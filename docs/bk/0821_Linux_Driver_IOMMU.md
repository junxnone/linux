-----

| Title     | Linux Driver IOMMU                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:44Z`                               |
| Updated @ | `2026-12-06T04:21:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/821) |

-----

# IOMMU 驱动

IOMMU（见 [VFIO 与 IOMMU](0788_Linux_Virt_VFIO.md)）为设备 DMA
做地址翻译与保护。本文看**驱动/内核侧**：设备驱动如何通过 **DMA API**
透明使用 IOMMU，以及 **IOMMU 驱动**（Intel VT-d、AMD-Vi、ARM SMMU、RISC-V IOMMU）与
**IOMMU core、`iommu_domain`**。DMA 基础见
[DMA](0442_Driver_Hardware_DMA.md)。

## 设备驱动视角：透明

``` c
// 驱动只用 DMA API，不关心是否有 IOMMU
dma_set_mask_and_coherent(dev, DMA_BIT_MASK(64));
void *buf = dma_alloc_coherent(dev, SZ, &dma_handle, GFP_KERNEL);       // dma_handle 是设备看到的地址（IOVA 或物理地址）
dma_addr_t da = dma_map_single(dev, ptr, len, DMA_TO_DEVICE);
dma_unmap_single(dev, da, len, DMA_TO_DEVICE);
```

有 IOMMU 时，`dma_handle` 是 **IOVA**，由 IOMMU 页表翻译到物理页；**没有 IOMMU
时**就是物理地址（或经过 bounce buffer /
swiotlb）。因此设备**只能访问已被映射的内存**，越界 DMA 被
IOMMU 阻止并上报 fault。

## 内核层次

``` mermaid
flowchart TD
    A["设备驱动 DMA API dma_map dma_alloc"] --> B["dma-mapping 层 dma-iommu"]
    B --> C["IOMMU core iommu_domain iommu_map iommu_unmap iommu_group"]
    C --> D["IOMMU 硬件驱动 intel-iommu amd-iommu arm-smmu-v3 apple-dart"]
    D --> E["硬件 页表 TLB IOTLB 故障队列"]
```

图中：驱动用统一的 **DMA API**；`dma-iommu` 把 IOVA 分配（`iova` 分配器）与 `iommu_map`
结合；IOMMU core 提供抽象；最底层是各厂商的 IOMMU 驱动配置硬件页表。

## 核心概念

| 概念                          | 说明                                                                            |
| --------------------------- | ----------------------------------------------------------------------------- |
| `iommu_group`               | **隔离粒度**：同组设备不能互相隔离，必须一起分配，见 [VFIO 与 IOMMU](0788_Linux_Virt_VFIO.md)          |
| `iommu_domain`              | 一套 IOVA→物理的页表（地址空间）                                                           |
| **DMA domain**              | 内核自己用：设备 DMA 通过 IOVA，**严格（strict）**或**惰性（lazy）** IOTLB 刷新（`iommu.strict=0/1`） |
| **Identity (passthrough)**  | `iommu=pt`：不翻译，性能最好，安全隔离弱                                                     |
| **Unmanaged / user domain** | 交给 VFIO/虚拟机，由使用者管理映射                                                          |
| SVA/PASID                   | **共享虚拟地址**：设备直接使用进程页表，GPU/加速器（`iommu_sva_bind_device`）                        |
| ATS/PRI                     | 设备端缓存翻译、设备端缺页请求                                                               |
| 中断重映射                       | 防止设备伪造 MSI 攻击，`iommu` 的 IR                                                    |

## IOMMU 驱动要实现（`struct iommu_ops`）

