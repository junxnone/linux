-----

| Title     | Linux Kernel cpuidle                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:05:03Z`                               |
| Updated @ | `2026-12-07T03:55:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/796) |

-----

# cpuidle 框架

CPU
**空闲时**进入**不同深度的睡眠状态（C-state）**：越深越省电，但**唤醒延迟越长**，且进出有能量开销。**cpuidle**
框架决定"选哪个状态"。与调频 [cpufreq 框架](0795_Linux_Kernel_cpufreq.md) 共同组成 CPU
电源管理。

## C-state

| 状态        | 典型含义                | 退出延迟（量级）      | 功耗 |
| --------- | ------------------- | ------------- | -- |
| C0        | 运行                  | —             | 最高 |
| C1/C1E    | 停止时钟（`HLT`/`MWAIT`） | 约 1–2 µs      | 较低 |
| C3        | 刷 L1/L2 缓存，停缓存时钟    | 约 50–100 µs   | 更低 |
| C6        | 核心断电（保存状态）          | 约 100–200+ µs | 很低 |
| C7/C8/C10 | 封装级深睡眠，关闭 L3、更多模块   | 数百 µs 至 ms    | 最低 |
| POLL      | 忙等                  | 0             | 高  |

``` bash
cat /sys/devices/system/cpu/cpuidle/current_driver ; cat /sys/devices/system/cpu/cpuidle/current_governor
for s in /sys/devices/system/cpu/cpu0/cpuidle/state*; do echo "$(cat $s/name) latency=$(cat $s/latency)us residency=$(cat $s/residency)us usage=$(cat $s/usage) time=$(cat $s/time)"; done
sudo cpupower idle-info ; sudo turbostat --quiet --show Core,CPU%c1,CPU%c6,Pkg%pc6,PkgWatt -i 2
```

## 关键概念

  - **exit latency（退出延迟）**：从该状态恢复运行所需时间。
  - **target residency（目标驻留时间）**：只有预计**空闲时间 ≥
    该值**，进入该状态才**净省电**（进出成本摊销后）。

## 选择流程

``` mermaid
flowchart TD
    A["CPU 无任务 进入 idle 循环"] --> B["governor 预测下一次唤醒时间 参考定时器 与 历史间隔"]
    B --> C["在 退出延迟 小于 延迟限制 PM QoS 且 目标驻留时间 小于 预测空闲时间 的状态中 选最深"]
    C --> D["驱动执行 MWAIT 或 ACPI 进入 该 C-state"]
    D --> E["中断或定时器 唤醒 记录实际空闲时间 反馈给 governor"]
```

图中：governor 预测空闲时长，同时遵守**延迟约束（PM QoS）**，挑选"最深但划算"的状态；预测错误的代价：太深 →
唤醒延迟大；太浅 → 浪费能耗。

## governor

| governor                          | 说明                                      |
| --------------------------------- | --------------------------------------- |
| `menu`                            | 经典：基于预测与统计（周期性事件校正因子），tick 开启时用         |
| `teo`（Timer Events Oriented，5.1+） | 基于**定时器事件命中率**统计，NO\_HZ 下表现更好，延迟更低，现代默认 |
| `ladder`                          | 阶梯式升降（用于周期 tick 系统）                     |
| `haltpoll`                        | 虚拟机里先轮询一小段时间再 halt，降低唤醒延迟               |

## 驱动

| 驱动                             | 说明                                    |
| ------------------------------ | ------------------------------------- |
| `intel_idle`                   | Intel CPU 使用 `MWAIT` 提示，状态表按 CPU 型号内置 |
| `acpi_idle`                    | 通用 ACPI `_CST` 表                      |
| ARM `psci_cpuidle`（`arm_idle`） | 通过 PSCI 固件调用，设备树描述 idle-states        |
| `haltpoll_cpuidle`             | KVM 客户机                               |

``` dts
idle-states {
    entry-method = "psci";
    CPU_SLEEP: cpu-sleep {
        compatible = "arm,idle-state";
        arm,psci-suspend-param = <0x0010000>;
        entry-latency-us = <40>; exit-latency-us = <100>; min-residency-us = <300>;
    };
};
```

## 对延迟与功耗的权衡

| 需求     | 做法                                                                                                          |
| ------ | ----------------------------------------------------------------------------------------------------------- |
| 低延迟/实时 | 限制深睡眠：`intel_idle.max_cstate=1`、`processor.max_cstate=1`；或进程通过 **PM QoS**（`/dev/cpu_dma_latency`）声明需要的最大延迟  |
| 省电     | 允许深 C-state，保持 NO\_HZ，减少唤醒源，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md)、[powertop](0841_Tools_OS_powertop.md) |
| 虚拟机    | 宿主 `idle=halt`/haltpoll；客户机避免过深                                                                             |

``` bash
# 应用在运行期间限制 CPU 唤醒延迟（打开文件，写入 µs，保持 fd 打开）
exec 3> /dev/cpu_dma_latency ; echo -n -e '\x00\x00\x00\x00' >&3 ; sleep 3600     # 0µs，禁止深睡眠；关闭 fd 恢复
cpupower idle-set -D 10                    # 禁用延迟 > 10µs 的状态
echo 1 | sudo tee /sys/devices/system/cpu/cpu2/cpuidle/state3/disable
```

`cyclictest` 等实时测量常因 C-state 唤醒延迟失败，见
[PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md)、[cyclictest
延迟测量](0792_Linux_RT_Cyclictest.md)。

## 观察

``` bash
sudo perf stat -e power:cpu_idle -a sleep 5
sudo trace-cmd record -e power:cpu_idle sleep 3 ; trace-cmd report | head
sudo powertop                               # Idle stats 页：各 C-state 驻留
cat /sys/kernel/debug/cpuidle/* 2>/dev/null
```

## Reference

  - [内核文档 cpuidle](https://docs.kernel.org/admin-guide/pm/cpuidle.html)
