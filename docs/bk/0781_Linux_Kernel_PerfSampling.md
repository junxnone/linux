-----

| Title     | Linux Kernel PerfSampling                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:00:15Z`                               |
| Updated @ | `2026-12-06T04:00:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/781) |

-----

# perf 采样原理

`perf record`
通过**性能监控单元（PMU）计数器溢出中断**或**定时器**周期性**采样**程序状态（指令指针、调用栈），统计各函数占比。理解其原理才能正确解读火焰图与热点，并知道**采样偏差**从何而来。用法见
[perf
与硬件计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)，概念对比见
[采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 采样流程

``` mermaid
flowchart TD
    A["perf_event_open 配置事件 cycles 频率 99Hz 或 周期"] --> B["PMU 计数器 编程为 溢出时产生 NMI 中断"]
    B --> C["计数器溢出 触发 PMI 中断 NMI"]
    C --> D["内核中断处理 perf_event_overflow 记录 IP 栈 pid tid 时间 CPU 等"]
    D --> E["写入 mmap 环形缓冲 ring buffer"]
    E --> F["perf record 用户态 读取 写入 perf.data"]
    F --> G["perf report script 符号化 聚合 火焰图"]
```

图中：硬件计数器每累计 N 个事件就**溢出中断**，内核在中断里记录**当前执行位置与调用栈**，写入共享环形缓冲，用户态进程读取并保存。

## 事件类型

| 类型     | 例子                                                        | 机制                                               |
| ------ | --------------------------------------------------------- | ------------------------------------------------ |
| 硬件事件   | `cycles`、`instructions`、`cache-misses`、`branch-misses`    | PMU 计数器溢出                                        |
| 软件事件   | `cpu-clock`、`task-clock`、`page-faults`、`context-switches` | 内核 hrtimer / 软件计数                                |
| 跟踪点    | `sched:sched_switch`、`syscalls:*`                         | tracepoint 每次触发记录                                |
| 动态探针   | kprobe、uprobe                                             | 见 [kprobe 实现原理](0779_Linux_Kernel_KprobeImpl.md) |
| 原始 PMU | `-e r003c`                                                | 厂商事件编码                                           |

``` bash
perf list | head -30
sudo perf record -F 99 -a -g -- sleep 10           # 按频率 99Hz（每秒 99 次）全系统采样
sudo perf record -e cycles -c 1000000 ./app         # 按周期：每 100 万个 cycles 采一次
sudo perf record -e cpu-clock -F 999 -p <PID>       # 无 PMU 的虚拟机里用软件时钟
perf stat -e cycles,instructions ./app              # 计数模式（不采样）
sudo sysctl kernel.perf_event_paranoid=1            # 权限
```

## 频率与周期

| 模式 | 参数      | 说明                                 |
| -- | ------- | ---------------------------------- |
| 频率 | `-F 99` | 内核动态调整周期使**每秒约 99 个样本**（默认 4000Hz） |
| 周期 | `-c N`  | 每 N 个事件一个样本，样本量与事件数成正比             |

用 **99/997** 而非 100/1000 避免与系统定时器\*\*同步（lockstep）\*\*造成偏差。统计误差随样本数增加按
$1/\\sqrt{n}$ 降低，**至少几千个样本**才稳定。

## 采样偏差（skid）

  - PMU 溢出中断要经过流水线，记录的 IP 可能**偏离真正触发事件的指令**几条到几十条（**skid**）。
  - **PEBS（Intel）/ IBS（AMD）/ SPE（ARM）** 由硬件在触发时直接记录**精确 IP**：`-e
    cycles:pp`、`:ppp`。
  - 跨 NMI 的采样会错过**关中断区**（旧的 `cpu-clock` 软件事件不能在关中断时采样）。
  - **inlined 函数**、JIT 代码、缺符号导致归因不准。

## 调用栈获取

| 方式                         | 说明                           | 取舍                                                                  |
| -------------------------- | ---------------------------- | ------------------------------------------------------------------- |
| `--call-graph fp`（默认 `-g`） | 沿**帧指针**链回溯                  | 快，但要求 `-fno-omit-frame-pointer`；多数发行版库没有帧指针                         |
| `--call-graph dwarf`       | 复制一段**用户栈**，事后用 DWARF CFI 展开 | 通用，**开销大、数据量大**                                                     |
| `--call-graph lbr`         | Intel **LBR**（最近分支记录）硬件回溯    | 快，深度有限（约 16–32）                                                     |
| **ORC**（内核）                | 内核栈用 ORC 展开器                 | 内核默认                                                                |
| eBPF stack                 | `bpf_get_stackid`            | 用于 BCC/bpftrace，见 [bpftrace 剖析实战](0679_Linux_Perf_bpftraceCases.md) |

``` bash
sudo perf record -F 99 -a --call-graph dwarf,16384 -- sleep 10
sudo perf report --no-children --stdio | head -50
sudo perf script -F comm,pid,tid,time,ip,sym | head
```

## 采样 vs 追踪

| 项目   | 采样               | 追踪（trace）                                                   |
| ---- | ---------------- | ----------------------------------------------------------- |
| 记录什么 | 周期性"快照"（统计性）     | **每个**事件                                                    |
| 开销   | **低且可控**（与频率成正比） | 与事件频率成正比，可能很高                                               |
| 精度   | 统计近似，抓不到短暂事件     | 精确，不会漏                                                      |
| 适合   | CPU 热点、整体画像      | 延迟、顺序、因果，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md) |

## 虚拟机与容器

  - 云虚拟机常**没有虚拟 PMU**，只能 `cpu-clock`（基于 hrtimer，精度和能采样的上下文受限）。
  - 容器内 perf 需要 `CAP_PERFMON`/`SYS_ADMIN` 与 `perf_event_paranoid`，见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。
  - 多路复用：计数器数量有限（通常 4–8），事件过多会**时分复用**并按比例缩放（`perf stat` 显示百分比），结果有误差。

## 排错

| 现象                | 原因                           |
| ----------------- | ---------------------------- |
| 大量 `[unknown]`    | 缺符号/帧指针；安装 debuginfo，`-g` 编译 |
| 栈很浅或错             | 无帧指针；改 `dwarf` 或 `lbr`       |
| `cycles` 不支持      | 虚拟机无 PMU，用 `cpu-clock`       |
| 样本偏向定时器附近         | 频率与系统 tick 同步，换 99/997       |
| 丢样本 `lost chunks` | 缓冲不足，`-m` 增大 mmap 页数，降低频率    |

读图见 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md)，持续采集见 [Pyroscope
持续剖析](0678_Linux_Perf_Pyroscope.md)。

## Reference

  - [perf wiki](https://perf.wiki.kernel.org/)
  - 《Systems Performance》第 13 章
