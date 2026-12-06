-----

| Title     | Linux Driver PWM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:25:49Z`                               |
| Updated @ | `2026-12-06T04:25:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/825) |

-----

# PWM

**PWM（脉宽调制）** 输出固定周期、可调占空比的方波，用于**LED 调光、背光、风扇/电机调速、舵机、蜂鸣器**。内核 **PWM
子系统**抽象了 PWM
控制器，消费者驱动（`pwm-backlight`、`pwm-fan`、`pwm-leds`、`pwm-beeper`）或用户态
sysfs 使用。

$$duty = \\frac{t\_{on}}{T}, \\qquad f = \\frac{1}{T}$$

其中：

  - $t\_{on}$ 为高电平时间，$T$ 为周期，$f$ 为频率；
  - $duty$ 为占空比（0–100%），决定平均输出功率。

## 用户态 sysfs

``` bash
ls /sys/class/pwm/                                       # pwmchip0 ...
echo 0 | sudo tee /sys/class/pwm/pwmchip0/export         # 导出通道 0 → pwm0
echo 1000000 | sudo tee /sys/class/pwm/pwmchip0/pwm0/period       # 周期 1ms（ns）
echo 250000  | sudo tee /sys/class/pwm/pwmchip0/pwm0/duty_cycle   # 高电平 250µs → 25%
echo normal  | sudo tee /sys/class/pwm/pwmchip0/pwm0/polarity     # 或 inversed（需在使能前设）
echo 1 | sudo tee /sys/class/pwm/pwmchip0/pwm0/enable
cat /sys/class/pwm/pwmchip0/npwm
```

## 设备树与消费者

``` dts
pwm0: pwm@7e20c000 { compatible = "vendor,pwm"; reg = <...>; #pwm-cells = <3>; clocks = <&clk CLK_PWM>; };
backlight { compatible = "pwm-backlight"; pwms = <&pwm0 0 5000000 0>;       /* 控制器 通道 周期ns 极性 */
            brightness-levels = <0 4 8 16 32 64 128 255>; default-brightness-level = <6>; power-supply = <&reg_bl>; };
fan { compatible = "pwm-fan"; pwms = <&pwm0 1 40000 0>; cooling-levels = <0 102 170 230 255>; #cooling-cells = <2>; };
```

风扇可作为 [thermal 框架](0797_Linux_Kernel_thermal.md) 的冷却设备。

## 内核 API

消费者：

``` c
struct pwm_device *pwm = devm_pwm_get(dev, NULL);
struct pwm_state st; pwm_init_state(pwm, &st);
st.period = 1000000; pwm_set_relative_duty_cycle(&st, 25, 100); st.enabled = true;     // 25%
pwm_apply_might_sleep(pwm, &st);                         // 原子应用整个状态（周期+占空比+极性+使能）
```

提供者（控制器驱动）：实现 `struct pwm_ops { .apply = my_apply, .get_state =
my_get_state }`，`devm_pwmchip_add`（`pwm_chip`）。`apply`
应保证周期/占空比**无毛刺切换**。

## 注意

| 点       | 说明                                                                                |
| ------- | --------------------------------------------------------------------------------- |
| 分辨率     | 由计数器位数与时钟决定；周期太短/占空比太小会量化                                                         |
| 需要时钟与复位 | 先 [clk 子系统](0818_Linux_Driver_Clk.md)、[reset 控制器](0820_Linux_Driver_Reset.md) 再配置 |
| 引脚复用    | 要在 [pinctrl 子系统](0817_Linux_Driver_Pinctrl.md) 里选择 PWM 功能                         |
| 舵机      | 周期 20ms，高电平 1–2ms                                                                 |
| 背光闪烁    | 频率过低（\<200Hz）人眼可见；常用 20 kHz 以上避开可听噪声                                              |
| 软件 PWM  | 用 GPIO+hrtimer，抖动大，不适合精确控制，见 [内核定时器](0807_Linux_Driver_KernelTimer.md)            |
| 调试      | `cat /sys/kernel/debug/pwm`，示波器/逻辑分析仪                                             |

## Reference

  - [内核文档 PWM](https://docs.kernel.org/driver-api/pwm.html)
