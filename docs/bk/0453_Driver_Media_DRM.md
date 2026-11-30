-----

| Title     | Driver Media DRM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:29Z`                               |
| Updated @ | `2026-11-30T03:27:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/453) |

-----

# DRM 与 KMS

**DRM（Direct Rendering Manager，直接渲染管理器）**是 Linux 图形的内核子系统，负责**GPU
访问**（命令提交、显存管理）；**KMS（Kernel Mode
Setting，内核模式设置）**是其中管理**显示输出**（分辨率、刷新率、多显示器、翻页）的部分。Wayland、X.org、Mesa、Weston、`kmscube`
都建立在 `/dev/dri/*` 上。Intel 驱动见 [Intel
GPU](0456_Driver_GPU_Intel.md)；桌面协议关系见 [X11 与
Wayland](0285_Desktop_DisplayServer.md)。

## 架构

``` mermaid
flowchart TD
    A["应用 Wayland 客户端 浏览器 游戏"] --> B["Mesa 用户态 OpenGL Vulkan 驱动"]
    B -->|"ioctl 提交命令缓冲 管理 GEM 对象"| C["DRM 内核 dev dri renderD128"]
    D["合成器 Weston Mutter KWin"] -->|"atomic ioctl 配置显示"| E["KMS dev dri card0"]
    C --> F["GPU 硬件"]
    E --> G["显示控制器 CRTC 平面 编码器 连接器"]
    G --> H["显示器 HDMI DP eDP"]
    C -.->|"DMA-BUF 共享缓冲"| D
```

图中：

  - **渲染节点 `/dev/dri/renderD128`**：无特权的 GPU 计算/渲染访问（普通应用，可经 Mesa
    使用）；**主节点 `/dev/dri/card0`**：含
    KMS，用于显示控制，通常只有合成器/显示服务器（需
    DRM master）使用。
  - 应用在用户态用 **Mesa** 构建命令缓冲，通过 **ioctl** 提交给 DRM；渲染结果存放在 **GEM 缓冲**中，以
    **DMA-BUF** 的形式共享给合成器，见
    [DMA](0442_Driver_Hardware_DMA.md)、[ioctl](0431_Driver_Char_ioctl.md)。
  - 合成器通过 KMS **配置显示管线**，把合成后的帧缓冲送显示器。

## KMS 显示管线对象

| 对象                  | 作用                                                  |
| ------------------- | --------------------------------------------------- |
| **Framebuffer（FB）** | 一块要显示的像素缓冲（包装 GEM 对象，指定格式/大小/stride）                |
| **Plane（平面）**       | 硬件图层：primary（主）、cursor（光标）、overlay（叠加，如视频），可独立缩放/混合 |
| **CRTC**            | 显示控制器：生成时序（分辨率、刷新率），把平面混合成输出                        |
| **Encoder**         | 把像素流编码为信号（TMDS、DP）                                  |
| **Connector**       | 物理接口（HDMI-A-1、DP-1、eDP-1），含 EDID、连接状态、支持的模式         |

``` mermaid
flowchart LR
    P1["Primary plane FB"] --> C["CRTC 时序 混合"]
    P2["Overlay plane 视频"] --> C
    P3["Cursor plane"] --> C
    C --> E["Encoder"]
    E --> K["Connector HDMI-A-1"]
    K --> M["显示器"]
```

图中：每个 CRTC 绑定多个 plane，混合后经 encoder 编码输出到一个 connector；**使用 overlay
平面**可让视频帧直接送显示控制器而不经 GPU 合成，**省电**（硬件叠加）。

## 原子模式设置（Atomic KMS）

现代 KMS 使用 **atomic**
接口：把所有改变（模式、FB、平面位置、属性）作为一个**原子提交**，要么整体生效，要么整体失败（`TEST_ONLY`
先校验）；支持 `page flip`（垂直同步时翻页，防撕裂）。

``` bash
ls -l /dev/dri/                                   # card0 renderD128 by-path/
modetest -M i915                                  # libdrm-tests：列出 connector encoder crtc plane 与模式
modetest -M i915 -s 33@31:1920x1080               # 设置模式（会接管显示）
drm_info                                          # 更友好的拓扑信息
cat /sys/class/drm/card0-HDMI-A-1/status          # connected | disconnected
cat /sys/class/drm/card0-eDP-1/modes | head       # 支持的显示模式
sudo cat /sys/kernel/debug/dri/0/state            # 当前原子状态（平面、CRTC、FB）
xrandr --listproviders ; wayland-info | head      # 见 X11 与 Wayland
kmscube                                           # 不借助合成器直接测试 GBM/EGL/KMS
```

`edid-decode /sys/class/drm/card0-DP-1/edid` 可解码 EDID（显示器的能力、型号、色域）。

