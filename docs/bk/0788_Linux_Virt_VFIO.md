-----

| Title     | Linux Virt VFIO                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:07Z`                               |
| Updated @ | `2026-12-07T04:01:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/788) |

-----

# VFIO 与 IOMMU

**VFIO（Virtual Function I/O）** 让**用户态进程安全地直接访问硬件设备**（把物理设备**直通**给虚拟机，或给
DPDK/SPDK 使用），依赖 **IOMMU** 提供 **DMA 地址翻译与隔离**。是 GPU 直通、SR-IOV VF 直通、NVMe
直通的基础。用户态驱动见 [用户态驱动](0423_Driver_Userspace.md)。

## IOMMU 的作用

``` mermaid
flowchart LR
    A["设备 发起 DMA 使用 IOVA"] --> B["IOMMU Intel VT-d AMD-Vi ARM SMMU 页表翻译 与 权限检查"]
    B --> C["物理内存 HPA 仅限被允许的页"]
    B -.越权访问.-> D["DMA 被阻止 并 报告 IOMMU fault"]
```

图中：IOMMU 像 CPU 的 MMU，**把设备的 DMA
地址（IOVA）翻译为物理地址并检查权限**；设备被限制在分配给它的内存里，所以**用户态/虚拟机即使控制设备也无法
DMA 读写宿主其他内存**。

## 启用 IOMMU

``` bash
# 启动参数（x86）：intel_iommu=on iommu=pt   或   amd_iommu=on iommu=pt
sudo dmesg | grep -iE 'DMAR|IOMMU|AMD-Vi'
ls /sys/kernel/iommu_groups/ | head ; find /sys/kernel/iommu_groups -type l | sort -V | head
```

`iommu=pt`（passthrough）：宿主设备不翻译（性能好），仅给 VFIO 设备翻译。

## IOMMU 组

IOMMU 的隔离粒度是**组（group）**：同组设备共享隔离域（因 PCIe ACS
缺失、桥后多功能设备等），**直通必须整组一起**交给
VFIO。

``` bash
for g in /sys/kernel/iommu_groups/*; do echo "Group ${g##*/}:"; for d in $g/devices/*; do echo -n "  "; lspci -nns ${d##*/}; done; done
```

组过大（如整个主板芯片组设备在一组）需 ACS override 补丁（降低隔离，不推荐在不可信环境）。

## 绑定设备到 VFIO

``` bash
lspci -nn | grep -i nvidia                           # 01:00.0 [10de:2204]
sudo modprobe vfio-pci
echo 10de 2204 | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id
# 或使用 driverctl / 启动参数 vfio-pci.ids=10de:2204,10de:1aef
sudo driverctl set-override 0000:01:00.0 vfio-pci
ls -l /sys/bus/pci/devices/0000:01:00.0/driver       # → vfio-pci
ls /dev/vfio/                                         # /dev/vfio/vfio 与 /dev/vfio/<group>
```

## 给虚拟机直通

``` bash
# QEMU
qemu-system-x86_64 -enable-kvm -m 8G -cpu host -device vfio-pci,host=0000:01:00.0,multifunction=on ...
# libvirt：<hostdev mode='subsystem' type='pci' managed='yes'><source><address domain='0' bus='1' slot='0' function='0'/></source></hostdev>
```

客户机直接使用原生驱动，近似裸机性能。GPU 直通常用于游戏虚拟机、AI 训练；要处理 **VGA 仲裁、ROM、重置（FLR）问题**。

## 用户态使用（API）

``` mermaid
flowchart TD
    A["打开 /dev/vfio/vfio container"] --> B["打开 /dev/vfio/N group 并 VFIO_GROUP_SET_CONTAINER"]
    B --> C["VFIO_SET_IOMMU 选择 Type1"]
    C --> D["VFIO_IOMMU_MAP_DMA 把用户内存映射到 IOVA"]
    D --> E["VFIO_GROUP_GET_DEVICE_FD 得到设备 fd"]
    E --> F["mmap BAR 访问 MMIO 配置中断 eventfd"]
```

图中：user 进程先建立 **container + group**，用 `MAP_DMA` 把自己的内存映射给 IOMMU，再取得设备
fd，**`mmap` 设备 BAR 直接读写寄存器**，中断通过 eventfd 传递；DPDK/SPDK 用的就是这条路径，见
[DPDK 简介](0667_Linux_Perf_DPDK.md)。新接口 **iommufd**（6.2+）统一了 VFIO、vDPA 的
IOMMU 管理。

## MMIO 与中断

| 机制                    | 说明                                                            |
| --------------------- | ------------------------------------------------------------- |
| BAR `mmap`            | 用户态直接访问设备寄存器，见 [ioremap 与 MMIO](0737_Linux_Kernel_ioremap.md) |
| MSI/MSI-X → eventfd   | `VFIO_DEVICE_SET_IRQS` 把中断转为 eventfd，KVM 用 **irqfd** 注入虚拟机    |
| **posted interrupts** | 设备中断直接注入运行中的 vCPU，无需 VM Exit                                  |
| ATS/PRI、PASID         | 共享虚拟地址（SVA），GPU/加速器直接使用进程页表                                   |

## 对比与限制

| 项目    | VFIO 直通                    | virtio        | SR-IOV VF                                             |
| ----- | -------------------------- | ------------- | ----------------------------------------------------- |
| 性能    | 近原生                        | 较高（半虚拟化）      | 近原生                                                   |
| 迁移/快照 | 困难（设备状态）；新有 VFIO migration | 容易            | 困难                                                    |
| 设备共享  | 独占整个设备                     | 共享            | **一块物理卡分成多个 VF**，见 [SR-IOV](0789_Linux_Virt_SRIOV.md) |
| 安全隔离  | 依赖 IOMMU 与 ACS             | 依赖 hypervisor | 同 VFIO                                                |

  - 常见坑：IOMMU 组过大、设备不支持 FLR 重置、中断重映射（`interrupt remapping`）未启用 →
    安全隔离不完整。
  - 与 [内存热插拔](0738_Linux_Kernel_MemHotplug.md)、大页配合：`VFIO_IOMMU_MAP_DMA`
    会**固定（pin）内存**。

## Reference

  - [内核文档 VFIO](https://docs.kernel.org/driver-api/vfio.html)
  - [Arch Wiki PCI
    passthrough](https://wiki.archlinux.org/title/PCI_passthrough_via_OVMF)
