-----

| Title     | Linux Kernel Sched RealTime                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:14:39Z`                               |
| Updated @ | `2026-11-30T02:14:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/373) |

-----

# 实时调度 FIFO RR DEADLINE

普通任务由 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md) 公平分配
CPU，但**公平不等于可预测**：无法保证某个任务在 X 毫秒内一定得到
CPU。**实时调度**为对**时间确定性**有要求的任务（工业控制、音视频处理、机器人、通信基站）提供三种策略：`SCHED_FIFO`、`SCHED_RR`、`SCHED_DEADLINE`。它们的调度类优先级**高于**普通类。注意：**实时
≠ 快**，而是"**可预测的最坏响应时间**"。

## 三种实时策略

| 策略                            | 调度类    | 优先级范围                      | 规则                                                                              |
| ----------------------------- | ------ | -------------------------- | ------------------------------------------------------------------------------- |
| `SCHED_FIFO`                  | rt     | 1–99（越大越高）                 | 先进先出：任务一直运行，直到**主动让出/阻塞**或被**更高优先级**实时任务抢占；同优先级之间不按时间片轮转                        |
| `SCHED_RR`                    | rt     | 1–99                       | 同 FIFO，但同优先级任务之间按**时间片**（默认约 100 ms，`/proc/sys/kernel/sched_rr_timeslice_ms`）轮转 |
| `SCHED_DEADLINE`              | dl（最高） | 不用优先级，用**运行时间/截止期限/周期**三参数 | 基于 **EDF**（最早截止期限优先）+ **CBS**（恒定带宽服务器），带准入控制                                    |
| `SCHED_NORMAL`/`BATCH`/`IDLE` | fair   | nice -20..19               | 普通类，见 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)                             |

``` mermaid
flowchart TD
    A["调度类优先级 高 到 低"] --> B["stop 类"]
    B --> C["SCHED_DEADLINE：dl 类"]
    C --> D["SCHED_FIFO 与 SCHED_RR：rt 类 优先级 99 到 1"]
    D --> E["SCHED_NORMAL BATCH IDLE：fair 类 CFS 或 EEVDF"]
    E --> F["idle 类"]
```

图中：

  - 只要有可运行的 DEADLINE 任务，就先于所有 FIFO/RR；只要有可运行的 RT 任务，**所有普通任务都得不到 CPU**。
  - 因此**一个不阻塞的高优先级 RT 任务可以独占 CPU，使系统失去响应**（连 `ssh` 都进不去）。为防止这种情况，内核有
    **RT 限流**（见下文）。

## 使用：chrt

``` bash
chrt -p <pid>                       # 查看策略与优先级
chrt -f 50 ./rtapp                  # 以 SCHED_FIFO 优先级 50 启动
chrt -r 30 ./rtapp                  # SCHED_RR 优先级 30
chrt -f -p 80 <pid>                 # 修改已运行进程
chrt -b 0 ./job                     # SCHED_BATCH（普通类的批处理变体）
chrt -i 0 ./job                     # SCHED_IDLE
chrt -d --sched-runtime 5000000 --sched-deadline 10000000 --sched-period 10000000 0 ./dlapp   # DEADLINE（纳秒）
chrt -m                             # 显示各策略的优先级范围
ps -eo pid,cls,rtprio,pri,comm | head      # cls：FF=FIFO RR=RR DLN=DEADLINE TS=normal；rtprio
```

需要 root 或 `CAP_SYS_NICE`（或 `ulimit -r`/`RLIMIT_RTPRIO` 授权）。chrt 的基础见
[chrt](0012_Tools_chrt.md)；在代码中：

``` c
struct sched_param sp = { .sched_priority = 50 };
sched_setscheduler(0, SCHED_FIFO, &sp);                 // 或 pthread_setschedparam
mlockall(MCL_CURRENT | MCL_FUTURE);                      // 锁定内存，避免缺页造成的延迟抖动
```

systemd 服务：`CPUSchedulingPolicy=fifo`、`CPUSchedulingPriority=50`，见 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## SCHED\_FIFO / SCHED\_RR 的规则细节

1.  **同一优先级**：FIFO 任务运行到阻塞/主动 `sched_yield`；RR 任务用完时间片后排到**同优先级队列末尾**。
2.  **被更高优先级抢占**：被抢占的 FIFO 任务回到**其优先级队列的队首**（继续运行时不会排到后面）。
3.  **新唤醒的任务**：优先级高于当前运行任务则立即抢占。
4.  100 个优先级之间严格分层，高优先级永不被低优先级打断。

### 优先级反转

低优先级任务持有高优先级任务需要的锁时，高优先级任务被阻塞；若此时**中优先级**任务抢占了低优先级任务，高优先级任务就被中优先级任务**间接延迟**，称为**优先级反转**（Mars
Pathfinder 事故的原因）。解决：\*\*优先级继承（PI）\*\*互斥锁——持锁者临时继承等待者的最高优先级。用户态用
`PTHREAD_PRIO_INHERIT`（基于 `FUTEX_LOCK_PI`，见 [线程与
futex](0369_Linux_Kernel_Futex.md)），内核用 `rt_mutex`。

## SCHED\_DEADLINE：EDF + CBS

任务声明三个参数（单位纳秒）：

| 参数              | 含义                              |
| --------------- | ------------------------------- |
| `runtime`（$C$）  | 每个周期内**最多**需要的 CPU 时间（最坏执行时间预算） |
| `deadline`（$D$） | 每个周期开始后，必须在多久内完成                |
| `period`（$T$）   | 周期（任务重复出现的间隔）                   |

