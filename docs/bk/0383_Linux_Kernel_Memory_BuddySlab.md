-----

| Title     | Linux Kernel Memory BuddySlab                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:21:37Z`                               |
| Updated @ | `2026-11-30T02:21:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/383) |

-----

# 伙伴系统与 slab

内核需要不断分配和释放内存：整页（驱动缓冲、页缓存、页表）和小对象（`task_struct`、`inode`、`dentry`、`sk_buff`）。Linux
用**两层分配器**：底层的**伙伴系统（buddy allocator）**按**页**为单位管理物理内存；上层的 **slab/SLUB
分配器**在整页之上切分出**固定大小的小对象**。虚拟内存见
[虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)。

## 整体分层

``` mermaid
flowchart TD
    A["kmalloc kfree 小对象 / kmem_cache_alloc 专用对象缓存"] --> B["slab SLUB 分配器：把整页切成同尺寸对象 缓存复用"]
    B --> C["伙伴系统 alloc_pages：按 2 的 order 次方个连续页分配"]
    D["vmalloc：虚拟连续 物理可不连续"] --> C
    C --> E["物理内存：按 NUMA 节点和 zone 组织的页框"]
```

图中：

  - 要整页或多页物理连续内存，直接调 `alloc_pages`（伙伴系统）；要几十到几千字节的小对象，用
    `kmalloc`/`kmem_cache_alloc`（slab），slab 自己向伙伴系统要整页再切分。
  - `vmalloc` 通过页表把离散页拼成虚拟连续区，不要求物理连续，但访问略慢（需页表映射）。
  - 关键结论：**伙伴系统管"页"，slab 管"对象"**，二者共同构成内核内存分配的基础。

## 物理内存的组织：节点与 zone

每个 NUMA 节点（见 [NUMA](0388_Linux_Kernel_Memory_NUMA.md)）内的物理页按用途/寻址能力分成
**zone**：

| zone           | 含义                       |
| -------------- | ------------------------ |
| `ZONE_DMA`     | 低 16 MiB，兼容只能寻址 24 位的老设备 |
| `ZONE_DMA32`   | 低 4 GiB，32 位 DMA 设备      |
| `ZONE_NORMAL`  | 其余可被内核直接映射的内存            |
| `ZONE_MOVABLE` | 只放可迁移页，便于内存热拔插与整理碎片      |

``` bash
cat /proc/zoneinfo | head -40        # 各 zone 的空闲页、水位（min/low/high）
cat /proc/buddyinfo                  # 各 zone 各阶的空闲块数量
cat /proc/pagetypeinfo | head -30    # 按迁移类型细分
```

