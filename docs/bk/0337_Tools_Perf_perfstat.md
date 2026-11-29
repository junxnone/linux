-----

| Title     | Tools Perf perfstat                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:27:15Z`                               |
| Updated @ | `2026-11-29T17:27:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/337) |

-----

# perf stat

`perf` 是 Linux 内核自带的**性能分析工具集**（包
`linux-tools`），统一了硬件性能计数器、软件事件、跟踪点的访问。其中
`perf stat` 是最简单的用法：**运行一个命令（或观察一段时间），统计事件总数并汇总输出**——像给程序做一次"体检"，告诉你用了多少
CPU 周期、执行了多少指令、缓存/分支表现如何、发生了多少上下文切换和缺页。它**开销极低**，是性能分析的第一步，随后再用 [perf
record 与 report](0338_Tools_Perf_perfrecord.md) 找热点。

## 安装与权限

``` bash
sudo apt install linux-tools-common linux-tools-$(uname -r)    # perf 工具需要与内核版本匹配
perf --version
cat /proc/sys/kernel/perf_event_paranoid        # 权限级别：-1 无限制 … 2/3 严格
sudo sysctl -w kernel.perf_event_paranoid=1     # 允许普通用户统计自己的进程（见 sysctl 文章）
```

虚拟机中通常没有硬件计数器（显示 `<not supported>`），需宿主启用 vPMU；容器内需要
`CAP_PERFMON`/`CAP_SYS_ADMIN`。

## 基本用法

``` bash
perf stat ls                                   # 统计一个命令
perf stat -r 10 ./myprog                       # 重复 10 次，输出平均值与波动（±）
perf stat -p 1234 -- sleep 10                  # 统计已运行进程 10 秒
perf stat -a -- sleep 5                        # 全系统（所有 CPU）5 秒
perf stat -a -A -- sleep 5                     # -A：分别列出每个 CPU
perf stat -e cycles,instructions,cache-misses ./myprog           # 指定事件
perf stat -I 1000 -a -- sleep 10               # 每 1000 ms 输出一次区间值（时间序列）
perf stat -d ./myprog                          # -d：增加详细事件（L1/LLC 缓存），-dd / -ddd 更多
perf stat --topdown -a -- sleep 5              # 自顶向下微架构分析（支持的 CPU）
```

## 输出解读

``` text
 Performance counter stats for './myprog':

         12,345.67 msec task-clock                #    0.998 CPUs utilized
             3,210      context-switches          #  260.0 /sec
                12      cpu-migrations            #    1.0 /sec
            45,000      page-faults               #    3.6 K/sec
    36,000,000,000      cycles                    #    2.916 GHz
    50,400,000,000      instructions              #    1.40  insn per cycle
     9,000,000,000      branches                  #  729.0 M/sec
        90,000,000      branch-misses             #    1.00% of all branches

      12.370000000 seconds time elapsed
      12.280000000 seconds user
       0.060000000 seconds sys
```

| 指标                             | 含义与判断                                                                      |
| ------------------------------ | -------------------------------------------------------------------------- |
| `task-clock` / `CPUs utilized` | 进程**实际占用 CPU** 的毫秒数与平均占用的 CPU 数；接近 1 说明单线程满负荷运行，远小于 1 说明大量时间在**等待**（I/O/锁） |
| `context-switches`             | 上下文切换数，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)                         |
| `cpu-migrations`               | 在 CPU 之间迁移的次数，多则缓存局部性差，可绑核，见 [taskset](0034_Tools_Process_taskset.md)      |
| `page-faults`                  | 缺页次数，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)                       |
| `cycles`                       | CPU 时钟周期数（与频率有关，`GHz` 显示平均频率，见 [turbostat](0314_Tools_OS_turbostat.md)）    |
| `instructions`                 | 退休（执行完）的指令数                                                                |
| **`insn per cycle`（IPC）**      | 每周期指令数 = instructions / cycles，反映 CPU 效率                                   |
| `branches` / `branch-misses`   | 分支指令数 / 预测失败占比，一般 \< 2%                                                    |
| `time elapsed / user / sys`    | 墙钟时间 / 用户态 / 内核态耗时，`sys` 大说明系统调用多                                          |

**IPC 的解读**：现代 CPU 峰值可达 4–6。IPC \< 1 通常说明 CPU
大量周期在**等待数据**（内存/缓存未命中）；IPC \> 2
说明执行效率高。IPC 低 + `cache-misses` 高 → 内存受限，见 [CPU 缓存与 perf
计数器](0315_Linux_Perf_CPUCache.md)。

## 事件类型

