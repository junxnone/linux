-----

| Title     | Linux Perf RunQueue                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:12:51Z`                               |
| Updated @ | `2026-11-29T17:12:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/313) |

-----

# 运行队列与调度延迟

CPU 的**饱和度**不看使用率，而看**有多少任务在排队等
CPU**，以及它们**等了多久**。前者是**运行队列长度**，后者是**调度延迟**。当任务想运行却要先排队，响应时间就会变长——即使
CPU 使用率看起来"才 70%"。

## 概念

| 概念                                   | 含义                                  |
| ------------------------------------ | ----------------------------------- |
| 运行队列（run queue）                      | 每个 CPU 一个，保存**已就绪、等待在该 CPU 上运行**的任务 |
| 可运行任务（R 状态）                          | 正在运行，或在运行队列中等待                      |
| 运行队列长度                               | 等待 CPU 的任务数（不含正在运行的那个）              |
| 调度延迟（scheduling latency / wait time） | 任务从**变为可运行**到**真正获得 CPU** 之间的时间     |

``` mermaid
flowchart LR
    S["睡眠中的任务 被唤醒"] --> Q["进入某 CPU 的运行队列 排队"]
    Q -->|"调度延迟：等待时间"| R["获得 CPU 开始运行"]
    R --> T["时间片用完 或 主动阻塞"]
    T --> Q
    T --> S
```

图中：

  - 任务被唤醒后先进入运行队列，直到被调度器选中才开始运行，这段等待就是**调度延迟**。
  - CPU 越忙、队列越长，等待越久；对延迟敏感的服务（如接口响应）会直接受影响。
  - 关键结论：**队列长度/调度延迟是 CPU 饱和度的直接度量**，对应 [USE 方法](0300_Linux_Perf_USE.md)
    中 CPU 的 "S"。

## 查看运行队列长度

``` bash
vmstat 1                    # r 列：运行队列长度（含正在运行的），持续 > 核数 说明饱和
sar -q 1                    # runq-sz：运行队列长度；ldavg-1/5/15 平均负载；plist-sz：任务总数
cat /proc/loadavg           # 第四个字段 "3/512"：当前可运行数 / 总数
uptime                      # 负载，见 uptime 与负载文章
mpstat -P ALL 1             # 看是否各 CPU 均衡
```

`vmstat` 的 `r` 为运行中 + 排队的数量，若 `r` 长期大于 CPU 核数（$r \>
N\_{\\text{CPU}}$），说明**有任务在排队**。平均负载（[负载与 load
average](0304_Linux_Perf_LoadAverage.md)）还包含 D 状态，而 `r` 只反映 CPU
需求，因此更直接。

## 查看调度延迟

调度延迟不能从 `top` 看到，需要内核的调度统计或追踪：

``` bash
# pidstat 的 %wait：进程等待 CPU 的时间占比
pidstat -u 1                              # 见 pidstat 文章

# schedstat：每个进程累计的运行时间、等待时间、被调度次数
cat /proc/<pid>/schedstat                 # run_time(ns) wait_time(ns) timeslices
cat /proc/<pid>/sched | grep -E 'wait|sum_exec'

# perf sched：记录并统计调度延迟
sudo perf sched record -- sleep 10
sudo perf sched latency --sort max        # 各任务的平均/最大调度延迟
sudo perf sched timehist | head           # 时间线：wait time / sch delay / run time

# eBPF 工具（BCC）：runqlat 直方图
sudo runqlat-bpfcc 1 5                    # 见 BCC 工具集文章
sudo bpftrace -e 'tracepoint:sched:sched_wakeup { @s[args->pid] = nsecs; } tracepoint:sched:sched_switch /@s[args->next_pid]/ { @us = hist((nsecs - @s[args->next_pid]) / 1000); delete(@s[args->next_pid]); }'
```

`runqlat` 输出直方图（单位 μs）：

