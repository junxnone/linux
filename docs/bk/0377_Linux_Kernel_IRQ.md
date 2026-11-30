-----

| Title     | Linux Kernel IRQ                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:15:00Z`                               |
| Updated @ | `2026-11-30T02:15:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/377) |

-----

# 硬中断与软中断

\*\*中断（interrupt）\*\*是硬件（网卡、磁盘、键盘、定时器）**主动通知 CPU"我有事要处理"**的机制。CPU
收到中断后暂停当前执行的代码，转去运行**中断处理程序**，处理完再回来。Linux
把中断处理分成两部分：\*\*硬中断（上半部）\*\*做最紧急的最少工作，\*\*软中断（下半部）\*\*做耗时的后续处理。这样既及时响应硬件，又不长时间关中断。

## 为什么要分上下半部

硬中断处理期间，**同一 CPU
上的该中断（甚至所有中断）被屏蔽**，所以必须极快。但很多处理很耗时（如网卡收到几百个包，要做协议栈解析）。解决：

``` mermaid
flowchart TD
    A["硬件产生中断（如网卡收到包）"] --> B["CPU 保存现场 跳转到中断处理入口 屏蔽该中断"]
    B --> C["上半部 hard IRQ：确认硬件 读取必要状态 把数据取出 登记下半部任务 约微秒级"]
    C --> D["打开中断 返回被打断的代码 或 立即进入软中断处理"]
    D --> E["下半部 softirq：协议栈处理 数据处理 可以较长 允许被硬中断打断"]
    E --> F["数据交给应用 唤醒等待的进程"]
```

图中：

  - **上半部（top
    half，硬中断）**：在**关中断**或屏蔽本中断的情况下运行，只做**必须立刻完成**的事（应答硬件、拷贝少量数据、调度下半部），尽快返回。
  - **下半部（bottom
    half，软中断等）**：在**开中断**状态下延后处理，可以较长；它也是**中断上下文**（不能睡眠），但可以被新的硬中断打断。
  - 关键结论：**"快速响应 + 延迟处理"**，在中断延迟与吞吐之间折中。

## 下半部的三种实现

| 机制                      | 上下文                                 | 能否睡眠   | 并发性                              | 说明                                                                                   |
| ----------------------- | ----------------------------------- | ------ | -------------------------------- | ------------------------------------------------------------------------------------ |
| **softirq（软中断）**        | 中断上下文                               | 否      | **同一种软中断可在多个 CPU 上同时运行**         | 静态定义的固定几种，性能关键（网络、块层、定时器）                                                            |
| **tasklet**             | 软中断（`HI_SOFTIRQ`/`TASKLET_SOFTIRQ`） | 否      | 同一个 tasklet **同一时刻只在一个 CPU 上运行** | 基于 softirq 的简化封装，驱动常用（正逐步淘汰），见 [tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md) |
| **workqueue（工作队列）**     | **进程上下文**（内核线程 `kworker`）           | **可以** | 由内核线程池调度                         | 需要睡眠/拿互斥锁/分配大块内存的延后工作                                                                |
| **threaded IRQ（线程化中断）** | 进程上下文（`irq/N-name` 线程）              | 可以     |                                  | `request_threaded_irq`：上半部极短，下半部在专属内核线程中运行；PREEMPT\_RT 默认如此                          |

## 内核定义的软中断

`include/linux/interrupt.h` 中固定的几类（按优先级从高到低）：

| 编号 | 名称                 | 用途                                                                  |
| -- | ------------------ | ------------------------------------------------------------------- |
| 0  | `HI_SOFTIRQ`       | 高优先级 tasklet                                                        |
| 1  | `TIMER_SOFTIRQ`    | 定时器到期处理，见 [时钟与定时器](0379_Linux_Kernel_Clock.md)                      |
| 2  | `NET_TX_SOFTIRQ`   | 网络发送                                                                |
| 3  | `NET_RX_SOFTIRQ`   | **网络接收**（NAPI 轮询），见 [网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md) |
| 4  | `BLOCK_SOFTIRQ`    | 块设备 I/O 完成                                                          |
| 5  | `IRQ_POLL_SOFTIRQ` | 中断轮询                                                                |
| 6  | `TASKLET_SOFTIRQ`  | 普通 tasklet                                                          |
| 7  | `SCHED_SOFTIRQ`    | 调度器负载均衡                                                             |
| 8  | `HRTIMER_SOFTIRQ`  | 高精度定时器（部分），见 [hrtimer](0380_Linux_Kernel_hrtimer.md)                |
| 9  | `RCU_SOFTIRQ`      | RCU 回调，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)                       |

