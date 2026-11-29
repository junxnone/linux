-----

| Title     | Tools OS slabtop                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:11Z`                               |
| Updated @ | `2026-11-29T17:13:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/317) |

-----

# slabtop 与 smem

`free` 只给出内存的总体数字。要回答"**内存到底被谁用掉了**"，需要更细的工具：**slabtop**
查看**内核**对象缓存（slab）的占用，**smem**
以更公平的方式统计**每个进程**的内存（PSS）。两者分别回答"内核吃了多少"和"各进程吃了多少"。

## 为什么 ps/top 的内存数字不准

进程的内存统计有几种口径，因为物理页可能被**多个进程共享**（共享库、fork 后的写时复制页）：

| 指标         | 含义                         | 问题                                   |
| ---------- | -------------------------- | ------------------------------------ |
| VSZ / VIRT | 虚拟地址空间大小                   | 包含未实际使用、未映射到物理内存的部分，通常远大于实际          |
| RSS / RES  | 常驻物理内存                     | **共享页被每个进程完整计入**，多个进程相加会重复计算（大于真实总和） |
| USS        | 进程**独占**的物理内存              | 不含共享部分，低估                            |
| **PSS**    | 比例分摊：独占页全算 + 共享页按共享进程数平均分摊 | **各进程 PSS 之和等于实际使用量**，最公平            |

``` mermaid
flowchart LR
    S["共享库 libc 占 2 MB 被 4 个进程共享"] --> A["RSS：每个进程各计 2 MB 共 8 MB 重复"]
    S --> P["PSS：每个进程各计 0.5 MB 共 2 MB 准确"]
```

图中：

  - 同一个共享库的 2 MB 物理页被 4 个进程映射：RSS 口径下每个进程都算 2 MB，四个进程一加就多算了；PSS
    口径下每个进程只分摊 0.5 MB，总和与真实占用一致。
  - 关键结论：要统计**一组进程**（如所有 Chrome 进程）总共用了多少内存，用 **PSS**（smem），不要把 RSS 相加。

## smem：按进程、用户、映射统计

``` bash
sudo apt install smem
smem -tk                              # 按进程，单位自动（k=带单位），-t 总计
smem -rtk                             # 按 PSS 降序（-r 逆序）
smem -s pss -r -k | head              # 同上，更明确
smem -u -tk                           # 按用户汇总
smem -m -tk                           # 按映射（库/文件）汇总
smem -w -tk                           # 系统内存整体视图（内核、缓存、空闲）
smem -P chrome -tk                    # 匹配进程名（正则）
smem -c "pid user command uss pss rss" -k
```

输出示例：

``` text
  PID User     Command                         Swap      USS      PSS      RSS
 4321 alice    /usr/lib/firefox/firefox           0   612.4M   680.1M   920.0M
 5678 alice    /usr/bin/python3 worker.py         0   210.2M   215.7M   260.5M
-------------------------------------------------------------------------------
   92 3                                          0     3.1G     3.3G     4.5G
```

读法：排序以 **PSS** 为准；`USS` 是该进程退出后**一定能释放**的内存；`RSS`
仅作参考。同类进程很多时按命令分组统计更有意义。

## /proc 里的底层数据

``` bash
cat /proc/4321/status | grep -E 'VmRSS|VmSize|VmSwap|RssAnon|RssFile|RssShmem'
cat /proc/4321/smaps_rollup           # 汇总的 Pss / Shared / Private 统计
awk '/^Pss:/ {s+=$2} END {print s " kB"}' /proc/4321/smaps    # 手工计算 PSS，见 awk 文章
```

见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)；进程地址空间见
[进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)。

## slabtop：内核对象缓存

内核频繁分配固定大小的对象（`inode`、`dentry`、`task_struct`、网络缓冲区……），为避免碎片并加速分配，使用
**slab 分配器**为每种对象建立缓存池，见 [伙伴系统与
slab](0383_Linux_Kernel_Memory_BuddySlab.md)。`free` 里这些内存算在 `used` 或
`buff/cache` 中（可回收的 slab），而**不属于任何进程**，因此 `ps`/`smem` 都看不到，需要 `slabtop`：

``` bash
sudo slabtop                          # 交互式，类似 top
sudo slabtop -o                       # 输出一次后退出
sudo slabtop -o -s c | head -20       # -s c：按缓存总大小排序
sudo slabtop -s a                     # 按活动对象数排序
sudo cat /proc/slabinfo | head        # 原始数据
grep -E 'Slab|SReclaimable|SUnreclaim' /proc/meminfo
```

