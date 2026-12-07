-----

| Title     | Linux Kernel Folio                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:19Z`                               |
| Updated @ | `2026-12-07T03:50:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/731) |

-----

# folio 与大页面

**folio** 是 Linux 内存管理的新抽象：表示**一组物理连续、按 2 的幂对齐的页**（可以是 1
页，也可是大页），避免对"复合页的尾页"的歧义。目标是让页缓存、回写、回收**以更大粒度**工作，降低每页开销（5.16
起逐步推进，Matthew Wilcox 主导）。

## 为什么需要

``` mermaid
flowchart LR
    A["旧模型 struct page 既可能是 头页 也可能是 尾页 API 要处理复合页"] --> B["bug 与性能开销 compound_head 到处调用"]
    C["新模型 struct folio 保证是头页 或 单页"] --> D["页缓存 以 folio 为单位 大块 IO 与 LRU 操作"]
```

图中：函数参数用 `struct folio *` 即可确定它不是尾页，省去重复的 `compound_head()`，类型层面消除一类错误。

| 项目     | page             | folio                             |
| ------ | ---------------- | --------------------------------- |
| 大小     | 4KB（`PAGE_SIZE`） | 2^order 页（4KB…数 MB）               |
| 尾页问题   | 需要判断             | 不会是尾页                             |
| 页缓存条目  | 一页一项             | 一个 folio 一项（大 folio 减少 XArray 项数） |
| 回收/LRU | 按页               | 按 folio，一次处理多页                    |

## 收益

  - **页缓存大 folio**：ext4、XFS、Btrfs、NFS 支持后，读写以 folio
    为粒度，减少元数据与锁操作，吞吐提升明显（顺序 IO
    尤其）。
  - **匿名内存 mTHP（multi-size THP，6.8+）**：除 2MB THP 外还有 16KB–1MB
    的中等大页，减少碎片与内存膨胀，见 [THP 与 HugePages
    调优](0652_Linux_Perf_THP.md)。
  - 缺页可一次映射多个 PTE（`fault-around`、`set_ptes`）。
  - 降低 LRU、回收、迁移的 per-page 开销，见 [内存回收与
    kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。

## 查看与配置

``` bash
grep -E 'AnonHugePages|FileHugePages|FilePmdMapped|ShmemHugePages' /proc/meminfo
ls /sys/kernel/mm/transparent_hugepage/hugepages-*/enabled       # 各尺寸 mTHP 开关
echo always | sudo tee /sys/kernel/mm/transparent_hugepage/hugepages-64kB/enabled
grep thp /proc/vmstat | head
# 文件系统大 folio 支持：XFS/ext4 新内核默认可用，LBS（block size > page size）
cat /proc/kpageflags 与 tools/mm/page-types   # 页标志统计
```

## 开发者视角

``` c
struct folio *folio = filemap_get_folio(mapping, index);
if (!IS_ERR(folio)) {
    size_t nr = folio_nr_pages(folio);              // 页数
    void *addr = kmap_local_folio(folio, 0);
    /* ... */
    folio_put(folio);
}
folio_lock(folio); folio_mark_dirty(folio); folio_unlock(folio);
```

文件系统与驱动逐步从 `page` API（如 `find_get_page`、`SetPageDirty`）迁移到 `folio`
API（`filemap_get_folio`、`folio_mark_dirty`）。

## 注意

  - 大 folio 提高吞吐但可能增加**内存占用与延迟抖动**（拆分、整理），与
    [内存碎片分析](0651_Linux_Perf_Fragmentation.md) 相关。
  - 内核代码里要区分 `folio_nr_pages()`，不要假设单页。
  - 相关：[页缓存](0384_Linux_Kernel_Memory_PageCache.md)、[MGLRU](0732_Linux_Kernel_MGLRU.md)、[伙伴系统与
    slab](0383_Linux_Kernel_Memory_BuddySlab.md)。

## Reference

  - [内核文档 folio](https://docs.kernel.org/mm/physical_memory.html)
  - [Memory folios (LWN)](https://lwn.net/Articles/849538/)