## GEM、DMA-BUF 与 PRIME

| 概念                                  | 说明                                                          |
| ----------------------------------- | ----------------------------------------------------------- |
| **GEM**（Graphics Execution Manager） | 内核内的显存/系统内存对象管理，用 handle 引用，支持 mmap 到用户态                    |
| **TTM**                             | 更复杂的显存管理（独显：VRAM 与系统内存之间迁移）                                 |
| **DMA-BUF / PRIME**                 | 跨设备共享 GEM 对象，导出为文件描述符（fd）传给别的驱动（如 iGPU 渲染、dGPU 显示；相机帧给 GPU） |
| **fences（`dma_fence`）**             | 同步原语：GPU 渲染完成前显示不能读该缓冲（隐式/显式同步）                             |

这使得**零拷贝**流水线成为可能：摄像头/解码器 → DMA-BUF → GPU 合成 → 显示，见 [V4L2
框架](0450_Driver_Media_V4L2.md)。

## 写一个简单的 DRM 驱动

小型显示（SPI 屏、简单 framebuffer）使用 DRM helper，最简单的是**simple-display-pipe**：

``` c
static const struct drm_simple_display_pipe_funcs my_pipe_funcs = {
    .enable  = my_enable,        // 启动显示
    .disable = my_disable,
    .update  = my_update,        // 把 FB 内容推送给显示面板（SPI 传输等）
};
drm_simple_display_pipe_init(drm, &priv->pipe, &my_pipe_funcs, formats, nformats, NULL, connector);
drm_mode_config_reset(drm);
drm_dev_register(drm, 0);
drm_fbdev_generic_setup(drm, 0);              // 提供 /dev/fb0 兼容的 fbdev 仿真与 fbcon
```

大量小屏幕驱动（`drivers/gpu/drm/tiny/`、`panel/`）是参考样例；面板的**时序/供电/背光**在设备树描述，见
[设备树](0439_Driver_Model_DeviceTree.md)、[SPI](0444_Driver_Hardware_SPI.md)。

## 与 fbdev、Wayland 的关系

| 层           | 说明                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------- |
| **fbdev**   | 旧的帧缓冲接口（`/dev/fb0`），只管显示、无 GPU；已被 DRM 取代，DRM 提供**fbdev 仿真**以兼容控制台，见 [framebuffer](0455_Driver_Media_Framebuffer.md) |
| **X.org**   | 通过 DDX 驱动/`modesetting` 使用 DRM/KMS                                                                                  |
| **Wayland** | 合成器直接成为 DRM master，客户端通过 `wl_buffer` 传 DMA-BUF，见 [X11 与 Wayland](0285_Desktop_DisplayServer.md)                     |
| **Mesa**    | 实现 OpenGL/Vulkan，生成 GPU 命令，通过 DRM 提交                                                                                |

## 调试

``` bash
dmesg -T | grep -iE 'drm|i915|amdgpu|nouveau|\[drm\]'       # 见 dmesg 文章
echo 0x1e | sudo tee /sys/module/drm/parameters/debug       # 开启 DRM 调试日志（内核参数 drm.debug=0x1e）
sudo cat /sys/kernel/debug/dri/0/i915_display_info          # i915 显示详情
sudo cat /sys/kernel/debug/dri/0/clients                    # 谁打开了 DRM 设备（含 master）
sudo intel_gpu_top                                          # Intel GPU 利用率
```

## 常见问题

1.  **黑屏/只有 fbcon**：KMS 驱动未加载（缺固件、冲突的 nomodeset），见
    [固件加载](0449_Driver_Hardware_Firmware.md)、[内核启动参数](0356_Linux_Kernel_Cmdline.md)（`nomodeset`
    会禁用 KMS）。
2.  **外接显示器没信号**：EDID 读取失败、线缆、DP MST/带宽不足，`cat status`，`dmesg`。
3.  **屏幕撕裂**：合成器没使用 page flip/vsync，或使用旧式 X.org 无合成。
4.  **多 GPU（Optimus）切换**：PRIME offload（`DRI_PRIME=1`），见 [Intel
    GPU](0456_Driver_GPU_Intel.md)。
5.  **`Permission denied` /dev/dri/renderD128**：用户需在 `render` 组中，见 [用户组与
    id](0205_Linux_Group.md)。
6.  **VRR/HDR 支持**：依赖 KMS 属性（`VRR_ENABLED`、`HDR_OUTPUT_METADATA`）与合成器。

## 相关文章

  - [Intel GPU i915 与 xe](0456_Driver_GPU_Intel.md)
  - [framebuffer](0455_Driver_Media_Framebuffer.md)
  - [X11 与 Wayland](0285_Desktop_DisplayServer.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
