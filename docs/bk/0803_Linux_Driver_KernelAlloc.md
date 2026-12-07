-----

| Title     | Linux Driver KernelAlloc                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:00Z`                               |
| Updated @ | `2026-12-07T03:46:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/803) |

-----

# 内核内存分配 API

驱动里分配内存要根据**用途**选
API：普通对象、物理连续、DMA、用户可见、托管（devres）。选错会造成**死锁、睡眠错误、泄漏、碎片**。底层原理见
[伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)、[vmalloc 与
kmalloc](0736_Linux_Kernel_Kmalloc.md)。

## 选择表

| 需求            | API                                                                                           |
| ------------- | --------------------------------------------------------------------------------------------- |
| 小对象（\<页大小）    | `kmalloc` / `kzalloc` / `kcalloc`                                                             |
| 数组（防溢出）       | `kmalloc_array`、`kcalloc`、`kvmalloc_array`                                                    |
| 大块、不要求物理连续    | `vmalloc`、`kvmalloc`（先 kmalloc 失败回退 vmalloc）                                                  |
| 固定大小的频繁对象     | `kmem_cache_create` + `kmem_cache_alloc`（slab 缓存）                                             |
| 整页            | `alloc_pages(gfp, order)`、`__get_free_pages`                                                  |
| **设备 DMA 缓冲** | `dma_alloc_coherent`、`dma_map_single`（流式）、`dmam_alloc_coherent`                               |
| **随设备自动释放**   | **devm\_**\*：`devm_kzalloc`、`devm_kmalloc_array`，见 [devres 托管资源](0814_Linux_Driver_devres.md) |
| 复制用户缓冲        | `memdup_user`、`vmemdup_user`、`strndup_user`                                                   |
| 高对齐/小粒度池      | `dma_pool_create`（小的 DMA 描述符）                                                                 |
| per-CPU       | `alloc_percpu`，见 [per-CPU 变量](0763_Linux_Kernel_PerCPU.md)                                    |
| 内存池（保证分配不失败）  | `mempool_create`（保留最小数量，用于存储路径）                                                               |

## GFP 标志规则

``` c
void *p = kzalloc(sizeof(*p), GFP_KERNEL);     // 进程上下文，可睡眠
void *q = kzalloc(sizeof(*q), GFP_ATOMIC);      // 中断/自旋锁内：不睡眠，易失败
void *r = kzalloc(n, GFP_NOIO);                 // 存储/块路径：避免递归进入 IO
void *s = kzalloc(n, GFP_NOFS);                 // 文件系统内部
```

| 上下文                   | 可用标志                                                    |
| --------------------- | ------------------------------------------------------- |
| 进程上下文，无锁              | `GFP_KERNEL`                                            |
| 持自旋锁、中断、软中断           | `GFP_ATOMIC`/`GFP_NOWAIT`                               |
| 内存回收路径（块设备、文件系统、网络存储） | `GFP_NOIO`/`GFP_NOFS`，或用 `memalloc_noio_save()` 作用域 API |
| 需要 DMA 低端内存           | `GFP_DMA`/`GFP_DMA32`（现代用 DMA API 代替）                   |

**一定检查返回值**，`NULL` 时返回 `-ENOMEM`，并在出错路径释放已分配资源（`goto err` 模式或 devm）。

## 典型 probe 写法

``` c
static int my_probe(struct platform_device *pdev) {
    struct my_dev *d = devm_kzalloc(&pdev->dev, sizeof(*d), GFP_KERNEL);     // 随设备解绑自动释放
    if (!d) return -ENOMEM;
    d->buf = dmam_alloc_coherent(&pdev->dev, SZ, &d->dma, GFP_KERNEL);        // 同样托管
    if (!d->buf) return -ENOMEM;
    d->wq = alloc_workqueue("my", WQ_UNBOUND, 0);                              // 非托管资源要手动清理
    if (!d->wq) return -ENOMEM;
    platform_set_drvdata(pdev, d);
    return 0;
}
```

## 内存泄漏与调试

``` bash
sudo cat /proc/slabinfo | head ; sudo slabtop -o | head
grep -E 'Slab|SUnreclaim|VmallocUsed|Percpu' /proc/meminfo
echo scan | sudo tee /sys/kernel/debug/kmemleak ; sudo cat /sys/kernel/debug/kmemleak       # 见 [kmemleak](0858_Linux_Debug_kmemleak.md)
# 启动参数：slub_debug=FZPU（红区/毒化/用户跟踪）；CONFIG_KASAN，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)
sudo cat /sys/kernel/debug/page_owner 2>/dev/null | head       # page_owner=on
```

## 注意事项

  - `kmalloc` 大小受限（`KMALLOC_MAX_SIZE`，约 4MB），且大块易受碎片影响，见
    [内存碎片分析](0651_Linux_Perf_Fragmentation.md)。
  - 分配的内存**默认不清零**（`kzalloc` 清零），防止信息泄露/未初始化问题。
  - `kfree(NULL)` 安全；释放后置 `NULL`。
  - 释放与 **RCU** 读者：`kfree_rcu()`，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)。
  - `vmalloc` 内存**不可用于 DMA**，且不要在原子上下文使用。
  - 流式 DMA 映射要**成对 `dma_unmap_*`**，见 [DMA](0442_Driver_Hardware_DMA.md)。

## Reference

  - [内核文档
    memory-allocation](https://docs.kernel.org/core-api/memory-allocation.html)
  - [DMA API 指南](https://docs.kernel.org/core-api/dma-api-howto.html)
