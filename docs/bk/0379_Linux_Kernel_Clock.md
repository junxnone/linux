-----

| Title     | Linux Kernel Clock                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:15:10Z`                               |
| Updated @ | `2026-11-30T02:15:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/379) |

-----

# 时钟与定时器

内核需要回答两个不同的问题：**"现在几点"**（时间的度量与维护）和
**"过一会儿叫我"**（定时器：在未来的某时刻触发动作）。前者由**时钟源（clocksource）**与**时间保持（timekeeping）**子系统负责，后者由**时钟事件（clockevent）**与**定时器框架**负责。调度器的时间片、超时、`sleep`、TCP
重传、`cron`，都建立在它们之上。用户态时间设置见 [时区与
timedatectl](0279_Tools_OS_timedatectl.md)，高精度定时见
[hrtimer](0380_Linux_Kernel_hrtimer.md)。

## 两个层面

``` mermaid
flowchart TD
    subgraph 计时 度量时间
      A["clocksource 时钟源：TSC HPET ACPI PM kvm-clock arch timer 提供单调递增计数器"] --> B["timekeeping：把计数转换为纳秒 维护 CLOCK_REALTIME MONOTONIC 等"]
    end
    subgraph 触发 在未来某刻叫我
      C["clockevent 时钟事件设备：LAPIC 定时器 HPET ARM generic timer 可编程在某时刻产生中断"] --> D["定时器框架：低精度 timer wheel 高精度 hrtimer"]
    end
    B -.->|"时间值"| D
    C -.->|"定时中断"| D
```

图中：

  - **clocksource** 是一个单调计数器（如 CPU 的 TSC
    周期计数），内核读取它并乘以转换系数得到时间——它**回答"现在几点"**。
  - **clockevent** 是可编程的"闹钟"硬件（如本地 APIC
    定时器）：设定一个未来时刻，到点产生中断——它**负责"到点叫我"**。
  - 上层有两套定时器：低精度的 **timer wheel**（`timer_list`，约 1 个节拍精度）与高精度的
    [hrtimer](0380_Linux_Kernel_hrtimer.md)（纳秒级）。

## 时钟源（clocksource）

``` bash
cat /sys/devices/system/clocksource/clocksource0/available_clocksource
# tsc hpet acpi_pm
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
# tsc
dmesg | grep -iE 'clocksource|tsc' | head           # 见 dmesg 文章
```

| 时钟源                                                 | 特点                                                                                                                |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **TSC**（Time Stamp Counter）                         | CPU 内部周期计数器，读取极快（几十个周期，**可在用户态通过 vDSO 读**，见 [vDSO](0365_Linux_Kernel_vDSO.md)），现代 CPU 有"不变 TSC"（频率恒定、跨核同步）；**首选** |
| HPET                                                | 主板高精度事件定时器，读取慢（要访问 MMIO），旧系统回退用                                                                                   |
| ACPI PM Timer                                       | 精度低、读取很慢，最后的回退                                                                                                    |
| `kvm-clock` / `xen` / `hyperv_clocksource_tsc_page` | 虚拟机的半虚拟化时钟                                                                                                        |
| ARM `arch_sys_counter`                              | ARM 通用计时器                                                                                                         |
| `jiffies`                                           | 基于节拍的粗糙时钟源，保底                                                                                                     |

时钟源不稳定（如 TSC 在某些旧平台跨核不同步、会随频率变化）时，内核会**标记 TSC 不可靠并切换**到 HPET，导致
`clock_gettime` 变慢（无法用 vDSO 直读），日志里会见到 `clocksource: Marking clocksource
'tsc' as unstable`。

## 内核维护的几种"时间"

通过 `clock_gettime(clk_id)` 访问，见 `man 2 clock_gettime`：

