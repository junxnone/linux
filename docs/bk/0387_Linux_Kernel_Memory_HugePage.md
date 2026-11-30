-----

| Title     | Linux Kernel Memory HugePage                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:21:57Z`                               |
| Updated @ | `2026-11-30T02:21:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/387) |

-----

# 大页与透明大页

默认内存页是 4 KiB。管理大量内存时，页太小带来两个问题：**页表很大**、**TLB 覆盖范围太小（TLB miss 多）**，见
[虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)。\*\*大页（huge
page）\*\*用更大的页（x86-64 上 **2 MiB** 或 **1 GiB**）来映射，一个 TLB 项覆盖的内存大 512 倍（或
262144 倍），显著提升大内存程序（数据库、虚拟机、HPC、JVM）的性能。

## 好处与代价

| 好处              | 说明                                                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 减少 **TLB miss** | 同样 TLB 容量覆盖的内存大得多，访问大工作集更快（常有 5–30% 提升）                                                                                        |
| 页表更小            | 2 MiB 页省掉最后一级页表（PTE 级），页表内存下降 512 倍                                                                                            |
| 缺页更少            | 一次缺页建立 2 MiB 映射                                                                                                                |
| 代价              | **内存浪费**（稀疏使用的 2 MiB 区域也占满）、**分配需要连续的 2 MiB 物理内存**（碎片时失败/需规整，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)）、**换出粒度变大** |

## 两种使用方式

| 方式                                    | 说明                                          |
| ------------------------------------- | ------------------------------------------- |
| **显式大页（HugeTLB / hugetlbfs）**         | 管理员**预留**一批大页，应用显式使用；预留的内存**不会被换出、不参与普通分配** |
| **透明大页（THP, Transparent Huge Pages）** | 内核**自动**在合适时把连续的普通页合并/直接分配为 2 MiB 页，应用无需修改  |

## 显式大页（HugeTLB）

``` bash
cat /proc/meminfo | grep -i huge
# HugePages_Total:  512
# HugePages_Free:   512
# HugePages_Rsvd:     0
# Hugepagesize:    2048 kB
sudo sysctl -w vm.nr_hugepages=1024                 # 预留 1024 个 2 MiB 页（共 2 GiB），尽量在启动早期做，减少碎片问题
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
# 1 GiB 页：启动参数 hugepagesz=1G hugepages=16 default_hugepagesz=1G，见 内核启动参数
grep -i hugepages /proc/sys/vm/nr_hugepages* ; ls /sys/kernel/mm/hugepages/
```

使用（任选其一）：

``` c
void *p = mmap(NULL, 2<<20, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS|MAP_HUGETLB, -1, 0);   // 匿名大页
// 或挂载 hugetlbfs 后 open/mmap 文件：mount -t hugetlbfs none /mnt/huge
// SysV 共享内存：shmget(..., SHM_HUGETLB)
```

数据库（Oracle、PostgreSQL `huge_pages=on`）、DPDK、QEMU/KVM（`-mem-path
/dev/hugepages`，见 [KVM 与
QEMU](0298_Linux_Virtualization_KVM.md)）常用。特点：**预留即占用**（`free`
里显示已用），且不能被其他用途使用或换出；预留不足时 `mmap` 失败。

## 透明大页（THP）

``` bash
cat /sys/kernel/mm/transparent_hugepage/enabled
# always [madvise] never
cat /sys/kernel/mm/transparent_hugepage/defrag
# always defer defer+madvise [madvise] never
grep -E 'AnonHugePages|ShmemHugePages|FileHugePages' /proc/meminfo
grep thp /proc/vmstat | head
```

| `enabled` 取值 | 含义                                                        |
| ------------ | --------------------------------------------------------- |
| `always`     | 所有符合条件的匿名内存区域都尝试使用大页                                      |
| `madvise`    | **只有**应用 `madvise(MADV_HUGEPAGE)` 标记的区域使用（折中，**多数发行版默认**） |
| `never`      | 禁用                                                        |

工作方式：

``` mermaid
flowchart TD
    A["缺页：匿名内存区域 对齐的 2 MiB 范围"] --> B{"THP 允许 且 能拿到 2 MiB 连续物理内存?"}
    B -->|"是"| C["直接分配一个 2 MiB 大页 一次缺页映射整个范围"]
    B -->|"否 碎片"| D["回退到普通 4 KiB 页 视 defrag 设置 可能先规整 再试"]
    E["khugepaged 后台线程：扫描已有普通页区域 条件满足时合并成大页 collapse"]
```

