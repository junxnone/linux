-----

| Title     | Linux Perf Fragmentation                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:39Z`                               |
| Updated @ | `2026-12-07T03:57:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/651) |

-----

# 内存碎片分析

内存碎片分两类：**外部碎片**（空闲页被切碎，无法分配大块连续物理内存，如大页、DMA、`order>0`
分配）和**内部碎片**（分配粒度大于实际使用）。系统显示还有很多空闲内存，却报
`page allocation failure: order:N`，多半是外部碎片。伙伴系统见 [伙伴系统与
slab](0383_Linux_Kernel_Memory_BuddySlab.md)。

## 查看碎片

``` bash
cat /proc/buddyinfo
# Node 0, zone Normal  4096 2048 512 128 32 8 2 1 0 0 0
#                       order0 1 2 3 ...  10   → 每个 order 的空闲块数（2^order 页）
cat /proc/pagetypeinfo                    # 按迁移类型（movable/unmovable/reclaimable）
cat /sys/kernel/debug/extfrag/extfrag_index     # -1 表示分配会成功，趋近 1000 表示失败因碎片
cat /sys/kernel/debug/extfrag/unusable_index
grep -E 'compact_(stall|fail|success)|thp_fault_fallback' /proc/vmstat
```

**解读 `buddyinfo`**：高 order（右侧）数字接近 0，而低 order 很多 →
碎片严重，申请大页/大块连续内存将失败或触发整理。

``` mermaid
flowchart LR
    A["内存页被各种分配 长期不可移动页散布"] --> B["空闲页分散 无法合并成大块 buddy"]
    B --> C["高 order 分配失败 大页 THP 回退"]
    C --> D["触发 直接 compaction 内存整理 进程卡顿"]
    D --> E["kcompactd 后台整理 成本 CPU 与延迟"]
```

图中：不可移动的页（内核数据、锁定页）散布在内存里会阻止空闲页合并；失败时内核通过**compaction**整理，但直接整理会让分配进程停顿。

## 缓解

``` bash
echo 1 | sudo tee /proc/sys/vm/compact_memory            # 手动触发整理（会卡顿）
cat /proc/sys/vm/{compaction_proactiveness,min_free_kbytes,extfrag_threshold,watermark_scale_factor}
sudo sysctl vm.min_free_kbytes=262144                    # 提高保留空闲内存，降低碎片与直接回收概率
sudo sysctl vm.compaction_proactiveness=20               # 主动整理（5.9+）
sudo sysctl vm.watermark_scale_factor=100
echo 3 | sudo tee /proc/sys/vm/drop_caches               # 释放页缓存，可暂时缓解（见 [页缓存](0326_Linux_Perf_PageCache.md)）
```

| 手段                   | 说明                                                                                |
| -------------------- | --------------------------------------------------------------------------------- |
| **预留大页**             | 开机预留 HugeTLB（`hugepages=`），避免运行时分配，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md) |
| 关闭/限制 THP            | 碎片导致 `khugepaged`/直接整理卡顿时 `transparent_hugepage=madvise`                          |
| 提高 `min_free_kbytes` | 给内核留余量                                                                            |
| 减少长期占用               | 内存泄漏、slab 无限增长，见 [slabtop](0317_Tools_OS_slabtop.md)                              |
| CMA                  | 为需要连续内存的设备预留，见 [CMA 连续内存](0735_Linux_Kernel_CMA.md)                               |
| 定期重启                 | 长期运行的极端办法                                                                         |

## 诊断步骤

1.  **现象**：`dmesg | grep -E 'page allocation failure|order:'`，见
    [dmesg](0277_Tools_OS_dmesg.md)。
2.  `free -m` 空闲多？`cat /proc/buddyinfo` 高 order 是否为 0？
3.  `vmstat 1` 的 `sy` 高、`compact_stall` 增长 → 直接整理。
4.  `perf top` 或 [火焰图](0649_Linux_Perf_FlameCPU.md) 看是否有
    `compaction_alloc`、`isolate_migratepages`。
5.  对比 `unusable_index`，确认大页失败因碎片。
6.  根据业务选择预留大页/调参。

## 内部碎片

  - slab 对象大小与分配粒度不匹配（`slabtop` 看 `OBJ USE`），可选 slab 合并或调整对象大小。
  - 用户态分配器（glibc ptmalloc）碎片：`malloc_trim`、换
    jemalloc/tcmalloc；`MALLOC_ARENA_MAX`。
  - THP 导致的内存膨胀（bloat）。

## Reference

  - [内核文档
    /proc/buddyinfo](https://docs.kernel.org/filesystems/proc.html)
  - [Compaction](https://docs.kernel.org/admin-guide/sysctl/vm.html)
