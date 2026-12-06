-----

| Title     | Linux Driver MediaController                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:30:12Z`                               |
| Updated @ | `2026-12-06T04:30:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/845) |

-----

# Media Controller

复杂摄像头/ISP 硬件由**多个子模块串联**（传感器 → MIPI CSI-2 接收 → ISP → 缩放 → 输出 DMA），**一个
`/dev/videoX` 无法表达拓扑与每个模块的参数**。**Media Controller
框架**把整条链路抽象为**实体（entity）、焊盘（pad）、链路（link）**的**有向图**，并提供
`/dev/mediaX` 让用户态**查看与配置管线**。基础见 [V4L2 框架](0450_Driver_Media_V4L2.md)。

## 概念

``` mermaid
flowchart LR
    S["imx219 传感器 subdev 实体 pad0 source"] -->|link| C["csi2 接收 subdev sink source"]
    C -->|link| I["isp subdev sink0 source0"]
    I -->|link| V["video-capture 视频节点 /dev/video0 实体"]
    I -->|link metadata| M["stats 统计节点 /dev/video1"]
```

图中：**实体**可以是传感器、桥、ISP 阶段、DMA 通道；每个有若干**pad**（sink 输入/source 输出）；**link**
连接 pad，可设为 enabled/disabled/immutable。用户态**使能链路并为各 pad
设置格式/分辨率**，格式需**沿链路协商一致**。

| 对象                 | 设备节点               | 说明                                                         |
| ------------------ | ------------------ | ---------------------------------------------------------- |
| Media device       | `/dev/media0`      | 拓扑与链路管理（`MEDIA_IOC_G_TOPOLOGY`、`MEDIA_IOC_SETUP_LINK`）     |
| **V4L2 视频节点**      | `/dev/video*`      | 缓冲 I/O（`QBUF/DQBUF`），一个实体                                  |
| **V4L2 subdev 节点** | `/dev/v4l-subdev*` | 子设备**控制与格式配置**（不是缓冲 I/O）：`VIDIOC_SUBDEV_S_FMT`、裁剪、`S_CTRL` |

## 命令行操作

``` bash
sudo apt install v4l-utils
media-ctl -p -d /dev/media0                           # 打印拓扑：实体、pad、link、当前格式
media-ctl -d /dev/media0 --print-dot | dot -Tpng -o topo.png     # 画拓扑图（graphviz）
media-ctl -d /dev/media0 -l "'imx219 1-0010':0 -> 'csi2':0 [1]"                  # 使能链路
media-ctl -d /dev/media0 -V "'imx219 1-0010':0 [fmt:SRGGB10_1X10/1920x1080]"      # 设置传感器输出格式
media-ctl -d /dev/media0 -V "'csi2':0 [fmt:SRGGB10_1X10/1920x1080]"
v4l2-ctl -d /dev/v4l-subdev2 --list-subdev-mbus-codes ; v4l2-ctl -d /dev/v4l-subdev2 --set-ctrl exposure=1000
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=RGGB --stream-mmap --stream-count=5
```

格式用 **mbus code**（`SRGGB10_1X10` 总线格式）与 **pixelformat**（内存像素格式，如
`RG10`）两套命名，区别：**总线上的比特排布** vs **缓冲里的存储格式**。

## 驱动

``` c
// 子设备注册（传感器）
v4l2_i2c_subdev_init(&sensor->sd, client, &my_subdev_ops);
sensor->sd.flags |= V4L2_SUBDEV_FL_HAS_DEVNODE;          // 创建 /dev/v4l-subdev*
sensor->pad.flags = MEDIA_PAD_FL_SOURCE;
media_entity_pads_init(&sensor->sd.entity, 1, &sensor->pad);
v4l2_async_register_subdev_sensor(&sensor->sd);          // 异步注册，等待桥驱动绑定

// 桥驱动（拥有 media_device 与 v4l2_device）
media_device_init(&mdev); v4l2_device_register(dev, &v4l2_dev);
v4l2_async_nf_init(&notifier, &v4l2_dev);                // 通过设备树 endpoint 描述等待传感器 subdev
media_create_pad_link(&sensor->entity, 0, &csi->entity, 0, MEDIA_LNK_FL_ENABLED | MEDIA_LNK_FL_IMMUTABLE);
media_device_register(&mdev);
```

拓扑来自设备树的 **port/endpoint 图（OF graph）**：

``` dts
sensor@10 { compatible = "sony,imx219"; port { imx219_out: endpoint { remote-endpoint = <&csi_in>; data-lanes = <1 2>; link-frequencies = /bits/ 64 <456000000>; }; }; };
csi2 { ports { port@0 { csi_in: endpoint { remote-endpoint = <&imx219_out>; data-lanes = <1 2>; }; }; }; };
```

设备树见 [设备树](0439_Driver_Model_DeviceTree.md)；**异步 subdev**机制与 [延迟探测
EPROBE\_DEFER](0823_Linux_Driver_EprobeDefer.md) 思路一致：各模块 probe 顺序不定，由
notifier 等到全部到齐再组装管线。

## 与用户态框架

| 框架                 | 说明                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **libcamera**      | 现代相机栈：通过 Media Controller 发现管线、配置、IPA（图像处理算法，3A）；Raspberry Pi、Intel IPU6、Rockchip；GStreamer `libcamerasrc`、PipeWire |
| 传统 `v4l2` 应用       | 简单 UVC 相机直接 `/dev/video0` 即可；复杂 SoC 相机需要先 `media-ctl` 配置                                                            |
| Android Camera HAL | 厂商 HAL 使用                                                                                                           |

排错：`media-ctl -p` 看链路是否 enabled、各 pad 格式是否一致（不一致 → `STREAMON` 报
`EPIPE`/`Broken pipe`）；`dmesg` 看 CSI
错误（`ECC`/`CRC`/`lane`）；`v4l2-compliance -m /dev/media0`。相关见
[V4L2 相机驱动](0451_Driver_Media_Camera.md)、[ISP
驱动](0452_Driver_Media_ISP.md)、[V4L2 M2M
编解码](0844_Linux_Driver_V4L2M2M.md)。

## Reference

  - [内核文档 Media
    Controller](https://docs.kernel.org/userspace-api/media/mediactl/media-controller.html)
  - [libcamera](https://libcamera.org/)
