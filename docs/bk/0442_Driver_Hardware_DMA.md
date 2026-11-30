-----

| Title     | Driver Hardware DMA                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:56Z`                               |
| Updated @ | `2026-11-30T03:16:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/442) |

-----

# DMA

**DMA（Direct Memory Access，直接内存访问）**让设备**自己读写系统内存**，不需要 CPU
逐字节搬运。网卡收包、磁盘读写、摄像头出帧、GPU 传纹理都靠
DMA。驱动要做的是：分配**设备能访问的内存**、告诉设备物理（总线）地址、处理**缓存一致性**和**地址转换（IOMMU）**。它与
[中断处理](0441_Driver_Hardware_IRQ.md) 配合：DMA 完成后设备发中断通知。用户侧零拷贝见 [mmap
驱动](0434_Driver_Char_mmap.md)。

## 地址概念

``` mermaid
flowchart LR
    A["CPU 虚拟地址 内核线性映射 vmalloc"] -->|"MMU 页表"| B["物理地址"]
    B -->|"可能经 IOMMU 转换"| C["总线地址 DMA 地址 设备看到的地址"]
    D["设备 DMA 引擎"] -->|"发出 DMA 地址"| C
```

图中：

  - CPU 用**虚拟地址**，经 MMU 变成**物理地址**；设备使用的是**总线地址（DMA 地址，`dma_addr_t`）**。
  - 没有 IOMMU 时通常**物理地址 = 总线地址**（可能有固定偏移）；有 **IOMMU**（Intel
    VT-d、AMD-Vi、ARM SMMU）时，总线地址是 IOMMU
    映射出的**IOVA**，设备只能访问被显式映射的内存，增强安全与隔离，见
    [KVM](0298_Linux_Virtualization_KVM.md) 设备直通。
  - **永远不要把虚拟地址或 `virt_to_phys` 的结果直接交给设备**，必须用 DMA API 获得 `dma_addr_t`。

## 两类映射

| 类型  | 一致性（coherent）                                  | 流式（streaming）                                            |
| --- | ---------------------------------------------- | -------------------------------------------------------- |
| 用途  | 设备与 CPU **长期共享**的结构：描述符环、控制块                   | **一次性**传输缓冲：一个网络包、一块磁盘数据                                 |
| API | `dma_alloc_coherent()` / `dma_free_coherent()` | `dma_map_single()` / `dma_unmap_single()`、`dma_map_sg()` |
| 缓存  | 双方总能看到最新值（不缓存或硬件一致）                            | 需要在传输前后**同步缓存**                                          |
| 开销  | 较慢（可能禁用缓存），分配有限                                | 效率高，缓冲可来自任意 `kmalloc`                                    |

表中选择原则：**长期共享的控制结构用一致性映射，数据缓冲用流式映射**。

## 一致性映射

``` c
#include <linux/dma-mapping.h>

dma_set_mask_and_coherent(dev, DMA_BIT_MASK(64));          // 声明设备可寻址位数（64 位；老设备 32 位）
void *ring;
dma_addr_t ring_dma;
ring = dma_alloc_coherent(dev, SZ_4K, &ring_dma, GFP_KERNEL);
// ring：CPU 使用的虚拟地址；ring_dma：写入设备寄存器的地址
writel(lower_32_bits(ring_dma), base + REG_RING_LO);
writel(upper_32_bits(ring_dma), base + REG_RING_HI);
...
dma_free_coherent(dev, SZ_4K, ring, ring_dma);
// devm 版本：dmam_alloc_coherent()
```

## 流式映射（带方向）

``` c
dma_addr_t d = dma_map_single(dev, buf, len, DMA_TO_DEVICE);      // 方向：DMA_TO_DEVICE / FROM_DEVICE / BIDIRECTIONAL
if (dma_mapping_error(dev, d)) return -ENOMEM;                    // 必须检查
writel(d, base + REG_ADDR); writel(len, base + REG_LEN); writel(START, base + REG_CTRL);
/* 等待完成中断 */
dma_unmap_single(dev, d, len, DMA_TO_DEVICE);                     // 取消映射后 CPU 才能安全访问 buf

// 同一块缓冲多次传输、CPU 需要中途读取时：
dma_sync_single_for_cpu(dev, d, len, DMA_FROM_DEVICE);            // 设备→CPU 之前，使缓存失效
dma_sync_single_for_device(dev, d, len, DMA_FROM_DEVICE);         // 把所有权交回设备
```

