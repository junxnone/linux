-----

| Title     | Linux Driver PanelBacklight                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:30:40Z`                               |
| Updated @ | `2026-12-06T04:30:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/849) |

-----

# 显示面板与背光

嵌入式/笔记本的屏幕链路：**显示控制器（DRM CRTC）→ 接口桥（DSI/LVDS/eDP）→ 面板（panel）→
背光（backlight）**。内核 [DRM 与 KMS](0453_Driver_Media_DRM.md) 里的
**`drm_panel`** 框架描述面板的**时序、上电顺序、背光**，让同一显示控制器驱动能适配不同面板。

## 链路

``` mermaid
flowchart LR
    A["CRTC 显示控制器 像素时钟 hsync vsync 时序"] --> B["Encoder 桥 DSI LVDS eDP RGB"]
    B --> C["drm_panel 面板驱动 prepare enable 上电 初始化命令 序列"]
    C --> D["LCD OLED 面板"]
    E["背光 PWM GPIO 或 PMIC LED 驱动 backlight 设备"] --> D
    F["regulator 电源 reset GPIO enable GPIO"] --> C
```

图中：面板驱动负责**上电时序（电源 → 复位 → 发 DSI 初始化命令 → 开显示）**与**视频模式时序**；背光是独立设备（PWM 或
I2C 背光芯片），由 `backlight` class 控制亮度。

## 面板描述（简单面板）

``` dts
panel: panel {
    compatible = "panel-simple";                     /* 或具体型号如 "innolux,at070tn92"、"boe,tv101wum-nl6"（DSI） */
    backlight = <&backlight>;
    power-supply = <&reg_lcd_3v3>;
    enable-gpios = <&gpio 22 GPIO_ACTIVE_HIGH>;
    reset-gpios = <&gpio 23 GPIO_ACTIVE_LOW>;
    port { panel_in: endpoint { remote-endpoint = <&lvds_out>; }; };
};
backlight: backlight { compatible = "pwm-backlight"; pwms = <&pwm 0 5000000 0>;
    brightness-levels = <0 4 8 16 32 64 128 255>; default-brightness-level = <6>; enable-gpios = <&gpio 24 GPIO_ACTIVE_HIGH>; power-supply = <&reg_bl>; };
```

面板时序（`display-timings` 或驱动里的 `struct drm_display_mode`）：像素时钟、水平/垂直
**active/front porch/sync/back porch**：

$$f\_{pclk} = (H\_{active}+H\_{fp}+H\_{sync}+H\_{bp}) \\times
(V\_{active}+V\_{fp}+V\_{sync}+V\_{bp}) \\times f\_{refresh}$$

其中：

  - $f\_{pclk}$ 为像素时钟；
  - $H\_*/V\_*$ 分别为水平、垂直方向的有效区与前肩、同步、后肩像素/行数；
  - $f\_{refresh}$ 为刷新率。时序与面板数据手册不符会导致**花屏、抖动、不显示**。

## DSI 面板驱动骨架

``` c
static int my_panel_prepare(struct drm_panel *p) {
    regulator_bulk_enable(...);                              // 1 上电
    gpiod_set_value_cansleep(ctx->reset, 0); usleep_range(1000, 2000);
    gpiod_set_value_cansleep(ctx->reset, 1); msleep(120);    // 2 复位释放，等待面板就绪（手册规定时间）
    mipi_dsi_dcs_exit_sleep_mode(ctx->dsi); msleep(120);     // 3 发 DCS/厂商初始化命令序列
    mipi_dsi_generic_write_seq(ctx->dsi, 0xB9, 0xF1, 0x12, 0x83);
    return 0;
}
static int my_panel_enable(struct drm_panel *p) { mipi_dsi_dcs_set_display_on(ctx->dsi); return 0; }   // 4 开显示（在视频流开始后）
static int my_panel_disable(...) / unprepare(...)           // 反向：关显示、进入睡眠、复位拉低、断电
static int my_get_modes(struct drm_panel *p, struct drm_connector *c) { /* drm_mode_duplicate(c->dev, &mode); drm_mode_probed_add */ }
static const struct drm_panel_funcs funcs = { .prepare = my_panel_prepare, .enable = my_panel_enable, .disable = ..., .unprepare = ..., .get_modes = my_get_modes };
drm_panel_init(&ctx->panel, dev, &funcs, DRM_MODE_CONNECTOR_DSI);
ret = drm_panel_of_backlight(&ctx->panel);                  // 解析 backlight 属性
drm_panel_add(&ctx->panel);
```

