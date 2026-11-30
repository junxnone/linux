-----

| Title     | Driver GPU Accel                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:55Z`                               |
| Updated @ | `2026-11-30T03:27:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/458) |

-----

# 计算加速器框架

GPU 之外，越来越多的专用 AI/计算芯片出现：Intel **NPU**（Meteor Lake 起的 VPU）、AMD
XDNA、Habana Gaudi、各类推理卡。它们不是显示设备，却长期各自在 `drivers/gpu/drm/` 或
`drivers/misc/` 里实现私有接口，用户态难以统一。为此内核引入 **`accel` 子系统（compute
accelerators，设备节点 `/dev/accel/accelN`）**：沿用 [DRM 与
KMS](0453_Driver_Media_DRM.md) 的基础设施（GEM
缓冲、`ioctl`、DMA-BUF、调度），但**不提供显示功能**，统一设备命名与权限，让**加速器设备作为一等公民**。

## 架构

``` mermaid
flowchart TD
    A["应用 AI 框架 OpenVINO PyTorch"] --> B["用户态运行时 Level Zero NPU UMD 或 厂商 runtime"]
    B -->|"ioctl 提交推理作业 管理缓冲"| C["dev accel accel0"]
    C --> D["accel 子系统 基于 DRM core"]
    D --> E["厂商驱动 intel_vpu amdxdna habanalabs qaic"]
    E --> F["设备固件 与 硬件 NPU TPU"]
    D -.->|"GEM 对象 DMA-BUF 共享"| G["GPU 或 相机 或 解码器"]
```

图中：

  - **`/dev/accel/accelN`** 是计算加速器专用节点，区别于 GPU 的
    `/dev/dri/card*`/`renderD*`，避免把计算卡误识别成显卡、被显示服务器占用。
  - 复用 DRM 核心：**GEM 缓冲对象**、**DMA-BUF 共享**（与 GPU、相机零拷贝，见
    [DMA](0442_Driver_Hardware_DMA.md)）、基于 `ioctl` 的作业提交，见
    [ioctl](0431_Driver_Char_ioctl.md)。
  - 厂商驱动负责**固件加载、作业队列、上下文隔离、电源与错误恢复**；用户态运行时（Level
    Zero、`libze_intel_npu`、厂商 SDK）封装 ioctl 为 AI 框架可用的接口。

## 常见加速器驱动

| 驱动                                | 设备                                               | 备注                                                                            |
| --------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------- |
| `intel_vpu`（`drivers/accel/ivpu`） | Intel **NPU**（Meteor Lake、Lunar Lake、Arrow Lake） | PCIe 设备，需要 `intel/vpu/*.bin` 固件；用户态 Level Zero + OpenVINO                     |
| `amdxdna`                         | AMD XDNA（Ryzen AI NPU）                           | 6.14 起合入                                                                      |
| `habanalabs`                      | Intel Habana Gaudi                               | 数据中心训练/推理卡                                                                    |
| `qaic`                            | Qualcomm Cloud AI 100                            | 数据中心推理                                                                        |
| `rocket` 等                        | Rockchip NPU                                     | 嵌入式                                                                           |
| GPU 驱动                            | i915/xe/amdgpu/nouveau/NVIDIA                    | 也可计算，使用 `/dev/dri/renderD*`，见 [Intel GPU i915 与 xe](0456_Driver_GPU_Intel.md) |

## 查看与使用

``` bash
ls -l /dev/accel/                               # accel0（Intel NPU 等）
lspci -nnk | grep -iA3 -E 'processing|npu|vpu'  # NPU 在 PCI 里常显示为 Processing accelerators，见 lspci
dmesg -T | grep -iE 'ivpu|vpu|accel|npu'        # 固件加载与初始化，见 dmesg 文章
# intel_vpu 0000:00:0b.0: [drm] Firmware: intel/vpu/vpu_37xx_v0.0.bin, version: ...
cat /sys/class/accel/accel0/device/npu_busy_time_us 2>/dev/null     # NPU 忙时间
ls /sys/class/accel/accel0/device/                  # 频率、功耗等属性
sudo apt install intel-level-zero-npu level-zero    # Ubuntu：用户态 Level Zero 驱动
# 权限：用户需在 render 组，规则见 udev 规则
```