要点：

  - **所有权**概念：映射期间缓冲归设备，CPU 不要访问；`unmap` 或 `sync_for_cpu` 后归
    CPU。违反会读到旧缓存数据。
  - 缓冲必须来自**可 DMA 的内存**（`kmalloc`、`alloc_pages`、页缓存页）；**不能是栈、`vmalloc`
    地址、`ioremap` 的 I/O 地址**，见
    [虚拟内存](0381_Linux_Kernel_Memory_VirtualMemory.md)。
  - 非连续的多段数据用 **scatter-gather**（`dma_map_sg`、`struct
    scatterlist`），设备一次传输多个片段；有 IOMMU 时还能把物理上不连续的页拼成连续的
    IOVA 范围。

## DMA 引擎框架

SoC 通常有**独立的 DMA 控制器**（不是外设自带的 DMA）。内核的 **dmaengine** 框架让驱动以"通道"请求 DMA
传输：

``` c
struct dma_chan *ch = dma_request_chan(dev, "rx");                 // 设备树 dmas/dma-names 指定
struct dma_async_tx_descriptor *tx = dmaengine_prep_slave_single(ch, buf_dma, len, DMA_DEV_TO_MEM, DMA_PREP_INTERRUPT);
tx->callback = my_dma_done;                                         // 完成回调（在软中断上下文）
dmaengine_submit(tx);
dma_async_issue_pending(ch);                                        // 启动
```

内存到内存拷贝、SPI/I2S/UART 的 DMA 收发常用此接口，见 [SPI](0444_Driver_Hardware_SPI.md)。

## 与 CPU 缓存、dma-buf

  - x86 对 DMA 做**硬件缓存一致**（snoop），驱动较少关心；**ARM/RISC-V**
    常需要软件维护缓存，所以必须严格使用 DMA
    API，不要"凭经验"省略 sync。
  - **dma-buf** 是跨驱动共享缓冲的框架：相机采集的帧可直接被 GPU/编码器使用而**零拷贝**，见 [V4L2
    框架](0450_Driver_Media_V4L2.md)、[DRM 与
    KMS](0453_Driver_Media_DRM.md)。用户态通过 fd 传递，`mmap` 后可 CPU 访问。
  - \*\*CMA（连续内存分配器）\*\*为需要大块物理连续内存的设备（相机、显示）预留区域，见 [伙伴系统与
    slab](0383_Linux_Kernel_Memory_BuddySlab.md)。

## 观察与调试

``` bash
cat /proc/iomem | head                              # 物理地址空间布局
dmesg -T | grep -iE 'dma|iommu|swiotlb|cma'         # 见 dmesg 文章
cat /sys/kernel/debug/dma-api/dump 2>/dev/null      # CONFIG_DMA_API_DEBUG：检查映射错误
cat /proc/meminfo | grep -i cma
lspci -vv | grep -iE 'iommu|ats'                     # 见 lspci
```

`CONFIG_DMA_API_DEBUG=y` 能在**重复映射、忘记
unmap、方向错误、越界**时打印警告，是驱动开发必开的选项。`swiotlb`（弹跳缓冲）用于设备寻址范围不足（如
32 位设备访问高端内存）时拷贝中转，性能有损。

## 常见问题

1.  **数据偶尔错乱/旧数据**：缓存一致性问题：流式映射漏了 `sync`/`unmap`，或用了错误的方向。
2.  **`DMA-API: device driver failed to check map error`**：没有调用
    `dma_mapping_error()`。
3.  **设备无法访问高地址内存**：未设置正确的 DMA mask；32 位设备只能用低 4 GiB，需要 swiotlb 或
    `GFP_DMA32`。
4.  **IOMMU 缺页错误 `DMAR: [DMA Write] Request device ...
    fault`**：设备访问了未映射的地址（驱动 bug 或设备越界），见
    [dmesg](0277_Tools_OS_dmesg.md)。
5.  **能否对栈变量做 DMA**：不能，栈可能在 vmalloc 区且会被重用。
6.  **对用户缓冲做 DMA**：用 `pin_user_pages()` 锁住页，再建立 scatter-gather 映射（如
    RDMA、VFIO）。

## 相关文章

  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [mmap 驱动](0434_Driver_Char_mmap.md)
  - [PCIe](0446_Driver_Hardware_PCIe.md)
  - [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)
