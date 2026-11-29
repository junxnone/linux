-----

| Title     | Tools OS turbostat                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:12:56Z`                               |
| Updated @ | `2026-11-29T17:12:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/314) |

-----

# CPU 频率与功耗 turbostat

CPU
的**运行频率不是固定的**：现代处理器会根据负载、温度、功耗限制动态调整（DVFS，动态电压频率调节），还有睡眠状态（C-state）和睿频（Turbo）。同样"使用率
100%"，在 4.9 GHz 与 1.2 GHz 下性能相差数倍。`turbostat` 是 Intel
提供的、读取处理器**实际频率、睡眠状态、温度和功耗**的工具，可以判断"CPU
是否被降频、是否在省电模式、是否触发了功耗/温度墙"。

## 基本概念

| 概念                | 含义                                                |
| ----------------- | ------------------------------------------------- |
| P-state           | 性能状态，对应不同的频率/电压组合；P0 最高                           |
| 基础频率（Base，TSC 频率） | 额定频率，常用于时间计数基准                                    |
| 睿频（Turbo / Boost） | 在功耗、温度允许时超过基础频率运行                                 |
| C-state           | 空闲睡眠状态：C0 运行，C1/C1E 轻度，C3/C6/C7… 越深越省电，但唤醒越慢      |
| Package / Core    | 封装（整颗 CPU）与单个物理核；有 package C-state 与 core C-state |
| TDP / PL1 / PL2   | 热设计功耗；PL1 为持续功率限制，PL2 为短时突发上限                     |
| Throttling（降频）    | 因温度（thermal）或功耗/电流限制，被迫降低频率                       |

## 查看频率

``` bash
grep MHz /proc/cpuinfo                          # 每个逻辑 CPU 当前频率（采样瞬间）
lscpu | grep -i mhz                             # 见 lscpu 文章
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq     # kHz
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor     # 调速策略
cpupower frequency-info                          # linux-tools 包
sudo turbostat --quiet --interval 2              # 周期性输出
```

`/proc/cpuinfo` 的 MHz 是**软件看到的**，不一定等于硬件实际频率；`turbostat` 通过 MSR
寄存器读取实际值。

## turbostat 的使用

``` bash
sudo apt install linux-tools-common linux-tools-$(uname -r)    # 包含 turbostat
sudo turbostat                                   # 默认每 5 秒输出
sudo turbostat --interval 1                      # 每秒
sudo turbostat -i 1 --show Core,CPU,Avg_MHz,Busy%,Bzy_MHz,TSC_MHz,CoreTmp,PkgWatt
sudo turbostat -i 2 sleep 10                     # 在运行某命令期间统计一次
sudo turbostat --Summary -i 1                    # 仅汇总行
```

输出示例：

``` text
Core CPU Avg_MHz Busy% Bzy_MHz TSC_MHz IRQ   POLL C1%  C6%   CoreTmp PkgTmp PkgWatt
 -    -   2300   65.2  3530    2400    8200  0    4.0  25.0   72      74     38.5
 0    0   3600   98.1  3670    2400    1100  0    0.2  0.1    78      74
 0    1   1200   33.0  3640    2400    900   0    5.0  50.0
```

| 列                   | 含义                                |
| ------------------- | --------------------------------- |
| `Avg_MHz`           | 该周期内的**平均有效频率**（把睡眠时间也平均进去）       |
| `Busy%`             | 处于 C0（执行指令）的时间比例                  |
| `Bzy_MHz`           | **繁忙时**的平均频率（只在 C0 状态下），反映真实的运行速度 |
| `TSC_MHz`           | 基础/TSC 时钟频率（参考）                   |
| `IRQ`               | 该周期的中断数                           |
| `C1%`/`C6%`         | 各 C-state 驻留时间占比，反映空闲时的睡眠深度       |
| `CoreTmp`/`PkgTmp`  | 核心 / 封装温度（℃）                      |
| `PkgWatt`/`CorWatt` | 封装 / 核心功耗（W）                      |
| `Pkg%pc2`…`Pkg%pc6` | package 级 C-state 驻留              |

重点关系：`Avg_MHz ≈ Busy% × Bzy_MHz`。`Busy%` 高但 `Bzy_MHz`
远低于预期（低于基础频率），说明被降频。

## 判断是否被降频

``` mermaid
flowchart TD
    A["应用变慢 但 CPU 使用率不高或不稳定"] --> B["turbostat：Bzy_MHz 与 CoreTmp PkgWatt"]
    B --> C{Bzy_MHz 低于预期}
    C -->|"温度接近上限"| D["热降频：改善散热 降低负载 见 sensors 文章"]
    C -->|"功耗达到 PL1 PL2"| E["功耗墙：检查 BIOS 功耗设置 电源计划 供电"]
    C -->|"governor 为 powersave 且 负载低"| F["省电策略：调整 governor"]
    C -->|"虚拟机"| G["看不到真实频率 受宿主机控制"]
```

