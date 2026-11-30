-----

| Title     | Linux Kernel hrtimer                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:15:15Z`                               |
| Updated @ | `2026-11-30T02:15:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/380) |

-----

# hrtimer

hrtimer（high-resolution timer，**高精度定时器**）是内核的**纳秒级定时器**框架。传统的
`timer_list`（时间轮，见
[时钟与定时器](0379_Linux_Kernel_Clock.md)）精度只有一个时钟节拍（HZ=250
时为 4 ms），对**精确睡眠、周期采样、多媒体、实时控制、调度器的精确时间片**不够用。hrtimer
把定时器按\*\*到期时间（纳秒）\*\*组织，并直接编程硬件的"一次性"时钟事件设备，精度可达微秒甚至更好。用户态的
`nanosleep`、`clock_nanosleep`、`timerfd`、`timer_create` 的精度都来自它。

## 与 timer\_list 对比

| 对比    | `timer_list`（低精度） | `hrtimer`（高精度）            |
| ----- | ----------------- | ------------------------- |
| 精度    | 一个节拍（1–10 ms）     | 纳秒计时，实际取决于硬件，**微秒级**      |
| 数据结构  | 时间轮（分级哈希，O(1)）    | **红黑树**，按到期时间排序（O(log n)） |
| 单位    | jiffies           | `ktime_t`（纳秒）             |
| 触发    | 在节拍中断 / 软中断中检查    | 直接为**下一个到期时刻**编程时钟事件设备    |
| 典型用途  | 超时（大多被取消，追求低开销）   | 精确延时、周期任务、调度器             |
| 回调上下文 | 软中断               | 默认**硬中断上下文**（可选软中断模式）     |

## 工作原理

``` mermaid
flowchart TD
    A["hrtimer_start 加入到期时间"] --> B["插入当前 CPU 的 hrtimer 红黑树 按到期时间排序"]
    B --> C{"该定时器是最早到期的吗"}
    C -->|"是"| D["重新编程时钟事件设备 clockevent：下一次中断时刻 = 该到期时间"]
    D --> E["到点：时钟事件设备中断 hrtimer_interrupt"]
    E --> F["遍历红黑树 运行所有已到期定时器的回调"]
    F --> G["根据返回值 HRTIMER_NORESTART 或 RESTART 决定是否重新入队 再次为最早的到期时间编程设备"]
```

图中：

  - 每个 CPU
    一棵红黑树，最左节点就是**最早到期**的定时器；加入或删除后，内核据此**重新设置硬件定时器**到下一个最早的到期时刻，而不是靠固定节拍轮询。
  - 到期时一次中断可处理一批已到期的定时器；是否重新触发由回调返回值决定。
  - 这依赖**时钟事件设备支持一次性（oneshot）模式**（本地 APIC 定时器、ARM generic timer
    都支持）；因此高精度模式下，周期节拍本身也是用一个 hrtimer
    模拟的（`tick_sched_timer`）。

启用条件：`CONFIG_HIGH_RES_TIMERS=y`，且硬件支持；运行时检查：

``` bash
grep HIGH_RES /boot/config-$(uname -r)               # CONFIG_HIGH_RES_TIMERS=y
cat /proc/timer_list | grep -E 'hres_active|resolution'
# .hres_active    : 1            ← 高精度模式已启用
# .resolution: 1 nsecs           ← 分辨率 1 ns（时钟事件设备实际精度取决于硬件，见下）
cat /proc/timer_list | grep -A12 'Clock Event Device'
dmesg | grep -i hrtimer | head                        # 见 dmesg 文章
```

## 内核 API

``` c
#include <linux/hrtimer.h>

static struct hrtimer my_timer;

static enum hrtimer_restart my_cb(struct hrtimer *t) {
    /* 默认在硬中断上下文：不能睡眠，要快 */
    hrtimer_forward_now(t, ms_to_ktime(10));         // 周期性：把到期时间向后推 10 ms
    return HRTIMER_RESTART;                           // 重新入队；一次性则返回 HRTIMER_NORESTART
}

hrtimer_init(&my_timer, CLOCK_MONOTONIC, HRTIMER_MODE_REL);   // 单调时钟，相对时间模式
my_timer.function = my_cb;
hrtimer_start(&my_timer, ms_to_ktime(10), HRTIMER_MODE_REL);  // 10 ms 后触发
/* 退出时 */
hrtimer_cancel(&my_timer);                                     // 取消并等待回调完成
```

