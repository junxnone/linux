-----

| Title     | Driver Media Camera                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:19Z`                               |
| Updated @ | `2026-11-30T03:27:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/451) |

-----

# V4L2 相机驱动

一个现代 **MIPI CSI 相机**（手机、笔记本、嵌入式板）不是单个设备，而是**由传感器、串行接收器、ISP、DMA
引擎等多个硬件块串成的流水线**。Linux 用 **V4L2 子设备（subdev）+ Media
Controller** 把它们表示成**图（实体与链接）**，用户态可以灵活配置每个环节。USB 摄像头（UVC）是单一的 video
节点，要简单得多。基础概念见 [V4L2 框架](0450_Driver_Media_V4L2.md)，硬件处理见 [ISP
驱动](0452_Driver_Media_ISP.md)。

## 硬件流水线

``` mermaid
flowchart LR
    A["镜头 与 传感器 IMX HM OV"] -->|"MIPI CSI-2 差分 lane"| B["CSI-2 接收器 PHY 与 控制器"]
    B --> C["ISP 或 直通"]
    C --> D["DMA 写入内存 video capture 节点"]
    A -.->|"I2C 控制 曝光增益 寄存器"| E["SoC I2C 控制器"]
    F["闪光灯 对焦马达 VCM"] -.->|"I2C 或 GPIO"| E
```

图中：

  - **传感器**通过 MIPI CSI-2 把 RAW（Bayer）像素流发给接收器；传感器的**控制通道是
    I2C**（寄存器配置曝光、增益、分辨率），见
    [I2C](0443_Driver_Hardware_I2C.md)。
  - **接收器**把串行数据变为并行像素流，交给 **ISP**（或绕过）处理后由 **DMA** 写入内存缓冲，见
    [DMA](0442_Driver_Hardware_DMA.md)。
  - 闪光灯、对焦马达（VCM）、IR 灯等辅助器件各是独立的 I2C/GPIO 设备。

## 子设备与 Media Controller

在 V4L2 中每个硬件块是一个 **subdev**，有若干 **pad（端口）**，用 **link** 连接形成拓扑：

``` mermaid
flowchart LR
    S["sensor subdev pad0 源"] -->|"link"| R["csi2 subdev pad0 接收 pad1 发送"]
    R -->|"link"| V["video node capture dev video0"]
```

图中：传感器的输出 pad 链接到接收器的输入 pad，再链接到最终的 `/dev/video0`；**每条 link 两端 pad
的格式（宽高、媒体总线码）必须一致**，由用户态程序逐级设置。

``` bash
media-ctl -p -d /dev/media0                         # 打印拓扑：entity、pad、link、格式
# - entity 1: imx219 10-0010 (1 pad, 1 link)  type V4L2 subdev
#       pad0: Source  [fmt:SRGGB10_1X10/3280x2464 field:none]
#          -> "csi2":0 [ENABLED]
# - entity 2: csi2 (2 pads, 2 links)
# - entity 5: video0 (1 pad)  type Node  device node name /dev/video0

media-ctl -d /dev/media0 -V '"imx219 10-0010":0 [fmt:SRGGB10_1X10/1920x1080]'    # 设置传感器输出格式
media-ctl -d /dev/media0 -V '"csi2":0 [fmt:SRGGB10_1X10/1920x1080]'
media-ctl -d /dev/media0 -l '"imx219 10-0010":0 -> "csi2":0 [1]'                  # 启用链接
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap --stream-count=10
v4l2-ctl -d /dev/v4l-subdev0 --list-ctrls            # 传感器控制：exposure gain test_pattern
v4l2-ctl -d /dev/v4l-subdev0 --set-ctrl=test_pattern=1     # 输出彩条：验证链路而不依赖镜头
```

**排错技巧**：先用传感器的 **test pattern（测试图案）**，能出图说明 CSI 链路与 DMA
通路正常，问题在传感器配置/上电；用 `media-ctl` 逐级检查格式匹配。

## 写传感器驱动

传感器驱动是一个 **I2C 从设备驱动**同时实现 **V4L2 subdev 接口**：