``` text
     usecs               : count     distribution
         0 -> 1          : 12043    |****************************************|
         2 -> 3          : 8120     |**************************          |
        ...
      1024 -> 2047       : 35       |                                    |
      4096 -> 8191       : 12       |                                    |
```

读法：大多数唤醒在几微秒内就获得 CPU，**长尾**（毫秒级）是问题所在；调度延迟的 p99 才反映用户的感受，见
[延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)。工具见 [BCC
工具集](0348_Tools_Trace_BCC.md)、[eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)。

## 调度延迟变大的原因

| 原因              | 说明                       | 处理                                                                                                                                    |
| --------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| CPU 饱和          | 任务数 \> 核数，必然排队           | 增加核数、减少并发、优化 CPU 使用，见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)                                                                        |
| 低优先级/权重         | nice 值大的任务得到的份额小         | 调整优先级，见 [nice renice](0248_Tools_Process_nice.md)                                                                                     |
| 实时任务抢占          | RT 任务独占核                 | 检查 `chrt -p`，见 [chrt](0012_Tools_chrt.md)、[实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)                                |
| 不均衡的负载          | 某些核队列很长，其他核空闲            | 负载均衡、绑核策略、`cpuset`，见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md)                                                           |
| cgroup CPU 限额   | 被 `cpu.max` 限流（throttle） | 检查 `cpu.stat` 的 `nr_throttled`，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)                                                |
| 虚拟机 steal       | 宿主机不给 vCPU 时间            | 看 `%steal`                                                                                                                            |
| 长时间关抢占/关中断的内核路径 | 内核中长耗时区间                 | 内核追踪（`irqsoff`、`preemptoff` tracer，见 [ftrace 原理](0419_Linux_Kernel_Trace_ftrace.md)）；抢占模型见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md) |
| 频率过低            | 省电模式使每次处理变慢              | 见 [turbostat](0314_Tools_OS_turbostat.md)                                                                                             |

## 排队论视角

CPU 使用率越高，等待时间非线性上升（见 [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md) 的 $W
= S/(1-\\rho)$）。所以**即使平均使用率只有 70–80%，突发流量仍可能造成明显排队**。对延迟敏感的在线服务，常让 CPU
平均使用率保持在 50%–60% 以内以留出余量。

## 与多核/NUMA

每个核有独立的运行队列，调度器通过**负载均衡**在核之间迁移任务。因此：

  - 整体 `r` 不大，但某个核上队列很长（绑核或亲和性设置不当）也会让特定任务延迟高，用
    [mpstat](0308_Tools_OS_mpstat.md) 看均衡性。
  - 迁移任务会损失缓存局部性，`perf stat -e cpu-migrations` 可统计；NUMA 下跨节点迁移代价更高，见
    [NUMA](0388_Linux_Kernel_Memory_NUMA.md)。

## 常见问题

1.  **`r` 比核数大一点算问题吗**：短时波动正常；持续大于核数且延迟变大才是饱和。
2.  **使用率不高但延迟抖动**：可能是突发（采样间隔内的尖峰）、cgroup 限流、绑核不均，用更细的采样与 `runqlat` 验证。
3.  **容器里 CPU 很闲但被限速**：查看 `/sys/fs/cgroup/.../cpu.stat` 的
    `throttled_usec`。
4.  **如何判断是调度延迟还是 I/O 延迟**：`pidstat -u` 的 `%wait` 与 `-d` 的 `iodelay`
    分别对应；`off-CPU` 分析区分阻塞原因，见 [off-CPU
    分析](0341_Tools_Perf_OffCPU.md)。
5.  **想要更低的调度延迟**：实时调度、`isolcpus` 隔离核、`nohz_full`、PREEMPT\_RT 内核，见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## 相关文章

  - [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)
  - [上下文切换](0312_Linux_Perf_ContextSwitch.md)
  - [负载与 load average](0304_Linux_Perf_LoadAverage.md)
  - [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)