| 概念        | 说明                                                                                                                   |
| --------- | -------------------------------------------------------------------------------------------------------------------- |
| `ktime_t` | 纳秒时间类型；`ns_to_ktime()`、`ms_to_ktime()`、`ktime_get()`、`ktime_sub()`                                                   |
| 时钟        | `CLOCK_MONOTONIC`（首选）、`CLOCK_REALTIME`（受时间调整影响）、`CLOCK_BOOTTIME`                                                     |
| 模式        | `HRTIMER_MODE_ABS`（绝对时间）、`HRTIMER_MODE_REL`（相对当前）；`_PINNED`（固定在当前 CPU）、`_SOFT`（回调在软中断中运行，可更安全）                       |
| 回调返回值     | `HRTIMER_NORESTART`（一次性）/ `HRTIMER_RESTART`（周期性，需先 `hrtimer_forward`）                                                |
| 范围定时器     | `hrtimer_set_expires_range_ns(timer, soft, delta)`：允许到期时间落在 `[soft, soft+delta]` 内，让内核**合并**多个定时器的唤醒以省电（timer slack） |

回调在**中断上下文**，不能睡眠；若要做耗时/睡眠的事，在回调里提交工作，见 [tasklet 与
workqueue](0378_Linux_Kernel_Workqueue.md)。PREEMPT\_RT 下 hrtimer
回调默认在线程里运行，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。

## 用户态如何使用

用户态的精确睡眠与定时器接口最终都落到 hrtimer：

``` c
#include <time.h>
struct timespec ts = { .tv_sec = 0, .tv_nsec = 500000 };          // 500 μs
clock_nanosleep(CLOCK_MONOTONIC, 0, &ts, NULL);                    // 相对睡眠
clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &abs_ts, NULL);    // 绝对时间睡眠：周期任务应使用，避免累计漂移

#include <sys/timerfd.h>
int fd = timerfd_create(CLOCK_MONOTONIC, 0);                       // 把定时器变成文件描述符
struct itimerspec its = { .it_value = {0, 1000000}, .it_interval = {0, 1000000} };    // 1 ms 周期
timerfd_settime(fd, 0, &its, NULL);
// 然后在 epoll 里等待 fd 可读，见 epoll 文章
```

周期任务的正确写法：**用绝对时间**（`TIMER_ABSTIME`，每次在上次目标时间上加周期），避免"处理耗时 + 睡眠"导致的周期漂移：

``` c
clock_gettime(CLOCK_MONOTONIC, &next);
for (;;) {
    do_work();
    next.tv_nsec += 1000000;              // +1 ms
    if (next.tv_nsec >= 1000000000L) { next.tv_nsec -= 1000000000L; next.tv_sec++; }
    clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next, NULL);
}
```

用户态接口：`sleep`/`usleep`（基于 `nanosleep`）、`setitimer`（到期发 SIGALRM，见
[信号机制](0370_Linux_Kernel_Signal.md)）、POSIX
`timer_create`（可发信号或线程回调）、`timerfd`（最适合事件循环，见
[epoll](0401_Linux_Kernel_Network_epoll.md)）。

## 实际精度与影响因素

hrtimer 的**理论分辨率是 1 ns**，但**实际精度/延迟**取决于：

