-----

| Title     | Driver Hardware PowerManagement                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:22:04Z`                               |
| Updated @ | `2026-11-30T03:22:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/448) |

-----

# 电源管理

电源管理（Power Management，PM）既关系到**笔记本/手机的续航**，也关系到**数据中心的能耗与散热**。Linux 的 PM
分三个层次：**系统睡眠**（整机挂起/休眠）、**运行时 PM**（空闲设备单独断电）、**CPU 动态管理**（空闲 C 状态、频率 P
状态）。设备如何参与由驱动的 `dev_pm_ops` 决定。固件侧的电源状态定义见
[ACPI](0440_Driver_Model_ACPI.md)。

## 三个层次

``` mermaid
flowchart TD
    A["电源管理"] --> B["系统睡眠 整机"]
    A --> C["运行时 PM 单个设备"]
    A --> D["CPU 管理"]
    B --> B1["s2idle 浅空闲"]
    B --> B2["S3 suspend to RAM deep"]
    B --> B3["S4 hibernate 休眠到磁盘"]
    C --> C1["设备空闲 自动 suspend 唤醒"]
    D --> D1["cpuidle C 状态 空闲深度"]
    D --> D2["cpufreq P 状态 频率电压"]
```

图中：

  - **系统睡眠**：整机冻结用户进程、挂起所有设备，睡眠期间极低功耗，唤醒后恢复，**需要所有驱动实现 suspend/resume**。
  - **运行时 PM**：系统保持运行，**没有使用的设备自行进入低功耗**（如空闲的 USB 控制器、PCIe 设备、摄像头）。
  - **CPU 管理**：核心空闲进入深度睡眠（C 状态）、忙时升频（P 状态），见
    [turbostat](0314_Tools_OS_turbostat.md)、[CPU
    缓存与频率](0303_Linux_Perf_Baseline.md)。

## 系统睡眠

| 模式               | `/sys/power/state`          | 说明                                                                             |
| ---------------- | --------------------------- | ------------------------------------------------------------------------------ |
| `freeze`（s2idle） | `freeze`                    | 软件空闲，所有设备挂起，CPU 进最深空闲；唤醒快，功耗较高（现代笔记本"Modern Standby"）                          |
| 挂起到内存 S3         | `mem`（`mem_sleep` 选 `deep`） | 内存自刷新，其余断电，功耗很低；需固件支持                                                          |
| 休眠 S4            | `disk`                      | 内存写入 swap/休眠镜像，完全断电；恢复需要 resume 分区，见 [swap](0386_Linux_Kernel_Memory_zswap.md) |
| 混合休眠             | `suspend-then-hibernate`    | 先挂起，一段时间后转休眠                                                                   |

``` bash
cat /sys/power/state              # freeze mem disk
cat /sys/power/mem_sleep          # s2idle [deep]：方括号为当前选择
sudo systemctl suspend            # 见 systemctl
sudo systemctl hibernate
journalctl -b -1 | grep -iE 'suspend|PM:'      # 上次睡眠日志，见 journalctl
cat /sys/power/pm_wakeup_irq 2>/dev/null       # 上次唤醒源中断
ls /sys/devices/system/wakeup/ ; cat /proc/acpi/wakeup     # 谁能唤醒系统
```

睡眠流程：**冻结用户进程和可冻结内核线程 → 设备按拓扑逆序 `suspend` → 关闭非引导 CPU → 进入睡眠 →
唤醒后逆过程**。任何驱动的 `suspend` 回调失败会使整个睡眠**中止**（`PM: Device
xxx failed to suspend`）。

## 驱动的 PM 回调

``` c
static int my_suspend(struct device *dev)
{
    struct my_dev *d = dev_get_drvdata(dev);
    writel(0, d->base + REG_ENABLE);           // 停止硬件，保存必要状态
    clk_disable_unprepare(d->clk);
    return 0;
}
static int my_resume(struct device *dev)
{
    struct my_dev *d = dev_get_drvdata(dev);
    clk_prepare_enable(d->clk);
    my_hw_reinit(d);                           // 恢复寄存器
    return 0;
}
static DEFINE_SIMPLE_DEV_PM_OPS(my_pm, my_suspend, my_resume);      // 系统睡眠回调
// 驱动结构：.driver.pm = pm_sleep_ptr(&my_pm),
```

## 运行时 PM

让设备**空闲时自动断电**，被使用时再唤醒：

