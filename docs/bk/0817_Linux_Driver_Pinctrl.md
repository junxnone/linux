-----

| Title     | Linux Driver Pinctrl                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:16Z`                               |
| Updated @ | `2026-12-07T03:47:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/817) |

-----

# pinctrl 子系统

SoC 的引脚（pad）往往**多功能复用**：同一个物理引脚可以是 GPIO、I2C SDA、UART TX、SPI
MISO；还有上拉/下拉、驱动强度、电压域、斜率等**电气属性**。**pinctrl**
子系统统一管理**引脚复用（mux）**与**引脚配置（conf）**，使设备驱动只需"声明用哪组引脚状态"。GPIO
见 [GPIO](0445_Driver_Hardware_GPIO.md)。

## 概念

| 概念          | 说明                                                                               |
| ----------- | -------------------------------------------------------------------------------- |
| pin         | 一个物理引脚（编号）                                                                       |
| group       | 一组可以一起被复用的引脚（如 `i2c0_grp`：SDA+SCL）                                               |
| function    | 引脚功能（如 `i2c0`、`uart1`、`gpio`）                                                    |
| **mux**     | 把 group 连接到哪个 function                                                           |
| **conf**    | 电气配置：`bias-pull-up`、`bias-pull-down`、`drive-strength`、`input-enable`、`slew-rate` |
| **state**   | 设备的一组引脚配置：`default`、`sleep`、`idle`、`init`                                        |
| pinctrl 驱动  | 描述该 SoC 引脚/复用/配置的**硬件相关驱动**                                                      |
| pinctrl 客户端 | 使用引脚的设备（I2C 控制器、UART…），在设备树里声明 state                                             |

``` mermaid
flowchart TD
    A["设备驱动 I2C 控制器 probe"] --> B["driver core 自动 pinctrl_bind_pins 选择 default 状态"]
    B --> C["pinctrl core 读取 DT 中 pinctrl-0 所指的配置节点"]
    C --> D["SoC pinctrl 驱动 写 复用寄存器 与 配置寄存器"]
    D --> E["引脚现在作为 I2C SDA SCL 上拉 4mA"]
    F["suspend 时 切换 sleep 状态 引脚 回 GPIO 低功耗"] -.-> D
```

图中：设备驱动在 probe 前由 driver core **自动应用 `default` 引脚状态**，pinctrl 核心把配置交给
SoC 驱动写寄存器；睡眠/恢复时切换 `sleep`/`default` 状态。

## 设备树

``` dts
&pinctrl {
    i2c0_pins: i2c0-pins {                      /* 引脚配置节点（格式由具体 SoC 绑定决定） */
        pins = "gpio4", "gpio5";
        function = "i2c0";
        bias-pull-up;
        drive-strength = <4>;
    };
    i2c0_sleep: i2c0-sleep {
        pins = "gpio4", "gpio5";
        function = "gpio";
        bias-disable;
        input-enable;
    };
};
&i2c0 {
    pinctrl-names = "default", "sleep";
    pinctrl-0 = <&i2c0_pins>;
    pinctrl-1 = <&i2c0_sleep>;
    status = "okay";
};
```

厂商格式不同：i.MX 用 `fsl,pins =
<MX8MM_IOMUXC_I2C1_SCL_I2C1_SCL 0x400001c3>`，STM32 用 `pinmux =
<STM32_PINMUX('B', 8, AF4)>`，Rockchip 用 `rockchip,pins = <0 RK_PB5 1
&pcfg_pull_up>`。详见 [设备树](0439_Driver_Model_DeviceTree.md)。

## 客户端 API

``` c
// 通常不需要：driver core 已自动应用 default 状态
struct pinctrl *p = devm_pinctrl_get(dev);
struct pinctrl_state *s = pinctrl_lookup_state(p, "sleep");
pinctrl_select_state(p, s);                      // 在 suspend 回调里手动切换
// 或简化：pinctrl_pm_select_sleep_state(dev) / pinctrl_pm_select_default_state(dev)
```

## pinctrl 驱动（SoC 侧）

``` c
static const struct pinctrl_pin_desc my_pins[] = { PINCTRL_PIN(0, "gpio0"), PINCTRL_PIN(1, "gpio1"), /* ... */ };
static const struct pinmux_ops my_pmxops = { .get_functions_count = ..., .get_function_name = ..., .get_function_groups = ..., .set_mux = my_set_mux };
static const struct pinconf_ops my_confops = { .pin_config_set = my_conf_set, .pin_config_get = my_conf_get };
static struct pinctrl_desc my_desc = { .name = "my-pinctrl", .pins = my_pins, .npins = ARRAY_SIZE(my_pins),
    .pctlops = &my_pctlops, .pmxops = &my_pmxops, .confops = &my_confops, .owner = THIS_MODULE };
devm_pinctrl_register(dev, &my_desc, d);
```

常借助 `pinctrl-single`（通用寄存器映射）、`pinctrl-mcp23s08`（I2C GPIO 扩展器）等通用框架。

## 与 GPIO 的关系

引脚用作 GPIO 时，`gpiod_get` 会通过 `pinctrl_gpio_request` **自动切换到 GPIO 功能**（需要
pinctrl 与 gpio chip 关联，`gpio-ranges`）。`pinctrl_gpio_set_config` 设置上拉等。

## 调试

``` bash
sudo cat /sys/kernel/debug/pinctrl/pinctrl-handles          # 各设备当前状态
sudo cat /sys/kernel/debug/pinctrl/<controller>/pins        # 每个引脚当前 mux/conf
sudo cat /sys/kernel/debug/pinctrl/<controller>/pinmux-pins # 谁占用了哪个引脚（冲突排查）
sudo cat /sys/kernel/debug/pinctrl/<controller>/pingroups
sudo cat /sys/kernel/debug/pinctrl/<controller>/pinconf-pins
sudo cat /sys/kernel/debug/gpio                             # GPIO 状态
```

| 常见问题                           | 说明                                                                          |
| ------------------------------ | --------------------------------------------------------------------------- |
| `pin X already requested by Y` | 引脚被两个设备/功能占用（冲突）                                                            |
| 外设不工作但驱动 probe 成功              | 复用没配对（DT 的 function/group 写错），或缺上拉（I2C 必须有上拉）                               |
| 引脚电平异常                         | 配置的偏置/驱动强度、电压域不对                                                            |
| `EPROBE_DEFER`                 | pinctrl 驱动还没 probe，见 [延迟探测 EPROBE\_DEFER](0823_Linux_Driver_EprobeDefer.md) |
| 睡眠恢复后外设失效                      | 缺 `sleep`/`default` 状态切换                                                    |

## Reference

  - [内核文档 pin
    control](https://docs.kernel.org/driver-api/pin-control.html)
  - [pinctrl DT
    绑定](https://docs.kernel.org/devicetree/bindings/pinctrl/pinctrl-bindings.html)