每个 zone 有三条**水位线**（min/low/high）：空闲页低于 low 时唤醒 `kswapd` 后台回收，低于 min
时分配者要同步回收，见 [内存回收与
kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。

## 伙伴系统：按 2 的幂分配

核心思想：把空闲页按**连续块大小**分成 11 个阶（order 0–10），块含 $2^{order}$ 个连续页（order 0 = 4
KiB，order 10 = 4 MiB），每阶一条空闲链表。

``` mermaid
flowchart LR
    A["请求 order=1（2 页）"] --> B{"order 1 链表有空闲块?"}
    B -->|"有"| C["直接取走"]
    B -->|"没有"| D["向更高阶找：取 order 2 块 拆成两个 order 1 伙伴 一个给请求者 一个放回 order 1 链表"]
    E["释放 order 1 块"] --> F{"它的伙伴也空闲?"}
    F -->|"是"| G["合并成 order 2 块 继续向上尝试合并"]
    F -->|"否"| H["放入 order 1 空闲链表"]
```

图中：

  - **分配**：从所需阶开始找空闲块；没有就取更高阶的块**对半拆分**，一半使用，另一半（"伙伴"）放回对应链表。
  - **释放**：检查伙伴是否空闲，是则**合并**成更高阶，反复进行，从而**重新形成大块、对抗碎片**。
  - 两个块互为伙伴的条件：大小相同、物理地址相邻且合并后对齐到更大阶。伙伴的页框号用异或得到：$\\text{buddy\_pfn} =
    \\text{pfn} \\oplus 2^{order}$。

其中 $\\text{pfn}$ 是块首页的页框号，$\\oplus$ 是按位异或，$order$ 是块的阶；对一个块，翻转其第 $order$
位就得到伙伴的起始页框号。

`/proc/buddyinfo` 示例：

``` text
Node 0, zone   Normal   1200  800  450  210  90  40  20  8  3  1  0
                         order0 1 2 3 4 5 6 7 8 9 10
```

读法：各列是 order 0…10 的**空闲块数**。**右侧（高阶）数量接近 0**
说明**外部碎片严重**：虽然总空闲页多，但找不到连续的大块，高阶分配（如大页、某些驱动的
DMA 缓冲）会失败，触发**内存规整（compaction）**。

## 迁移类型与碎片

为减少碎片，页按**可迁移性**分组：

| 类型                    | 说明                   |
| --------------------- | -------------------- |
| `MIGRATE_UNMOVABLE`   | 内核分配的页，无法移动（页表、slab） |
| `MIGRATE_MOVABLE`     | 用户页、页缓存，可通过迁移（改页表）移动 |
| `MIGRATE_RECLAIMABLE` | 可回收的 slab、可丢弃缓存      |

把相同类型的页聚在一起，使可移动页能被**规整**出大连续块：`echo 1 > /proc/sys/vm/compact_memory`
手动触发，或 `kcompactd` 后台进行，THP 缺页时的规整可能带来延迟，见
[大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)。

## slab / SLUB：小对象缓存

直接用伙伴系统分配几十字节会严重浪费（最小 4 KiB），且频繁分配释放同类对象（如每个进程的 `task_struct`）开销大。slab
的做法：

  - 为每种对象建一个 **`kmem_cache`**，向伙伴系统取整页（称 slab），**预先切成同尺寸对象**；
  - 分配时直接从空闲对象链表取，释放时放回，**对象常保持已构造状态**，复用快且缓存友好；
  - 每 CPU 有本地缓存（per-CPU freelist），**大多数分配无需加锁**。

三种实现：SLAB（历史）、**SLUB**（现在默认，更简单）、SLOB（嵌入式小内存，已移除）；`CONFIG_SLUB`。

``` c
struct kmem_cache *c = kmem_cache_create("my_obj", sizeof(struct my_obj), 0, SLAB_HWCACHE_ALIGN, NULL);
struct my_obj *o = kmem_cache_alloc(c, GFP_KERNEL);
kmem_cache_free(c, o);
kmem_cache_destroy(c);

void *p = kmalloc(200, GFP_KERNEL);     // 通用：从 kmalloc-256 缓存分配（向上取整到 2 的幂档位）
kfree(p);
```

`kmalloc` 使用一组**通用缓存**（`kmalloc-8`、`-16`、`-32` …
`-8192`），请求大小向上取整到最近档位，所以 200 字节实际占
256 字节（有内部碎片）。大于约 8 KiB 的 `kmalloc` 直接走伙伴系统。

``` bash
sudo cat /proc/slabinfo | head          # 各缓存的对象数、大小
sudo slabtop -o -s c | head -15         # 按占用排序，见 slabtop 与 smem 文章
grep -E 'Slab|SReclaimable|SUnreclaim' /proc/meminfo
ls /sys/kernel/slab/ | head             # SLUB 的每缓存属性
```

## GFP 标志：告诉分配器能做什么

| 标志                                     | 含义                                                                   |
| -------------------------------------- | -------------------------------------------------------------------- |
| `GFP_KERNEL`                           | 常规：**可以睡眠**，可触发回收/IO；进程上下文使用                                         |
| `GFP_ATOMIC`                           | **不能睡眠**（中断/自旋锁内），可使用保留内存，更易失败，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md) |
| `GFP_NOWAIT` / `GFP_NOIO` / `GFP_NOFS` | 禁止等待 / 禁止发起 IO / 禁止进入文件系统（避免回收路径递归死锁）                                |
| `GFP_USER` / `GFP_HIGHUSER_MOVABLE`    | 用户页分配                                                                |
| `__GFP_ZERO`                           | 清零                                                                   |
| `__GFP_NOWARN`、`__GFP_RETRY_MAYFAIL`   | 失败行为控制                                                               |

在原子上下文用错标志（`GFP_KERNEL`）会触发 `BUG: sleeping function called from invalid
context`，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。

## 观察与排错

``` bash
dmesg | grep -iE 'page allocation failure|order:'     # 高阶分配失败日志，见 dmesg 文章
cat /proc/vmstat | grep -E 'compact|pgalloc|allocstall'
sudo bpftrace -e 'tracepoint:kmem:mm_page_alloc { @[args->order] = count(); }'     # 按阶统计页分配，见 eBPF 与 bpftrace
sudo bpftrace -e 'kprobe:kmem_cache_alloc { @[comm] = count(); }'
echo 1 | sudo tee /proc/sys/vm/compact_memory         # 手动规整
```

内核泄漏的线索是 `SUnreclaim` 持续增长；开启 `slub_debug`、`kmemleak` 可定位，见 [slabtop 与
smem](0317_Tools_OS_slabtop.md)、[KASAN 与
lockdep](0465_Driver_Debug_KASAN.md)。

## 常见问题

1.  **`page allocation failure: order:4`**：碎片导致没有连续的 order 4 块；增大
    `vm.min_free_kbytes`、触发规整，或驱动改用 `vmalloc`/分散列表。
2.  **总空闲很多却分配失败**：见高阶块数量（`buddyinfo` 右侧为 0）。
3.  **`kmalloc` 能申请多大**：受 `KMALLOC_MAX_SIZE` 限制（通常 4 MiB），更大用 `vmalloc`
    或 CMA。
4.  **slab 占用很大**：`dentry`/`inode` 缓存可回收，见 [inode 与
    dentry](0392_Linux_Kernel_InodeDentry.md)；不可回收增长则可能泄漏。
5.  **用户态 `malloc` 与它们的关系**：用户态堆最终通过缺页向伙伴系统要页，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## 相关文章

  - [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)
  - [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)
  - [slabtop 与 smem](0317_Tools_OS_slabtop.md)
  - [free 与 available](0316_Tools_OS_free.md)
