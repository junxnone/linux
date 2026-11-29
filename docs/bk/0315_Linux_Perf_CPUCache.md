-----

| Title     | Linux Perf CPUCache                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:01Z`                               |
| Updated @ | `2026-11-29T17:13:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/315) |

-----

# CPU 缓存与 perf 计数器

CPU 比内存快得多（访问内存约 100 ns，访问 L1 缓存约 1
ns），因此在两者之间设有多级**缓存**。程序性能常常取决于**缓存命中率**，而不仅仅是指令数。现代
CPU 内置的\*\*性能监控单元（PMU）\*\*可以用硬件计数器统计缓存未命中、分支预测失败、每周期指令数等，`perf stat`
就是读取它们的工具。

## 存储层次

``` mermaid
flowchart TD
    R["寄存器 约 0.3 ns"] --> L1["L1 缓存 32–64 KB 每核 约 1 ns"]
    L1 --> L2["L2 缓存 256 KB–2 MB 每核 约 4 ns"]
    L2 --> L3["L3 缓存 数 MB–数十 MB 共享 约 10–40 ns"]
    L3 --> M["内存 DRAM 约 80–100 ns"]
    M --> D["SSD 约 100 μs / 机械盘 约 10 ms"]
```

图中：

  - 越靠近 CPU 越快、越小、越贵；每一级都是下一级的缓存。命中最近一级最快，未命中则逐级向下查找。
  - 一次 L3 未命中（要访问内存）的代价约等于几百个时钟周期，足以让 CPU 空转等待。
  - 关键结论：**高性能代码的核心是让数据待在缓存里**，也就是提高局部性。

可用 `lscpu -C` 或 `lscpu | grep cache` 查看各级缓存大小，见 [lscpu lsmem
lsblk](0281_Tools_OS_lscpu.md)。

## 局部性原理

| 局部性   | 含义               | 优化                           |
| ----- | ---------------- | ---------------------------- |
| 时间局部性 | 刚访问过的数据很快会再次访问   | 复用已加载的数据，避免反复遍历              |
| 空间局部性 | 访问某地址后，附近地址也会被访问 | 顺序访问数组；缓存以 64 字节**缓存行**为单位加载 |

例：按行遍历二维数组（内存中连续）比按列遍历快得多，因为后者每次访问都跳过一个缓存行。数据结构紧凑（结构体字段排布、数组代替链表）也能显著提高命中率。

## 缓存未命中的三类

| 类型                | 原因                           |
| ----------------- | ---------------------------- |
| 强制未命中（compulsory） | 第一次访问，必然未命中                  |
| 容量未命中（capacity）   | 工作集比缓存大，数据被淘汰                |
| 冲突未命中（conflict）   | 多个地址映射到同一组缓存行，互相驱逐           |
| 一致性未命中（coherence） | 多核共享数据被其他核修改，本核缓存失效（**伪共享**） |

## perf stat：读取硬件计数器

``` bash
sudo apt install linux-tools-common linux-tools-$(uname -r)
perf stat ./myprog                              # 运行程序并统计
perf stat -p 1234 -- sleep 10                   # 统计某进程 10 秒
perf stat -a -- sleep 5                         # 全系统
perf stat -e cycles,instructions,cache-references,cache-misses,branches,branch-misses ./myprog
perf stat -d ./myprog                           # 输出更详细（含 L1/LLC 缓存）
perf list | less                                # 列出可用事件
```

示例输出：

``` text
 Performance counter stats for './myprog':
      12,345.67 msec task-clock                #    0.998 CPUs utilized
         3,210      context-switches          #  260.0 /sec
    36,000,000,000  cycles                    #    2.916 GHz
    50,400,000,000  instructions              #    1.40  insn per cycle
     9,000,000,000  branches
        90,000,000  branch-misses             #    1.00% of all branches
       800,000,000  cache-misses              #   12.5 % of all cache refs
```

| 指标                                  | 含义                             | 评估                                              |
| ----------------------------------- | ------------------------------ | ----------------------------------------------- |
| `cycles`                            | CPU 时钟周期数                      | 与频率相关，见 [turbostat](0314_Tools_OS_turbostat.md) |
| `instructions`                      | 执行的指令数                         |                                                 |
| **IPC（insn per cycle）**             | 每周期指令数 = instructions / cycles | **越高越好**；现代 CPU 峰值约 4–6；低于 1 通常说明在**等待**（内存、缓存） |
| `cache-misses` / `cache-references` | 缓存未命中数 / 访问数（通常指末级缓存 LLC）      | 比例高说明内存访问瓶颈                                     |
| `branch-misses`                     | 分支预测失败                         | 一般 \< 2%；高则影响流水线                                |
| `context-switches`、`cpu-migrations` | 切换与迁移次数                        | 见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)     |
| `task-clock`                        | 进程实际在 CPU 上运行的毫秒数              |                                                 |