图中：

  - 先比较实际繁忙频率与期望频率，再根据温度、功耗和调速策略三个方向找原因。
  - 热降频在内核日志里也会留下记录：`dmesg | grep -i throttl`，见
    [dmesg](0277_Tools_OS_dmesg.md)；温度监控见 [sensors
    温度](0284_Tools_OS_sensors.md)。
  - 关键结论：**使用率相同，频率不同，性能就不同**。性能测试前必须固定或记录频率，否则结果不可比，见
    [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## 调速器（governor）与策略

``` bash
cpupower frequency-info -g                      # 可用策略
sudo cpupower frequency-set -g performance      # 固定高性能
sudo cpupower frequency-set -g powersave
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor | sort | uniq -c    # 汇总，见 uniq 文章
# intel_pstate 驱动
cat /sys/devices/system/cpu/intel_pstate/status
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo      # 关闭睿频（基准测试时为了稳定）
cat /sys/devices/system/cpu/intel_pstate/no_turbo
```

| 策略                          | 行为                                                       |
| --------------------------- | -------------------------------------------------------- |
| `performance`               | 尽量保持高频，延迟最低，功耗最高                                         |
| `powersave`                 | 偏向省电；在 `intel_pstate` 下仍会随负载提升频率（与旧 `acpi-cpufreq` 含义不同） |
| `ondemand` / `conservative` | 按负载动态调节（旧驱动）                                             |
| `schedutil`                 | 与调度器联动的调节策略                                              |

服务器低延迟场景常设置 `performance` 并限制深 C-state；笔记本则偏向省电。

## C-state 与唤醒延迟

深睡眠省电，但从深 C-state（如 C6）唤醒需要几十到上百微秒，**对低延迟服务有影响**：

``` bash
sudo turbostat -i 1 --show CPU,C1%,C6%,Pkg%pc6
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/name
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/latency
sudo cpupower idle-info
# 限制最深 C-state（内核启动参数，见内核启动参数文章）
#   intel_idle.max_cstate=1 processor.max_cstate=1
```

与 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md) 联合考虑：任务被唤醒时若 CPU
处于深睡眠，还要加上唤醒延迟。

## 功耗

``` bash
sudo turbostat -i 1 --show PkgWatt,CorWatt,RAMWatt
cat /sys/class/powercap/intel-rapl:0/energy_uj        # RAPL 能耗计数（微焦）
sudo powertop                                         # 功耗分析（笔记本）
```

RAPL（Running Average Power Limit）是 Intel 的功耗测量与限制接口；功耗曲线结合 [sensors
温度](0284_Tools_OS_sensors.md) 能判断是否进入功耗墙。

## 在虚拟机与容器中

  - 虚拟机通常**不暴露**真实的 MSR，turbostat 无法读取；`/proc/cpuinfo` 的 MHz 可能是固定值。
  - 云主机的 CPU 频率由宿主机决定，`steal` 时间反映被挤占，见 [CPU
    使用率分解](0311_Linux_Perf_CPUUsage.md)。
  - 容器里读取的是宿主机的频率信息，且需要 root 和相关能力。

## 与性能分析的关系

| 场景            | 如何用                                                             |
| ------------- | --------------------------------------------------------------- |
| 基准测试结果波动      | 检查是否频率变化（睿频、热降频），固定 governor 与睿频                                |
| 对比两个机器/内核     | 记录频率，否则对比无意义，见 [基线与对比](0303_Linux_Perf_Baseline.md)             |
| CPU 密集任务比预期慢  | 查看 `Bzy_MHz`、温度、功耗，排除降频                                         |
| IPC（每周期指令数）分析 | 频率 × IPC = 性能，见 [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md) |
| 服务器节能         | 用 C-state、governor 平衡功耗与延迟                                      |

## 常见问题

1.  **`turbostat: CPUID(6): ...` 或读不到 MSR**：需要 root；加载 `msr` 模块（`sudo
    modprobe msr`）；虚拟机不支持。
2.  **`/proc/cpuinfo` 显示频率一直很低**：瞬时采样，CPU 空闲时降频；以 turbostat 的 `Bzy_MHz`
    为准。
3.  **AMD 处理器**：turbostat 支持有限，使用
    `cpupower`、`amd_pstate`、`zenpower`/`ryzenadj` 等。
4.  **设置 performance 后仍不到最高频率**：受温度/功耗限制，或 BIOS 禁用了睿频。
5.  **深 C-state 导致偶发延迟尖峰**：限制 C-state，或使用 `/dev/cpu_dma_latency` 请求低延迟。

## 相关文章

  - [sensors 温度](0284_Tools_OS_sensors.md)
  - [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)
  - [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)
  - [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)