``` c
static const struct v4l2_subdev_ops my_sd_ops = {
    .video = &my_video_ops,            // s_stream：开始/停止输出
    .pad   = &my_pad_ops,              // enum_mbus_code, enum_frame_size, get_fmt, set_fmt
};

static int my_probe(struct i2c_client *client)
{
    struct my_sensor *s = devm_kzalloc(&client->dev, sizeof(*s), GFP_KERNEL);
    s->xclk  = devm_clk_get(&client->dev, "xclk");                       // 传感器时钟，见 GPIO/平台驱动的时钟
    s->reset = devm_gpiod_get_optional(&client->dev, "reset", GPIOD_OUT_HIGH);   // 复位线，见 GPIO
    s->supplies = ...;                                                    // regulator：avdd dvdd iovdd 上电顺序
    s->regmap = devm_regmap_init_i2c(client, &regmap_cfg);

    v4l2_i2c_subdev_init(&s->sd, client, &my_sd_ops);
    v4l2_ctrl_handler_init(&s->ctrls, 4);
    v4l2_ctrl_new_std(&s->ctrls, &my_ctrl_ops, V4L2_CID_EXPOSURE, 4, 65535, 1, 1000);
    v4l2_ctrl_new_std(&s->ctrls, &my_ctrl_ops, V4L2_CID_ANALOGUE_GAIN, 0, 255, 1, 16);
    s->sd.ctrl_handler = &s->ctrls;

    s->pad.flags = MEDIA_PAD_FL_SOURCE;
    s->sd.entity.function = MEDIA_ENT_F_CAM_SENSOR;
    media_entity_pads_init(&s->sd.entity, 1, &s->pad);
    return v4l2_async_register_subdev_sensor(&s->sd);          // 异步注册：等待接收器驱动 bound
}
```

| 步骤         | 要点                                                                                                                                                    |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 上电时序       | 按芯片手册：regulator → 时钟 → 释放复位；用 `pm_runtime` 管理，见 [电源管理](0448_Driver_Hardware_PowerManagement.md)                                                       |
| 设备树        | 传感器节点含 `reg`、`clocks`、`reset-gpios`、`port { endpoint { remote-endpoint = <&csi_in>; data-lanes = <1 2>; } }`，见 [设备树](0439_Driver_Model_DeviceTree.md) |
| 格式         | 声明支持的媒体总线码（如 `MEDIA_BUS_FMT_SRGGB10_1X10`）与分辨率                                                                                                        |
| 控制         | 曝光、增益、垂直/水平翻转、测试图案，通过 I2C 写寄存器                                                                                                                        |
| `s_stream` | 写寄存器序列启动/停止输出，打开流时再上电                                                                                                                                 |
| 异步注册       | `v4l2_async_*`：子设备与接收器驱动谁先加载都可以，匹配后自动绑定                                                                                                               |

设备树里的 `endpoint`/`data-lanes`/`remote-endpoint` 描述 CSI
连接关系：传感器端与接收器端互相指向，驱动通过
`v4l2_fwnode_endpoint_parse()` 读取。

## libcamera 与用户态

对 MIPI 相机，**应用不直接用 `/dev/videoN`**，而是通过 **libcamera**（含 IPA
模块做自动曝光/白平衡/对焦）：

``` bash
sudo apt install libcamera-tools
cam --list                          # 列出相机
cam -c1 --capture=10 --file         # 采集
```

PipeWire/GStreamer 的 `libcamerasrc`、浏览器的摄像头都经它；Intel 笔记本的 IPU6 相机依赖 ISP
与 `ipu6-camera-hal`，见 [ISP 驱动](0452_Driver_Media_ISP.md)。

## 常见问题

1.  **没有 `/dev/video0` / `media-ctl` 拓扑缺实体**：传感器 probe 失败（I2C
    地址/上电/时钟）；`dmesg | grep -iE 'imx|ov|csi|v4l2'`，见
    [dmesg](0277_Tools_OS_dmesg.md)。
2.  **I2C 能看到芯片 ID 但无图像**：CSI lane 数/频率与设备树不一致；`link-frequencies`
    错；链路格式不匹配。
3.  **采集时 `select timeout`**：传感器未开始输出（`s_stream` 失败），或 DMA/中断未触发，见
    [中断处理](0441_Driver_Hardware_IRQ.md)。
4.  **图像全黑/全绿**：RAW 数据未经 ISP；曝光/增益太小；黑电平；先用 test pattern。
5.  **多相机同时工作带宽不足**：CSI lane 与 DMA 带宽共享；降分辨率或帧率。
6.  **笔记本摄像头在 Linux 下不工作**：很多新 Intel 机型用 IPU6/IPU7，需要内核 6.x + 固件 + 用户态
    HAL，见 [固件加载](0449_Driver_Hardware_Firmware.md)。

## 相关文章

  - [V4L2 框架](0450_Driver_Media_V4L2.md)
  - [ISP 驱动](0452_Driver_Media_ISP.md)
  - [I2C](0443_Driver_Hardware_I2C.md)
  - [设备树](0439_Driver_Model_DeviceTree.md)