IPC 的计算：

$$ \\text{IPC} = \\frac{\\text{instructions}}{\\text{cycles}} $$

其中：

  - $\\text{instructions}$：退休（完成）的指令数。
  - $\\text{cycles}$：消耗的时钟周期数。
  - IPC 低（如 0.3–0.8）：CPU 大部分时间在**停顿等待数据**——典型的内存受限（memory-bound）；IPC
    高（\> 2）：CPU
    在高效地执行指令，属于计算受限（compute-bound）。优化方向因此不同：前者改善内存访问，后者减少指令数或用
    SIMD。

## 用计数器诊断

``` mermaid
flowchart TD
    A["perf stat 得到 IPC 与 miss 比例"] --> B{"IPC 低"}
    B -->|"是 且 cache-misses 高"| C["内存受限：改善数据布局 减小工作集 预取 对齐 避免伪共享"]
    B -->|"是 且 branch-misses 高"| D["分支预测问题：减少不可预测分支 排序数据 无分支写法"]
    B -->|"是 但两者都不高"| E["可能在等 I/O 锁 或 频率低 / 被降频 / 虚拟机 steal"]
    B -->|"否 IPC 高"| F["计算受限：减少指令数 向量化 SIMD 更好的算法"]
```

图中：

  - 先用 IPC 判断"在忙还是在等"，再用 miss 计数器定位等什么。
  - 与采样结合：`perf record -e cache-misses` 可以找到**是哪些函数、哪些代码行**产生了大量缓存未命中，见
    [perf record 与 report](0338_Tools_Perf_perfrecord.md)。
  - 关键结论：计数器告诉你"现象"，采样告诉你"位置"，见
    [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 采样具体事件

``` bash
sudo perf record -e cache-misses -c 10000 -g ./myprog         # 每 10000 次未命中采样一次
sudo perf report --stdio
sudo perf record -e LLC-load-misses -a -g -- sleep 10
sudo perf mem record ./myprog && sudo perf mem report         # 内存访问分析（支持的 CPU）
sudo perf c2c record ./myprog && sudo perf c2c report         # 检测伪共享（false sharing）
```

## 伪共享（false sharing）

两个线程各自修改**不同的变量**，但这两个变量位于**同一缓存行**（64
字节）。每次写入都会使对方核心的该缓存行失效，导致缓存行在核之间来回传递（"乒乓"），性能骤降：

``` c
struct counters { long a; long b; };   // a、b 在同一缓存行，两个线程分别写 a、b → 伪共享
struct counters { long a; char pad[56]; long b; };   // 填充/对齐到 64 字节，避免伪共享
```

`perf c2c` 能直接报告热点缓存行。多核同步的内存模型见
[原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)。

## 其他常用计数器

| 事件                                | 含义                                                                  |
| --------------------------------- | ------------------------------------------------------------------- |
| `L1-dcache-load-misses`           | L1 数据缓存读未命中                                                         |
| `LLC-load-misses`                 | 末级缓存未命中（访问内存）                                                       |
| `dTLB-load-misses`                | 数据 TLB 未命中，对应大页优化，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md) |
| `stalled-cycles-frontend/backend` | 流水线前端/后端停顿周期                                                        |
| `page-faults`                     | 缺页次数，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)                |
| `cpu-migrations`                  | 任务在核间迁移次数                                                           |

不同 CPU 型号支持的事件不同；虚拟机内通常**没有**硬件计数器（需宿主开启 vPMU）。

## 常见问题

1.  **`<not supported>` 或 `<not counted>`**：虚拟机无 PMU、事件在该 CPU
    不支持，或计数器不足引发复用（multiplexing）；减少同时统计的事件。
2.  **权限错误**：`perf_event_paranoid` 限制，`sudo sysctl
    kernel.perf_event_paranoid=1` 或使用 root，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)。
3.  **`cache-misses` 的具体含义依赖 CPU**：通常指 LLC，不同架构不同，用具体事件名更明确。
4.  **结果波动大**：频率变化、其他任务干扰；固定频率、绑核（见
    [taskset](0034_Tools_Process_taskset.md)）、多次取平均，见
    [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。
5.  **优化后指令数少了但没变快**：瓶颈在内存，不在指令数。

## 相关文章

  - [perf stat](0337_Tools_Perf_perfstat.md)
  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)
  - [页缓存](0384_Linux_Kernel_Memory_PageCache.md)（软件层缓存，与 CPU 缓存不同）
