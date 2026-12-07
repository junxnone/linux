-----

| Title     | Linux Kernel CMA                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:48Z`                               |
| Updated @ | `2026-12-07T03:50:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/735) |

-----

# CMA 连续内存

某些设备（摄像头、ISP、显示、无 IOMMU 的 DMA 引擎）需要**物理连续**的大块内存（几十
MB）。系统运行久了由于碎片，伙伴系统很难分出大块连续页。**CMA（Contiguous
Memory Allocator）**
在启动时**预留一片内存区域**：平时让**可移动页**（用户匿名页、页缓存）借用，需要时把它们**迁移走**，腾出连续空间给设备。

## 原理

``` mermaid
flowchart LR
    A["启动时预留 CMA 区域 如 256MB"] --> B["平时 作为 MIGRATE_CMA 类型 只允许 可移动页 使用"]
    C["驱动 dma_alloc_coherent 请求 64MB 连续"] --> D["CMA 分配器 把区域内占用页 迁移 compaction 到别处"]
    D --> E["返回 连续物理内存给设备"]
    F["设备释放"] --> A
```

图中：CMA 区域不是"浪费"——只有**可移动**的页能占用它，所以内核整体内存利用率不受影响；设备需要时迁移走这些页。

## 配置

``` text
# 内核参数：全局默认 CMA 大小
cma=256M
cma=256M@0-4G                  # 在 0–4GB 物理范围内
```

设备树（嵌入式）预留：

``` dts
reserved-memory {
    #address-cells = <2>; #size-cells = <2>; ranges;
    linux,cma {
        compatible = "shared-dma-pool";
        reusable;                      /* reusable → CMA，可被可移动页借用 */
        size = <0 0x10000000>;         /* 256MB */
        alignment = <0 0x2000>;
        linux,cma-default;             /* 作为全局默认池 */
    };
    camera_pool: camera@0 { compatible = "shared-dma-pool"; reusable; size = <0 0x4000000>; };
};
&camera { memory-region = <&camera_pool>; };
```

设备树见
[设备树](0439_Driver_Model_DeviceTree.md)。内核配置：`CONFIG_CMA=y`、`CONFIG_DMA_CMA=y`、`CONFIG_CMA_SIZE_MBYTES`。

## 驱动使用

``` c
// 通过 DMA API，自动使用 CMA（无需直接调用 cma_alloc）
void *cpu_addr = dma_alloc_coherent(dev, size, &dma_handle, GFP_KERNEL);
...
dma_free_coherent(dev, size, cpu_addr, dma_handle);
// 或 dma_alloc_attrs(..., DMA_ATTR_FORCE_CONTIGUOUS)
```

DMA 接口见 [DMA](0442_Driver_Hardware_DMA.md)；零拷贝缓冲共享见 [DMA-BUF
与零拷贝](0843_Linux_Driver_DMABUF.md)。

## 查看

``` bash
grep -i cma /proc/meminfo                          # CmaTotal CmaFree
cat /sys/kernel/debug/cma/cma-*/{count,used,order_per_bit}
dmesg | grep -i cma                                # Reserved ... for CMA
cat /proc/pagetypeinfo | grep -i cma
```

## 常见问题

| 现象                                                          | 原因/处理                                                                                   |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `cma: cma_alloc: alloc failed, req-size: N pages, ret: -16` | 区域内有**不可迁移页**（被 pin 的页、DMA 中的页、`get_user_pages` 长期固定）或区域太小 → 增大 CMA、减少长期 pin            |
| 分配很慢                                                        | 需要页迁移与回写，延迟毫秒级；启动早期预分配                                                                  |
| 内存"不足"但 CMA 空闲                                              | CMA 内只能放可移动页，不可迁移的内核分配用不了，见 [内存碎片分析](0651_Linux_Perf_Fragmentation.md)                  |
| 区域太大                                                        | 内核不可移动分配压力增大，权衡                                                                         |
| 大页预留                                                        | CMA 也可用于**运行时分配 1GB 大页**（`hugetlb_cma=`），见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md) |

## 替代方案

  - **IOMMU/SMMU**：设备通过 IOMMU 访问**分散物理页**，不再需要连续内存，见 [IOMMU
    驱动](0821_Linux_Driver_IOMMU.md)。
  - **启动时预留**（`memmap=`、`mem=`）：浪费但最简单。
  - `scatter-gather` DMA：设备支持的话优先。

## Reference

  - [内核文档 CMA](https://docs.kernel.org/admin-guide/mm/cma_debugfs.html)