| 时钟                                             | 含义                          | 特点                                                            |
| ---------------------------------------------- | --------------------------- | ------------------------------------------------------------- |
| `CLOCK_REALTIME`                               | 墙钟时间（UTC，自 1970-01-01 起的秒数） | 可被 NTP/管理员**调整、跳变**，见 [NTP 与 chrony](0280_Tools_OS_chrony.md) |
| `CLOCK_MONOTONIC`                              | 自开机起的单调时间（不含挂起）             | **不会回退**，受 NTP 频率微调（slew）影响；测量**时间间隔/超时**首选                   |
| `CLOCK_MONOTONIC_RAW`                          | 单调时间，**不受 NTP 调整**          | 纯硬件时钟，用于精确测量                                                  |
| `CLOCK_BOOTTIME`                               | 自开机起的时间，**包含挂起（suspend）时间** | 需要在系统睡眠后仍计时的场合                                                |
| `CLOCK_TAI`                                    | 国际原子时（无闰秒）                  |                                                               |
| `CLOCK_PROCESS_CPUTIME_ID`/`THREAD_CPUTIME_ID` | 进程/线程消耗的 CPU 时间             | 不走 vDSO                                                       |

**测量耗时用 `CLOCK_MONOTONIC`，不要用 `CLOCK_REALTIME`**（后者可能被 NTP
校时或手动修改而"回拨"，导致负的耗时）。

## 时钟节拍（tick）与 HZ

传统上，内核靠**周期性时钟中断**（节拍，tick）推进时间、驱动调度器：

| 概念          | 说明                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| `CONFIG_HZ` | 每秒节拍数：100、250（常见默认）、300、1000；`CONFIG_HZ=250` 意味着每 4 ms 一个节拍                                                   |
| `jiffies`   | 全局计数器，开机以来的节拍数；`jiffies_to_msecs()` 转换；32 位上会回绕，比较要用 `time_after()`                                           |
| 节拍中断做什么     | 更新时间、减少当前任务的时间片并检查是否需要重新调度（见 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)）、运行到期的低精度定时器、更新统计（`top` 的 `us/sy`） |

``` bash
getconf CLK_TCK                    # 用户态看到的节拍单位（固定 100，用于 /proc/stat 单位 USER_HZ）
grep CONFIG_HZ /boot/config-$(uname -r)
cat /proc/timer_list | head -30    # 时钟事件设备与各 CPU 的定时器状态（root）
```

**节拍的问题**：即便系统空闲，CPU 也每秒被唤醒几百次，浪费电、阻止深度睡眠。

### Tickless（NO\_HZ）

| 模式                            | 说明                                                                                                                                       |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `NO_HZ_IDLE`（默认）              | **空闲**的 CPU 停止周期节拍，只在需要时（有定时器到期）才唤醒，大幅省电                                                                                                 |
| `NO_HZ_FULL`（`nohz_full=` 参数） | 只有**一个可运行任务**的 CPU 也停止节拍，减少对 HPC/实时任务的干扰，见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md)、[内核启动参数](0356_Linux_Kernel_Cmdline.md) |
| 周期节拍                          | 老式，始终保持                                                                                                                                  |

## 低精度定时器：timer wheel

`timer_list` 基于**时间轮**，精度是节拍（HZ=250 即 4 ms），添加/删除是 $O(1)$
的，适合**超时类**用途（如 TCP
重传超时、设备操作超时），因为超时**大多会在到期前被取消**，所以追求低开销而非精度。

``` c
#include <linux/timer.h>
struct timer_list my_timer;

static void my_timeout(struct timer_list *t) {
    /* 在软中断上下文（TIMER_SOFTIRQ）运行：不能睡眠 */
}
timer_setup(&my_timer, my_timeout, 0);
mod_timer(&my_timer, jiffies + msecs_to_jiffies(500));    // 500 ms 后触发（或重设）
del_timer_sync(&my_timer);                                  // 驱动退出时：删除并等待回调完成
```

定时器回调运行在**软中断上下文**（见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)），要睡眠就在回调里提交
`work`，见 [tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md)。

## 休眠与延迟 API