图中：

  - THP 在**缺页时**尝试直接给 2 MiB 页，失败则回退 4 KiB；另有后台线程 **khugepaged**
    把已存在的、满足条件的普通页**合并**成大页。
  - `defrag` 控制缺页时**是否同步规整内存**以凑连续块：`always`
    会直接阻塞规整（可能造成**延迟尖刺**）；`madvise`/`defer`
    更温和。
  - 大页被部分取消映射/换出时会\*\*拆分（split）\*\*回普通页。

## THP 的利弊与建议

| 场景                                                  | 建议                                                                           |
| --------------------------------------------------- | ---------------------------------------------------------------------------- |
| 通用服务器/桌面                                            | 默认（`madvise`）即可                                                              |
| **数据库**（Redis、MongoDB、Couchbase、部分 Oracle 场景）       | 厂商常建议**关闭 THP**（`never`）：fork 后写时复制变成复制 2 MiB（延迟高、内存暴涨）、规整造成延迟抖动；改用显式大页（若支持） |
| 大内存科学计算、JVM（`-XX:+UseTransparentHugePages`）、内存分析型负载 | 可开启 `madvise`/`always`，常有显著收益                                                |
| 延迟敏感服务                                              | 关闭或 `defrag=never/defer`，避免直接规整停顿                                            |

``` bash
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
# 永久：启动参数 transparent_hugepage=never，或 systemd tmpfiles、tuned 配置，见 内核启动参数
```

典型的 THP 问题表现：`khugepaged` 或 `kcompactd` 占 CPU、应用偶发长停顿、RSS
比预期大（大页占满）、容器内存统计偏大。

## 观察 TLB 收益

``` bash
sudo perf stat -e dTLB-load-misses,dTLB-loads,iTLB-load-misses -p <pid> -- sleep 10      # 见 perf stat 文章
grep -E 'thp_fault_alloc|thp_collapse_alloc|thp_split|thp_fault_fallback' /proc/vmstat      # THP 分配成功/回退/拆分
grep AnonHugePages /proc/<pid>/smaps_rollup                                                 # 某进程用了多少 THP
```

`thp_fault_fallback` 增长说明拿不到连续大页（碎片），可尝试规整 `echo 1 >
/proc/sys/vm/compact_memory`。

## 大页与其他机制的关系

| 机制       | 关系                                                                                                                   |
| -------- | -------------------------------------------------------------------------------------------------------------------- |
| 缺页       | 大页缺页一次映射 2 MiB，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)                                                       |
| NUMA     | 大页分配在访问节点，跨节点迁移代价大，见 [NUMA](0388_Linux_Kernel_Memory_NUMA.md)                                                        |
| cgroup   | THP 计入 memory cgroup；大页预留（hugetlb）有独立的 cgroup 控制器 `hugetlb.2MB.max`，见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md) |
| 回收与 swap | THP 换出前先拆分；显式大页不可换出，见 [交换与 zswap](0386_Linux_Kernel_Memory_zswap.md)                                                 |
| 页缓存      | 文件大页（`CONFIG_READ_ONLY_THP_FOR_FS`、large folio）在新内核逐步支持，见 [页缓存](0384_Linux_Kernel_Memory_PageCache.md)               |
| 虚拟化      | 宿主机用大页作客户机内存，可减少两级页表（EPT）的 TLB miss，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)                                 |

## 常见问题

1.  **预留大页失败（`HugePages_Total` 小于设置值）**：内存碎片，无法凑够连续块；启动早期预留（内核参数）或先规整。
2.  **预留后可用内存"消失"**：预留的大页不再供普通分配，`free` 显示已占用。
3.  **数据库开了大页仍报 `could not map hugepage`**：预留数量不够，或进程的 `memlock` 限制，见
    [ulimit](0041_Tools_OS_ulimit.md)；PostgreSQL 的 `huge_pages` 需预留 ≥
    共享内存。
4.  **THP 导致 RSS 虚高**：稀疏访问的区域被整页分配；改 `madvise` 或关闭。
5.  **容器内改 THP 设置**：它是全局参数，只能在宿主机改。
6.  **1 GiB 页怎么用**：需要 CPU 支持 `pdpe1gb`，启动时预留，适合超大内存应用与 DPDK。

## 相关文章

  - [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)
  - [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)
  - [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)
  - [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)
