-----

| Title     | Driver Media V4L2                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:22:14Z`                               |
| Updated @ | `2026-11-30T03:22:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/450) |

-----

# V4L2 框架

**V4L2（Video for Linux 2）**是 Linux 处理**视频采集与编解码设备**的内核子系统与用户态 API：USB
摄像头（UVC）、笔记本摄像头、MIPI CSI 相机、TV 卡、视频编解码器、HDMI 采集卡都通过它暴露为
`/dev/videoN`。它是 GStreamer、FFmpeg、OpenCV、浏览器摄像头调用的基础。相机驱动实例见 [V4L2
相机驱动](0451_Driver_Media_Camera.md)，图像处理流水线见 [ISP
驱动](0452_Driver_Media_ISP.md)。

## 设备节点与类型

| 节点                        | 用途                                       |
| ------------------------- | ---------------------------------------- |
| `/dev/videoN`             | 视频采集/输出/编解码（M2M）设备                       |
| `/dev/v4l-subdevN`        | **子设备**（传感器、ISP 模块）的细粒度控制                |
| `/dev/mediaN`             | **Media Controller**：描述复杂设备的拓扑（实体、端口、链接） |
| `/dev/vbiN`、`/dev/radioN` | VBI 数据、广播收音机                             |

设备类型：采集（capture）、输出（output，如视频叠加）、**M2M（memory-to-memory，编解码/缩放器：输入缓冲经硬件处理后输出缓冲）**、元数据（统计信息）。

## 工作流程

``` mermaid
sequenceDiagram
    participant App as 应用
    participant K as V4L2 驱动
    App->>K: open dev video0
    App->>K: VIDIOC_QUERYCAP 查询能力
    App->>K: VIDIOC_S_FMT 设置格式 分辨率 像素格式
    App->>K: VIDIOC_REQBUFS 申请 N 个缓冲 MMAP 或 DMABUF
    App->>K: mmap 缓冲 并 VIDIOC_QBUF 入队
    App->>K: VIDIOC_STREAMON 启动
    K-->>App: 帧采集完成 poll 可读
    App->>K: VIDIOC_DQBUF 取出已填充缓冲
    App->>K: 处理数据 然后 QBUF 重新入队
    App->>K: VIDIOC_STREAMOFF 停止
```

图中：

  - 流程核心是**缓冲队列**：应用申请若干缓冲并**入队（QBUF）**，驱动/硬件把帧填入后应用\*\*出队（DQBUF）\*\*处理，再入队形成环路——零拷贝的
    mmap/DMABUF 方式避免复制整帧，见 [mmap
    驱动](0434_Driver_Char_mmap.md)、[DMA](0442_Driver_Hardware_DMA.md)。
  - 使用 **`poll`/`select`/`epoll`** 等待帧就绪，见 [poll 与
    select](0433_Driver_Char_poll.md)。
  - 控制（曝光、增益、亮度）通过 `VIDIOC_S_CTRL`/`VIDIOC_S_EXT_CTRLS`，格式与分辨率用
    `S_FMT`，帧率用 `S_PARM`。

## 命令行工具 v4l2-ctl

``` bash
sudo apt install v4l-utils
v4l2-ctl --list-devices                          # 所有 video 设备
v4l2-ctl -d /dev/video0 --all                    # 全部信息
v4l2-ctl -d /dev/video0 --list-formats-ext       # 支持的像素格式/分辨率/帧率
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1280,height=720,pixelformat=MJPG
v4l2-ctl -d /dev/video0 --list-ctrls             # 控制项：brightness exposure_auto ...
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_absolute=200
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=100 --stream-to=/dev/null    # 测试采集帧率
media-ctl -p -d /dev/media0                      # 打印 media 拓扑
ffplay -f v4l2 -video_size 1280x720 -i /dev/video0
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! autovideosink
```

## 像素格式

| 格式                          | 类型            | 说明                                                    |
| --------------------------- | ------------- | ----------------------------------------------------- |
| `YUYV`（YUY2）                | 打包 YUV 4:2:2  | 许多 USB 摄像头的原始输出，带宽大                                   |
| `NV12`                      | 半平面 YUV 4:2:0 | 硬件编解码/显示常用；Y 平面 + 交错 UV 平面                            |
| `MJPG`                      | 压缩            | USB 摄像头高分辨率高帧率时用（需要解码）                                |
| `H264`/`HEVC`               | 压缩            | 相机内置编码器                                               |
| `SRGGB10`、`SBGGR12` 等 Bayer | RAW           | 传感器原始数据，需 ISP 处理，见 [ISP 驱动](0452_Driver_Media_ISP.md) |
| `RGB24`/`BGR3`              | 打包 RGB        | 简单显示                                                  |

