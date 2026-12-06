-----

| Title     | Linux Driver LED                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:24Z`                               |
| Updated @ | `2026-12-06T04:26:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/830) |

-----

# LED 子系统

**LED class（`/sys/class/leds/`）** 为板载 LED
提供统一控制：亮度、**触发器（trigger）**（心跳、磁盘活动、CPU
负载、网络活动、定时闪烁、GPIO 键控）、颜色/多色、闪烁硬件。

## sysfs

``` bash
ls /sys/class/leds/                                      # input3::capslock  led0  ACT  mmc0::
cd /sys/class/leds/led0
cat brightness max_brightness trigger
echo 1 | sudo tee brightness
echo heartbeat | sudo tee trigger                         # 心跳；其他 mmc0 disk-activity cpu timer netdev phy0rx default-on none
echo timer | sudo tee trigger ; echo 200 | sudo tee delay_on ; echo 800 | sudo tee delay_off
echo netdev | sudo tee trigger ; echo eth0 | sudo tee device_name ; echo 1 | sudo tee link rx tx
```

命名约定 `devicename:color:function`，如
`green:status`、`phy0-led`、`input3::capslock`。

## 设备树（gpio-leds）

``` dts
leds {
    compatible = "gpio-leds";
    led-act { label = "ACT"; gpios = <&gpio 29 GPIO_ACTIVE_LOW>; linux,default-trigger = "mmc0"; };
    led-status { color = <LED_COLOR_ID_GREEN>; function = LED_FUNCTION_STATUS; gpios = <&gpio 12 0>; default-state = "keep"; };
};
```

`default-state`：`on/off/keep`（`keep` 保持 bootloader 状态）。PWM 调光
LED：`compatible = "pwm-leds"; pwms = <&pwm 0 5000000 0>;`，见
[PWM](0825_Linux_Driver_PWM.md)。I2C LED 驱动器（`lp5523`、`pca963x`）用
[regmap](0816_Linux_Driver_Regmap.md)。

## 驱动

``` c
static void my_brightness_set(struct led_classdev *led, enum led_brightness b) { /* 必须不睡眠；否则用 brightness_set_blocking */ }
static int my_blocking_set(struct led_classdev *led, enum led_brightness b) { return regmap_write(map, REG_PWM, b); }
led->name = "my:green:status"; led->max_brightness = 255; led->brightness_set_blocking = my_blocking_set;
led->flags = LED_CORE_SUSPENDRESUME; led->default_trigger = "heartbeat";
devm_led_classdev_register(dev, led);
// 多色：struct led_classdev_mc（multi_intensity 属性）
// 硬件闪烁：led->blink_set = my_blink_set
```

## 触发器机制

``` mermaid
flowchart LR
    A["触发器源 heartbeat 磁盘活动 网络 cpu timer"] --> B["led_trigger_event 或 内部定时 led_set_brightness"]
    B --> C["LED class 设备 brightness_set 回调"]
    C --> D["硬件 GPIO PWM I2C 驱动 LED"]
```

图中：触发器是**事件到亮度的映射**；用户在 `trigger` 文件里选择，也可由设备树 `linux,default-trigger`
预设。自定义触发器 `led_trigger_register_simple()` 与 `led_trigger_event(trig,
LED_FULL)`。

## 用途与技巧

| 场景                | 做法                                                                               |
| ----------------- | -------------------------------------------------------------------------------- |
| 系统状态              | `heartbeat`/`panic`（内核 panic 时闪烁）/`default-on`                                   |
| 存储/网络活动           | `disk-activity`、`mmc0`、`netdev`、`phy0rx`                                         |
| 电源指示              | `power`、`battery-charging`                                                       |
| RGB 状态灯           | 多色 LED + 用户态守护                                                                   |
| 键盘 LED（Caps Lock） | `input3::capslock` 由 input 子系统驱动，见 [input 子系统](0829_Linux_Driver_Input.md)       |
| 睡眠时               | `LED_CORE_SUSPENDRESUME`、`LED_RETAIN_AT_SHUTDOWN`                                |
| 调试                | 点灯是**最小的驱动验证**，先点亮 LED 确认 GPIO/PWM/I2C 可用，见 [GPIO](0445_Driver_Hardware_GPIO.md) |

注意电流限制与限流电阻；PWM 调光频率避免可见闪烁；多 LED 同时全亮时电源能力。

## Reference

  - [内核文档 LED](https://docs.kernel.org/leds/leds-class.html)
