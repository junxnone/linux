-----

| Title     | Linux Driver amdgpu                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:33:52Z`                               |
| Updated @ | `2026-12-07T03:48:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/850) |

-----

# AMD amdgpu

**amdgpu** 是 AMD GPU 的内核 DRM 驱动（GCN 及以后，含 RDNA/CDNA），**开源并在主线**，与用户态
**Mesa（RadeonSI/RADV）** 和计算栈 **ROCm** 配合。是 Linux 上体验最好的独立 GPU
驱动之一（几乎免安装）。

## 栈

``` mermaid
flowchart TD
    A["应用 OpenGL Vulkan VA-API ROCm HIP"] --> B["Mesa radeonsi RADV 或 ROCm 运行时 libhsa"]
    B --> C["libdrm amdgpu ioctl"]
    C --> D["内核 amdgpu 驱动 DRM KMS GEM TTM 内存 ring 调度 电源 固件"]
    D --> E["GPU 硬件 GFX 计算 SDMA 视频 VCN 显示 DCN"]
    D --> F["firmware /lib/firmware/amdgpu/ 微码 PSP SMU"]
```

图中：**内核驱动**管理显存（TTM/GEM）、命令环（ring）、显示（DC/DCN）、电源（SMU）并**加载固件**；用户态
Mesa/ROCm 通过 libdrm 提交命令。

## 查看

``` bash
lspci -k | grep -A3 -i vga ; lsmod | grep amdgpu ; dmesg | grep -iE 'amdgpu|firmware'
ls /sys/class/drm/card0/device/ ; cat /sys/class/drm/card0/device/{gpu_busy_percent,mem_info_vram_used,mem_info_vram_total,pp_dpm_sclk,power_dpm_force_performance_level}
cat /sys/class/drm/card0/device/hwmon/hwmon*/{temp1_input,power1_average,fan1_input}
sudo cat /sys/kernel/debug/dri/0/amdgpu_pm_info ; sudo cat /sys/kernel/debug/dri/0/amdgpu_firmware_info
radeontop ; nvtop ; rocm-smi ; vulkaninfo --summary ; glxinfo -B | grep -iE 'renderer|version'
```

## 调优与参数

| 项                                                        | 说明                                                                                            |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `power_dpm_force_performance_level`                      | `auto/low/high/manual`；手动时用 `pp_od_clk_voltage` 超频/降压                                         |
| `amdgpu.ppfeaturemask=0xffffffff`                        | 解锁超频/功耗控制特性（启动参数）                                                                             |
| `amdgpu.dc=1`、`amdgpu.dcdebugmask`、`amdgpu.sg_display=0` | 显示相关（闪屏时试）                                                                                    |
| `amdgpu.gpu_recovery=1`                                  | GPU 挂起后自动重置恢复                                                                                 |
| `amdgpu.runpm=0`                                         | 关闭运行时电源管理（排障：休眠/唤醒问题）                                                                         |
| 工具                                                       | `corectrl`、`lact`、`radeon-profile` 图形化                                                        |
| 固件                                                       | `linux-firmware` 必须较新，否则 `Failed to load firmware`，见 [固件加载](0449_Driver_Hardware_Firmware.md) |

## 常见问题

| 现象                                                               | 处理                                                                                                |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `[drm] ... ring gfx timeout, signaled seq=... , emitted seq=...` | GPU 挂起：更新内核/Mesa/固件，`amdgpu.gpu_recovery=1`，`amdgpu.ppfeaturemask` 降级时钟；`dmesg` 获取 `GPU reset` 信息 |
| 黑屏/闪烁（eDP/多显示器）                                                  | PSR/PSR-SU（`amdgpu.dcdebugmask=0x10`）、显示时钟，见 [HiDPI 与多显示器配置](0597_Desktop_HiDPI.md)               |
| 休眠恢复失败                                                           | `amdgpu.runpm=0`、`mem_sleep_default=s2idle/deep`，见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)         |
| 性能差                                                              | `power_dpm_force_performance_level`、PCIe ASPM、ReBAR（Resizable BAR）开启                              |
| 混合显卡                                                             | `DRI_PRIME=1`（Mesa）、`switcheroo-control`                                                          |
| ROCm 找不到 GPU                                                     | 需 ROCm 支持的架构/内核版本，用户加入 `render`/`video` 组，见 [ROCm](0933_Linux_AI_ROCm.md)                         |

## 内核视角（要点）

KMS 显示由 **DC（Display Core）** 管理；内存 **TTM + GEM**，VRAM/GTT 分配，**VM**（每进程
GPU 页表）；命令提交 **drm\_sched**（调度器）与 **fence**，见 [DMA-BUF
与零拷贝](0843_Linux_Driver_DMABUF.md)；电源由 **SMU** 固件控制；虚拟化见 [GPU
虚拟化](0855_Linux_Driver_GPUVirt.md)；DRM 总览 [DRM 与
KMS](0453_Driver_Media_DRM.md)。

## Reference

  - [内核文档 amdgpu](https://docs.kernel.org/gpu/amdgpu/index.html)
  - [ArchWiki AMDGPU](https://wiki.archlinux.org/title/AMDGPU)