表中 RAW Bayer 数据每个像素只有一种颜色分量，需要去马赛克、白平衡、降噪等 ISP 处理才得到可看的图像。

## 用户态最小示例

``` c
int fd = open("/dev/video0", O_RDWR);
struct v4l2_format fmt = { .type = V4L2_BUF_TYPE_VIDEO_CAPTURE };
fmt.fmt.pix.width = 640; fmt.fmt.pix.height = 480;
fmt.fmt.pix.pixelformat = V4L2_PIX_FMT_YUYV;
ioctl(fd, VIDIOC_S_FMT, &fmt);                                   // ioctl 接口见 ioctl 文章

struct v4l2_requestbuffers req = { .count = 4, .type = V4L2_BUF_TYPE_VIDEO_CAPTURE, .memory = V4L2_MEMORY_MMAP };
ioctl(fd, VIDIOC_REQBUFS, &req);
for (unsigned i = 0; i < req.count; i++) {
    struct v4l2_buffer b = { .type = req.type, .memory = V4L2_MEMORY_MMAP, .index = i };
    ioctl(fd, VIDIOC_QUERYBUF, &b);
    bufs[i] = mmap(NULL, b.length, PROT_READ | PROT_WRITE, MAP_SHARED, fd, b.m.offset);
    ioctl(fd, VIDIOC_QBUF, &b);
}
int type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
ioctl(fd, VIDIOC_STREAMON, &type);
struct v4l2_buffer b = { .type = type, .memory = V4L2_MEMORY_MMAP };
ioctl(fd, VIDIOC_DQBUF, &b);                                      // 阻塞到一帧到达
process(bufs[b.index], b.bytesused);
ioctl(fd, VIDIOC_QBUF, &b);
```

V4L2 的 API 完全基于 [ioctl](0431_Driver_Char_ioctl.md) 与
`mmap`，是学习其结构化设计（`_IOWR` 命令号、结构体 ABI）的良好样本。

## 内核驱动框架

``` mermaid
flowchart TD
    A["驱动 probe"] --> B["v4l2_device_register"]
    B --> C["video_device 注册 video_register_device 创建 dev videoN"]
    C --> D["vb2_queue videobuf2 管理缓冲分配 mmap dmabuf"]
    D --> E["ops buf_queue start_streaming stop_streaming"]
    E --> F["硬件 DMA 写帧 中断 vb2_buffer_done"]
    B --> G["v4l2_subdev 传感器 ISP 子设备 链接 media entity"]
```

图中：

  - **`video_device`** 对应 `/dev/videoN`，`v4l2_file_operations` 与
    `v4l2_ioctl_ops` 提供标准 ioctl 的回调。
  - \*\*videobuf2（vb2）\*\*是缓冲管理库，负责分配、mmap、dmabuf 导入导出、队列状态；驱动只需实现
    `queue_setup`、`buf_queue`、`start_streaming` 等回调；帧完成时在中断/线程里调用
    `vb2_buffer_done()`，见 [中断处理](0441_Driver_Hardware_IRQ.md)。
  - 复杂相机由多个**子设备**组成（传感器、MIPI CSI 接收器、ISP），通过 **Media Controller**
    拓扑链接，用户态用 `media-ctl` 配置，见 [V4L2
    相机驱动](0451_Driver_Media_Camera.md)。

## 常见问题

1.  **`VIDIOC_S_FMT` 成功但帧率低**：像素格式带宽大（YUYV 640x480 vs 1080p），USB 带宽限制，改用
    MJPG；`lsusb -t` 看 USB 速度，见 [USB 驱动](0447_Driver_Hardware_USB.md)。
2.  **`Device or resource busy`**：被其他程序占用；`lsof /dev/video0`，见
    [lsof](0252_Tools_Process_lsof.md)。
3.  **一个摄像头有多个 `/dev/video*`**：UVC 的元数据节点或 IR 摄像头；`v4l2-ctl
    --list-devices` 区分。
4.  **图像偏绿/发暗**：自动曝光/白平衡控制；RAW 流需要 ISP。
5.  **`Permission denied`**：用户需在 `video` 组中，见 [用户组与
    id](0205_Linux_Group.md)、[udev 规则](0438_Driver_Model_udev.md)。
6.  **GStreamer/ffmpeg 报格式不支持**：`--list-formats-ext` 对照。

## 相关文章

  - [V4L2 相机驱动](0451_Driver_Media_Camera.md)
  - [ISP 驱动](0452_Driver_Media_ISP.md)
  - [ioctl](0431_Driver_Char_ioctl.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
