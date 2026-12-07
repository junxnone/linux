-----

| Title     | Linux Driver GPUVirt                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:26Z`                               |
| Updated @ | `2026-12-07T03:45:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/855) |

-----

# GPU 虚拟化

**GPU 虚拟化**让多台虚拟机/容器**共享或隔离使用**同一块物理 GPU：云游戏、VDI、AI
训练推理、开发测试。主要路径：**直通（Passthrough）**、**SR-IOV/MIG
硬件分区**、**mediated/vGPU**、**virtio-gpu（VirGL/Venus/native
context）**、**API 转发**。

## 方案对比

| 方案                                                | 性能  | 隔离                  | 共享        | 典型                                                                |
| ------------------------------------------------- | --- | ------------------- | --------- | ----------------------------------------------------------------- |
| **直通（VFIO）**                                      | 近原生 | 强（独占）               | 否，一卡一虚拟机  | 游戏 VM、训练，见 [VFIO 与 IOMMU](0788_Linux_Virt_VFIO.md)                |
| **SR-IOV**                                        | 近原生 | 强（硬件）               | 是（VF）     | Intel Flex/Arc Pro、AMD MxGPU，见 [SR-IOV](0789_Linux_Virt_SRIOV.md) |
| **NVIDIA MIG**                                    | 近原生 | 强（硬件分区：独立 SM+显存+缓存） | 是（最多 7 份） | A100/H100                                                         |
| **mediated vGPU（NVIDIA vGPU、Intel GVT-g（旧））**     | 高   | 中（驱动/固件调度）          | 是（时间片）    | VDI、云 GPU，需许可                                                     |
| **virtio-gpu 3D（VirGL / Venus / native context）** | 中–高 | 软件                  | 是         | QEMU/KVM 通用，无需特殊硬件                                                |
| **API 转发（rCUDA 等）/ 远程渲染**                         | 中   | 软件                  | 是         | 远程                                                                |
| 软件渲染                                              | 低   | —                   | —         | llvmpipe                                                          |

``` mermaid
flowchart TD
    A["物理 GPU"] --> B{"虚拟化方式"}
    B -->|整卡| C["VFIO 直通 给一台 VM"]
    B -->|硬件分区| D["MIG 或 SR-IOV VF 每个 VM 独立实例"]
    B -->|驱动时间片| E["vGPU mediated device 调度器 分时"]
    B -->|纯软件| F["virtio-gpu 虚拟 GPU 主机 Mesa 渲染 VirGL Venus"]
```

图中：越往下（软件）**越灵活**但**性能与隔离越弱**；越往上（硬件）性能强但**数量和灵活性受限**。

## virtio-gpu 与 Venus

``` bash
# QEMU：virtio-gpu 带 3D（virglrenderer）
qemu-system-x86_64 -enable-kvm -m 8G -device virtio-vga-gl -display sdl,gl=on ...
# Venus：Vulkan 命令序列化到主机；native context：客户机用户态驱动直接跟主机 DRM 驱动对话（最高性能）
# 客户机内：glxinfo -B | grep virgl  ；vulkaninfo --summary 看 Venus
```

| 技术                                     | 说明                                                                          |
| -------------------------------------- | --------------------------------------------------------------------------- |
| **VirGL**                              | 把客户机 OpenGL 命令转到主机 virglrenderer（OpenGL 3D）                                 |
| **Venus**                              | 转发 Vulkan 命令到主机 GPU                                                         |
| **native context（DRM native context）** | 客户机使用**原生用户态驱动**（Mesa amdgpu/freedreno），通过 virtio-gpu 与主机内核 DRM 交互，**接近裸机** |
| `blob` 资源/`udmabuf`                    | 主机与客户机零拷贝共享缓冲，见 [DMA-BUF 与零拷贝](0843_Linux_Driver_DMABUF.md)                 |

## 直通要点（VFIO）

``` bash
echo "options vfio-pci ids=10de:2204,10de:1aef" | sudo tee /etc/modprobe.d/vfio.conf        # 把独显交给 vfio-pci
# libvirt：<hostdev> 直通；需要：IOMMU、ACS/IOMMU 组、UEFI(OVMF)、禁用 hypervisor 标志（NVIDIA 旧驱动 Error 43）
# Looking Glass / 双显卡笔记本：把帧缓冲从直通 GPU 共享回宿主
```

注意：重置问题（FLR 缺失，AMD 部分卡的 "reset bug"）、显示输出、内存 ReBAR、PCIe ACS，见 [IOMMU
驱动](0821_Linux_Driver_IOMMU.md)。

## 多租户云 GPU

| 需求       | 方案                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------ |
| 强隔离与 SLA | **MIG / SR-IOV / 整卡直通**                                                                                |
| 提高利用率    | 时间切片、MPS、vGPU（需评估干扰），见 [GPU 调度与 cgroup](0853_Linux_Driver_GPUCgroup.md)                                |
| 容器（K8s）  | device plugin + MIG；GPU Operator，见 [GPU 容器 nvidia-container-toolkit](0934_Linux_AI_NvidiaContainer.md) |
| 实时迁移     | 直通难；vGPU/virtio-gpu 可迁移（VFIO migration 在发展）                                                            |
| 安全       | 显存清零、固件/驱动隔离、侧信道（GPU.zip 类研究）                                                                          |

## 性能与排错

``` bash
nvidia-smi -q | grep -iE 'virtualization|mode|MIG'
lspci -nnk | grep -A3 -i vga ; dmesg | grep -iE 'vfio|iommu|BAR'
virsh nodedev-list --cap pci ; virsh domstats vm1
```

| 现象                    | 处理                                                                        |
| --------------------- | ------------------------------------------------------------------------- |
| 直通后客户机 `Code 43`/驱动失败 | 隐藏虚拟化（`<kvm><hidden state='on'/></kvm>`、`hv_vendor_id`），固件 ROM            |
| 主机黑屏                  | GPU 被 vfio 接管（单 GPU 直通需脚本切换）                                              |
| vGPU 无许可              | 需 License Server                                                          |
| virtio-gpu 画面慢        | 缺 3D 支持（virglrenderer）、需使用 Venus/native context                           |
| 带宽低                   | PCIe 链路降速、ReBAR、NUMA 亲和，见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md) |

## Reference

  - [内核文档 virtio-gpu](https://docs.kernel.org/gpu/drivers.html)
  - [VFIO GPU passthrough
    (ArchWiki)](https://wiki.archlinux.org/title/PCI_passthrough_via_OVMF)
