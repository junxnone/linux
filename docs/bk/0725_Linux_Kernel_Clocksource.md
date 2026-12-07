-----

| Title     | Linux Kernel Clocksource                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:44Z`                               |
| Updated @ | `2026-12-07T03:50:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/725) |

-----

# clocksource 与 clockevent

内核时间子系统有两类硬件抽象：**clocksource**（"现在几点"：单调递增的计数器，读取时间）与
**clockevent**（"到点叫我"：可编程定时器，产生中断）。二者合起来支撑
`gettimeofday`、`nanosleep`、tick、hrtimer。上层见
[时钟与定时器](0379_Linux_Kernel_Clock.md)、[hrtimer](0380_Linux_Kernel_hrtimer.md)。

## 概念

| 抽象          | 作用                                         | 例子                                             |
| ----------- | ------------------------------------------ | ---------------------------------------------- |
| clocksource | 读取**自由运行计数器**，换算为纳秒；提供 `timekeeping` 的时间基准 | `tsc`、`hpet`、`acpi_pm`、`arch_sys_counter`（ARM） |
| clockevent  | 在指定时间点触发**中断**，驱动 tick 与高精度定时器             | LAPIC timer、HPET、`arch_timer`                  |

``` mermaid
flowchart TD
    A["硬件计数器 TSC HPET ARM Generic Timer"] --> B["clocksource 读时间 精度 频率 rating"]
    B --> C["timekeeping 维护 CLOCK_MONOTONIC REALTIME"]
    C --> D["gettimeofday clock_gettime 含 vDSO"]
    E["可编程定时器 LAPIC timer"] --> F["clockevent 到期中断"]
    F --> G["tick 与 hrtimer 到期 调度器 定时器"]
```

图中：clocksource 负责**读**，clockevent 负责**触发**，两者是时间子系统的两条腿；`timekeeping`
把计数器读数换算成各种 POSIX 时钟。

## 查看

``` bash
cat /sys/devices/system/clocksource/clocksource0/current_clocksource       # tsc
cat /sys/devices/system/clocksource/clocksource0/available_clocksource     # tsc hpet acpi_pm
sudo dmesg | grep -iE 'clocksource|tsc|hpet'
cat /proc/timer_list | head -40              # clockevent 设备与每 CPU hrtimer 基准
cat /proc/timer_list | grep -E 'Clock Event Device|event_handler'
sudo cat /proc/interrupts | grep -iE 'LOC|timer'
```

## 选择与切换

``` bash
echo hpet | sudo tee /sys/devices/system/clocksource/clocksource0/current_clocksource
# 启动参数：clocksource=tsc  tsc=reliable  clocksource=hpet
```

内核按 **rating** 选择最高评分且可用的：`tsc`（300，快、可 vDSO）\> `hpet`（250）\>
`acpi_pm`（200）。TSC 若被判为**不稳定**（频率漂移、跨核不同步），会回退到
HPET/acpi\_pm，`clock_gettime` 变慢，见 [时间戳与
TSC](0729_Linux_Kernel_TSC.md)。

## 性能对比

| clocksource                          | 读取开销                          | 说明                                     |
| ------------------------------------ | ----------------------------- | -------------------------------------- |
| `tsc`                                | 约 20–30ns（vDSO，无系统调用）         | 首选，见 [vDSO](0365_Linux_Kernel_vDSO.md) |
| `hpet`                               | 约 0.5–1µs（读内存映射寄存器，非 vDSO 或慢） | 备用                                     |
| `acpi_pm`                            | 数 µs                          | 最慢                                     |
| 虚拟机 `kvm-clock`/`hyperv_clocksource` | 取决于半虚拟化实现                     | 云主机默认                                  |

`clock_gettime` 变慢会拖垮日志、数据库、追踪（每次调用都取时间）：

``` bash
perf stat -e syscalls:sys_enter_clock_gettime -a sleep 5      # 非 vDSO 时会有大量系统调用
```

## 切换到 clockevent 视角

| 模式              | 说明                                                       |
| --------------- | -------------------------------------------------------- |
| 周期 tick         | 固定 `CONFIG_HZ`（100/250/1000）定时中断                         |
| 动态 tick（NO\_HZ） | 空闲/单任务时停止 tick，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md) |
| 高精度（hrtimer）    | clockevent 设为 one-shot 模式，按下一个最近到期事件编程                   |
| 广播              | 深度 C-state 下 LAPIC 停转，由 HPET 广播唤醒                        |

## 排错

  - 启动日志 `clocksource: timekeeping watchdog ... Marking clocksource
    'tsc' as unstable`：TSC 与 watchdog 不一致，排查固件/节能/虚拟化。
  - 虚拟机时间漂移：使用 `kvm-clock`、NTP/chrony，见 [NTP 与
    chrony](0280_Tools_OS_chrony.md)、[hwclock
    硬件时钟](0590_Tools_OS_hwclock.md)。
  - 实时系统：固定频率并使用 TSC，见 [实时系统调优](0793_Linux_RT_Tuning.md)。

## Reference

  - [内核文档 timers](https://docs.kernel.org/timers/index.html)
