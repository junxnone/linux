-----

| Title     | Linux Driver Input                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:17Z`                               |
| Updated @ | `2026-12-07T03:46:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/829) |

-----

# input 子系统

**input
子系统**统一处理**键盘、鼠标、触摸屏、游戏手柄、按键、加速度计开关、旋转编码器**等**输入事件**，把硬件相关的驱动与上层（`evdev`、X11/Wayland、终端）解耦。事件以
**`struct input_event`（类型+代码+值）** 流动。

``` mermaid
flowchart LR
    A["硬件 驱动 键盘 触摸 gpio-keys"] -->|input_report_key 或 abs input_sync| B["input core"]
    B --> C["handler evdev 暴露 /dev/input/eventN"]
    B --> D["handler kbd 终端 / mousedev 旧"]
    C --> E["libinput Xorg Wayland 合成器 应用"]
```

图中：驱动用 `input_report_*` 上报，`input_sync` 表示一帧结束；**evdev handler** 把事件暴露为
`/dev/input/event*` 字符设备，用户态通过 libinput 等库消费。

## 事件类型

| 类型                                 | 说明            | 代码例                                |
| ---------------------------------- | ------------- | ---------------------------------- |
| `EV_KEY`                           | 按键/按钮         | `KEY_A`、`BTN_LEFT`、`KEY_POWER`     |
| `EV_REL`                           | 相对位移          | `REL_X`、`REL_WHEEL`                |
| `EV_ABS`                           | 绝对坐标          | `ABS_X`、`ABS_MT_POSITION_X`（多点触控）  |
| `EV_SW`                            | 开关            | `SW_LID`（合盖）、`SW_HEADPHONE_INSERT` |
| `EV_MSC`、`EV_LED`、`EV_SND`、`EV_FF` | 杂项、LED、蜂鸣、力反馈 |                                    |
| `EV_SYN`                           | 同步            | `SYN_REPORT`（帧结束）                  |

## 用户态

``` bash
cat /proc/bus/input/devices                        # 所有设备与 handler
ls -l /dev/input/ /dev/input/by-id/
sudo evtest /dev/input/event3                      # 打印事件
sudo libinput list-devices ; sudo libinput debug-events
sudo evemu-record /dev/input/event3                # 录制可回放
sudo apt install input-utils ; sudo input-events 3
xinput list ; xev                                   # X11
```

`evtest` 输出：`Event: time ..., type 1 (EV_KEY), code 30 (KEY_A),
value 1`（1 按下，0 释放，2 自动重复）。

## 驱动骨架（GPIO 按键）

``` c
struct input_dev *in = devm_input_allocate_device(dev);
in->name = "my-keys"; in->id.bustype = BUS_HOST;
input_set_capability(in, EV_KEY, KEY_POWER);
input_set_capability(in, EV_KEY, KEY_VOLUMEUP);
devm_input_register_device... = input_register_device(in);
// 中断/去抖后：
input_report_key(in, KEY_POWER, pressed);
input_sync(in);

// 触摸屏（多点触控 Type B）
input_set_abs_params(in, ABS_MT_POSITION_X, 0, 1023, 0, 0);
input_mt_init_slots(in, 10, INPUT_MT_DIRECT);
input_mt_slot(in, slot); input_mt_report_slot_state(in, MT_TOOL_FINGER, active);
input_report_abs(in, ABS_MT_POSITION_X, x); input_report_abs(in, ABS_MT_POSITION_Y, y); input_sync(in);
```

现成驱动：`gpio-keys`（设备树）、`gpio-keys-polled`、`rotary-encoder`、`matrix-keypad`、`adp5588-keys`。设备树：

``` dts
gpio-keys { compatible = "gpio-keys";
  power { label = "Power"; gpios = <&gpio 3 GPIO_ACTIVE_LOW>; linux,code = <KEY_POWER>; debounce-interval = <20>; wakeup-source; }; };
```

## 要点

| 点      | 说明                                                                                                      |
| ------ | ------------------------------------------------------------------------------------------------------- |
| 去抖     | 机械按键需要软件/硬件去抖，`debounce-interval`                                                                       |
| 自动重复   | input core 的 `rep`（`EV_REP`）处理，默认 250ms/33ms                                                            |
| 唤醒     | 按键作为系统唤醒源（`wakeup-source`），见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)                                     |
| 多点触控协议 | **Type B**（带 slot 跟踪）优先；`libinput` 做手势、palm rejection                                                   |
| 校准与旋转  | 触摸屏坐标变换（`touchscreen-inverted-x`、`touchscreen-swapped-x-y`），见 [触摸屏驱动](0848_Linux_Driver_Touchscreen.md) |
| 权限     | `/dev/input/event*` 默认 `root:input`；Wayland/logind 动态授权                                                 |
| 安全     | 能读事件即能记录按键（keylogger），生产环境限制 `input` 组                                                                  |
| 力反馈    | `EV_FF`，手柄振动                                                                                            |
| 虚拟设备   | `uinput`（`/dev/uinput`）用户态创建虚拟键盘/鼠标，自动化测试/远程控制                                                          |

## Reference

  - [内核文档 input](https://docs.kernel.org/input/index.html)
  - [libinput](https://wayland.freedesktop.org/libinput/doc/latest/)
