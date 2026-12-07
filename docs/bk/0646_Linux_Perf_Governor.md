-----

| Title     | Linux Perf Governor                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:04Z`                               |
| Updated @ | `2026-12-07T03:57:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/646) |

-----

# CPU governor 调优

**CPU 频率调节器（governor）** 决定内核何时升降 CPU
频率，在**性能与功耗**之间折中。服务器延迟抖动、基准测试不稳定，常常是频率变化造成。框架实现见
[cpufreq 框架](0795_Linux_Kernel_cpufreq.md)。

## 查看

``` bash
cpupower frequency-info
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
cat /sys/devices/system/cpu/cpu0/cpufreq/{scaling_cur_freq,scaling_min_freq,scaling_max_freq}
grep MHz /proc/cpuinfo | head
sudo turbostat --quiet --interval 2           # 实际频率、C-state、功耗，见 [CPU 频率与功耗 turbostat](https://junxnone.github.io/xwiki/#/0399_Hardware_PMUs_Turbostat)
```

## 常见 governor

| governor       | 行为                                        | 适用                 |
| -------------- | ----------------------------------------- | ------------------ |
| `performance`  | 始终最高频率                                    | **延迟敏感、基准测试、服务器**  |
| `powersave`    | 始终最低频率（intel\_pstate 下**不等于**最低，由 EPP 决定） | 省电                 |
| `ondemand`     | 负载高时升频                                    | 旧默认                |
| `conservative` | 渐进升降                                      | 电池设备               |
| `schedutil`    | 使用调度器的 PELT 利用率决策，响应快                     | 现代默认（acpi-cpufreq） |
| `userspace`    | 用户手动设定                                    | 特殊                 |

## 设置

``` bash
sudo cpupower frequency-set -g performance                  # 全部 CPU
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
sudo cpupower frequency-set -d 2.0GHz -u 3.5GHz            # 限制范围
sudo tuned-adm profile throughput-performance               # RHEL 系：tuned 配置集
sudo powerprofilesctl set performance                       # 桌面
```

永久化：`/etc/default/cpufrequtils`（Debian）、`tuned`、systemd
服务、`cpupower.service`。

## intel\_pstate 驱动

Intel 新 CPU 默认使用 `intel_pstate`（硬件 P-state，HWP）：

``` bash
cat /sys/devices/system/cpu/intel_pstate/status             # active / passive
cat /sys/devices/system/cpu/intel_pstate/no_turbo
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo    # 关闭 Turbo，使频率稳定（基准测试）
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference
```

active 模式只有 `performance`/`powersave` 两个 governor，其行为由硬件 **EPP**（energy
performance preference）控制。

## 流程

``` mermaid
flowchart LR
    A["调度器 PELT 负载 利用率"] --> B["governor schedutil ondemand"]
    B --> C["cpufreq 核心 设置目标频率"]
    C --> D["驱动 intel_pstate acpi-cpufreq"]
    D --> E["硬件 P-state 实际频率"]
```

图中：governor 只是"策略"，驱动把目标频率转成硬件调频；响应延迟包括采样周期与硬件切换时间，可能造成突发负载初期变慢。

## 与延迟的关系

  - 低频→突发请求→升频需要毫秒级，**首批请求延迟高**；`performance` 可消除。
  - 同时要控制 **C-state**（深睡眠唤醒慢）：`cpupower idle-set -D 0` 或启动参数
    `intel_idle.max_cstate=1`，见 [cpuidle
    框架](0796_Linux_Kernel_cpuidle.md)。
  - 基准测试：固定 governor 并关闭 Turbo，见
    [性能回归测试](0638_Linux_Perf_Regression.md)。
  - 功耗与温度：`performance` 会提高功耗与发热，见
    [电源与热管理](https://junxnone.github.io/xwiki/#/0415_Hardware_CPU_PowerMgmt)。

## 虚拟机

虚拟机里通常看不到 cpufreq，频率由宿主控制；云主机要选用独占/高性能实例类型。

## Reference

  - [内核文档 cpufreq](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