OpenVINO 示例：

``` bash
pip install openvino
python3 -c "import openvino as ov; print(ov.Core().available_devices)"       # ['CPU', 'GPU', 'NPU']
benchmark_app -m model.xml -d NPU -hint latency                              # 在 NPU 上基准
```

## 编写 accel 驱动的要点

``` c
static const struct file_operations my_fops = {
    .owner = THIS_MODULE,
    DRM_ACCEL_FOPS,                              // 提供 open/release/ioctl/mmap/poll 等标准实现
};
static const struct drm_driver my_driver = {
    .driver_features = DRIVER_COMPUTE_ACCEL | DRIVER_GEM,    // 声明为计算加速器：创建 /dev/accel/accelN
    .fops = &my_fops,
    .ioctls = my_ioctls,                         // 厂商私有 ioctl：创建缓冲、提交作业、等待完成
    .num_ioctls = ARRAY_SIZE(my_ioctls),
    .name = "my_accel", .desc = "My NPU",
};
```

| 部分       | 要点                                                                                |
| -------- | --------------------------------------------------------------------------------- |
| **缓冲管理** | 使用 GEM/`drm_gem_shmem` 或 DMA-BUF，支持 IOMMU 映射，见 [DMA](0442_Driver_Hardware_DMA.md) |
| **作业提交** | 命令缓冲/作业描述通过 ioctl，在内核校验后提交到硬件队列；异步完成用 `dma_fence`                                 |
| **调度**   | DRM scheduler 提供作业调度、超时与重置（hang recovery）                                         |
| **安全**   | 用户可提交的命令受限，防止越界 DMA；IOMMU 隔离进程，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md)  |
| **电源管理** | 空闲断电（runtime PM），见 [电源管理](0448_Driver_Hardware_PowerManagement.md)                |
| **固件**   | `request_firmware` 加载，见 [固件加载](0449_Driver_Hardware_Firmware.md)                  |
| **中断**   | 作业完成中断 → 线程化处理，见 [中断处理](0441_Driver_Hardware_IRQ.md)                              |

## 与其他框架的比较

| 框架                  | 适用           | 特点                                       |
| ------------------- | ------------ | ---------------------------------------- |
| **DRM render node** | GPU 计算       | 与显示共享驱动；Level Zero/OpenCL/Vulkan Compute |
| **accel**           | 专用 AI/NPU 设备 | 无显示、专用节点、标准 DRM 基础                       |
| **`uio` / `vfio`**  | 用户态驱动/设备直通   | 内核只做映射，驱动在用户态（DPDK、SPDK）                 |
| **RDMA/`ib_core`**  | 网络直接内存访问     | 另一套通信栈                                   |
| **自定义字符设备**         | 小型/私有        | 无共享基础设施，维护成本高                            |

表中 accel 的价值在于**统一 API 与基础设施**；VFIO 则适合把整个设备交给虚拟机或用户态框架，见
[KVM](0298_Linux_Virtualization_KVM.md)。

## 常见问题

1.  **`/dev/accel/accel0` 不存在**：内核未启用 `CONFIG_DRM_ACCEL`；缺固件；BIOS 禁用了
    NPU；内核版本过低（NPU 需 6.3+，更多型号新）。
2.  **OpenVINO 看不到 NPU**：缺 Level Zero 用户态驱动或 NPU 固件，用户不在 `render` 组。
3.  **NPU 推理反而慢**：模型算子不支持，回退到 CPU；使用静态形状；检查量化（INT8/FP16）。
4.  **GPU 与 NPU 如何选**：NPU 更低功耗、适合持续推理（视频会议背景虚化、降噪）；GPU 吞吐更高，通用性更强。
5.  **多个进程共享**：驱动提供上下文隔离，但并发调度能力与性能取决于固件/硬件。
6.  **容器里使用**：传递 `/dev/accel/accel0` 与 render 组，见
    [Docker](0295_Linux_Container_Docker.md)。

## 相关文章

  - [Intel GPU i915 与 xe](0456_Driver_GPU_Intel.md)
  - [DRM 与 KMS](0453_Driver_Media_DRM.md)
  - [固件加载](0449_Driver_Hardware_Firmware.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