``` bash
perf list                              # 列出本机支持的所有事件
perf list hw                           # 硬件事件：cycles instructions cache-misses branch-misses …
perf list sw                           # 软件事件：context-switches page-faults cpu-migrations …
perf list cache                        # 缓存事件：L1-dcache-load-misses LLC-load-misses dTLB-load-misses …
perf list tracepoint | head            # 内核跟踪点（sched:sched_switch 等），见 tracepoint 文章
perf stat -e 'sched:sched_switch' -a -- sleep 5        # 统计跟踪点触发次数
perf stat -e 'syscalls:sys_enter_*' -p 1234 -- sleep 5 # 统计各系统调用次数（通配）
```

| 类别                                    | 说明                                                           | 虚拟机支持        |
| ------------------------------------- | ------------------------------------------------------------ | ------------ |
| 硬件（`cycles`、`instructions`…）          | CPU 的 PMU 计数器                                                | 通常无（除非 vPMU） |
| 软件（`context-switches`、`page-faults`…） | 内核自己维护的计数                                                    | 有            |
| 跟踪点（`sched:*`、`block:*`、`syscalls:*`） | 内核静态探针，见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) | 有            |
| 原始事件 `r<hex>` / `cpu/event=…/`        | 直接指定 CPU 型号相关的事件编码                                           | 取决于 CPU      |

## 计数器复用与精度

CPU 的硬件计数器数量有限（常见 4–8
个）。请求的事件数超过它时，内核会**轮流（multiplexing）使用计数器**，然后按比例放大估算，输出里会出现事件后面的百分比，如
`(66.67%)`：

``` text
     9,000,000,000      branches                  (66.67%)
        90,000,000      branch-misses             (66.67%)
```

百分比表示该事件**实际被监测的时间占比**，低于 100% 说明是估算值，精度下降。减少同时统计的事件（分几次运行），或使用事件组 `-e
'{cycles,instructions}'` 保证它们同时被计数。

## 实战例子

``` bash
# 比较两种实现
perf stat -r 5 -e task-clock,cycles,instructions,cache-misses ./impl_a
perf stat -r 5 -e task-clock,cycles,instructions,cache-misses ./impl_b

# 判断一个服务是 CPU 受限还是在等待
perf stat -p $(pgrep -o myservice) -- sleep 10
# "CPUs utilized" 远小于 1 → 大部分时间在睡眠（等 I/O/锁），转向 off-CPU 分析
# CPUs utilized ≈ 线程数 → CPU 密集，转向 perf record 找热点

# 看全系统每秒的上下文切换和缺页
perf stat -a -I 1000 -e context-switches,page-faults,cpu-migrations -- sleep 10
```

``` mermaid
flowchart TD
    A["perf stat：体检"] --> B{"CPUs utilized 与 IPC"}
    B -->|"利用率低"| C["大量等待：off-CPU 分析 见 off-CPU"]
    B -->|"利用率高 IPC 低"| D["内存或缓存受限：perf record 采样 cache-misses 事件"]
    B -->|"利用率高 IPC 高"| E["计算受限：perf record -g 找热点函数 火焰图"]
    B -->|"branch-misses 高"| F["分支预测问题"]
    B -->|"context-switches 或 sys 高"| G["频繁切换 或 系统调用多：strace perf trace"]
```

图中：

  - `perf stat` 的结果用来**选择下一步**：该用采样（找 CPU 热点）、off-CPU 分析（找等待）、还是追踪系统调用。
  - 这与 [USE
    方法](0300_Linux_Perf_USE.md)、[排错流程](0302_Linux_Perf_Troubleshooting.md)
    的思路一致：先低成本地分类，再深入。

## 输出到文件与脚本处理

``` bash
perf stat -x, -o stat.csv -e cycles,instructions ./myprog        # -x, CSV 输出，-o 写文件
perf stat -j ./myprog                                              # JSON 输出（较新版本）
awk -F, '$3=="instructions"{i=$1} $3=="cycles"{c=$1} END{printf "IPC=%.2f\n", i/c}' stat.csv    # 计算 IPC，见 awk 文章
```

## 常见问题

1.  **`<not supported>`**：虚拟机无 PMU，或 CPU 不支持该事件；改用软件事件/跟踪点。
2.  **`<not counted>`**：计数器不足或权限不够，减少事件、提升权限。
3.  **`Permission denied`/`perf_event_paranoid`**：调整参数或使用 root。
4.  **perf 版本与内核不匹配**：安装对应 `linux-tools-$(uname -r)`。
5.  **结果波动大**：用 `-r` 重复；固定频率与绑核，见
    [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。
6.  **短命令统计不准**：执行时间太短，计数的相对误差大，延长或重复运行。

## 相关文章

  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
  - [USE 方法](0300_Linux_Perf_USE.md)
