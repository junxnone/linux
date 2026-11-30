-----

| Title     | Driver Media ISP                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:24Z`                               |
| Updated @ | `2026-11-30T03:27:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/452) |

-----

# ISP 驱动

传感器输出的是 **RAW Bayer
数据**：每个像素只有红/绿/蓝其中一个颜色分量，亮度线性、带噪声、有缺陷像素。要得到能看的图像，需要经过
**ISP（Image Signal Processor，图像信号处理器）**——一条由多个固定功能模块组成的硬件流水线——转换成
YUV/RGB。ISP 通常集成在 SoC（Intel IPU、高通 Spectra、瑞芯微 RkISP、树莓派 PiSP）里，驱动通过
V4L2 把它暴露出来，**参数计算（3A 算法）则由用户态完成**。传感器与拓扑见 [V4L2
相机驱动](0451_Driver_Media_Camera.md)，框架见 [V4L2
框架](0450_Driver_Media_V4L2.md)。

## ISP 流水线

``` mermaid
flowchart LR
    A["RAW Bayer 传感器"] --> B["黑电平校正 BLC"]
    B --> C["坏点校正 DPC"]
    C --> D["镜头阴影校正 LSC"]
    D --> E["降噪 去马赛克 Demosaic"]
    E --> F["白平衡 AWB 与 色彩矩阵 CCM"]
    F --> G["Gamma 色调映射 HDR"]
    G --> H["颜色空间转换 RGB 到 YUV"]
    H --> I["缩放 裁剪 锐化"]
    I --> J["YUV NV12 输出 到编码或显示"]
    E -.->|"统计数据 直方图 AF 窗口"| K["用户态 3A 算法"]
    K -.->|"参数 曝光 增益 白平衡 增益"| B
    K -.->|"曝光增益"| L["传感器"]
```

图中：

  - 实线是**像素数据流**：每个模块对图像做一种校正（黑电平、坏点、镜头暗角、降噪、去马赛克、白平衡、色彩校正、Gamma、色彩转换、缩放锐化）。
  - 虚线是**控制闭环**：ISP 产生**统计数据**（亮度直方图、白平衡区域平均、对焦清晰度）→ 用户态 **3A 算法**（AE
    自动曝光、AWB 自动白平衡、AF 自动对焦）计算 → 把**参数**写回 ISP 与传感器曝光/增益。
  - 3A 与调参（tuning）是厂商核心知识产权，所以 ISP 驱动往往**把硬件寄存器参数交给用户态 IPA 模块**，内核只负责收发。

## 内核接口：V4L2 Meta 与 Media

| 接口                                         | 作用                                                                           |
| ------------------------------------------ | ---------------------------------------------------------------------------- |
| `/dev/videoN` capture（输入输出）                | RAW 输入（M2M ISP）与处理后图像输出（NV12/YUYV）                                           |
| **params 节点**（`V4L2_BUF_TYPE_META_OUTPUT`） | 用户态把 ISP 配置参数（结构体）**作为缓冲**提交给内核，每帧可不同                                        |
| **stats 节点**（`V4L2_BUF_TYPE_META_CAPTURE`） | 内核把每帧统计数据返回用户态                                                               |
| Media Controller                           | 描述 sensor → csi → isp → video 的拓扑，见 [V4L2 相机驱动](0451_Driver_Media_Camera.md) |
| `v4l2-isp` 框架（新）                           | 参数/统计缓冲的通用打包格式                                                               |
| Request API                                | 把"配置 + 缓冲"绑成原子请求，保证参数与帧严格对应（用于编解码、ISP）                                       |

``` bash
media-ctl -p -d /dev/media0 | grep -iE 'isp|stats|params|video'
v4l2-ctl -d /dev/video2 --all                 # params / stats 元数据节点
v4l2-ctl --list-devices
```

**两类 ISP 架构**：