满足 $runtime \\le deadline \\le
period$。调度规则：**绝对截止期限最早的任务先运行**（EDF）；每个任务有"预算"，用完就被**暂停（throttle）到下一个周期**（CBS），因此一个任务超出预算**不会影响其他任务**，这提供了**时间隔离**。

### 准入控制

内核创建/修改 DEADLINE 任务时检查是否可调度：系统总带宽需满足

$$ \\sum\_{i} \\frac{runtime\_i}{period\_i} \\le U\_{\\max} \\cdot M $$

其中：

  - $runtime\_i/period\_i$：任务 $i$ 占用的 CPU 带宽（利用率）。
  - $M$：CPU 数（全局 EDF 的准入检查是近似的）。
  - $U\_{\\max}$：允许 DEADLINE 任务使用的最大比例，由 `sched_rt_runtime_us /
    sched_rt_period_us`（默认 95%）限制。
  - 超出则调用失败（`EBUSY`），这样**已接纳的任务保证能满足截止期限**。

示例：每 10 ms 周期需要最多 2 ms CPU，要求 10 ms 内完成：`runtime=2ms deadline=10ms
period=10ms`，带宽 20%。DEADLINE 适合**周期性**、**最坏执行时间已知**的任务（视频帧处理、传感器控制环）。

## RT 限流（防止独占）

``` bash
cat /proc/sys/kernel/sched_rt_period_us        # 1000000（1 秒）
cat /proc/sys/kernel/sched_rt_runtime_us       # 950000：每 1 秒周期内，RT 任务最多用 0.95 秒，保留 5% 给普通任务
sudo sysctl -w kernel.sched_rt_runtime_us=-1   # 关闭限流（危险：RT 任务死循环将卡死系统）
```

限流让即使 RT 任务死循环，系统仍保留 5% 给普通任务（如 `ssh`、`kill`），便于救援。真正的硬实时系统会精心设计后才关闭，并配合
`isolcpus` 将 RT 任务隔离到专属 CPU，见 [CPU 亲和与 NUMA
调度](0375_Linux_Kernel_Sched_Affinity.md)。参数见 [sysctl
参数](0357_Linux_Kernel_sysctl.md)；cgroup v2 下使用 RT 需额外启用
`CONFIG_RT_GROUP_SCHED` 或将 RT 任务放在根 cgroup。

## 让系统真正"实时"

调度策略只是一部分，还要消除**不确定延迟**的来源：

| 延迟来源                | 对策                                                                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 内核不可抢占（长时间关抢占/中断）   | **PREEMPT\_RT** 补丁/内核（主线 6.12 已合入），让几乎所有内核代码可抢占，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                                                            |
| 缺页、换页               | `mlockall`、预先触碰内存、禁用 swap，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)                                                                               |
| 其他任务/中断干扰           | `isolcpus=`、`nohz_full=`、`rcu_nocbs=`，把中断绑到别的核（`/proc/irq/*/smp_affinity`），见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)、[内核启动参数](0356_Linux_Kernel_Cmdline.md) |
| CPU 频率/C-state 切换延迟 | `performance` governor、限制 C-state，见 [turbostat](0314_Tools_OS_turbostat.md)                                                                             |
| 共享缓存/内存带宽争用         | Intel RDT/CAT 缓存分区，绑核，NUMA 亲和                                                                                                                           |
| 优先级反转               | PI 互斥锁、避免低优先级持有共享资源                                                                                                                                     |
| SMI（固件中断）           | `hwlat` 检测，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)                                                                                           |
| 定时器精度               | 高精度定时器，见 [hrtimer](0380_Linux_Kernel_hrtimer.md)                                                                                                        |

测量与验证：

``` bash
sudo apt install rt-tests
sudo cyclictest -m -p 90 -t 4 -a -i 1000 -D 60     # 测周期性唤醒的延迟：最小/平均/最大延迟（微秒）
sudo hackbench                                      # 制造调度压力
sudo trace-cmd record -e sched:sched_wakeup -e sched:sched_switch ...      # 追踪延迟来源
```

`cyclictest` 的 **Max** 延迟是实时系统最关心的指标（最坏情况）；通常在**负载压力下**（`stress-ng`，见
[stress-ng](0334_Tools_Benchmark_stressng.md)）测量。

## 常见问题

1.  **设置 FIFO 后系统卡死**：RT 任务死循环/不阻塞；用 `sched_rt_runtime_us` 限流保底，或设置合理的
    `ulimit -t`（CPU 时间上限），在测试环境小心使用。
2.  **`chrt: failed to set pid ... Operation not permitted`**：需要
    root/`CAP_SYS_NICE`，或 `RLIMIT_RTPRIO`。
3.  **DEADLINE 设置返回 `EBUSY`**：准入失败（带宽超限）；或需要 `sched_attr` 与
    `SCHED_FLAG_RESET_ON_FORK` 等，且不能与 cpuset 的限制冲突。
4.  **容器中使用实时调度**：需要 `--cap-add SYS_NICE`，并考虑 RT
    带宽（`--cpu-rt-runtime`），见 [Docker
    基础](0295_Linux_Container_Docker.md)。
5.  **FIFO 与 RR 的选择**：需要同优先级公平轮转用 RR；任务彼此协作并主动让出用 FIFO。
6.  **是否需要 PREEMPT\_RT 内核**：软实时（偶尔超时可接受）用普通低延迟内核即可；硬实时（超时不可接受）需要
    PREEMPT\_RT 与整体设计。

## 相关文章

  - [chrt](0012_Tools_chrt.md)
  - [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)
  - [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)
  - [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)
