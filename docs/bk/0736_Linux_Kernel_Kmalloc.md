-----

| Title     | Linux Kernel Kmalloc                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:55Z`                               |
| Updated @ | `2026-12-07T03:51:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/736) |

-----

# vmalloc 与 kmalloc

内核代码需要内存时，常用 **`kmalloc`**（物理连续、基于 slab）和
**`vmalloc`**（虚拟连续、物理可不连续）。选对分配器关乎**性能、可靠性、能否
DMA**。背景见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)。

## 对比

| 项目      | `kmalloc`                      | `vmalloc`           |
| ------- | ------------------------------ | ------------------- |
| 物理连续    | **是**                          | 否（虚拟地址连续，由多个不连续页拼成） |
| 大小限制    | 通常 ≤ 4MB（受 `KMALLOC_MAX_SIZE`） | 可很大（受 vmalloc 地址空间） |
| 速度      | **快**，直接线性映射，无需新页表             | 慢：建立页表、TLB、分配多页     |
| 用于 DMA  | **可以**（`GFP_DMA` 区域）           | **不可**              |
| 缓存/TLB  | 利用大页线性映射，TLB 友好                | 小页映射，TLB 压力大        |
| 可在原子上下文 | `GFP_ATOMIC` 可以                | **不可**（可能睡眠）        |

``` mermaid
flowchart TD
    A["需要内核内存"] --> B{"大小 与 是否要物理连续"}
    B -->|小 且 需 DMA 或 原子上下文| C["kmalloc GFP_KERNEL GFP_ATOMIC"]
    B -->|大块 只在 CPU 访问| D["vmalloc 或 kvmalloc"]
    B -->|不确定 先尝试连续| E["kvmalloc 先 kmalloc 失败回退 vmalloc"]
    B -->|按对象大小固定 频繁分配| F["kmem_cache_create 专用 slab"]
```

图中：默认用 `kmalloc`；大块且不要求连续时用 `vmalloc`；`kvmalloc` 兼顾两者；固定大小对象用专用 slab 缓存。

## API

``` c
void *p = kmalloc(size, GFP_KERNEL);          // 可能睡眠，进程上下文
void *q = kzalloc(size, GFP_KERNEL);          // 清零
void *a = kmalloc(size, GFP_ATOMIC);          // 不睡眠，中断/自旋锁内；可用内存池有限，易失败
kfree(p);
void *v = vmalloc(1 << 24);  vfree(v);        // 16MB
void *k = kvmalloc(size, GFP_KERNEL);  kvfree(k);   // 首选的"通用大块"接口
void *arr = kvmalloc_array(n, sizeof(*arr), GFP_KERNEL);   // 防乘法溢出
struct kmem_cache *c = kmem_cache_create("my_obj", sizeof(struct my_obj), 0, SLAB_HWCACHE_ALIGN, NULL);
void *o = kmem_cache_alloc(c, GFP_KERNEL);
```

## GFP 标志要点

| 标志                                     | 含义                            |
| -------------------------------------- | ----------------------------- |
| `GFP_KERNEL`                           | 可睡眠、可回收、可文件系统/IO（进程上下文默认）     |
| `GFP_ATOMIC`                           | 不睡眠，可动用保留内存                   |
| `GFP_NOWAIT`                           | 不睡眠、不回收                       |
| `GFP_NOIO` / `GFP_NOFS`                | 避免递归进入 IO / 文件系统（存储驱动、文件系统内部） |
| `GFP_DMA` / `GFP_DMA32`                | 低端 DMA 区域（16MB / 4GB）         |
| `__GFP_ZERO`                           | 清零                            |
| `__GFP_NOWARN` / `__GFP_RETRY_MAYFAIL` | 失败不告警 / 努力但可失败                |
| `GFP_USER`/`GFP_HIGHUSER_MOVABLE`      | 用户页分配                         |

## 常见问题

  - **碎片导致 kmalloc 大块失败**：`page allocation failure: order:5`，见
    [内存碎片分析](0651_Linux_Perf_Fragmentation.md)；改用 `kvmalloc`
    或缩小单次分配。
  - 在**中断/自旋锁**中使用 `GFP_KERNEL` 会睡眠 → BUG（`might_sleep` 检查，需
    `CONFIG_DEBUG_ATOMIC_SLEEP`）。
  - `vmalloc` 内存**不能用于 DMA**，需 `dma_alloc_coherent`，见
    [DMA](0442_Driver_Hardware_DMA.md)、[CMA
    连续内存](0735_Linux_Kernel_CMA.md)。
  - 检查泄漏：`kmemleak`（[kmemleak](0858_Linux_Debug_kmemleak.md)）、`slabtop`、`/proc/slabinfo`、`/proc/vmallocinfo`。

<!-- end list -->

``` bash
sudo slabtop -o | head ; grep -E 'Slab|SReclaimable|SUnreclaim|VmallocUsed' /proc/meminfo
sudo head /proc/vmallocinfo
sudo cat /proc/buddyinfo
```

slab 监控见 [slabtop](0317_Tools_OS_slabtop.md)；设备驱动里的分配见 [内核内存分配
API](0803_Linux_Driver_KernelAlloc.md)。

## Reference

  - [内核文档
    memory-allocation](https://docs.kernel.org/core-api/memory-allocation.html)