| 类型           | 说明                             | 例子                         |
| ------------ | ------------------------------ | -------------------------- |
| **在线 / 流式**  | 传感器 → ISP → DMA 直通，不经内存，低延迟低功耗 | Rockchip RkISP1、Intel IPU6 |
| **离线 / M2M** | ISP 从内存读 RAW、写回处理结果，可重复处理/拼接多帧 | Raspberry Pi（PiSP 前端+后端）   |

表中在线 ISP 帧率实时、功耗低，但参数需要提前预测（用上一帧统计）；离线 ISP 灵活，可对同一帧多次处理。

## 软 ISP 与 GPU ISP

没有硬件 ISP 时（如 USB 摄像头输出已处理好；或简单 MIPI 相机无 ISP）：

  - **libcamera Software ISP（SoftISP）**：用 CPU（+
    SIMD）完成去马赛克、白平衡、Gamma，适合低分辨率应用；
  - **GPU ISP**：用 OpenGL/Vulkan/OpenCL 着色器实现，适合桌面平台，见 [Intel
    GPU](0456_Driver_GPU_Intel.md)；
  - Intel IPU6 在 Linux 上的路径：`intel-ipu6` 内核驱动（V4L2 media）+
    `ipu6-camera-hal`/`libcamera` + 厂商 IPA，**必须固件**，见
    [固件加载](0449_Driver_Hardware_Firmware.md)。

## 调试与调参

``` bash
# 抓取 RAW 帧并检查
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap --stream-count=1 --stream-to=raw.bin
# 将 raw.bin 用 rawpy / dcraw / ImageMagick 转换检查；比较 ISP 输出与 RAW

# libcamera：保存 DNG
cam -c1 --capture=1 --file=frame#.dng            # 或 libcamera-still --raw
# 日志
LIBCAMERA_LOG_LEVELS=*:DEBUG cam -c1 --capture=1
dmesg -T | grep -iE 'isp|ipu|rkisp|cio2|csi'     # 见 dmesg 文章
```

调参的核心步骤：**黑电平 → 镜头阴影 → 白平衡增益与 CCM（用色卡）→ Gamma/色调曲线 →
降噪与锐化平衡**；室内不同色温需要多组
CCM，在运行时按估计的色温插值。

## 与其他子系统的协作

  - **DMA-BUF**：ISP 输出缓冲可零拷贝传给 GPU（显示）、编码器（V4L2 M2M）、神经网络加速器，见
    [DMA](0442_Driver_Hardware_DMA.md)、[DRM 与
    KMS](0453_Driver_Media_DRM.md)、[计算加速器框架](0458_Driver_GPU_Accel.md)。
  - **电源管理**：相机不用时要关闭 ISP 与传感器（运行时 PM），见
    [电源管理](0448_Driver_Hardware_PowerManagement.md)。
  - **中断**：每帧完成/统计就绪时发中断，驱动在线程里处理，见 [中断处理](0441_Driver_Hardware_IRQ.md)。

## 常见问题

1.  **预览偏色/过暗**：缺 ISP 调参文件（tuning）或 3A 未运行；检查 libcamera `ipa` 日志。
2.  **帧率低于预期**：曝光时间太长（低光自动延长）；ISP 带宽/DDR 带宽；降低分辨率。
3.  **有 RAW 流但无处理后的流**：ISP 驱动未加载/固件缺失；`media-ctl -p` 看拓扑是否完整。
4.  **统计数据延迟一帧导致曝光震荡**：3A 的收敛速度与滤波参数。
5.  **"内核驱动开源但调参闭源"**：这是业界常态；Intel IPU6 的 HAL、高通 Camx 均是闭源用户态。
6.  **想自己写 ISP 驱动**：从
    `rkisp1`（`drivers/media/platform/rockchip/rkisp1/`）或 `vsp1`
    的参考实现看起。

## 相关文章

  - [V4L2 框架](0450_Driver_Media_V4L2.md)
  - [V4L2 相机驱动](0451_Driver_Media_Camera.md)
  - [DRM 与 KMS](0453_Driver_Media_DRM.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
