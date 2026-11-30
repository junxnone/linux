-----

| Title     | Driver Hardware GPIO                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:21:49Z`                               |
| Updated @ | `2026-11-30T03:21:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/445) |

-----

# GPIO

\*\*GPIO（General Purpose
Input/Output，通用输入输出）\*\*是芯片上可由软件控制的数字引脚：输出高/低电平（点灯、使能芯片、复位），或读取输入电平（按键、中断信号）。一个引脚除了
GPIO 还可能复用为 I2C/SPI/UART 等功能，由 \*\*pinctrl（引脚控制）\*\*子系统配置。GPIO
常作为其他驱动的"配角"：片选、复位、使能、中断线。

## 两个子系统

``` mermaid
flowchart TD
    A["物理引脚 pad"] --> B["pinctrl 引脚复用 上下拉 驱动强度"]
    B --> C["功能 GPIO"]
    B --> D["功能 I2C SCL"]
    B --> E["功能 SPI MOSI"]
    C --> F["gpiolib GPIO 控制器 chip 线 offset"]
    F --> G["消费者驱动 gpiod_get 获取描述符"]
    F --> H["用户态 gpiod libgpiod 字符设备"]
```

图中：

  - **pinctrl** 决定"这个引脚现在是什么功能、是否上拉、驱动强度"；**gpiolib** 只关心"作为 GPIO
    时的输入输出与中断"。
  - 一个 GPIO 控制器（`gpio_chip`）管理一组**线（line）**；消费者驱动通过 **gpiod
    描述符**接口申请线，而不是用全局数字编号。
  - 用户态通过 `/dev/gpiochipN` 字符设备（**libgpiod**）访问。

## 消费者驱动：gpiod API

设备树中声明：

``` text
sensor@48 {
    compatible = "vendor,mytemp";
    reset-gpios = <&gpio1 7 GPIO_ACTIVE_LOW>;     /* 控制器 gpio1 的第 7 线，低电平有效 */
    enable-gpios = <&gpio1 8 GPIO_ACTIVE_HIGH>;
    irq-gpios = <&gpio1 9 GPIO_ACTIVE_HIGH>;
};
```

驱动里：

``` c
#include <linux/gpio/consumer.h>

struct gpio_desc *rst = devm_gpiod_get(dev, "reset", GPIOD_OUT_HIGH);   // 获取 "reset-gpios"，方向输出，初始逻辑"有效"
if (IS_ERR(rst)) return dev_err_probe(dev, PTR_ERR(rst), "reset gpio\n");

gpiod_set_value_cansleep(rst, 1);        // 逻辑值 1 = 有效（硬件上因 ACTIVE_LOW 为低电平）
usleep_range(1000, 2000);
gpiod_set_value_cansleep(rst, 0);        // 释放复位

struct gpio_desc *irq_gpio = devm_gpiod_get(dev, "irq", GPIOD_IN);
int irq = gpiod_to_irq(irq_gpio);        // 转为中断号
devm_request_threaded_irq(dev, irq, NULL, my_thread, IRQF_TRIGGER_FALLING | IRQF_ONESHOT, "mydev", priv);
```

| API                                       | 说明                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------ |
| `devm_gpiod_get(dev, "con_id", flags)`    | 获取名为 `con_id-gpios` 的线；`GPIOD_IN`/`GPIOD_OUT_LOW`/`GPIOD_OUT_HIGH` |
| `gpiod_get_value()` / `gpiod_set_value()` | 读写**逻辑值**（已处理 active-low 翻转）                                       |
| `*_cansleep` 版本                           | GPIO 位于 I2C/SPI 扩展器上（读写会睡眠）时必须使用                                   |
| `gpiod_to_irq()`                          | GPIO 转中断号，见 [中断处理](0441_Driver_Hardware_IRQ.md)                    |
| `gpiod_direction_input/output()`          | 改变方向                                                               |

