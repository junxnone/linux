-----

| Title     | Linux Kernel Memory Reclaim                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:21:47Z`                               |
| Updated @ | `2026-11-30T02:21:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/385) |

-----

# 内存回收与 kswapd

物理内存是有限的。当空闲内存不足时，内核必须**回收**一部分页（丢弃缓存、写回脏页、把匿名页换出到
swap）来满足新的分配。负责这件事的是**后台回收线程 kswapd**
与**直接回收（direct reclaim）**。这套机制决定了系统在内存压力下**是平滑运行还是卡顿**。分配器见 [伙伴系统与
slab](0383_Linux_Kernel_Memory_BuddySlab.md)。

## 触发：水位线

每个 zone 有三条水位线（`/proc/zoneinfo` 的 `min`/`low`/`high`）：

``` mermaid
flowchart TD
    A["空闲页数 持续减少"] --> B["低于 low 水位：唤醒 kswapd 后台异步回收 不阻塞应用"]
    B --> C["回收直到高于 high 水位 kswapd 休眠"]
    A --> D["仍快速下降 低于 min 水位：分配者自己执行直接回收 同步阻塞"]
    D --> E["直接回收仍失败 回收 规整 多次重试 最终触发 OOM Killer"]
```

图中：

  - **kswapd** 是每个 NUMA 节点一个的内核线程（`kswapd0`、`kswapd1`）。空闲页跌破 **low**
    就被唤醒，**后台**回收到 **high**，应用感觉不到。
  - 如果应用分配得太快、kswapd 来不及，空闲页跌到 **min**，**分配请求者自己**就要同步回收（**direct
    reclaim**）——此时应用线程被阻塞，表现为**延迟尖刺**。
  - 实在回收不出来才走 OOM，见 [OOM
    killer](0390_Linux_Kernel_Memory_OOMKiller.md)、[OOM
    分析](0320_Linux_Perf_OOM.md)。
  - `vm.min_free_kbytes` 决定 min 水位的大小（low/high 由它派生）：调大让 kswapd
    更早工作，减少直接回收，但保留更多空闲内存。

<!-- end list -->

``` bash
grep -E 'min|low|high' /proc/zoneinfo | head -12
cat /proc/sys/vm/min_free_kbytes
cat /proc/sys/vm/watermark_scale_factor          # low/high 相对 min 的间隔（默认 10，即 0.1%）
ps -eo pid,comm,pcpu | grep kswapd
```

## 回收什么

内核按页类型和"冷热"选择回收对象：

| 页类型                                | 回收方式                                                                  | 代价            |
| ---------------------------------- | --------------------------------------------------------------------- | ------------- |
| **干净的文件页**（页缓存，磁盘上有副本）             | **直接丢弃**，需要时再从磁盘读                                                     | 最低，优先         |
| **脏的文件页**                          | 先**写回**磁盘，再回收                                                         | 需 I/O         |
| **匿名页**（堆、栈，没有磁盘副本）                | 写到 **swap** 后回收（无 swap 则无法回收）                                         | 需 I/O，且可能再被读回 |
| **可回收的 slab**（`dentry`、`inode` 缓存） | 通过 shrinker 回调释放，见 [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md) | 低             |
| 内核不可回收内存、`mlock` 页、页表              | 不可回收                                                                  | —             |

选择策略：基于 **LRU**（最近最少使用）：每个 zone/节点有文件页与匿名页各自的 active/inactive 链表，回收从
**inactive 尾部**扫描：被引用过的页晋升回 active，没被引用的页被回收。较新内核（6.1+）的
\*\*MGLRU（Multi-Gen LRU）\*\*把页按"代"分组，判断冷热更准、开销更低、对工作集估计更好（`echo y >
/sys/kernel/mm/lru_gen/enabled`）。

## swappiness：文件页与匿名页的权衡

``` bash
cat /proc/sys/vm/swappiness              # 默认 60，范围 0–200（较新内核）
sudo sysctl vm.swappiness=10
```

它控制回收时**倾向回收匿名页（换出）还是文件页（丢缓存）**：值越大越愿意换出匿名页，保留更多文件缓存；值越小越保护匿名页（让应用内存常驻），优先丢缓存。数据库/缓存服务常设较小值（1–10）；0
不是"禁用 swap"，只是极不情愿换出；要彻底禁用用 `swapoff`/不配置 swap，见 [增加
Swap](0083_Ubuntu_IncreaseSwap.md)、[sysctl
参数](0357_Linux_Kernel_sysctl.md)。

## 观察回收活动