`prepare`（上电、初始化，在视频输出前）与
`enable`（开背光/显示，视频稳定后）分离，避免**闪屏/花屏**；`disable/unprepare`
反序。电源与复位见 [regulator 子系统](0819_Linux_Driver_Regulator.md)、[reset
控制器](0820_Linux_Driver_Reset.md)，GPIO 见
[GPIO](0445_Driver_Hardware_GPIO.md)。

## 背光

``` bash
ls /sys/class/backlight/ ; cat /sys/class/backlight/*/{brightness,max_brightness,actual_brightness,bl_power,type}
echo 128 | sudo tee /sys/class/backlight/intel_backlight/brightness
brightnessctl set 50% ; light -S 60                         # 用户态工具
sudo systemctl status systemd-backlight@backlight:*         # 保存/恢复亮度
```

| 背光类型                                                       | 说明                                               |
| ---------------------------------------------------------- | ------------------------------------------------ |
| `pwm-backlight`                                            | PWM 调光，见 [PWM](0825_Linux_Driver_PWM.md)         |
| `gpio-backlight`                                           | 仅开关                                              |
| I2C 背光芯片（`lp855x`、`lm3630a`、`ktd253`）                      | 亮度寄存器，常带 boost 升压与 LED 电流                        |
| 笔记本 `intel_backlight`/`acpi_video0`/`nvidia_wmi_backlight` | 由 GPU 或 ACPI 提供，有多个同时存在要选对                       |
| OLED                                                       | 无传统背光，亮度通过面板寄存器（DCS 命令 `set_display_brightness`） |
| **PWM 频率**                                                 | 低频（\<200Hz）闪烁与头晕，高频（20kHz+）避免可听噪声；DC 调光无闪烁       |
| **自适应背光 CABC**                                             | 面板内容自适应降低亮度省电（面板控制器功能）                           |

## 调试

``` bash
modetest -M <driver> -c ; sudo cat /sys/kernel/debug/dri/0/state ; sudo cat /sys/kernel/debug/dri/0/summary
dmesg | grep -iE 'panel|dsi|backlight|drm'
echo 'file drivers/gpu/drm/panel/*.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 抓 DSI 初始化序列：用示波器/MIPI 分析仪；或从厂商 Android 内核/设备树提取 init code
```

| 常见现象     | 原因                                                                                 |
| -------- | ---------------------------------------------------------------------------------- |
| 黑屏但背光亮   | 面板初始化命令/时序错误、复位/电源顺序、DSI lane 数/频率                                                 |
| 白屏       | 面板没收到有效视频、`enable` 过早                                                              |
| 竖条/抖动/闪烁 | 像素时钟、porch 参数、DSI 速率，EMI/排线                                                        |
| 背光不可调    | PWM 引脚复用（见 [pinctrl 子系统](0817_Linux_Driver_Pinctrl.md)）、`brightness-levels`、使能脚    |
| 方向不对     | `rotation` 属性或 DRM plane 旋转，和触摸方向一起处理（见 [触摸屏驱动](0848_Linux_Driver_Touchscreen.md)） |
| 休眠后黑屏    | resume 顺序（先 regulator/复位再初始化，再恢复视频），见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)       |
| 切换分辨率失败  | 面板仅支持固定模式；`drm_display_mode` flags                                                 |

## Reference

  - [内核文档
    drm\_panel](https://docs.kernel.org/gpu/drm-kms-helpers.html#panel-helper-reference)
  - [DSI 面板 DT
    绑定](https://docs.kernel.org/devicetree/bindings/display/panel/panel-common.html)
