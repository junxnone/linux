-----

| Title     | Linux Kernel TSC                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:45:12Z`                               |
| Updated @ | `2026-12-06T03:45:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/729) |

-----

# 时间戳与 TSC

**TSC（Time Stamp Counter）** 是 x86 CPU 内每个核的 64 位计数器，`rdtsc`
指令读取，**单条指令即可获得高精度时间戳**（约 20 个周期）。它是 Linux 首选的
clocksource，也是 `clock_gettime` 通过 vDSO 免系统调用的基础。背景见 [clocksource 与
clockevent](0725_Linux_Kernel_Clocksource.md)、[vDSO](0365_Linux_Kernel_vDSO.md)。

## 历史与可靠性

| 阶段             | 问题                                          |
| -------------- | ------------------------------------------- |
| 早期             | TSC 随 **CPU 频率变化**（省电降频时变慢），不可用作时间源         |
| 多核             | 各核 TSC **不同步**                              |
| 现代（Nehalem 之后） | **invariant TSC**：频率恒定，不随 P/C-state 变化，各核同步 |

``` bash
grep -o -E 'constant_tsc|nonstop_tsc|tsc_reliable|tsc_known_freq|rdtscp' /proc/cpuinfo | sort -u
# constant_tsc + nonstop_tsc ⇒ invariant TSC
dmesg | grep -iE 'tsc: (Detected|Refined|Marking)'
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
```

## 用 TSC 计时

``` c
#include <x86intrin.h>
unsigned long long t0 = __rdtsc();
work();
unsigned long long t1 = __rdtsc();
double sec = (double)(t1 - t0) / tsc_hz;       // tsc_hz 需要标定，不是 CPU 当前频率
```

| 指令              | 说明                                     |
| --------------- | -------------------------------------- |
| `rdtsc`         | 读 TSC，**可能被乱序执行**，不能保证在之前指令完成后读取       |
| `rdtscp`        | 等待之前指令完成，并返回 `IA32_TSC_AUX`（CPU/节点 ID） |
| `lfence; rdtsc` | 序列化读取，用于精确测量小代码                        |

测量小函数要用 `lfence`/`rdtscp` 围栏，否则结果被乱序干扰；长时间用
`clock_gettime(CLOCK_MONOTONIC)` 更稳妥。

## 内核如何使用

``` mermaid
flowchart LR
    A["内核启动 校准 TSC 频率 PIT HPET 或 CPUID 15h"] --> B["注册 clocksource tsc rating 300"]
    B --> C["watchdog 周期用 HPET acpi_pm 交叉验证"]
    C --> D{"偏差超限"}
    D -->|是| E["标记 unstable 回退 hpet 或 acpi_pm"]
    D -->|否| F["用户态 vDSO 读取 TSC 换算纳秒 无系统调用"]
```

图中：内核先校准 TSC 频率，再用另一个时钟源作 watchdog；若发现漂移就降级，代价是 `clock_gettime`
变成系统调用，慢一个数量级。

## 常见问题

| 问题               | 说明与处理                                                                                                          |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| **TSC unstable** | 固件/节能/多路系统不同步；`tsc=reliable`（确认安全后）、`tsc=nowatchdog`、检查 BIOS 更新                                                |
| **虚拟机**          | 迁移（live migration）后宿主 TSC 频率不同，需要 **TSC scaling** 或使用 `kvm-clock`；检查 `tsc_known_freq`、`cpuid` 暴露 invariant TSC |
| 多 socket 不同步     | 老硬件；现代由固件同步（`tsc_adjust`）                                                                                      |
| 频率标定误差           | `Refined TSC clocksource calibration` 日志，晶振精度                                                                  |
| 休眠恢复             | 内核重新同步 TSC                                                                                                     |
| 应用自己 `rdtsc` 做时间 | 线程可能在不同核间迁移，要用 `rdtscp` 取核号或绑核；跨机器不可比                                                                          |

## 在性能工具中

  - `perf` 可用 `-k CLOCK_MONOTONIC_RAW`/`--clockid` 选择时间；`bpftrace` 的
    `nsecs` 来自 `ktime_get_ns`（基于 clocksource）。
  - 追踪里的时间戳（ftrace `trace_clock`）：`local`（每 CPU TSC，快但跨 CPU
    不可比）、`global`（跨 CPU 一致，较慢）、`x86-tsc`：

<!-- end list -->

``` bash
cat /sys/kernel/tracing/trace_clock
echo global | sudo tee /sys/kernel/tracing/trace_clock      # 见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)
```

## 与 NTP/PTP

TSC 只是**本机的高精度计数**，真实时间同步靠 NTP/PTP 调整，见 [NTP 与
chrony](0280_Tools_OS_chrony.md)、[PTP 精确时间](0591_Tools_OS_PTP.md)。

## Reference

  - [内核文档 TSC](https://docs.kernel.org/virt/kvm/x86/timekeeping.html)
  - Intel SDM Vol.3 §17.17 Time-Stamp Counter