| 因素          | 影响                                                                                       |
| ----------- | ---------------------------------------------------------------------------------------- |
| 硬件定时器       | 本地 APIC 定时器分辨率约几十 ns～μs；虚拟机里还有虚拟化开销                                                      |
| **中断延迟**    | 定时中断到来时 CPU 若在关中断区/深度 C-state，需要等待或唤醒，造成**抖动**，见 [turbostat](0314_Tools_OS_turbostat.md) |
| **调度延迟**    | 定时器到点后，唤醒的**用户态任务**还要等调度器运行它，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)                  |
| 内核抢占模型      | 非抢占内核可能因长内核路径延迟响应，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                           |
| timer slack | 为省电，普通任务的定时器默认允许 **50 μs** 的松弛合并（`prctl(PR_SET_TIMERSLACK)`；实时任务无 slack）                 |
| CPU 频率与功耗状态 | 深睡眠唤醒需要几十～几百 μs，限制 C-state 可改善                                                           |

测量延迟抖动：

``` bash
sudo apt install rt-tests
sudo cyclictest -m -p 90 -t1 -n -i 1000 -l 100000          # 周期 1 ms，记录实际唤醒与预期的偏差（Min/Avg/Max μs）
```

典型值：普通桌面内核数十～数百 μs，调好的 PREEMPT\_RT 内核可到几十 μs 以内；见 [实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## hrtimer 在内核中的使用

| 使用者                             | 说明                                                                         |
| ------------------------------- | -------------------------------------------------------------------------- |
| **调度器**                         | `SCHED_DEADLINE` 的预算与周期定时、CFS/EEVDF 的 `hrtick`（精确时间片，`HRTICK` 特性）、实时 RT 限流 |
| **周期节拍**（高精度模式）                 | 内核用 hrtimer 模拟周期节拍（`tick_sched_timer`），NO\_HZ 时随时可停                        |
| `nanosleep`、`timerfd`、POSIX 定时器 | 用户态定时                                                                      |
| 网络                              | 部分拥塞控制的 pacing（`fq` 调度器）、TCP 的高精度定时                                        |
| 驱动                              | 轮询硬件、PWM 软件实现、输入设备去抖                                                       |
| 电源管理                            | 唤醒源定时、`rtc` 相关                                                             |

## 观察 hrtimer

``` bash
cat /proc/timer_list | head -60                # 每个 CPU 的 hrtimer 队列：到期时间、回调函数、所属进程
sudo bpftrace -e 'tracepoint:timer:hrtimer_start { @[ksym(args->function)] = count(); }'    # 谁在启动 hrtimer，见 eBPF 与 bpftrace
sudo perf stat -e 'timer:hrtimer_*' -a -- sleep 5                                          # 见 perf stat 文章
sudo trace-cmd record -e timer:hrtimer_start -e timer:hrtimer_expire_entry sleep 3          # 见 ftrace 与 trace-cmd
```

`/proc/timer_list` 中每个 timer 行形如 `#0: <ffff...>, hrtimer_wakeup, S:01,
hrtimer_nanosleep,
sleep/1234`，含义：**回调函数**、状态、**创建者函数**、进程名/PID；用来找出"是谁在频繁唤醒
CPU"。

## 常见问题

1.  **`usleep(100)` 睡了几百微秒甚至更久**：定时器合并（timer slack）、调度延迟、C-state
    唤醒；用实时调度策略、`prctl(PR_SET_TIMERSLACK, 1)`、限制 C-state。
2.  **周期任务逐渐漂移**：使用相对睡眠累计误差，改用 `TIMER_ABSTIME` 绝对时间。
3.  **高精度没有启用**：硬件/虚拟机不支持一次性时钟事件，`hres_active = 0`；检查 `dmesg` 与内核配置。
4.  **在 hrtimer 回调里睡眠**：回调默认在硬中断上下文，必须极快且不睡眠，否则 `BUG: scheduling while
    atomic`。
5.  **笔记本待机耗电高**：大量高频 hrtimer 唤醒，`powertop` 找出元凶，增大 slack 或合并唤醒。
6.  **虚拟机里定时不准**：vCPU 被宿主机调度走，见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)
    的 `steal`。

## 相关文章

  - [时钟与定时器](0379_Linux_Kernel_Clock.md)
  - [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)
  - [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)
  - [硬中断与软中断](0377_Linux_Kernel_IRQ.md)