``` c
// probe
pm_runtime_set_autosuspend_delay(dev, 2000);       // 空闲 2 秒后挂起
pm_runtime_use_autosuspend(dev);
pm_runtime_enable(dev);

// 每次访问硬件前后
pm_runtime_get_sync(dev);                          // 若已挂起则唤醒（调用 runtime_resume）
do_io();
pm_runtime_mark_last_busy(dev);
pm_runtime_put_autosuspend(dev);                   // 引用计数减 1，为 0 时延迟挂起

static const struct dev_pm_ops my_pm = {
    SET_RUNTIME_PM_OPS(my_rt_suspend, my_rt_resume, NULL)
};
```

``` bash
cat /sys/devices/pci0000:00/0000:00:14.0/power/runtime_status      # active | suspended
cat .../power/control                                              # auto（允许 runtime PM）| on
cat .../power/runtime_suspended_time .../power/runtime_active_time
echo auto | sudo tee /sys/bus/pci/devices/0000:03:00.0/power/control   # 开启（省电）
sudo powertop                                                      # 交互式分析功耗并给出建议（Tunables 页）
```

`power/control` 为 `on` 表示**禁止**运行时挂起（设备始终供电）；`powertop --auto-tune`
会把可调项都改为省电值（可能引起个别设备的稳定性问题，如 USB 鼠标延迟）。

## CPU 的空闲与频率

``` bash
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/name       # POLL C1 C1E C6 ...
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor  # powersave / performance / schedutil
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
cpupower frequency-info ; cpupower idle-info
sudo cpupower frequency-set -g performance
sudo turbostat --quiet --show Core,CPU,Avg_MHz,Busy%,C6%,PkgWatt sleep 5       # 见 turbostat
```

| 项目                                 | 说明                                                                  |
| ---------------------------------- | ------------------------------------------------------------------- |
| governor `performance`             | 始终最高频，延迟最低、功耗高                                                      |
| governor `powersave` / `schedutil` | 按负载调节，Intel `intel_pstate` 驱动下 `powersave` 仍可动态升频                   |
| C 状态                               | C1 → C6 → C10 越深越省电，唤醒越慢；延迟敏感应用可限制 `/dev/cpu_dma_latency`           |
| 内核参数                               | `intel_pstate=passive`、`processor.max_cstate=1`、`cpuidle.off=1`（排障） |

## 唤醒源与故障排查

| 问题             | 排查                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------- |
| **合盖后立即醒来**    | `cat /proc/acpi/wakeup` 看哪些设备 `*enabled`，向 /proc/acpi/wakeup 写入设备名（如 XHC）可切换；USB 设备的 `power/wakeup`        |
| **睡眠后无法唤醒/黑屏** | 驱动 resume 失败；`pm_debug`、`no_console_suspend`；升级固件/内核，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)              |
| **耗电快（待机掉电）**  | 使用 `s2idle` 而非 `deep`；`powertop` 找出唤醒最频繁的进程；NVMe/网卡 ASPM；`cat /sys/kernel/debug/pm_genpd/pm_genpd_summary` |
| **休眠恢复失败**     | resume 分区/swapfile 偏移未配置（`resume=UUID=... resume_offset=...`），见 [GRUB](0360_Linux_Boot_GRUB.md)            |
| **调试挂起过程**     | `echo 1 > /sys/power/pm_trace`；`dmesg \| grep -i 'PM:'`；内核 `initcall_debug`；`pm_debug_messages`            |

## 常见问题

1.  **`mem_sleep` 只有 s2idle**：固件不提供 S3（新机型的 Modern Standby）；可在 BIOS
    中切换"Linux 睡眠模式"。
2.  **挂起后 Wi-Fi/蓝牙失效**：驱动 resume 缺陷或固件，重载模块；升级固件，见
    [固件加载](0449_Driver_Hardware_Firmware.md)。
3.  **运行时 PM 引起设备卡顿**：该设备 `power/control` 设为 `on`，或
    `usbcore.autosuspend=-1`，见 [USB 驱动](0447_Driver_Hardware_USB.md)。
4.  **笔记本续航差**：安装 `tlp`/`power-profiles-daemon`；`powertop` 优化；禁用不用的设备；检查
    GPU 是否进入低功耗态，见 [Intel GPU](0456_Driver_GPU_Intel.md)。
5.  **服务器上要不要开省电**：低延迟业务关闭深 C 状态、使用 `performance`；见 [CPU 频率与 C
    状态](0314_Tools_OS_turbostat.md)。

## 相关文章

  - [ACPI](0440_Driver_Model_ACPI.md)
  - [USB 驱动](0447_Driver_Hardware_USB.md)
  - [PCIe](0446_Driver_Hardware_PCIe.md)
  - [turbostat](0314_Tools_OS_turbostat.md)