关键概念：**逻辑值 vs 物理电平**。设备树标注 `GPIO_ACTIVE_LOW` 后，驱动里写 `1`
表示"让功能生效"，gpiolib
负责转换为低电平，驱动代码因此与板子接线无关。**旧的全局编号接口（`gpio_request(123)`、`/sys/class/gpio`）已被弃用**。

## pinctrl 配置

``` text
&pinctrl {
    uart1_pins: uart1-pins {
        pins = "A10", "A11";
        function = "uart1";              /* 引脚复用为 UART1 */
        bias-pull-up;
        drive-strength = <8>;
    };
};

&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart1_pins>;           /* 驱动 probe 前内核自动应用 */
};
```

`pinctrl-names`/`pinctrl-0` 在设备 probe 之前由内核自动应用；驱动也可在休眠时切换到 `sleep`
状态省电。节点格式随 SoC 厂商不同，参考其 binding 文档，见
[设备树](0439_Driver_Model_DeviceTree.md)。

## 用户态：libgpiod

旧的 `/sys/class/gpio` 接口已废弃（竞争、不能自动释放），现代方式：

``` bash
sudo apt install gpiod
gpiodetect                          # 列出控制器：gpiochip0 [pinctrl-intel] (360 lines)
gpioinfo gpiochip0 | head           # 每条线的名称、方向、使用者
gpioget gpiochip0 5                 # 读取线 5
gpioset gpiochip0 7=1               # 设置线 7 为高（进程退出后恢复；--toggle 等选项可保持）
gpiomon --num-events=3 gpiochip0 9  # 监听边沿事件
```

``` c
// C 程序（libgpiod v2）
struct gpiod_chip *chip = gpiod_chip_open("/dev/gpiochip0");
...
```

字符设备接口按 **fd** 持有线：进程退出线自动释放，不会遗留在导出状态。内核调试：

``` bash
sudo cat /sys/kernel/debug/gpio              # 每个控制器、每条线的状态与使用者
sudo cat /sys/kernel/debug/pinctrl/*/pinmux-pins
dmesg -T | grep -i gpio                      # 见 dmesg 文章
```

## 编写 GPIO 控制器驱动（概要）

``` c
struct gpio_chip *gc = &priv->gc;
gc->label = "my-gpio"; gc->parent = dev; gc->base = -1; gc->ngpio = 32;
gc->get = my_get; gc->set = my_set;
gc->direction_input = my_dir_in; gc->direction_output = my_dir_out;
gc->can_sleep = false;                       // MMIO 控制器不睡眠；I2C 扩展器为 true
ret = devm_gpiochip_add_data(dev, gc, priv);
```

控制器还可作为**中断控制器**（`gpio_irq_chip`）把引脚边沿事件分发为中断，见
[中断机制](0377_Linux_Kernel_IRQ.md)。常见的 GPIO 扩展芯片（PCA9535 经
I2C）是**可睡眠**的 GPIO，见 [I2C](0443_Driver_Hardware_I2C.md)。

## 常见问题

1.  **`devm_gpiod_get` 返回 `-ENOENT`**：设备树属性名必须是 `<con_id>-gpios`（如
    `reset-gpios`）。
2.  **高低电平反了**：`GPIO_ACTIVE_LOW` 标志错；驱动中应只用逻辑值。
3.  **`gpiod_set_value` 在可睡眠控制器上警告**：改用 `gpiod_set_value_cansleep`。
4.  **引脚不受控**：pinctrl 没把引脚复用成 GPIO，或被其他功能占用（`pinmux-pins` 查看）。
5.  **中断重复触发/漏触发**：触发类型（边沿/电平）与硬件不符；去抖（`gpiod_set_debounce`）。
6.  **`/sys/class/gpio` 不存在**：新内核不再默认启用，使用 libgpiod。

## 相关文章

  - [设备树](0439_Driver_Model_DeviceTree.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [I2C](0443_Driver_Hardware_I2C.md)
  - [SPI](0444_Driver_Hardware_SPI.md)
