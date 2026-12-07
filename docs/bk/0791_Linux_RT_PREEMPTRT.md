-----

| Title     | Linux RT PREEMPTRT                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:28Z`                               |
| Updated @ | `2026-12-07T04:00:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/791) |

-----

# PREEMPT\_RT

**PREEMPT\_RT** 补丁集把 Linux
变为**硬实时（确定性低延迟）**操作系统：让几乎所有内核代码都**可抢占**，最坏调度延迟从毫秒级降到**几十微秒**。经过近
20 年，**6.12 起合入主线**。用于工业控制、机器人、音频、电信、金融交易。

## 实时 ≠ 快

| 概念        | 说明                                     |
| --------- | -------------------------------------- |
| 实时        | **可预期的最坏响应时间**（deadline 必须满足），而不是平均吞吐高 |
| 硬实时       | 超过 deadline = 系统失败（工业控制、安全）            |
| 软实时       | 偶尔超时可容忍（音视频）                           |
| 抖动 jitter | 响应时间的波动                                |

PREEMPT\_RT 通常**牺牲一些吞吐**（约 5–15%）换取**有界延迟**。

## 抢占模型对比

| 模型                | `CONFIG_PREEMPT_*` | 说明                        |
| ----------------- | ------------------ | ------------------------- |
| `NONE`            | 服务器                | 内核态不抢占，吞吐最好               |
| `VOLUNTARY`       | 桌面默认旧              | 在 `cond_resched` 点让出      |
| `PREEMPT`         | 低延迟桌面              | 内核态可抢占（临界区除外）             |
| **`PREEMPT_RT`**  | 实时                 | **几乎全部可抢占**，自旋锁变睡眠锁，中断线程化 |
| `PREEMPT_DYNAMIC` | 新发行版               | 启动参数 `preempt=` 动态选择      |

详见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。

## 核心改动

``` mermaid
flowchart TD
    A["普通内核 spinlock 禁抢占 禁中断 临界区 不可抢占 延迟长"] --> B["PREEMPT_RT spinlock 变 rt_mutex 可睡眠 带优先级继承"]
    C["硬中断处理函数 在中断上下文 延迟不可控"] --> D["中断线程化 irq thread 以 SCHED_FIFO 优先级运行 可被抢占"]
    E["softirq 与 tasklet 在中断返回时运行"] --> F["在线程中运行 ksoftirqd 可调度"]
    G["高精度定时器 hrtimer"] --> H["在线程中到期 可配置优先级"]
```

图中：RT
内核把**不可抢占区域最小化**：自旋锁改为带**优先级继承（PI）**的睡眠互斥量，避免**优先级反转**；硬中断与软中断转为**内核线程**，按实时优先级与任务一起调度，见
[mutex 与 rwsem
实现](0767_Linux_Kernel_MutexRwsem.md)、[硬中断与软中断](0377_Linux_Kernel_IRQ.md)。

## 安装与确认

``` bash
uname -a                                        # 含 PREEMPT_RT 字样，如 6.12.0-rt
cat /sys/kernel/realtime                        # 1 表示 RT 内核
zcat /proc/config.gz | grep -E 'CONFIG_PREEMPT_RT|CONFIG_HZ|CONFIG_NO_HZ_FULL'
# Ubuntu Pro：sudo pro enable realtime-kernel；Debian：linux-image-rt-amd64；RHEL：kernel-rt
ps -eo pid,cls,rtprio,comm | grep -E 'irq/|ksoftirqd|rcu'       # 线程化的中断 irq/xx-eth0
```

## 使用实时调度

``` bash
chrt -f 80 ./rt_task                     # SCHED_FIFO 优先级 80，见 [chrt](0012_Tools_chrt.md)
chrt -r 50 ./rt_task                     # SCHED_RR
taskset -c 3 chrt -f 90 ./rt_task
sudo chrt -f -p 95 $(pgrep -f 'irq/.*-eth0')      # 调整中断线程优先级
cat /proc/sys/kernel/sched_rt_runtime_us /proc/sys/kernel/sched_rt_period_us    # RT 时间配额（默认 95%）
echo -1 | sudo tee /proc/sys/kernel/sched_rt_runtime_us      # 取消限制（失控 RT 任务会饿死系统，谨慎）
```

调度类见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。应用要使用
**`mlockall`**、预分配内存、避免页错误：

``` c
mlockall(MCL_CURRENT | MCL_FUTURE);                 // 锁住内存，防止换页延迟
struct sched_param p = { .sched_priority = 80 };
sched_setscheduler(0, SCHED_FIFO, &p);
pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT);    // 优先级继承互斥量
```

## 验证延迟

用 [cyclictest 延迟测量](0792_Linux_RT_Cyclictest.md) 测量最坏延迟，配合
[实时系统调优](0793_Linux_RT_Tuning.md)：

``` bash
sudo cyclictest -t -p 90 -n -i 200 -l 1000000 -h 400 -q
# T: 0 Avg:   4 Max:  38        ← 最大 38µs 为目标
```

## 常见延迟来源

| 来源                 | 对策                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| 硬件 SMI（系统管理中断）     | BIOS 关闭、`hwlatdetect` 检测                                                                        |
| CPU 节能 C-state/频率  | `intel_idle.max_cstate=0`、governor performance，见 [CPU governor 调优](0646_Linux_Perf_Governor.md) |
| 页错误、swap           | `mlockall`、关闭 swap                                                                              |
| 中断/softirq 干扰      | 中断绑核，见 [IRQ 亲和性](0728_Linux_Kernel_IRQAffinity.md)                                              |
| 定时器 tick           | `nohz_full`，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md)                                           |
| 长临界区驱动（非 RT 友好的驱动） | 审计 `latency` trace，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)                           |
| 同核超线程              | 关闭 SMT，见 [SMT 超线程影响](0644_Linux_Perf_SMT.md)                                                    |

## 与双内核方案

PREEMPT\_RT 直接在 Linux 上做实时；**Xenomai/RTAI** 用"双内核"方式，见 [Xenomai
与双内核](0794_Linux_RT_Xenomai.md)。

## Reference

  - [PREEMPT\_RT wiki](https://wiki.linuxfoundation.org/realtime/start)
  - [内核文档
    real-time](https://docs.kernel.org/core-api/real-time/index.html)
