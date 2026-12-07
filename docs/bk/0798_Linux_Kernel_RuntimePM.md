-----

| Title     | Linux Kernel RuntimePM                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:05:17Z`                               |
| Updated @ | `2026-12-07T03:54:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/798) |

-----

# runtime PM 内核实现

**runtime PM（运行时电源管理）**
让**单个设备在系统运行时**按需**挂起（suspend）**和**恢复（resume）**：空闲的设备（USB、PCIe、I2C、GPU、传感器）自动进入低功耗，使用时再唤醒。不同于**系统睡眠**（整机
S3/S4，见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)）。

## 状态与引用计数

| 状态                                | 含义       |
| --------------------------------- | -------- |
| `RPM_ACTIVE`                      | 设备活跃     |
| `RPM_SUSPENDED`                   | 已挂起（低功耗） |
| `RPM_SUSPENDING` / `RPM_RESUMING` | 过渡中      |

设备使用**引用计数** `usage_count`：只要有使用者（用户态打开设备、驱动正在处理 IO、子设备活动），计数 \>
0，设备**不能挂起**；计数为 0 且延迟到期后，PM core 调用驱动的 `runtime_suspend`。

``` mermaid
flowchart TD
    A["驱动 使用设备 pm_runtime_get_sync 引用 加1 必要时 resume"] --> B["操作硬件"]
    B --> C["pm_runtime_mark_last_busy + pm_runtime_put_autosuspend 引用减 1"]
    C --> D{"引用为 0 且 空闲超过 autosuspend 延迟"}
    D -->|是| E["PM core 调用 runtime_suspend 设备进入低功耗"]
    D -->|否| F["保持活跃"]
    E --> G["下次访问 pm_runtime_get 触发 runtime_resume"]
```

图中：**get/put 配对**界定"使用中"；放回后经过 **autosuspend 延迟**（避免频繁启停），才真正挂起；任何访问通过
`get` 自动唤醒，对上层透明。

## 驱动 API

``` c
#include <linux/pm_runtime.h>
static int my_runtime_suspend(struct device *dev) { /* 关时钟、关电源域、保存寄存器 */ return 0; }
static int my_runtime_resume(struct device *dev)  { /* 开时钟、恢复寄存器 */ return 0; }
static const struct dev_pm_ops my_pm = { SET_RUNTIME_PM_OPS(my_runtime_suspend, my_runtime_resume, NULL) };

probe():
    pm_runtime_set_autosuspend_delay(dev, 2000);         // 2 秒空闲才挂起
    pm_runtime_use_autosuspend(dev);
    pm_runtime_set_active(dev);                           // 告知当前已上电
    pm_runtime_enable(dev);
// 每次访问硬件
    ret = pm_runtime_resume_and_get(dev);                 // 增加引用并确保已 resume（失败自动 put）
    if (ret < 0) return ret;
    /* 访问寄存器 */
    pm_runtime_mark_last_busy(dev);
    pm_runtime_put_autosuspend(dev);
remove():
    pm_runtime_disable(dev); pm_runtime_set_suspended(dev);
```

| 函数                                                      | 说明                                                    |
| ------------------------------------------------------- | ----------------------------------------------------- |
| `pm_runtime_get_sync()` / `resume_and_get()`            | 引用 +1，**同步** resume（可睡眠）                              |
| `pm_runtime_get()`                                      | 引用 +1，**异步** 调度 resume                                |
| `pm_runtime_put()` / `put_autosuspend()` / `put_sync()` | 引用 -1，可能触发挂起                                          |
| `pm_runtime_get_noresume()`                             | 只增引用，用于已知活跃的场景                                        |
| `pm_runtime_forbid()/allow()`                           | 用户态可通过 sysfs 禁止/允许                                    |
| 设备依赖                                                    | 子设备活跃时，父设备（总线）保持活跃；`device_link` 管理 supplier/consumer |

## 用户态控制

``` bash
cat /sys/bus/pci/devices/0000:00:1f.6/power/runtime_status        # active / suspended
cat /sys/bus/pci/devices/0000:00:1f.6/power/control               # auto（允许）/ on（始终开）
echo auto | sudo tee /sys/bus/pci/devices/0000:00:1f.6/power/control
cat /sys/bus/usb/devices/1-1/power/{control,autosuspend_delay_ms,runtime_suspended_time,runtime_active_time}
echo 2000 | sudo tee /sys/bus/usb/devices/1-1/power/autosuspend_delay_ms
sudo powertop --auto-tune                                         # 把所有设备 control 设为 auto
```

`powertop` 的 Tunables 页展示"Bad"项（`control=on`）；见
[powertop](0841_Tools_OS_powertop.md)。

## 与系统睡眠协同

  - 进入系统睡眠前，PM core 会**先确保设备 resume 再 suspend**（或用
    `DPM_FLAG_SMART_SUSPEND` 优化：已 runtime-suspend 的设备睡眠时保持不动）。
  - 设备可设置**唤醒能力**（`power/wakeup`），在睡眠时作为唤醒源，runtime 中则通过 `pm_runtime_*`
    + 中断唤醒（remote wakeup）。

## 排查

``` bash
cat /sys/kernel/debug/pm_genpd/pm_genpd_summary                   # 电源域状态（ARM SoC）
echo 'file drivers/base/power/runtime.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control   # 动态调试，见 [dynamic debug](0460_Driver_Debug_DynamicDebug.md)
sudo trace-cmd record -e rpm sleep 5                              # runtime PM tracepoint：rpm_suspend/resume
dmesg | grep -iE 'runtime|resume|suspend'
```

| 问题          | 原因                                                          |
| ----------- | ----------------------------------------------------------- |
| 设备从不挂起      | 引用计数泄漏（`get` 未配对 `put`）、`control=on`、子设备活跃、驱动没启用 runtime PM |
| 唤醒慢导致 IO 延迟 | autosuspend 延迟太短；关闭该设备 runtime PM（延迟敏感场景）                   |
| resume 失败   | 恢复流程顺序、依赖电源/时钟未就绪，见 [clk 子系统](0818_Linux_Driver_Clk.md)     |
| 总线设备异常      | 总线父设备被挂起，需确保 `pm_runtime_enable` 顺序                         |

## 在 SoC 里

电源域（`generic PM domain, genpd`）、时钟门控、regulator 开关都由 runtime PM
回调驱动，是**手机/嵌入式续航**的核心；见
[电源管理](https://junxnone.github.io/xwiki/#/0415_Hardware_CPU_PowerMgmt)、[cpuidle
框架](0796_Linux_Kernel_cpuidle.md)。

## Reference

  - [内核文档 runtime PM](https://docs.kernel.org/power/runtime_pm.html)
