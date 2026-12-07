-----

| Title     | Linux Driver Touchscreen                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:30:33Z`                               |
| Updated @ | `2026-12-07T03:47:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/848) |

-----

# 触摸屏驱动

触摸屏驱动把**触摸控制器**（Goodix GT9xx、FocalTech FT5x06、Atmel
maXTouch、Synaptics、电阻式 TSC2007）的**触点数据**上报为 **input 事件**。多数为
**I2C/SPI 接口 + 中断（INT）+ 复位（RST）引脚**。input 基础见 [input
子系统](0829_Linux_Driver_Input.md)。

## 典型结构

``` mermaid
flowchart LR
    A["触摸传感面板 电容矩阵"] --> B["触摸控制器 IC 扫描 滤波 坐标计算 手势 触点跟踪"]
    B -->|INT 中断 有触摸数据| C["SoC GPIO 中断 线程化 handler"]
    C -->|I2C 读取 触点寄存器| B
    C --> D["input_mt_report_slot_state input_report_abs ABS_MT_*"]
    D --> E["input core 到 evdev 到 libinput 合成器"]
```

图中：控制器有数据时拉低 **INT**，驱动在**线程化中断**里通过 I2C 读取各触点坐标，再按**多点触控 Type B
协议**上报，由 libinput 处理手势。

## 设备树

``` dts
&i2c2 {
    touchscreen@5d {
        compatible = "goodix,gt911";
        reg = <0x5d>;
        interrupt-parent = <&gpio3>; interrupts = <10 IRQ_TYPE_EDGE_FALLING>;
        irq-gpios = <&gpio3 10 GPIO_ACTIVE_HIGH>;       /* 部分芯片用 INT 引脚选择 I2C 地址（复位时序） */
        reset-gpios = <&gpio3 11 GPIO_ACTIVE_HIGH>;
        AVDD28-supply = <&reg_3v3>; VDDIO-supply = <&reg_1v8>;
        touchscreen-size-x = <1280>; touchscreen-size-y = <800>;
        touchscreen-inverted-x; touchscreen-swapped-x-y;   /* 与显示方向匹配 */
    };
};
```

通用属性（`touchscreen-*`）由 `touchscreen_parse_properties()`
解析：`size-x/y`、`inverted-x/y`、`swapped-x-y`、`max-pressure`、`min-x/y`。电源见
[regulator 子系统](0819_Linux_Driver_Regulator.md)，复位/中断见
[GPIO](0445_Driver_Hardware_GPIO.md)、[pinctrl
子系统](0817_Linux_Driver_Pinctrl.md)。

## 驱动骨架

``` c
static irqreturn_t my_irq(int irq, void *data) {                       // devm_request_threaded_irq(dev, irq, NULL, my_irq, IRQF_ONESHOT | IRQF_TRIGGER_FALLING, ...)
    struct my_ts *ts = data; u8 buf[...];
    regmap_bulk_read(ts->map, REG_TOUCH, buf, sizeof buf);               // I2C 读（可睡眠，所以用线程化 IRQ），见 [regmap](0816_Linux_Driver_Regmap.md)
    int n = buf[0] & 0x0f;
    for (int i = 0; i < n; i++) {
        input_mt_slot(ts->input, id[i]);
        input_mt_report_slot_state(ts->input, MT_TOOL_FINGER, true);
        touchscreen_report_pos(ts->input, &ts->prop, x[i], y[i], true);  // 自动应用 invert/swap
        input_report_abs(ts->input, ABS_MT_TOUCH_MAJOR, w[i]);
    }
    input_mt_sync_frame(ts->input);                                       // 释放未更新的 slot
    input_sync(ts->input);
    return IRQ_HANDLED;
}
// 初始化
input_set_abs_params(in, ABS_MT_POSITION_X, 0, max_x, 0, 0); input_set_abs_params(in, ABS_MT_POSITION_Y, 0, max_y, 0, 0);
touchscreen_parse_properties(in, true, &ts->prop);
input_mt_init_slots(in, MAX_TOUCHES, INPUT_MT_DIRECT | INPUT_MT_DROP_UNUSED);
input_register_device(in);
```

固件/配置：很多控制器在启动时需要\*\*下载配置表（cfg）\*\*或固件（`request_firmware`），见
[固件加载](0449_Driver_Hardware_Firmware.md)。**休眠/唤醒**：suspend
时关闭中断或让触摸作为唤醒源，resume 需要重新复位/配置，见
[系统睡眠流程](0799_Linux_Kernel_Suspend.md)、[runtime PM
内核实现](0798_Linux_Kernel_RuntimePM.md)。

## 调试

``` bash
cat /proc/bus/input/devices | grep -A8 -i touch ; sudo evtest /dev/input/event2         # 查看原始事件（ABS_MT_*）
sudo libinput debug-events ; sudo libinput list-devices                                 # 手势/识别
sudo apt install xinput-calibrator ; sudo ts_calibrate                                   # 校准（电阻屏必须，电容屏通常不需要）
sudo i2cdetect -y 2 ; sudo i2cdump -y 2 0x5d                                             # I2C 通信是否正常
cat /proc/interrupts | grep -i touch                                                     # 中断是否在增长
dmesg | grep -iE 'goodix|ft5|touch|ts'
```

## 常见问题

| 现象         | 原因                                                                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 没有触摸设备     | I2C 地址/`compatible`、复位时序（地址选择由 INT/RST 时序决定）、供电、`dmesg` 无 probe 日志                                                                       |
| 坐标颠倒/镜像/偏移 | `touchscreen-inverted-x`、`swapped-x-y`，面板旋转时 libinput 校准矩阵（`LIBINPUT_CALIBRATION_MATRIX` udev 属性），见 [udev 规则](0438_Driver_Model_udev.md) |
| 触点抖动/幽灵点   | 噪声（电源/显示干扰）、固件配置、接地；充电时噪声常见                                                                                                              |
| 中断不触发      | 边沿/电平极性错、引脚复用/上拉、IRQ 线共用                                                                                                                 |
| 触点丢失/不松开   | `input_mt_sync_frame`/slot 状态管理错误                                                                                                        |
| 延迟高        | 线程化中断优先级、I2C 速率（400kHz）、控制器扫描率                                                                                                           |
| 手套/水滴/掌拒   | 控制器固件或 libinput 的 palm rejection                                                                                                         |

显示联动（背光、旋转）见 [显示面板与背光](0849_Linux_Driver_PanelBacklight.md)、[DRM 与
KMS](0453_Driver_Media_DRM.md)。

## Reference

  - [内核文档
    multi-touch](https://docs.kernel.org/input/multi-touch-protocol.html)
  - [touchscreen DT
    绑定](https://docs.kernel.org/devicetree/bindings/input/touchscreen/touchscreen.html)