``` c
static const struct iommu_ops my_iommu_ops = {
    .probe_device    = my_probe_device,        // 设备加入时，创建/关联 group
    .domain_alloc    = my_domain_alloc,
    .device_group    = my_device_group,
    .of_xlate        = my_of_xlate,            // 设备树 iommus = <&smmu 0x10> 中的 stream ID
    .pgsize_bitmap   = SZ_4K | SZ_2M | SZ_1G,
    .default_domain_ops = &(const struct iommu_domain_ops){
        .attach_dev = my_attach_dev, .map_pages = my_map_pages, .unmap_pages = my_unmap_pages,
        .iotlb_sync = my_iotlb_sync, .iova_to_phys = my_iova_to_phys },
};
iommu_device_register(&d->iommu, &my_iommu_ops, dev);
```

设备树中设备通过 `iommus` 属性指向 IOMMU，并给出 **stream ID**：

``` dts
smmu: iommu@2b400000 { compatible = "arm,smmu-v3"; reg = <0x2b400000 0x20000>; #iommu-cells = <1>; interrupts = <...>; };
gpu@2c000000 { iommus = <&smmu 0x10>; ... };
```

设备树见 [设备树](0439_Driver_Model_DeviceTree.md)。

## 观察与参数

``` bash
dmesg | grep -iE 'DMAR|IOMMU|SMMU|AMD-Vi|iommu: Default domain'
ls /sys/kernel/iommu_groups/*/devices ; cat /sys/kernel/iommu_groups/0/type          # DMA / identity / unmanaged
cat /sys/class/iommu/*/*                                                              # 硬件能力
# 启动参数：intel_iommu=on|off  amd_iommu=on  iommu=pt|force  iommu.strict=1|0  iommu.passthrough=1  arm-smmu.disable_bypass=1
sudo cat /sys/kernel/debug/iommu/intel/dmar_translation_struct 2>/dev/null
sudo trace-cmd record -e iommu -e intel_iommu sleep 3                                  # map/unmap/fault 事件
```

IOMMU fault 日志：`DMAR: [DMA Write NO_PASID] Request device [03:00.0]
fault addr 0x... [fault reason 0x05] PTE Write access is not set` → 设备
DMA 访问了未映射/无写权限的地址（驱动 bug、设备固件问题、passthrough 配置错误）。

## 性能与策略

| 选项                 | 影响                                      |
| ------------------ | --------------------------------------- |
| `iommu=pt`         | 直通，宿主设备不翻译，**吞吐/延迟最优**                  |
| strict 模式          | 每次 unmap 同步刷 IOTLB，安全但慢（高速网卡/NVMe 影响明显） |
| lazy 模式            | 批量异步刷，快但有时间窗口（设备可访问已释放内存）               |
| 大页映射（2MB/1GB IOVA） | 降低 IOTLB miss                           |
| per-CPU IOVA cache | 减少分配器锁竞争（`iova_rcache`）                 |

高速设备（100G 网卡）在 strict IOMMU 下性能可能下降 20–50%：常用做法是宿主设备 `pt`，只有 VFIO 设备翻译，见
[DPDK 简介](0667_Linux_Perf_DPDK.md)、[SR-IOV](0789_Linux_Virt_SRIOV.md)。

## 常见问题

| 现象             | 处理                                                               |
| -------------- | ---------------------------------------------------------------- |
| 设备 DMA 报错/系统卡死 | IOMMU fault：检查映射与 `dma_mask`                                     |
| IOMMU 组太大无法直通  | ACS 缺失，更换插槽/主板，或 ACS override（降低安全）                              |
| 驱动用物理地址做 DMA   | 开启 IOMMU 后失败：必须使用 DMA API，不能用 `virt_to_phys` 给设备                 |
| 32 位设备访问高端内存   | 通过 IOMMU 或 swiotlb bounce，见 [CMA 连续内存](0735_Linux_Kernel_CMA.md) |
| 虚拟机里 vIOMMU    | `intel-iommu` 模拟 + `caching-mode`，用于嵌套/DPDK 测试                   |

## Reference

  - [内核文档 IOMMU](https://docs.kernel.org/driver-api/iommu.html)
  - [DMA API](https://docs.kernel.org/core-api/dma-api.html)
