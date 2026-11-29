-----

| Title     | Linux Perf ContextSwitch                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:12:46Z`                               |
| Updated @ | `2026-11-29T17:12:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/312) |

-----

# 上下文切换

上下文切换（context switch）是 CPU
从运行一个任务（进程/线程）**切换到另一个**的过程：保存当前任务的寄存器与状态，恢复另一个任务的状态。多任务系统靠它让多个程序"同时"运行，但切换本身**有代价**，过多会让
CPU 把时间花在切换而不是干活上。

## 为什么会切换

| 类型                 | 触发原因                                    | 例子                          |
| ------------------ | --------------------------------------- | --------------------------- |
| 自愿切换（voluntary）    | 任务**主动**让出 CPU：等 I/O、等锁、`sleep`、`yield` | 读磁盘、`futex` 等待、`epoll_wait` |
| 非自愿切换（involuntary） | 任务被**强制**换下：时间片用完、被更高优先级任务抢占            | CPU 争用、实时任务到来               |
| 中断                 | 硬件/软件中断打断当前任务，处理后返回（属于**模式切换**，不一定切换任务） | 网卡中断、时钟中断                   |

切换分三种：**进程切换**（换地址空间，代价最大）、**线程切换**（同进程内，共享地址空间，代价较小）、**用户态/内核态模式切换**（系统调用，不算任务切换，代价更小）。

## 切换时发生了什么

``` mermaid
flowchart LR
    A["任务 A 运行"] --> B["触发 时间片耗尽 或 等待"]
    B --> C["保存 A 的寄存器 程序计数器 栈指针"]
    C --> D["调度器选择任务 B"]
    D --> E["切换页表 地址空间（进程间）"]
    E --> F["恢复 B 的寄存器"]
    F --> G["任务 B 运行"]
```

图中：

  - 保存与恢复寄存器很快（微秒以内）；但**真正昂贵的是切换后的间接成本**：新任务的数据不在 CPU 缓存里（缓存冷），页表切换使 TLB
    失效，需要重新填充，分支预测器也要重新"学习"。
  - 进程间切换需要切换页表，TLB 刷新更多；同一进程的线程间切换则不需要。
  - 关键结论：直接开销约 1–5 μs，但间接的缓存/TLB 损失可能让实际代价高出一个数量级。

## 查看切换次数

``` bash
vmstat 1                          # cs 列：每秒总上下文切换数，in 列：中断数
pidstat -w 1                      # 每个进程：cswch/s（自愿）与 nvcswch/s（非自愿）
pidstat -w -t 1                   # 每个线程
cat /proc/<pid>/status | grep ctxt
# voluntary_ctxt_switches:    1234
# nonvoluntary_ctxt_switches: 56
perf stat -e context-switches,cpu-migrations -p <pid> -- sleep 10      # 见 perf stat 文章
sar -w 1                          # 全局：proc/s（新建进程）、cswch/s
```

字段见
[vmstat](0307_Tools_OS_vmstat.md)、[pidstat](0309_Tools_OS_pidstat.md)。

## 如何解读

| 现象                     | 含义                       | 方向                                                                                                        |
| ---------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------- |
| `nvcswch/s` 很高         | 任务频繁被抢占，CPU 争用           | CPU 饱和：减少并发、绑核、提高优先级，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)、[nice renice](0248_Tools_Process_nice.md) |
| `cswch/s` 很高           | 任务频繁阻塞等待                 | I/O、锁竞争、频繁小通信（IPC）；找阻塞点，见 [off-CPU 分析](0341_Tools_Perf_OffCPU.md)                                         |
| 系统整体 `cs` 异常高 + `sy` 高 | 线程太多或锁竞争严重               | 减少线程数、使用线程池/异步、改善锁粒度                                                                                      |
| `cs` 高但吞吐正常            | 可能是 I/O 密集的正常现象（如大量网络连接） | 对比基线，见 [基线与对比](0303_Linux_Perf_Baseline.md)                                                               |

一个粗略的经验：每个 CPU 核每秒**几千次**切换是常态，**几万到十万以上**且伴随性能下降就值得调查——不过要与基线比较。

## 造成过多切换的常见原因

1.  **线程/进程过多**（远超核数）：每个任务只跑一点点就被换下。
2.  **锁竞争**：线程拿不到锁而睡眠，持锁者释放后再被唤醒，反复切换，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[线程与
    futex](0369_Linux_Kernel_Futex.md)。
3.  **大量短暂的阻塞调用**：同步 I/O、频繁 `sleep(0)`。
4.  **进程间通信（管道、Unix socket）的乒乓**：生产者-消费者紧密交替，见 [管道与
    FIFO](0404_Linux_IPC_Pipe.md)。
5.  **定时器/中断风暴**：高频率 timer、网络小包，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)。
6.  **实时优先级抢占**：见 [实时调度 FIFO RR
    DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 优化思路

| 目标             | 做法                                                                                                                     |
| -------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 减少线程数          | 线程池大小≈核数×(1+等待/计算比)；使用事件驱动/异步 I/O（`epoll`、`io_uring`），见 [epoll](0401_Linux_Kernel_Network_epoll.md)                    |
| 降低锁竞争          | 缩小临界区、使用无锁/分片结构、读写锁、RCU，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)                                                         |
| 批量处理           | 合并小请求、批量系统调用，减少往返                                                                                                      |
| 绑核/亲和性         | 让任务固定在某些核上，减少迁移与缓存失效，见 [taskset](0034_Tools_Process_taskset.md)、[CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md) |
| 调整优先级          | 避免关键任务被无谓抢占                                                                                                            |
| 增大时间片/减少抢占（谨慎） | 调度器参数，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                                                                     |

## 追踪具体的切换

``` bash
sudo perf sched record -- sleep 5 && sudo perf sched latency       # 记录调度事件并分析延迟
sudo perf trace -s -p <pid>                                          # 系统调用汇总
sudo bpftrace -e 'tracepoint:sched:sched_switch { @[args->prev_comm] = count(); }'    # 按进程统计被切走次数
sudo bpftrace -e 'tracepoint:sched:sched_switch /args->prev_state != 0/ { @[kstack] = count(); }' | head   # 自愿切换时的内核栈
```

追踪基础设施见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)、[eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)；采样与追踪的选择见
[采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 与其他概念的关系

  - **调度器**决定谁来跑、何时切换，见 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)。
  - **运行队列**长度反映等待 CPU 的任务数，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)。
  - **CPU 迁移**（任务从一个核换到另一个核）比同核切换代价更大，`perf stat -e cpu-migrations` 可统计。
  - 与 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md) 中的 `sy` 紧密相关：切换在内核态执行。

## 常见问题

1.  **上下文切换高就一定是问题吗**：不一定，需结合 CPU 使用率、延迟和基线判断。
2.  **线程越多越好吗**：不是，超过核数后收益递减，切换开销增加。
3.  **为什么容器里看到的切换数怪**：`/proc/stat` 的 `ctxt` 是宿主机全局的；容器内进程用
    `/proc/<pid>/status`。
4.  **如何降低中断导致的切换**：中断合并（`ethtool -C`）、RSS/RPS、中断亲和。
5.  **虚拟机里切换更贵**：VM exit 与宿主调度叠加，注意 `%steal`。

## 相关文章

  - [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)
  - [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)
  - [pidstat](0309_Tools_OS_pidstat.md)
  - [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)