| API                                    | 说明                               | 能否睡眠       |
| -------------------------------------- | -------------------------------- | ---------- |
| `msleep(ms)`、`ssleep(s)`               | 睡眠（基于定时器，精度约 1 个节拍，可能睡得更久）       | 是（进程上下文）   |
| `usleep_range(min, max)`               | 睡眠几微秒到几毫秒，可合并唤醒省电，**短延迟的推荐方式**   | 是          |
| `udelay(us)`、`ndelay(ns)`、`mdelay(ms)` | **忙等待**（空转），精确但浪费 CPU，用于几微秒的硬件时序 | 否（可在原子上下文） |
| `schedule_timeout(jiffies)`            | 设置超时并让出 CPU                      | 是          |
| `wait_event_timeout()`                 | 等待条件，带超时                         | 是          |
| `ktime_get()` 等                        | 读取时间（纳秒）                         | —          |

用户态：`sleep`、`nanosleep`、`clock_nanosleep`、`timerfd_create`、`setitimer`、`timer_create`，其精度取决于
hrtimer，见 [hrtimer](0380_Linux_Kernel_hrtimer.md)。

## 时间的调整（NTP）

``` bash
timedatectl timesync-status 2>/dev/null || chronyc tracking     # 见 NTP 与 chrony 文章
adjtimex -p 2>/dev/null                                         # 内核时间状态（offset、frequency、状态）
cat /proc/sys/kernel/timekeeping 2>/dev/null
```

NTP 通过 `adjtimex()` 影响内核时间：小偏差用**频率微调（slew）**——让时钟走得稍快/慢，**保持单调性**；大偏差（如
\> 128 ms）才**跳变（step）**，此时 `CLOCK_REALTIME` 会突变，`CLOCK_MONOTONIC` 不受影响。

## 观察与排错

``` bash
cat /proc/timer_list | grep -A3 'cpu:'                     # 各 CPU 的时钟事件设备、下次到期
cat /proc/timer_stats 2>/dev/null                          # 旧：定时器统计（需 CONFIG_TIMER_STATS）
sudo perf stat -e timer:timer_start,timer:timer_expire_entry -a -- sleep 5      # 定时器事件，见 perf stat 文章
sudo bpftrace -e 'tracepoint:timer:timer_start { @[ksym(args->function)] = count(); }'  # 谁在大量启动定时器
sudo trace-cmd record -e timer -e hrtimer sleep 3          # 见 ftrace 与 trace-cmd
powertop                                                   # 找出唤醒系统最多的定时器（笔记本省电）
```

## 常见问题

1.  **时间走快/走慢**：时钟源不稳定、NTP 未同步、虚拟机时间漂移；检查 `current_clocksource` 与 [NTP 与
    chrony](0280_Tools_OS_chrony.md)。
2.  **`clock_gettime` 变慢**：时钟源退回到 HPET/ACPI PM，vDSO 不可用，见
    [vDSO](0365_Linux_Kernel_vDSO.md)。
3.  **`sleep(1)` 实际睡得更久**：调度延迟、定时器合并（timer slack，默认 50 μs）；高精度需求用
    hrtimer 与实时调度，见 [实时调度 FIFO RR
    DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。
4.  **挂起/恢复后时间不对**：`CLOCK_MONOTONIC` 不含挂起时间，用
    `CLOCK_BOOTTIME`；`CLOCK_REALTIME` 在恢复后由 RTC 修正。
5.  **32 位 `jiffies` 回绕**：比较必须用 `time_after()`/`time_before()` 宏，不能直接
    `<`。
6.  **容器里的时间**：与宿主机共享内核时钟；时区另行设置，见 [时区与
    timedatectl](0279_Tools_OS_timedatectl.md)。

## 相关文章

  - [hrtimer](0380_Linux_Kernel_hrtimer.md)
  - [vDSO](0365_Linux_Kernel_vDSO.md)
  - [硬中断与软中断](0377_Linux_Kernel_IRQ.md)
  - [时区与 timedatectl](0279_Tools_OS_timedatectl.md)
