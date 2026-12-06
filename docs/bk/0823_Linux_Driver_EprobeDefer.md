-----

| Title     | Linux Driver EprobeDefer                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:59Z`                               |
| Updated @ | `2026-12-06T04:21:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/823) |

-----

# 延迟探测 EPROBE\_DEFER

设备之间存在**依赖**：一个 I2C 传感器依赖时钟控制器、稳压器、GPIO 控制器；这些提供者的驱动可能**比使用者晚加载**。驱动在
`probe` 时发现依赖尚未就绪，返回 **`-EPROBE_DEFER`**，**driver core
稍后重试**，直到依赖满足。这是内核解决**驱动加载顺序**问题的标准机制。

## 机制

``` mermaid
flowchart TD
    A["驱动 A probe 请求 clk regulator gpio"] --> B{"提供者 已注册"}
    B -->|否| C["返回 -EPROBE_DEFER 加入 deferred probe 队列"]
    B -->|是| D["继续 probe 成功"]
    E["任意驱动 probe 成功 或 新设备 注册"] --> F["driver core 触发 重试 deferred 队列"]
    F --> A
    G["late_initcall 超时 deferred_probe_timeout"] --> H["仍未成功 放弃 或 使用 dummy 资源"]
```

图中：失败的 probe 不是错误，而是"稍后再试"；每次有**新设备/驱动成功绑定**，核心会**重试所有延迟的设备**，链式依赖最终收敛。

## 驱动写法

``` c
struct clk *clk = devm_clk_get(dev, NULL);
if (IS_ERR(clk)) return dev_err_probe(dev, PTR_ERR(clk), "failed to get clk\n");
```

**`dev_err_probe()`**（5.x+）：

  - 若错误是 `-EPROBE_DEFER`，**只记录原因**（`/sys/kernel/debug/devices_deferred`
    与 deferred 描述），**不打印错误刷屏**；
  - 其他错误正常 `dev_err`。

常见的可能返回 `EPROBE_DEFER` 的
API：`devm_clk_get`、`devm_regulator_get`、`devm_gpiod_get`、`devm_reset_control_get`、`devm_phy_get`、`devm_pinctrl_get`、`of_find_i2c_device_by_node`/`i2c_get_adapter`、`devm_power_supply_get`、`iommu`
绑定。

``` c
// 依赖的"兄弟设备"（通过 phandle）
np = of_parse_phandle(dev->of_node, "codec", 0);
codec_dev = of_find_device_by_node(np); of_node_put(np);
if (!codec_dev || !platform_get_drvdata(codec_dev)) return -EPROBE_DEFER;
```

## 诊断

``` bash
cat /sys/kernel/debug/devices_deferred           # 当前延迟的设备及原因（"clk: ..., not ready"）
dmesg | grep -iE 'defer|probe of .* failed with error'
echo 'file drivers/base/dd.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
cat /sys/class/devlink/*/status 2>/dev/null       # fw_devlink 的供应者-消费者链接状态
cat /proc/cmdline | grep -E 'deferred_probe_timeout|fw_devlink'
```

典型输出：

``` text
$ cat /sys/kernel/debug/devices_deferred
2-0068   i2c: probe deferral - supplier regulator-3v3 not ready
7e804000.spi   spi-bcm2835: wait for supplier gpio@7e200000
```

## fw\_devlink（自动依赖）

内核解析**设备树的 phandle
依赖**（clocks、resets、`xxx-supply`、gpios、iommus、interconnects）自动建立
**device link**：**消费者在供应者 probe 前不会尝试 probe**，减少无意义的 `EPROBE_DEFER`
重试和日志。参数：

| 参数                                                    | 说明                                                       |
| ----------------------------------------------------- | -------------------------------------------------------- |
| `fw_devlink=on`（默认 permissive/on）                     | 依赖感知                                                     |
| `fw_devlink=off`                                      | 关闭                                                       |
| `fw_devlink.sync_state=timeout`、`fw_devlink.strict=1` | 同步状态与严格模式                                                |
| `deferred_probe_timeout=N`                            | **N 秒后**仍延迟的设备被放弃/使用 dummy（默认 0 = 立即停止重试？取决于内核：无模块时 10s） |

`sync_state` 回调：供应者（如时钟/电源控制器）在**所有消费者都 probe 完成后**才关闭未使用资源，避免启动早期关掉
bootloader 保留的资源。

## 常见根因

| 现象                        | 根因与处理                                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------- |
| 设备永远 deferred             | 提供者驱动**没编译/没加载**（模块缺失，**initramfs 里没有**）、DT 节点 `status = "disabled"`、`compatible` 不匹配 |
| 循环依赖                      | A 依赖 B，B 依赖 A（DT 写错或驱动设计问题）；`fw_devlink` 会检测并报告                                       |
| 引脚冲突/`pinctrl` 未就绪        | 见 [pinctrl 子系统](0817_Linux_Driver_Pinctrl.md)                                         |
| 启动后才加载的模块                 | 把必需驱动放入 initramfs，或编译进内核（=y），见 [initramfs](0361_Linux_Boot_initramfs.md)              |
| 日志中大量 `deferred`          | 正常；若最终都成功无需处理                                                                         |
| 供应者在 probe 里先返回成功但内部资源未就绪 | 使用 `device_links` 或 `component` 框架                                                    |
| 使用 `dummy` regulator      | 缺 `-supply` 属性；见 [regulator 子系统](0819_Linux_Driver_Regulator.md)                      |

## 写驱动注意

  - `probe` 里**尽早申请依赖**，失败时直接返回 `dev_err_probe`，不要先分配资源（`devm` 会清理，见
    [devres 托管资源](0814_Linux_Driver_devres.md)）。
  - **不要**用 `EPROBE_DEFER` 当作等待硬件就绪的手段（硬件响应慢用超时重试）。
  - 只在**返回前没有产生副作用**时使用，因为 probe 会被**重复调用**。
  - 多个子设备的聚合（显示、音频）用 `component` 框架，所有成员就绪后才 `bind`。
  - 驱动卸载/热插拔与 deferred 的交互：设备被移除时从队列清除。

## Reference

  - [内核文档
    driver-model/driver](https://docs.kernel.org/driver-api/driver-model/driver.html)
  - [fw\_devlink](https://docs.kernel.org/driver-api/device_link.html)