``` bash
cat /proc/softirqs                          # 每种软中断在每个 CPU 上的累计次数
watch -n1 "grep -E 'NET_RX|NET_TX|TIMER' /proc/softirqs"      # 观察变化，见 watch 文章
ps -eo pid,comm | grep ksoftirqd             # 每个 CPU 一个 ksoftirqd/N 内核线程
```

## 软中断何时运行

1.  **硬中断返回时**（`irq_exit()`）：处理本次中断挂起的软中断，最常见的路径，保证低延迟。
2.  在 **`local_bh_enable()`**（重新允许下半部）时：之前被禁用的软中断补做。
3.  由 **`ksoftirqd/N`
    内核线程**：当软中断太多/处理太久（避免饿死用户任务）时，转交给这个**可调度的线程**慢慢处理。`top`
    中看到 `ksoftirqd` 占用高，说明软中断负载很大（常见是**网络包处理**）。

<!-- end list -->

``` mermaid
flowchart LR
    A["硬中断处理结束 irq_exit"] --> B{"有挂起的软中断?"}
    B -->|"是 且 不过量"| C["在当前上下文直接处理 最多约 2 ms 或 10 轮"]
    C -->|"仍有剩余"| D["唤醒 ksoftirqd 线程 由它继续 参与普通调度"]
    B -->|"否"| E["返回被中断的任务"]
```

图中：

  - 软中断首先**就地**处理以降低延迟，但有时间/次数限制，防止长期霸占 CPU；超出后转给
    `ksoftirqd`，让它与普通任务一起被调度，保证用户任务不被饿死。
  - 如果 `ksoftirqd` 持续满载，说明网络/块 I/O 的软中断吞吐成为瓶颈，需要分散到多个 CPU（RSS/RPS、中断亲和）。

## 查看硬中断

``` bash
cat /proc/interrupts
```

``` text
           CPU0       CPU1       CPU2       CPU3
  0:         12          0          0          0   IO-APIC   2-edge      timer
  1:          0          0        850          0   IO-APIC   1-edge      i8042
 24:     120344          0          0          0   PCI-MSIX 524288-edge   eth0-TxRx-0
 25:          0     118220          0          0   PCI-MSIX 524289-edge   eth0-TxRx-1
LOC:    3012345    2998771    3001222    2990000   Local timer interrupts
NMI:          3          2          1          2   Non-maskable interrupts
```

| 列/行        | 含义                                                  |
| ---------- | --------------------------------------------------- |
| 第一列编号      | IRQ 号（`LOC`、`NMI`、`RES` 等为特殊/架构定义的计数）               |
| 各 CPU 列    | 该中断在各 CPU 上处理的累计次数                                  |
| 中断控制器/触发方式 | `IO-APIC`、`PCI-MSI(X)`（消息信号中断）、`edge` 边沿/`level` 电平 |
| 设备名        | 注册该中断的驱动设备，如 `eth0-TxRx-0` 表示网卡第 0 个队列              |

多队列网卡（MSI-X）每个队列一个中断，分布到不同 CPU，是网络**多核扩展**的基础。观察每秒中断数用 `vmstat 1` 的 `in`
列，见 [vmstat](0307_Tools_OS_vmstat.md)；`mpstat -I SUM/CPU` 看每核分布，见
[mpstat](0308_Tools_OS_mpstat.md)；`%irq`/`%soft`（`hi`/`si`）占比见 [CPU
使用率分解](0311_Linux_Perf_CPUUsage.md)。

## 中断亲和性（smp\_affinity）

决定一个中断由**哪些 CPU** 处理：

