-----

| Title     | Linux Kernel cpufreq                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:56Z`                               |
| Updated @ | `2026-12-07T03:55:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/795) |

-----

# cpufreq 框架

**cpufreq** 是内核的 CPU **动态调频**子系统：根据负载调整 CPU
频率/电压（P-state）以平衡**性能与功耗**。用户层调优见 [CPU
governor 调优](0646_Linux_Perf_Governor.md)，本文看内核框架。

## 三层结构

``` mermaid
flowchart TD
    A["governor 调频策略 performance powersave ondemand schedutil conservative"] --> B["cpufreq core 策略 policy 频率表 限制 通知"]
    B --> C["cpufreq driver 硬件接口 intel_pstate amd-pstate acpi-cpufreq cppc_cpufreq"]
    C --> D["硬件 P-state 寄存器 MSR 或 固件 CPPC"]
    E["调度器 PELT util 或 定时采样"] --> A
```

图中：**governor** 决定"要什么频率"，**core** 管理策略与约束，**driver** 与硬件交互把目标频率写入寄存器；现代
governor（schedutil）直接使用调度器的 [PELT 负载跟踪](0720_Linux_Kernel_PELT.md) 利用率。

## 核心对象

| 对象                             | 说明                                                        |
| ------------------------------ | --------------------------------------------------------- |
| `struct cpufreq_policy`        | 一组共享时钟的 CPU（`related_cpus`）的调频策略：min/max、当前 governor、当前频率 |
| `struct cpufreq_driver`        | 驱动操作集：`init`、`verify`、`target_index`/`fast_switch`、`get`  |
| `struct cpufreq_governor`      | 策略：`start`、`stop`、`limits`、`init`                         |
| 频率表（`cpufreq_frequency_table`） | 可用频率点                                                     |
| 性能域（Perf domain）               | EAS 使用的能量模型，见 [能效调度 EAS](0723_Linux_Kernel_EAS.md)        |
| QoS 请求                         | `freq_qos`（热、用户、PM QoS 对 min/max 的约束）                     |

## sysfs

``` bash
ls /sys/devices/system/cpu/cpu0/cpufreq/
cat /sys/devices/system/cpu/cpu0/cpufreq/{scaling_driver,scaling_governor,scaling_cur_freq,scaling_min_freq,scaling_max_freq,cpuinfo_min_freq,cpuinfo_max_freq,related_cpus,affected_cpus}
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
cat /sys/devices/system/cpu/cpufreq/boost                         # Turbo/Boost 开关
cat /sys/devices/system/cpu/cpu0/cpufreq/schedutil/rate_limit_us  # schedutil 调频最小间隔
grep MHz /proc/cpuinfo | head -4
sudo cpupower frequency-info ; sudo cpupower monitor
sudo turbostat --quiet --interval 2
```

## 主要驱动

| 驱动                               | 说明                                                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **intel\_pstate**                | Intel 新 CPU：active 模式（硬件 HWP 自主调频，只暴露 `performance`/`powersave`，由 **EPP** 控制偏好）、passive 模式（可用 schedutil 等） |
| **amd-pstate**（`amd-pstate-epp`） | AMD Zen 2+，通过 **CPPC**（Collaborative Processor Performance Control）；6.x 默认                                 |
| `acpi-cpufreq`                   | 通用 ACPI P-state 表，老 CPU                                                                                    |
| `cppc_cpufreq`                   | 通用 CPPC（ARM 服务器）                                                                                           |
| ARM SoC 驱动                       | `cpufreq-dt`（设备树 OPP 表）、`scmi-cpufreq`（固件 SCMI）、厂商驱动                                                       |
| virtual                          | 虚拟机通常不提供                                                                                                   |

OPP（Operating Performance Points）表在设备树中列出（频率-电压对），见
[设备树](0439_Driver_Model_DeviceTree.md)。

## governor 行为

| governor       | 机制                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------ |
| `performance`  | 最高频率                                                                                             |
| `powersave`    | 最低频率                                                                                             |
| `ondemand`     | 周期采样 CPU 空闲比，高负载跳到最高，再逐步降                                                                        |
| `conservative` | 逐级升降                                                                                             |
| `schedutil`    | 在**调度事件**（唤醒、负载更新）时直接依据 `util_avg` 设置频率：`freq = 1.25 × max_freq × util/max`，延迟低，支持 `fast_switch` |
| `userspace`    | 用户设定                                                                                             |

$$f\_{next} = 1.25 \\times f\_{max} \\times \\frac{util}{cap}$$

其中：

  - $f\_{next}$ 为 schedutil 选择的目标频率（会被吸附到最近的频率点）；
  - $f\_{max}$ 为 CPU 最大频率，$util$ 为调度器 PELT 估计的利用率，$cap$ 为 CPU 容量；
  - 系数 1.25 留出**25% 余量**，避免刚好跑满。

## 开发者接口

``` c
static struct cpufreq_driver my_driver = {
    .name = "my-cpufreq", .init = my_init, .verify = cpufreq_generic_frequency_table_verify,
    .target_index = my_target_index, .get = my_get, .attr = cpufreq_generic_attr,
};
cpufreq_register_driver(&my_driver);
// 内核其他部分通过 freq_qos 或 cpufreq_cpu_get 查询/限制
```

## 调试

``` bash
sudo trace-cmd record -e power:cpu_frequency -e power:cpu_idle sleep 5
sudo perf stat -e power/energy-pkg/ -a sleep 5                 # RAPL 能耗（支持时）
sudo bpftrace -e 'tracepoint:power:cpu_frequency { @[args->cpu_id] = hist(args->state); }'
```

热限频见 [thermal 框架](0797_Linux_Kernel_thermal.md)；与空闲状态协同见 [cpuidle
框架](0796_Linux_Kernel_cpuidle.md)；整体电源见
[电源管理](https://junxnone.github.io/xwiki/#/0415_Hardware_CPU_PowerMgmt)。

## Reference

  - [内核文档 cpufreq](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
  - [intel\_pstate](https://docs.kernel.org/admin-guide/pm/intel_pstate.html)
