-----

| Title     | Linux Kernel thermal                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:05:10Z`                               |
| Updated @ | `2026-12-07T03:56:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/797) |

-----

# thermal 框架

Linux **thermal 框架**监控芯片温度并在温度升高时**主动降温**：降低 CPU/GPU
频率、限制功耗、启动风扇、必要时**关机保护硬件**。服务器、笔记本、手机、嵌入式都依赖它。

## 核心概念

| 概念                  | 说明                                                                      |
| ------------------- | ----------------------------------------------------------------------- |
| **thermal zone**    | 一个温度传感器及其监控策略（CPU 封装、GPU、板载）                                            |
| **trip point（触发点）** | 温度阈值：`passive`（被动降温，降频）、`active`（风扇）、`hot`、`critical`（关机）               |
| **cooling device**  | 降温手段：`cpufreq`、`devfreq`（GPU）、风扇、`intel_powerclamp`、`power_limit`       |
| **governor**        | 如何把温度映射为冷却量：`step_wise`、`fair_share`、`bang_bang`、`power_allocator`（IPA） |
| 绑定（binding）         | zone 的某个 trip 绑定到某个 cooling device 与档位范围                                |

``` mermaid
flowchart LR
    A["温度传感器 DTS 板载 PMIC"] --> B["thermal zone 读取温度"]
    B --> C{"超过 trip point"}
    C -->|否| B
    C -->|是| D["thermal governor 决定冷却等级"]
    D --> E["cooling device cpufreq 降频 风扇加速 限功耗"]
    E --> F["温度下降 回滞 hysteresis 后恢复"]
    C -->|critical| G["orderly_poweroff 关机"]
```

图中：zone 周期性（或中断）读取温度，跨越触发点后由 governor 驱动冷却设备；温度回落（带迟滞）才恢复性能；到 critical
直接关机。

## sysfs

``` bash
ls /sys/class/thermal/
for z in /sys/class/thermal/thermal_zone*; do echo "$(cat $z/type) $(( $(cat $z/temp) / 1000 ))°C policy=$(cat $z/policy)"; done
cat /sys/class/thermal/thermal_zone0/trip_point_*_{temp,type}
for c in /sys/class/thermal/cooling_device*; do echo "$(cat $c/type) cur=$(cat $c/cur_state) max=$(cat $c/max_state)"; done
sensors                                       # lm-sensors
sudo thermald --no-daemon --loglevel=info     # Intel thermald：用户态补充，使用 RAPL/powerclamp
sudo turbostat --quiet --show CorWatt,PkgWatt,CoreTmp,PkgTmp,Bzy_MHz -i 2
sudo dmesg | grep -iE 'thermal|throttl|temperature above threshold'
```

## 冷却 governor

| governor                   | 策略                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------ |
| `step_wise`                | 温度升高→冷却等级逐步加一；降低→逐步减一（默认，简单）                                                         |
| `fair_share`               | 按权重在多个冷却设备间分配                                                                        |
| **`power_allocator`（IPA）** | 用 **PID 控制器**把功耗预算分给各设备（CPU、GPU），目标温度（`sustainable_power`、`k_po/k_pu/k_i`），手机/SoC 常用 |
| `bang_bang`                | 开关式（风扇）                                                                              |
| `user_space`               | 通知用户态（thermald）决策                                                                    |

``` bash
cat /sys/class/thermal/thermal_zone0/available_policies
echo power_allocator | sudo tee /sys/class/thermal/thermal_zone0/policy
```

## 设备树描述（嵌入式）

``` dts
thermal-zones {
    cpu-thermal {
        polling-delay-passive = <250>;        /* 超过 passive trip 后 250ms 轮询 */
        polling-delay = <1000>;
        thermal-sensors = <&tsens 4>;
        trips {
            cpu_alert: trip-passive { temperature = <85000>; hysteresis = <2000>; type = "passive"; };
            cpu_crit:  trip-crit    { temperature = <105000>; hysteresis = <2000>; type = "critical"; };
        };
        cooling-maps {
            map0 { trip = <&cpu_alert>; cooling-device = <&cpu0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>; };
        };
    };
};
```

见
[设备树](0439_Driver_Model_DeviceTree.md)、[hwmon](0831_Linux_Driver_hwmon.md)。

## 与调频的关系

热限频通过 **freq QoS** 限制 cpufreq 的**最大频率**：温度高 → 降低 `scaling_max_freq`
上限；温度恢复 → 解除。因此看到的"频率达不到标称"可能是**热/功耗限频**，见 [cpufreq
框架](0795_Linux_Kernel_cpufreq.md)、[CPU governor
调优](0646_Linux_Perf_Governor.md)。

## 排查性能下降

``` bash
# 是否被热限频
sudo turbostat --quiet --show Core,Avg_MHz,Bzy_MHz,CoreTmp,PkgTmp,PkgWatt,TSC_MHz -i 1
cat /sys/devices/system/cpu/cpu0/thermal_throttle/{core_throttle_count,package_throttle_count}
sudo rdmsr -a 0x19c                              # IA32_THERM_STATUS：bit0 thermal status，bit4 PROCHOT
sudo dmesg | grep -i 'cpu clock throttled'
```

| 现象        | 对策                                                     |
| --------- | ------------------------------------------------------ |
| 持续高负载频率下降 | 清灰、改善风道/导热硅脂、服务器风扇策略、降低功耗上限                            |
| 笔记本烫      | `thermald`、`power-profiles-daemon`、限制 Turbo            |
| 突然关机      | critical trip，检查传感器与散热                                 |
| 服务器风扇噪音   | BMC 风扇曲线，见 [ipmitool 与 BMC](0840_Tools_OS_ipmitool.md) |

## 虚拟机与服务器

虚拟机一般看不到 thermal zone；服务器的热管理主要在 **BMC/固件**（风扇策略、功耗封顶），OS 内是补充（RAPL
功率限制：`powercap` 接口 `/sys/class/powercap/intel-rapl*`）。

## Reference

  - [内核文档
    thermal](https://docs.kernel.org/driver-api/thermal/index.html)
  - [thermald](https://github.com/intel/thermal_daemon)
