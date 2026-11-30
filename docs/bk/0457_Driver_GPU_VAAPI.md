-----

| Title     | Driver GPU VAAPI                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:50Z`                               |
| Updated @ | `2026-11-30T03:27:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/457) |

-----

# Intel Media Driver 与 VA-API

视频的**硬件编解码**（H.264、HEVC、AV1、VP9）由 GPU 内的专用引擎完成，比 CPU 软件编码省电得多、速度快得多。在
Linux 上通过 **VA-API（Video Acceleration
API）**访问：应用（FFmpeg、GStreamer、Chrome、mpv、OBS）调用
`libva`，`libva` 加载**后端驱动**，后端经 [DRM 与 KMS](0453_Driver_Media_DRM.md)
的渲染节点操作 GPU。Intel 的后端是 **Intel Media Driver（`iHD`）**，旧平台还有
`i965`。GPU 基础见 [Intel GPU i915 与 xe](0456_Driver_GPU_Intel.md)。

## 软件栈

``` mermaid
flowchart TD
    A["FFmpeg GStreamer Chrome mpv OBS"] --> B["libva VA-API 前端"]
    B -->|"LIBVA_DRIVER_NAME"| C["后端驱动 iHD Intel Media Driver 或 i965 旧"]
    C --> D["Intel GmmLib 与 media 固件 HuC"]
    C -->|"dev dri renderD128 ioctl"| E["内核 i915 或 xe DRM 驱动"]
    E --> F["GPU 视频引擎 VCS 解码编码 VECS 增强"]
    A -.-> G["oneVPL 与 libvpl 可选另一接口"]
    G --> C
```

图中：

  - 应用只调用 **libva** 的统一 API；`libva` 根据显卡选择后端（Intel 新平台用
    `iHD`，`LIBVA_DRIVER_NAME=iHD` 可强制）。
  - 后端驱动和内核通过渲染节点提交视频任务；视频引擎（VCS）做解码/编码，VECS 做缩放、去隔行、色彩转换（VPP）。
  - 编码常需要 **HuC** 固件认证（低功耗编码 `VAEntrypointEncSliceLP`），见
    [固件加载](0449_Driver_Hardware_Firmware.md)。
  - **oneVPL / libvpl** 是 Intel 的另一视频 API，也通过相同的 Media Driver。

## 安装与检查

``` bash
sudo apt install intel-media-va-driver-non-free vainfo libva-drm2 intel-gpu-tools   # Ubuntu；iHD 非自由版含更多编码
# Fedora: sudo dnf install intel-media-driver libva-utils
ls -l /dev/dri/renderD128                    # 需要用户在 render 组，见用户组与 id
vainfo                                       # 列出支持的 profile 与 entrypoint
# vainfo: Driver version: Intel iHD driver for Intel(R) Gen Graphics - 24.1.0
# VAProfileH264Main       : VAEntrypointVLD       ← 解码
# VAProfileH264Main       : VAEntrypointEncSliceLP ← 低功耗编码
# VAProfileHEVCMain10     : VAEntrypointVLD
# VAProfileAV1Profile0    : VAEntrypointVLD
vainfo --display drm --device /dev/dri/renderD128
LIBVA_DRIVER_NAME=iHD vainfo
sudo intel_gpu_top                           # Video 引擎的利用率，验证确实走了硬件
```

| 术语                                    | 含义                                                   |
| ------------------------------------- | ---------------------------------------------------- |
| `VAProfile…`                          | 编码标准/配置（H264Main、HEVCMain10、VP9Profile2、AV1Profile0） |
| `VAEntrypointVLD`                     | **解码**（Variable Length Decoding）                     |
| `VAEntrypointEncSlice` / `EncSliceLP` | 编码 / 低功耗固定功能编码（更省电，质量略低）                             |
| `VAEntrypointVideoProc`               | 视频处理（缩放、去隔行、色彩转换，VPP）                                |

表中 `vainfo` 的输出是**能力清单**：没出现的 profile 不能硬件加速（例如旧 GPU 没有 AV1 解码）。

## 使用