``` bash
grep -E 'pgscan|pgsteal|pgrefill|allocstall|kswapd' /proc/vmstat
# pgscan_kswapd     kswapd 扫描的页数
# pgsteal_kswapd    kswapd 成功回收的页数
# pgscan_direct     直接回收扫描的页数（> 0 且增长 → 应用在被拖慢）
# allocstall_normal 进入直接回收的次数
# pgmajfault        回收后又被访问导致的主缺页（抖动迹象）
sar -B 1                                  # pgscank/s pgscand/s pgsteal/s %vmeff，见 sar 文章
vmstat 1                                  # si/so 换页，见 vmstat 文章
cat /proc/pressure/memory                 # PSI：some/full 的停顿百分比
sudo bpftrace -e 'tracepoint:vmscan:mm_vmscan_direct_reclaim_begin { @[comm] = count(); }'   # 谁在做直接回收，见 eBPF 与 bpftrace
```

**回收效率 `%vmeff`** = `pgsteal / pgscan`：接近 100%
说明扫描的页大多都能回收（轻松）；很低说明扫描了大量页却回收不出（热页多，**内存紧张/抖动**）。

PSI（压力停顿信息）是最直接的指标：`memory some avg10` 表示最近 10
秒内**至少有一个任务因等内存而停顿**的时间百分比，持续
\> 几个百分点意味着真实压力，`full` 表示所有任务都停顿。`systemd-oomd`/`earlyoom` 据此在内核 OOM
前介入，见 [OOM 分析](0320_Linux_Perf_OOM.md)。

## 抖动（thrashing）

当**工作集大于可用物理内存**时，刚被回收的页马上又被需要，导致不断换出/读回，系统几乎只在做 I/O：`si/so` 与
`pgmajfault` 居高不下，CPU `wa` 高，响应极慢。对策：增加内存、减少工作集（减小缓存/并发）、用 cgroup
限制失控的应用（`memory.high` 让它自己先被限流）、使用
[zswap](0386_Linux_Kernel_Memory_zswap.md) 压缩换页，见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)。

## 内存规整（compaction）

回收释放了页，但页可能很**零散**；要满足高阶（连续大块）分配，内核还需要**规整**——把可迁移页挪到一端，攒出连续空闲块（`kcompactd`），见
[伙伴系统与
slab](0383_Linux_Kernel_Memory_BuddySlab.md)。透明大页缺页时的"直接规整"可能带来较大延迟，见
[大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)。

## cgroup 内的回收

cgroup 的 `memory.high`/`memory.max`（见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)）会触发**该 cgroup 范围内的回收**：超过
high 的任务被限流并回收自己的页；达到 max 回收失败则 cgroup OOM。这样**一个容器的内存压力不会波及整机**。

## 调优与注意

| 调整                          | 说明                                                                                 |
| --------------------------- | ---------------------------------------------------------------------------------- |
| `vm.min_free_kbytes`        | 增大使 kswapd 更早启动，减少直接回收引起的尖刺；过大浪费内存，建议适度（如总内存的 1% 内）                                |
| `vm.watermark_scale_factor` | 加大 kswapd 的"提前量"                                                                   |
| `vm.swappiness`             | 文件/匿名回收倾向                                                                          |
| `vm.vfs_cache_pressure`     | 回收 dentry/inode 缓存的倾向（默认 100），见 [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md) |
| `vm.zone_reclaim_mode`      | NUMA 本地优先回收（多数场景设 0）                                                               |
| `vm.overcommit_memory`      | 分配承诺策略，见 [OOM 分析](0320_Linux_Perf_OOM.md)                                          |
| THP `defrag`                | 控制缺页时是否直接规整                                                                        |
| 不要定期 `drop_caches`          | 掩盖问题且降低性能，见 [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)                   |

## 常见问题

1.  **`kswapd0` 占用高 CPU**：内存持续紧张，在不停回收；找谁在分配内存，增加内存或限制应用。
2.  **应用偶发长停顿**：直接回收（`allocstall`）或 THP 规整；调大 `min_free_kbytes`、关闭 THP
    defrag。
3.  **有 swap 但还是 OOM**：swap 也耗尽，或回收速度跟不上分配速度。
4.  **没有 swap 的服务器内存压力更突兀**：匿名页无处可去，只能丢文件缓存，缓存丢光后直接 OOM；少量 swap 或 zswap
    提供缓冲。
5.  **容器里 `free` 看不出压力**：看 cgroup 的 `memory.events`、`memory.pressure`。

## 相关文章

  - [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)
  - [交换与 zswap](0386_Linux_Kernel_Memory_zswap.md)
  - [OOM killer](0390_Linux_Kernel_Memory_OOMKiller.md)
  - [free 与 available](0316_Tools_OS_free.md)