输出示例：

``` text
 Active / Total Objects (% used)    : 3158812 / 3267911 (96.7%)
 Active / Total Slabs (% used)      : 85412 / 85412 (100.0%)
 Active / Total Caches (% used)     : 132 / 190 (69.5%)
 Active / Total Size (% used)       : 780.3M / 812.0M (96.1%)

  OBJS ACTIVE  USE OBJ SIZE  SLABS OBJ/SLAB CACHE SIZE NAME
1200000 1180000  98%    0.19K  60000       20    240000K dentry
 900000  870000  96%    0.94K  ...                      ext4_inode_cache
```

| 列                 | 含义                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `OBJS` / `ACTIVE` | 对象总数 / 正在使用的对象数                                                                                     |
| `USE`             | 使用率                                                                                                 |
| `OBJ SIZE`        | 单个对象大小                                                                                              |
| `CACHE SIZE`      | 该缓存占用的总内存                                                                                           |
| `NAME`            | 缓存名：`dentry`（目录项）、`*_inode_cache`（inode）、`kmalloc-*`（通用分配）、`task_struct`、`TCP`、`sock_inode_cache` 等 |

## 内核内存的诊断

| 现象                                 | 可能原因                                                                                             |
| ---------------------------------- | ------------------------------------------------------------------------------------------------ |
| `dentry`、`inode_cache` 很大          | 遍历了大量文件（`find /`、备份、扫描），属**可回收**缓存，内存紧张时会释放，见 [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md) |
| `kmalloc-*`、`task_struct` 持续增长且不回收 | 可能是内核或驱动的内存泄漏，或进程/线程泄漏                                                                           |
| `SUnreclaim` 持续增长                  | **不可回收**的内核内存增加，是需要警惕的信号                                                                         |
| `sock_inode_cache`、`TCP` 很大        | 大量连接/套接字，见 [ss](0266_Tools_Networks_ss.md)                                                       |
| `buffer_head`、`radix_tree_node`    | 页缓存相关结构，与缓存文件量相关                                                                                 |

``` bash
# 持续观察不可回收 slab 是否增长（泄漏迹象）
watch -n 10 "grep -E 'SUnreclaim|SReclaimable' /proc/meminfo"      # 见 watch 文章
sudo grep -E '^(kmalloc|dentry|inode)' /proc/slabinfo | sort -k3 -nr | head
# 清理可回收的 dentry/inode 缓存（仅测试用途）
echo 2 | sudo tee /proc/sys/vm/drop_caches
```

`drop_caches` 的取值含义：1 = 页缓存，2 = dentry 和 inode，3 = 全部；**不要在生产环境定期执行**，见
[文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)。

## 把全部拼起来

``` mermaid
flowchart TD
    T[物理内存总量] --> K["内核：slab 页表 内核栈 驱动缓冲 → slabtop /proc/meminfo"]
    T --> P["进程：匿名页 + 文件映射 → smem PSS"]
    T --> C["页缓存与缓冲 → free buff/cache"]
    T --> F[空闲]
```

图中：

  - 物理内存最终分为内核占用、进程占用、页缓存和空闲四块；`free` 给出总览，`smem` 展开"进程"部分，`slabtop`
    展开"内核"部分。
  - 当 `used` 很大但所有进程的 PSS 之和远小于它，剩下的差额大概率在**内核**（slab、页表、驱动）——此时用
    `slabtop` 查找。
  - 完整的泄漏排查流程见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。

## 常见问题

1.  **`slabtop: Permission denied`**：读取 `/proc/slabinfo` 需要 root。
2.  **`smem` 总量与 `free` 不一致**：`smem -w` 显示整体划分，注意缓存、内核、共享内存的统计差异。
3.  **进程 RSS 加起来比总内存还大**：共享页被重复计算，用 PSS。
4.  **`kmalloc-*` 看不出是谁用的**：开启 slab 调试/`slub_debug`，或用 `kmemleak`、eBPF
    追踪分配，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)。
5.  **想知道容器各自占用**：看 cgroup 的 `memory.stat`，见 [cgroup
    内存限制](0321_Linux_Perf_CgroupMemory.md)。
6.  **GPU/驱动占用的内存**：不在普通进程统计里，可能在 `Shmem`、`SUnreclaim`
    或专用接口（`nvidia-smi`）。

## 相关文章

  - [free 与 available](0316_Tools_OS_free.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
  - [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)
  - [ps 与 pstree](0246_Tools_Process_ps.md)
