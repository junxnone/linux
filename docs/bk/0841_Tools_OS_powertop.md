-----

| Title     | Tools OS powertop                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:29:44Z`                               |
| Updated @ | `2026-12-06T04:29:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/841) |

-----

# powertop

**powertop** 是 Intel 开发的**功耗分析与调优**工具：显示**哪些进程/设备/内核定时器在唤醒 CPU
和消耗电量**，并给出**可调开关（Tunables）**。主要用于**笔记本续航、服务器节能、嵌入式功耗**。背景见
[cpuidle 框架](0796_Linux_Kernel_cpuidle.md)、[runtime PM
内核实现](0798_Linux_Kernel_RuntimePM.md)。

## 使用

``` bash
sudo apt install powertop
sudo powertop                                # 交互：Tab 切换 Overview / Idle stats / Frequency stats / Device stats / Tunables
sudo powertop --auto-tune                    # 把所有 Bad 的可调项设为 Good（一次性，重启失效）
sudo powertop --html=report.html --time=20   # 采集 20 秒生成报告
sudo powertop --calibrate                    # 校准电量估算（需要电池供电，耗时数分钟）
sudo powertop -c                             # 同 --calibrate
```

## 各页含义

| 页面                  | 说明                                                        |
| ------------------- | --------------------------------------------------------- |
| **Overview**        | 估算各"消耗者"的功耗、每秒唤醒次数（Wakeups/s）、GPU 操作等                     |
| **Idle stats**      | 各 **C-state/封装 C-state 驻留百分比**：目标是更多时间在深层（C6/C7/PC8/PC10） |
| **Frequency stats** | 各 CPU 频率状态与 Turbo 比例                                      |
| **Device stats**    | 各设备（USB、网卡、磁盘、音频）功耗估计                                     |
| **Tunables**        | **Bad/Good**：如 SATA ALPM、PCIe ASPM、USB 自动挂起、音频省电、Wi-Fi 省电 |

关键指标：**Wakeups/s 越低越省电**；**封装 C-state 到 PC6/PC8+** 才能真正降低整机功耗，而一个设备或进程不让
CPU 睡眠就会让整机停留在浅层 C-state。

## 原理

``` mermaid
flowchart LR
    A["内核 perf 事件 tracepoint power cpu_idle timer irq 事件"] --> B["powertop 统计 唤醒来源 进程 定时器 中断"]
    C["/sys 设备 power 控制 runtime_suspend 与 ASPM"] --> D["列出 Tunables 状态"]
    E["电池 放电速率 RAPL 估算模型"] --> F["估算 各组件 功耗"]
```

图中：powertop 用内核追踪点统计**谁唤醒了 CPU**，再结合电量/RAPL 估计各部分功耗，并枚举可以开启省电的设备选项。

## 常见 Tunables 与对应 sysfs

``` bash
echo auto | sudo tee /sys/bus/usb/devices/1-1/power/control                 # USB 自动挂起
echo auto | sudo tee /sys/bus/pci/devices/0000:00:1f.6/power/control        # PCI runtime PM
echo med_power_with_dipm | sudo tee /sys/class/scsi_host/host*/link_power_management_policy    # SATA 链路省电
echo powersupersave | sudo tee /sys/module/pcie_aspm/parameters/policy      # PCIe ASPM
sudo iw dev wlan0 set power_save on ; echo 1 | sudo tee /sys/module/snd_hda_intel/parameters/power_save
echo 1500 | sudo tee /proc/sys/vm/dirty_writeback_centisecs                 # 减少磁盘唤醒
```

可用 **TLP**（`tlp`、`tlp-stat`）或 `power-profiles-daemon`/`auto-cpufreq`
**持久化**这些设置，而不是每次开机运行 `--auto-tune`。服务器类场景用 [CPU governor
调优](0646_Linux_Perf_Governor.md)。

## 降低唤醒的做法

| 来源                                 | 做法                                                                               |
| ---------------------------------- | -------------------------------------------------------------------------------- |
| 高 Wakeups 的进程（浏览器、`kworker`、`rcu`） | 关闭不必要程序、浏览器硬件加速设置、减少轮询                                                           |
| 定时器                                | 避免 `usleep` 紧循环、合并定时器（`timer slack`），见 [内核定时器](0807_Linux_Driver_KernelTimer.md) |
| 驱动轮询                               | 禁用不需要的设备/驱动                                                                      |
| Tick                               | 使用 `NO_HZ`，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md)                             |
| 外设保持唤醒                             | USB 设备、蓝牙、触摸板导致，`powertop` 的 Device stats 定位                                     |

## 注意

  - **`--auto-tune` 可能导致副作用**：USB 鼠标/键盘延迟或断连（USB 自动挂起）、SATA
    链路电源管理导致磁盘卡顿或某些 SSD 异常。
  - 功耗估算的准确度依赖 `--calibrate`；也可直接用电池读数 `cat
    /sys/class/power_supply/BAT0/power_now`。
  - 服务器上更常用 RAPL：`sudo perf stat -a -e power/energy-pkg/
    sleep 10`、`turbostat`，见 [CPU 频率与功耗
    turbostat](https://junxnone.github.io/xwiki/#/0399_Hardware_PMUs_Turbostat)。
  - 虚拟机里 powertop 意义有限。

## Reference

  - [powertop](https://github.com/fenrus75/powertop)
  - [Arch Wiki Power
    management](https://wiki.archlinux.org/title/Power_management)
