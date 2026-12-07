-----

| Title     | Linux Kernel EAS                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:30Z`                               |
| Updated @ | `2026-12-07T03:50:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/723) |

-----

# 能效调度 EAS

**EAS（Energy Aware Scheduling）** 在**异构多核（big.LITTLE、DynamIQ、Intel
混合架构）**上让任务选择**满足性能前提下能耗最低**的
CPU：小任务放小核省电，重任务放大核。常用于手机、嵌入式、笔记本。

## 前提

| 条件           | 说明                                                  |
| ------------ | --------------------------------------------------- |
| 异构 CPU 容量    | 各 CPU 有不同的 `cpu_capacity`（如大核 1024，小核 400）          |
| **能量模型（EM）** | 每个频点的功耗：由设备树/固件提供，`/sys/kernel/debug/energy_model/` |
| 使用 schedutil | 频率随利用率联动                                            |
| 未过载          | EAS 只在 CPU 未过载（`overutilized` 为否）时介入，过载则回到传统均衡      |

``` bash
cat /sys/devices/system/cpu/cpu*/cpu_capacity
ls /sys/kernel/debug/energy_model/
cat /sys/kernel/debug/sched/energy_aware     # 需要 SCHED_DEBUG
```

## 选核逻辑

``` mermaid
flowchart TD
    A["任务唤醒 PELT util_avg"] --> B{"系统过载"}
    B -->|是| C["常规负载均衡 偏向性能"]
    B -->|否| D["遍历每个性能域 候选 CPU"]
    D --> E["用能量模型估算 放到该 CPU 后 全系统功耗"]
    E --> F["选 能耗最低 且能装下任务的 CPU"]
```

图中：EAS 用任务的 [PELT 负载跟踪](0720_Linux_Kernel_PELT.md) 的
`util_avg`，计算"放在每个候选 CPU 后整个系统的预计功耗"，选最省电的；性能域（同一频率域的
CPU）共享频率，所以要考虑**抬高频率带来的整域功耗**。

## 能量估算

$$E \\approx \\sum\_{pd} P\_{pd}(f)\\cdot\\frac{u\_{pd}}{cap\_{pd}(f)}$$

其中：

  - $pd$ 为性能域（共享时钟的一簇 CPU）；
  - $P\_{pd}(f)$ 为该域在频率 $f$ 的功耗（来自能量模型）；
  - $u\_{pd}$ 为域内总利用率，$cap\_{pd}(f)$ 为该频点下的容量；
  - 比值表示该域的忙碌程度，近似得到总能耗。

## 配合机制

| 机制                       | 作用                                                        |
| ------------------------ | --------------------------------------------------------- |
| **uclamp**               | 给任务/cgroup 设置利用率下限/上限（前台 App 提速、后台限频）                     |
| schedutil                | 根据利用率选频率，见 [CPU governor 调优](0646_Linux_Perf_Governor.md) |
| 热管理                      | 温度高时降低大核容量，见 [thermal 框架](0797_Linux_Kernel_thermal.md)   |
| 空闲状态                     | cpuidle，见 [cpuidle 框架](0796_Linux_Kernel_cpuidle.md)      |
| Android 的 top-app cgroup | 根据前后台设置 uclamp                                            |

## 观察与调试

``` bash
perf sched record -- sleep 5 ; perf sched map               # 各任务在哪些 CPU
sudo trace-cmd record -e sched:sched_energy_diff -e sched:sched_compute_energy sleep 5
# 看哪个 CPU 被选中的原因
cat /proc/sys/kernel/sched_energy_aware                       # 1 开启
echo 0 | sudo tee /proc/sys/kernel/sched_energy_aware         # 关闭 EAS 对比
```

对比关闭前后：功耗（电量计/powertop，见 [powertop](0841_Tools_OS_powertop.md)）与性能指标。

## 常见问题

  - 没有能量模型 → EAS 不启用：检查设备树 `dynamic-power-coefficient` 与
    `capacity-dmips-mhz`。
  - 前台卡顿：任务被放到小核，使用 uclamp.min 提升。
  - 与 [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md) 同时使用需谨慎。
  - Intel 混合架构（P/E 核）使用 **ITD/Thread Director + `intel_pstate`**，调度器通过
    `asym_packing`/容量差异处理。

## Reference

  - [内核文档 EAS](https://docs.kernel.org/scheduler/sched-energy.html)