``` bash
# FFmpeg 硬件解码（输出到 GPU 内存，零拷贝）
ffmpeg -hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi -i in.mp4 -f null -
# 硬件编码 H.264/HEVC
ffmpeg -vaapi_device /dev/dri/renderD128 -i in.mp4 -vf 'format=nv12,hwupload' -c:v h264_vaapi -b:v 5M out.mp4
ffmpeg -vaapi_device /dev/dri/renderD128 -i in.mp4 -vf 'format=nv12,hwupload' -c:v hevc_vaapi -qp 24 out.mkv
# 解码+缩放+编码（全程在 GPU，不经 CPU）
ffmpeg -hwaccel vaapi -hwaccel_output_format vaapi -i in.mp4 -vf 'scale_vaapi=w=1280:h=720' -c:v h264_vaapi out720.mp4
# QSV（Intel Quick Sync，经 oneVPL）
ffmpeg -hwaccel qsv -c:v h264_qsv -i in.mp4 -c:v hevc_qsv out.mp4

# GStreamer
gst-launch-1.0 filesrc location=in.mp4 ! qtdemux ! h264parse ! vah264dec ! videoconvert ! autovideosink
gst-inspect-1.0 | grep -i '^va'             # vah264dec vah265enc vapostproc ...

# mpv / 浏览器
mpv --hwdec=vaapi video.mp4                  # 终端状态行显示 "Using hardware decoding (vaapi)"
# Chrome: chrome://gpu 查看 Video Decode: Hardware accelerated
```

对比：**QSV**（Quick Sync Video）是 Intel 的编解码 API 名称，在 Linux 里经 `libvpl`
使用同一套 Media Driver；**VAAPI** 是开放标准，用法更广。对编码质量要求高（视频发布）时 CPU
软编（x264/x265）质量/码率仍更好，硬编适合实时（直播、转码批量、录屏）。

## 内核与固件条件

| 要求                     | 检查                                                                                      |
| ---------------------- | --------------------------------------------------------------------------------------- |
| 内核驱动加载（`i915`/`xe`）    | `lspci -k`、`ls /dev/dri`                                                                |
| GuC/HuC 固件加载           | `dmesg \| grep -iE 'guc\|huc'`；新平台低功耗编码需要 HuC                                           |
| 用户在 `render`/`video` 组 | `id` 查看，见 [用户组与 id](0205_Linux_Group.md)                                                |
| `LIBVA_DRIVER_NAME`    | 选错后端（`i965` 与 `iHD` 对应不同代 GPU）                                                          |
| 容器/虚拟机                 | 传递 `/dev/dri`：`docker run --device /dev/dri`，见 [Docker](0295_Linux_Container_Docker.md) |

## 多路与性能

``` bash
sudo intel_gpu_top -l                          # 周期性输出各引擎利用率
sudo cat /sys/kernel/debug/dri/0/i915_engine_info | head    # 引擎状态
ffmpeg -benchmark -hwaccel vaapi -i in.mp4 -f null -        # 速度因子 speed=
```

  - 视频引擎数量因平台而异：多个并发流可以分散到多个 VCS 引擎（Flex 170 有多个）；
  - 瓶颈常在 **CPU 与 GPU 之间的拷贝**（`hwdownload`/`hwupload`），尽量让整条流水线保持在 GPU
    内存（`-hwaccel_output_format vaapi`）；
  - 视频解码也能与 OpenVINO 推理配合：解码帧经 DMA-BUF 零拷贝交给 GPU 推理，见
    [DMA](0442_Driver_Hardware_DMA.md)。

## 常见问题

1.  **`vainfo` 报 `libva error: ... failed to open /dev/dri/renderD128` 或
    `va_getDriverName() failed`**：没有渲染节点权限/驱动未加载；检查 `render` 组与内核驱动。
2.  **没有 `VAEntrypointEncSliceLP`**：缺 HuC 固件或平台不支持；使用
    `VAEntrypointEncSlice`（`-low_power 0`）。
3.  **`iHD` 找不到而用 `i965`**：新 Gen9+ 平台应使用 `intel-media-va-driver`，旧 Gen8
    及以前用 `i965-va-driver`。
4.  **Chrome 无硬件解码**：需要开启
    `--enable-features=VaapiVideoDecoder`，或使用发行版已启用的包。
5.  **画面偏色/绿屏**：色彩空间或像素格式（nv12）不匹配，加 `scale_vaapi=format=nv12`。
6.  **在 NVIDIA/AMD 上**：AMD 用 Mesa `radeonsi` 的 VA-API；NVIDIA 用
    NVDEC/NVENC（`nvidia-vaapi-driver` 另一方案）。

## 相关文章

  - [Intel GPU i915 与 xe](0456_Driver_GPU_Intel.md)
  - [DRM 与 KMS](0453_Driver_Media_DRM.md)
  - [V4L2 框架](0450_Driver_Media_V4L2.md)
  - [固件加载](0449_Driver_Hardware_Firmware.md)
