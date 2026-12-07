-----

| Title     | Linux Driver MesaVulkan                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:33:59Z`                               |
| Updated @ | `2026-12-07T03:46:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/851) |

-----

# Mesa 与 Vulkan

**Mesa** 是 Linux 开源图形栈的用户态实现：**OpenGL/OpenGL
ES、Vulkan、OpenCL、VA-API/VDPAU 视频**，包含
AMD（RadeonSI、**RADV**）、Intel（**ANV**、iris）、软件渲染（**llvmpipe/lavapipe**）、NVIDIA
开源 **NVK/nouveau**、嵌入式 SoC（Panfrost、Freedreno、V3D）驱动。**Vulkan**
是低开销、显式的现代图形/计算 API。

## 层次

``` mermaid
flowchart TD
    A["应用 游戏 浏览器 合成器"] --> B["API OpenGL EGL Vulkan"]
    B --> C["Mesa 用户态驱动 编译着色器 NIR 管理资源"]
    C --> D["libdrm 与 内核 DRM 驱动 amdgpu i915 xe nouveau"]
    D --> E["GPU"]
    C -.窗口系统.-> F["Wayland X11 通过 DRI3 Present dma-buf"]
```

图中：Mesa 把应用的 API 调用转成 GPU 命令，着色器经 **NIR 中间表示**编译到 GPU ISA；与窗口系统通过
**DMA-BUF** 交换缓冲，见 [DMA-BUF 与零拷贝](0843_Linux_Driver_DMABUF.md)。

## 查看

``` bash
sudo apt install mesa-utils vulkan-tools mesa-vulkan-drivers libvulkan1
glxinfo -B ; eglinfo | head -30 ; vulkaninfo --summary
vkcube ; vkcube-wayland ; glxgears
MESA_LOADER_DRIVER_OVERRIDE=zink glxinfo -B | grep -i renderer     # Zink：OpenGL over Vulkan
ls /usr/share/vulkan/icd.d/ ; echo $VK_ICD_FILENAMES               # Vulkan ICD（驱动清单）
```

## 常用环境变量

| 变量                                                                     | 作用                       |
| ---------------------------------------------------------------------- | ------------------------ |
| `DRI_PRIME=1`                                                          | 使用独显渲染（混合显卡）             |
| `MESA_VK_DEVICE_SELECT=...`、`VK_LOADER_DEBUG=all`                      | Vulkan 设备选择/加载调试         |
| `LIBGL_ALWAYS_SOFTWARE=1`、`GALLIUM_DRIVER=llvmpipe`                    | 强制软件渲染（排查驱动问题、无 GPU 服务器） |
| `MESA_GLSL_CACHE_DIR`、`MESA_SHADER_CACHE_DISABLE=1`                    | 着色器缓存（首次卡顿，缓存后好）         |
| `RADV_PERFTEST`、`AMD_VULKAN_ICD`                                       | RADV 特性开关                |
| `MESA_DEBUG`、`LIBGL_DEBUG=verbose`、`INTEL_DEBUG`、`GALLIUM_HUD=fps,cpu` | 调试/HUD                   |
| `vblank_mode=0`                                                        | 关闭垂直同步测速                 |

## Vulkan 与 OpenGL 的区别

| 项目     | OpenGL        | **Vulkan**                                     |
| ------ | ------------- | ---------------------------------------------- |
| 状态模型   | 隐式状态机，驱动做大量工作 | **显式**：管线对象、命令缓冲、同步全由应用管理                      |
| CPU 开销 | 较高（驱动校验）      | **低**，多线程录制命令                                  |
| 着色器    | GLSL 源码（驱动编译） | **SPIR-V** 二进制（离线编译）                           |
| 同步     | 驱动隐式          | **应用显式**：fence、semaphore、barrier               |
| 适用     | 兼容旧应用         | 游戏引擎、compute、Wine/DXVK（Direct3D→Vulkan）、Proton |
| 计算     | OpenCL 另一 API | Vulkan compute shader                          |

Steam Proton 用 **DXVK/VKD3D-Proton** 把 D3D9–12 翻译为 Vulkan。无头计算：[OpenCL 与
Level Zero](0852_Linux_Driver_OpenCLLevelZero.md)。

## 排错

| 现象                                             | 处理                                                                                                      |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `libGL error: MESA-LOADER: failed to open ...` | 驱动/`libgl1-mesa-dri` 缺失，容器里没有 GPU 设备，见下                                                                 |
| `vulkaninfo` 没有设备                              | ICD 缺失（`mesa-vulkan-drivers`）、权限（用户在 `render`/`video` 组）、`/dev/dri/renderD128`                          |
| 只有 `llvmpipe`                                  | 内核没加载 GPU 驱动，或容器未映射 `/dev/dri`                                                                          |
| 卡顿/首次运行慢                                       | 着色器编译（缓存预热）；Vulkan 管线缓存                                                                                 |
| 画面撕裂                                           | 合成器/VSync/VRR，Wayland 下更好                                                                               |
| Wayland 应用启动失败                                 | `WAYLAND_DISPLAY`、`XDG_RUNTIME_DIR`                                                                     |
| 容器内用 GPU                                       | `--device /dev/dri`，用户组映射；NVIDIA 另见 [GPU 容器 nvidia-container-toolkit](0934_Linux_AI_NvidiaContainer.md) |

``` bash
ls -l /dev/dri/ ; groups ; sudo usermod -aG render,video $USER
docker run --rm -it --device /dev/dri --group-add video --group-add render ubuntu bash       # 容器使用 Mesa
```

驱动：[AMD amdgpu](0850_Linux_Driver_amdgpu.md)、[Intel GPU i915 与
xe](0456_Driver_GPU_Intel.md)、[Intel Media Driver 与
VA-API](0457_Driver_GPU_VAAPI.md)。

## Reference

  - [Mesa 3D](https://www.mesa3d.org/)
  - [Vulkan](https://www.vulkan.org/)
