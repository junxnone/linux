-----

| Title     | Linux Driver V4L2M2M                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:30:05Z`                               |
| Updated @ | `2026-12-07T03:48:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/844) |

-----

# V4L2 M2M 编解码

**V4L2 M2M（memory-to-memory）** 设备是**硬件编解码/变换引擎**的统一接口：用户态把数据放进 **OUTPUT
队列**（输入），设备处理后从 **CAPTURE
队列**（输出）取出结果。用于**视频解码（H.264/H.265/VP9/AV1）、编码、缩放/转换（颜色空间）、JPEG、去噪**。基础框架见
[V4L2 框架](0450_Driver_Media_V4L2.md)。

## 队列模型

``` mermaid
flowchart LR
    A["应用 H264 码流"] -->|VIDIOC_QBUF OUTPUT 队列 输入 压缩数据| B["M2M 设备 硬件解码器"]
    B -->|CAPTURE 队列 输出 NV12 YUV 帧| C["应用 或 显示 GPU 通过 DMA-BUF"]
    D["v4l2_m2m 框架 job 调度 一次取一个输入 一个输出缓冲配对"] --> B
```

图中：**命名以设备为视角反直觉**：OUTPUT = 送给设备的**输入**，CAPTURE = 设备产生的**输出**；框架按
job（一对输入/输出缓冲）调度硬件。

## 两类解码器接口

| 类型                 | 说明                                                                                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **有状态（stateful）**  | 硬件/固件**解析码流**，应用只喂码流（Qualcomm Venus、Samsung MFC、Amlogic）；使用 `V4L2_PIX_FMT_H264`；需处理**分辨率变更、`V4L2_EVENT_SOURCE_CHANGE`、drain、`V4L2_DEC_CMD_STOP`**                        |
| **无状态（stateless）** | 硬件只做解码核心，**应用/库解析码流头**，把\*\*参数（SPS/PPS/slice）以控制项（request API）\*\*交给内核（Rockchip VPU、Hantro、Cedrus、MediaTek）；格式 `V4L2_PIX_FMT_H264_SLICE`；用 **Media Request API** 绑定控制与缓冲 |

## 用户态使用

``` bash
v4l2-ctl --list-devices ; v4l2-ctl -d /dev/video0 --all
v4l2-ctl -d /dev/video0 --list-formats-out ; v4l2-ctl -d /dev/video0 --list-formats       # 输入/输出格式
ffmpeg -hide_banner -decoders | grep -i v4l2 ; ffmpeg -c:v h264_v4l2m2m -i in.mp4 -f null -    # 硬件解码
ffmpeg -i in.mp4 -c:v h264_v4l2m2m -b:v 4M out.mp4                                               # 硬件编码
gst-launch-1.0 filesrc location=a.mp4 ! qtdemux ! h264parse ! v4l2h264dec ! videoconvert ! autovideosink    # GStreamer
v4l2-compliance -d /dev/video0                                                                     # 一致性测试（驱动开发）
```

## 应用层调用序列（有状态解码）

1.  `S_FMT(OUTPUT, H264)`；`REQBUFS(OUTPUT)`；`QBUF`
    码流；`STREAMON(OUTPUT)`。
2.  等待 `V4L2_EVENT_SOURCE_CHANGE` → `G_FMT(CAPTURE)` 获得分辨率/像素格式 →
    `REQBUFS(CAPTURE)`（常用 `V4L2_MEMORY_DMABUF`/`MMAP`），`QBUF` 全部 →
    `STREAMON(CAPTURE)`。
3.  循环：`DQBUF(CAPTURE)` 取帧 → 用完 `QBUF` 回收；`QBUF(OUTPUT)` 更多码流。
4.  结束：`DECODER_CMD(STOP)` 排空，`STREAMOFF`。

输出帧用 **DMA-BUF** 直接送显示/GPU，**零拷贝**，见 [DMA-BUF
与零拷贝](0843_Linux_Driver_DMABUF.md)。

## 驱动框架

``` c
static const struct v4l2_m2m_ops m2m_ops = { .device_run = my_device_run, .job_ready = my_job_ready, .job_abort = my_job_abort };
dev->m2m_dev = v4l2_m2m_init(&m2m_ops);
// open 时：ctx->fh.m2m_ctx = v4l2_m2m_ctx_init(dev->m2m_dev, ctx, queue_init);
// queue_init 中初始化 OUTPUT/CAPTURE 两个 vb2_queue（videobuf2：.ops .mem_ops=&vb2_dma_contig_memops）
static void my_device_run(void *priv) {
    struct vb2_v4l2_buffer *src = v4l2_m2m_next_src_buf(ctx->fh.m2m_ctx), *dst = v4l2_m2m_next_dst_buf(ctx->fh.m2m_ctx);
    /* 编程硬件：输入地址 vb2_dma_contig_plane_dma_addr(&src->vb2_buf, 0)，输出地址 dst，启动 */
}
// 硬件完成中断：
v4l2_m2m_buf_done(src, VB2_BUF_STATE_DONE); v4l2_m2m_buf_done(dst, VB2_BUF_STATE_DONE); v4l2_m2m_job_finish(dev->m2m_dev, ctx->fh.m2m_ctx);
```

`videobuf2` 管理缓冲分配（`vb2_dma_contig` 连续/CMA、`vb2_dma_sg`
scatter-gather、`vb2_vmalloc`）；固件加载见
[固件加载](0449_Driver_Hardware_Firmware.md)；电源/时钟见 [runtime PM
内核实现](0798_Linux_Kernel_RuntimePM.md)、[clk
子系统](0818_Linux_Driver_Clk.md)。

## 常见问题

| 现象          | 原因                                                                           |
| ----------- | ---------------------------------------------------------------------------- |
| 解码卡住        | 没处理 `SOURCE_CHANGE`、CAPTURE 缓冲没有提前 queue、排空逻辑                                |
| 花屏/绿屏       | 像素格式/步长（stride）/对齐不一致；无状态解码参数错误                                              |
| 编码码率不对      | 控制项（`V4L2_CID_MPEG_VIDEO_BITRATE`、`HEADER_MODE`、GOP）                         |
| 性能低         | 缓冲数量不足（流水线空转）、CPU 拷贝帧，用 DMA-BUF                                              |
| `EBUSY`/多实例 | 硬件只支持有限并发上下文，M2M job 排队                                                      |
| 版本差异        | 无状态接口较新（≥5.x 稳定，Request API）；用户态库 `libva-v4l2-request`、FFmpeg `v4l2-request` |

相机/ISP 链路见 [V4L2 相机驱动](0451_Driver_Media_Camera.md)、[ISP
驱动](0452_Driver_Media_ISP.md)，管线拓扑见 [Media
Controller](0845_Linux_Driver_MediaController.md)。

## Reference

  - [内核文档 V4L2
    codec](https://docs.kernel.org/userspace-api/media/v4l/dev-decoder.html)
  - [v4l-utils](https://git.linuxtv.org/v4l-utils.git)
