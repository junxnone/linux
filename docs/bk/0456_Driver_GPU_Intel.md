-----

| Title     | Driver GPU Intel                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:45Z`                               |
| Updated @ | `2026-11-30T03:27:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/456) |

-----

# Intel GPU i915 与 xe

Intel 的 GPU 驱动（集成显卡 iGPU 与独立显卡 Arc/Data Center）位于内核的 `drivers/gpu/drm/`：

  - **`i915`**：长期主驱动，覆盖从 Gen2 到 Gen12（Alder Lake、Tiger Lake、Arc A 系列）；
  - **`xe`**：为 **Xe2（Lunar
    Lake、Battlemage）及更新硬件**重写的新驱动，更简洁、面向独显与计算，同时也支持较新的
    Xe-LPG（Meteor Lake）等。内核 6.8 起合入主线。

它们都是 [DRM 与 KMS](0453_Driver_Media_DRM.md) 驱动：`/dev/dri/card0`
提供显示（KMS），`/dev/dri/renderD128` 提供渲染与计算。用户态由
**Mesa**（OpenGL `iris`、Vulkan `anv`）、**Intel Media Driver**（视频，见
[Intel Media Driver 与 VA-API](0457_Driver_GPU_VAAPI.md)）、**oneAPI Level
Zero/OpenCL**（计算）组成。

## 组件

``` mermaid
flowchart TD
    A["应用 OpenGL Vulkan OpenCL VAAPI"] --> B["Mesa iris anv 或 compute runtime 或 media driver"]
    B -->|"ioctl 提交 batch buffer"| C["内核 i915 或 xe 驱动 dev dri"]
    C --> D["GuC 固件 调度 与 电源"]
    C --> E["HuC 固件 媒体认证"]
    C --> F["DMC 固件 显示电源 低功耗"]
    D --> G["GPU 引擎 RCS 渲染 BCS 拷贝 VCS 视频 VECS 视频增强 CCS 计算"]
```

图中：

  - 用户态驱动把工作构造成 **batch buffer**（GPU 命令），经 ioctl
    提交；内核负责内存管理（GEM）、上下文、调度、错误恢复和显示。
  - **GuC**（Graphics micro-Controller）固件负责**提交调度和电源管理**（新平台默认启用）；**HuC**
    辅助 HEVC/VP9 等媒体引擎认证；**DMC** 管理显示的低功耗状态。三者都需要
    `/lib/firmware/i915/*.bin`（或 `xe/`），缺失会降级或失败，见
    [固件加载](0449_Driver_Hardware_Firmware.md)。
  - GPU 由多个**引擎**组成：渲染（RCS）、拷贝（BCS）、视频解码/编码（VCS）、视频增强（VECS）、计算（CCS）。

## 识别与观察

``` bash
lspci -nnk | grep -A3 -E 'VGA|Display'                 # 设备 ID [8086:xxxx] 与当前驱动 i915 或 xe，见 lspci
ls /sys/class/drm/ ; ls /dev/dri/
cat /sys/class/drm/card0/device/driver/module/version 2>/dev/null
dmesg -T | grep -iE 'i915|xe |guc|huc|dmc'              # 固件加载情况，见 dmesg 文章
# [drm] GuC firmware i915/adlp_guc_70.1.1.bin version 70.1 ... loaded
# i915 0000:00:02.0: [drm] Finished loading DMC firmware i915/adlp_dmc_ver2_16.bin (v2.16)
sudo intel_gpu_top                                      # 各引擎利用率（intel-gpu-tools）
sudo cat /sys/kernel/debug/dri/0/gt0/uc/guc_info        # GuC/HuC 状态
cat /sys/class/drm/card0/gt_cur_freq_mhz /sys/class/drm/card0/gt_max_freq_mhz
vainfo ; clinfo | head ; vulkaninfo --summary           # 用户态栈检查
```

`intel_gpu_top` 的 Render/3D、Video、VideoEnhance、Blitter
列直观看到**哪个引擎在忙**：视频解码用 Video，游戏用 Render。

## 选择 i915 还是 xe

``` bash
cat /sys/bus/pci/devices/0000:00:02.0/driver/module/drivers 2>/dev/null
sudo modprobe -r i915 ; # 在 GRUB 中使用 i915.force_probe=<id> 与 xe.force_probe=<id> 选择
# 内核参数：i915.force_probe=!7d55 xe.force_probe=7d55      （关闭 i915 并让 xe 接管该设备 ID）
modinfo xe | head ; modinfo i915 | head
```

| 平台                                               | 默认驱动               |
| ------------------------------------------------ | ------------------ |
| Gen9–Gen12.x（Skylake … Alder Lake、Arc Alchemist） | `i915`（`xe` 实验性可选） |
| Xe2（Lunar Lake、Battlemage）                       | `xe`               |
| Meteor Lake / Arrow Lake                         | `i915`，较新内核可选 `xe` |