``` bash
cat /proc/irq/24/smp_affinity              # 十六进制位掩码，如 f = CPU 0–3
cat /proc/irq/24/smp_affinity_list         # 列表形式：0-3
echo 2 | sudo tee /proc/irq/24/smp_affinity_list        # 绑定到 CPU 2
cat /proc/irq/24/effective_affinity_list   # 实际生效的
sudo systemctl enable --now irqbalance     # irqbalance 守护进程：自动均衡，见 systemctl 文章
sudo apt install irqbalance
```

绑定原则：

| 目标     | 做法                                                                                                                                        |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 网络高吞吐  | 多队列网卡，让各队列中断分散到不同核（或同一 NUMA 节点内的核，靠近网卡），见 [NUMA](0388_Linux_Kernel_Memory_NUMA.md)、[CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md) |
| 实时/低延迟 | 把中断**全部绑到专用的"管家核"**，隔离核上不处理中断，见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)                                              |
| 避免单核瓶颈 | 一个队列中断全落在一个核时，该核 `%soft` 满载（用 `mpstat -P ALL` 发现）                                                                                         |

网络层面还有 **RSS**（网卡硬件按流哈希到多个队列）、**RPS/RFS**（软件把包分发到多个
CPU，`/sys/class/net/eth0/queues/rx-0/rps_cpus`）、**XPS**（发送队列与 CPU 对应）。

## 中断合并与 NAPI

高速网络下，每个包一个中断会使 CPU 被中断淹没（中断风暴）。两个机制缓解：

  - **中断合并（interrupt coalescing）**：网卡攒够一批包或一小段时间才触发一次中断，`ethtool -c
    eth0` / `-C eth0 rx-usecs 50`。
  - **NAPI（New API）**：收包时先用中断通知，**之后关闭该队列中断改为轮询**（在 `NET_RX_SOFTIRQ`
    中批量收包），收完再重新开启中断。**低负载用中断（低延迟），高负载用轮询（高吞吐）**，详见 [网络设备与
    NAPI](0403_Linux_Kernel_Network_NAPI.md)。

## 驱动中使用中断（概念）

``` c
// 申请中断
int ret = request_irq(irq, my_handler, IRQF_SHARED, "mydev", dev);
// 或线程化：request_threaded_irq(irq, hard_handler, thread_fn, flags, name, dev);

static irqreturn_t my_handler(int irq, void *dev_id) {
    // 上半部：应答硬件、读取少量状态；不能睡眠
    schedule_work(&dev->work);          // 把耗时工作交给下半部（工作队列）
    return IRQ_HANDLED;
}
free_irq(irq, dev);
```

要点：处理函数运行在**中断上下文**，**不能睡眠**（不能用
`mutex_lock`、`kmalloc(GFP_KERNEL)`、`copy_to_user`），共享数据需用自旋锁保护（`spin_lock_irqsave`）；详见
[中断处理](0441_Driver_Hardware_IRQ.md)、[tasklet 与
workqueue](0378_Linux_Kernel_Workqueue.md)、[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 常见问题

1.  **`ksoftirqd/N` 占满一个核**：软中断（多为网络）负载过高/集中在一个核；开启 RSS/RPS、调整中断亲和、增大
    `net.core.netdev_budget`，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。
2.  **`/proc/interrupts` 里某中断计数全落在 CPU0**：亲和性未分散；启用 `irqbalance` 或手动绑定。
3.  **系统 `%irq` 很高**：硬件中断风暴（设备故障、驱动 bug、网卡丢包重传）；找出增长最快的 IRQ 号。
4.  **"irq 16: nobody cared"**：中断没有被任何处理函数认领（共享中断硬件问题），内核会屏蔽它；`dmesg`
    查看，见 [dmesg](0277_Tools_OS_dmesg.md)。
5.  **在中断处理函数里睡眠**：内核报 `BUG: scheduling while atomic`；改用工作队列/线程化中断。
6.  **想统计中断延迟**：`cyclictest`、ftrace 的 `irqsoff` tracer，见 [ftrace 与
    trace-cmd](0345_Tools_Trace_ftrace.md)。

## 相关文章

  - [tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md)
  - [mpstat](0308_Tools_OS_mpstat.md)