上表为概要，具体以内核版本和发行版为准（可用 `force_probe` 指定）。内核较老时新硬件（`Device 8086:xxxx`
没有绑定驱动）会无图形/只有 `simpledrm`，升级内核与 `linux-firmware`、Mesa。

## 电源管理与性能

| 机制                        | 说明                          | 查看/配置                                                                            |
| ------------------------- | --------------------------- | -------------------------------------------------------------------------------- |
| **RC6**                   | GPU 空闲时进入低功耗（渲染 C 状态）       | `cat /sys/class/drm/card0/power/rc6_residency_ms`                                |
| **RPS（频率调节）**             | GPU 频率随负载升降                 | `gt_min_freq_mhz` `gt_max_freq_mhz` `gt_boost_freq_mhz`                          |
| **PSR / FBC / DC states** | 面板自刷新、帧缓冲压缩、显示 DC 状态，节省显示功耗 | `i915.enable_psr=0`（排障，屏幕闪烁时）                                                    |
| **runtime PM**            | 无显示/计算时整个 GPU 断电            | `cat .../power/runtime_status`，见 [电源管理](0448_Driver_Hardware_PowerManagement.md) |

多屏、HDR、高刷新率会阻止进入深度显示 DC 状态，导致笔记本耗电增加。

## 计算与 AI

  - **OpenCL / Level
    Zero（oneAPI）**：`intel-compute-runtime`、`intel-level-zero-gpu`，OpenVINO
    GPU 插件使用它们在 iGPU/dGPU 上推理；
  - **oneAPI / SYCL**：跨 CPU/GPU 编程；
  - **NPU**（Meteor Lake 起）不属于 GPU，由 `intel_vpu` 驱动，属于计算加速器子系统，见
    [计算加速器框架](0458_Driver_GPU_Accel.md)。

## 虚拟化与多 GPU

| 技术                                        | 说明                                                                               |
| ----------------------------------------- | -------------------------------------------------------------------------------- |
| **SR-IOV**（Alder Lake 起 iGPU，Arc/Flex 独显） | 一个 GPU 虚拟化出多个 VF 给 VM，见 [KVM](0298_Linux_Virtualization_KVM.md)                  |
| **GVT-g**（旧 Gen9-Gen11）                   | 基于 mediated passthrough 的 vGPU                                                   |
| **PRIME offload**                         | 双显卡笔记本：iGPU 显示，dGPU 渲染（`DRI_PRIME=1` 或 `__NV_PRIME_RENDER_OFFLOAD`），经 DMA-BUF 传帧 |
| **VFIO 直通**                               | 整个 GPU 交给虚拟机                                                                     |

## 错误与调试

``` bash
sudo cat /sys/class/drm/card0/error                      # GPU hang 错误状态转储
sudo cat /sys/kernel/debug/dri/0/i915_gpu_info 2>/dev/null
echo 0xe | sudo tee /sys/module/drm/parameters/debug     # DRM 日志
journalctl -k -b | grep -iE 'i915|GPU HANG'              # 见 journalctl
i915.enable_guc=3 i915.modeset=1 drm.debug=0x1e          # 内核参数示例（见 内核启动参数）
```

| 现象                    | 处理                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| `GPU HANG: ecode ...` | 内核会重置 GPU；收集 `/sys/class/drm/card0/error`；升级 Mesa/内核，上游报告                                       |
| 屏幕闪烁（笔记本）             | PSR/PSR2 兼容问题：`i915.enable_psr=0`                                                               |
| 黑屏/无 GuC              | 缺固件；`dmesg` 看 `Failed to load firmware`                                                         |
| 视频解码不工作               | HuC 未认证（需 `enable_guc=2/3`）、VA-API 驱动，见 [Intel Media Driver 与 VA-API](0457_Driver_GPU_VAAPI.md) |
| 虚拟机里没有 GPU 加速         | 需要 SR-IOV/直通/virtio-gpu                                                                         |

## 常见问题

1.  **i915 与 xe 区别**：xe 是新驱动，架构更清晰（无遗留 Gen2–Gen9 路径），面向 Xe 架构，是将来的方向。
2.  **哪个内核版本支持我的 GPU**：`lspci -nn` 取设备 ID，到内核源码
    `include/drm/intel/pciids.h` 搜索，或使用 `i915.force_probe`。
3.  **如何看 GPU 是否在用**：`intel_gpu_top`、`/sys/class/drm/card0/engine/*/`。
4.  **iGPU 与 dGPU 同时存在**：`/dev/dri/renderD128`、`renderD129`，选择用
    `DRI_PRIME` 或 Vulkan 的设备选择。
5.  **内存占用**：iGPU 使用系统内存（共享），BIOS 的 "DVMT" 是预留，实际可动态增长。

## 相关文章

  - [DRM 与 KMS](0453_Driver_Media_DRM.md)
  - [Intel Media Driver 与 VA-API](0457_Driver_GPU_VAAPI.md)
  - [计算加速器框架](0458_Driver_GPU_Accel.md)
  - [固件加载](0449_Driver_Hardware_Firmware.md)
