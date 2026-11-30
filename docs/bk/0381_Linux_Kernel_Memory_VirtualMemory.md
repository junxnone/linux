-----

| Title     | Linux Kernel Memory VirtualMemory                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:15:20Z`                               |
| Updated @ | `2026-11-30T02:15:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/381) |

-----

# 虚拟内存与页表

**虚拟内存**让每个进程拥有一个**独立的、连续的、巨大的地址空间**，而实际的物理内存是共享、有限且零散的。CPU 的
**MMU（内存管理单元）**在每次内存访问时，把进程使用的**虚拟地址**翻译成**物理地址**，翻译规则存放在**页表**中。这套机制带来：进程间**隔离**、**内存超额分配**（换页）、**按需分配**、**共享**（库、共享内存）、**文件映射**、**写时复制**。进程视角的地址布局见
[进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)。

## 为什么需要虚拟内存

| 问题（没有虚拟内存）         | 虚拟内存的解决                  |
| ------------------ | ------------------------ |
| 进程可随意读写他人/内核内存，不安全 | 每个进程独立地址空间，访问权限由页表控制     |
| 程序必须知道自己装载到哪个物理地址  | 每个程序都从固定的虚拟地址开始，装载位置无关   |
| 物理内存必须**连续**才能分配大块 | 虚拟连续、物理可离散，由页表拼接         |
| 内存总量 = 物理内存        | 可以超额：不常用的页换出到磁盘（swap）    |
| 无法共享               | 多个进程的页表指向同一物理页（共享库、共享内存） |

## 分页：基本单位是页

内存被划分为固定大小的**页（page）**，x86-64 默认 **4
KiB**。虚拟地址空间分成**虚拟页**，物理内存分成**页框（page
frame）**，页表记录"虚拟页 → 页框"的映射。

一个虚拟地址分为两部分：**页号**（找到页）与**页内偏移**（页内位置）：

$$ \\text{VA} = (\\text{virtual page number}) \\parallel
(\\text{offset}), \\qquad \\text{PA} = (\\text{page frame number})
\\parallel (\\text{offset}) $$

其中：

  - $\\text{VA}$ / $\\text{PA}$：虚拟地址 / 物理地址。
  - 页内偏移 $\\text{offset}$：对 4 KiB 页是低 **12 位**（$2^{12} =
    4096$），翻译前后**不变**。
  - $\\text{virtual page number}$：高位部分，用来**查页表**得到 $\\text{page frame
    number}$（物理页框号）。
  - 翻译只改变高位部分，低 12 位直接拼接。

## 多级页表（x86-64，4 级）

48 位虚拟地址用 **4 级页表**翻译（每级索引 9 位，共 36 位 + 12 位偏移）：

``` mermaid
flowchart TD
    VA["虚拟地址 48 位：PGD 索引 9 位 | PUD 索引 9 位 | PMD 索引 9 位 | PTE 索引 9 位 | 页内偏移 12 位"] --> CR3["CR3 寄存器：当前进程的 PGD（顶级页表）物理地址"]
    CR3 --> PGD["PGD 页全局目录：用 PGD 索引选一项 得到 PUD 表地址"]
    PGD --> PUD["PUD 页上级目录：用 PUD 索引选一项 得到 PMD 表地址"]
    PUD --> PMD["PMD 页中间目录：用 PMD 索引选一项 得到 PTE 表地址"]
    PMD --> PTE["PTE 页表项：用 PTE 索引选一项 得到 物理页框号 + 权限位"]
    PTE --> PA["物理地址 = 页框号 拼接 页内偏移"]
```

图中：

  - 每一级页表本身占一个 4 KiB 页，含 512 个 8 字节表项（$512 = 2^9$），由 9 位索引选择其一。
  - MMU 从 **CR3** 找到顶级表，依次用 4 段索引走完 4 级，最终的 **PTE**
    给出物理页框号；再拼上页内偏移得到物理地址。
  - **稀疏性**：没有被使用的地址区间，对应的下级页表根本**不存在**（顶级表项标为"无效"），所以巨大的 128 TiB
    地址空间只需少量页表，按需创建。
  - 内核代码里的命名：`pgd_t`、`p4d_t`（5 级时）、`pud_t`、`pmd_t`、`pte_t`；Linux 4.14
    起支持 **5 级页表**（57 位地址，128 PiB，`CONFIG_X86_5LEVEL`），用于超大内存机器。
  - 其他架构：ARM64 同样 4 级（4 KiB 页，48 位）；RISC-V 有 Sv39/Sv48/Sv57。

## 页表项（PTE）里有什么

x86-64 的 PTE（64 位）：

| 位     | 名称                 | 含义                                                                                    |
| ----- | ------------------ | ------------------------------------------------------------------------------------- |
| 0     | **P**（Present）     | 1 = 页在物理内存中；0 = 不在（未分配或已换出），访问触发 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)        |
| 1     | **R/W**            | 0 只读，1 可写                                                                             |
| 2     | **U/S**            | 0 仅内核可访问，1 用户态也可访问（用户/内核隔离的关键，见 [用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)）       |
| 5     | **A**（Accessed）    | 被访问过（硬件置位），页面回收据此判断冷热，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)           |
| 6     | **D**（Dirty）       | 被写过（硬件置位），换出/写回前需写盘                                                                   |
| 7     | PS                 | 在 PMD/PUD 项中表示**大页**（2 MiB / 1 GiB），见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md) |
| 12–51 | 页框号                | 物理页框地址（高位）                                                                            |
| 63    | **NX**（No eXecute） | 1 = 不可执行（W^X、防代码注入）                                                                   |

Present=0 时，其余位可被内核**自由使用**，例如记录页在 swap 的位置（交换项）。权限由**所有级别的权限位取交集**决定。

## TLB：翻译缓存

走 4 级页表要访问 4 次内存，太慢。CPU 内有 **TLB（Translation Lookaside
Buffer）**缓存最近的翻译结果（虚拟页号 → 页框号+权限），命中则**无需走页表**：

``` mermaid
flowchart LR
    A["访问虚拟地址"] --> B{"TLB 命中?"}
    B -->|"是 约 1 个周期"| C["得到物理地址 访问内存/缓存"]
    B -->|"否 TLB miss"| D["硬件页表遍历 page walk 最多 4 次内存访问"]
    D --> E["把翻译填入 TLB"]
    E --> C
```

图中：

  - TLB 命中率通常 \> 99%，所以虚拟内存的开销很小；`TLB miss` 时由硬件（x86/ARM）自动遍历页表，页表项本身也会被
    CPU 数据缓存缓存。
  - **切换进程**时 CR3 改变，旧翻译失效：为避免每次全刷 TLB，现代 CPU 用 **PCID/ASID**（地址空间标识符）给
    TLB 项打标签，可保留多个进程的翻译。
  - 修改页表后必须**刷新相关 TLB 项**（`invlpg`），多核时还要通过 **TLB
    shootdown**（核间中断）通知其他核，是
    `munmap`、`mprotect`、页回收时的开销来源。
  - 应用层面：频繁访问大量分散的页会导致 TLB miss 增多，**使用大页**可显著减少，见
    [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)；用
    `perf stat -e dTLB-load-misses` 观察，见 [CPU 缓存与 perf
    计数器](0315_Linux_Perf_CPUCache.md)。

## 内核如何管理

### 每个进程的页表

  - 进程的页表根（`pgd`）存在 `mm_struct`（见
    [task\_struct](0367_Linux_Kernel_TaskStruct.md)、[进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)）；调度到该进程时，内核把
    `mm->pgd` 的物理地址加载到 **CR3**。
  - **内核空间**的页表项在所有进程中相同（共享内核映射）；用户空间部分各不相同。
  - **KPTI**（页表隔离，缓解
    Meltdown）：用户态运行时使用的页表只含极少量内核页，进入内核时切换到完整页表，增加了系统调用/中断的开销，见
    [系统调用路径](0364_Linux_Kernel_Syscall.md)。

### 物理内存的管理

物理页由 `struct page`（每个页框一个，约 64 字节）描述，包含引用计数、标志、所属映射等；全部放在
`mem_map`/`vmemmap` 数组中。物理页的分配由**伙伴系统**负责，小对象由 **slab** 负责，见 [伙伴系统与
slab](0383_Linux_Kernel_Memory_BuddySlab.md)；**页缓存**让文件页也成为普通页，见
[页缓存](0384_Linux_Kernel_Memory_PageCache.md)。

### 直接映射（direct map）

内核把全部物理内存线性映射到内核虚拟地址的一段（`PAGE_OFFSET` 起），`__va(pa)`/`__pa(va)`
就是简单的加减偏移，让内核能快速访问任意物理页；`kmalloc`
返回的就是这一区域的地址（物理连续）。`vmalloc`
则在另一区域分配**虚拟连续、物理不连续**的内存。

## 页表占用多少内存

页表本身消耗内存。进程映射的地址范围越**分散**、越**大**，页表越多：

``` bash
grep -E 'VmPTE|PageTables' /proc/<pid>/status /proc/meminfo
# VmPTE:     120 kB          某进程的页表占用
# PageTables:  45000 kB      全系统页表占用
```

按 4 KiB 页映射 $S$ 字节，需要的 **PTE 页数**约为 $S/(4\\text{KiB} \\times 512) =
S/2\\text{MiB}$ 个页（每个 PTE 页覆盖 2 MiB），即页表约占被映射内存的 $8/4096 \\approx
0.2%$。映射 1 TiB 数据（4 KiB 页）页表约 2 GiB；每个共享这块内存的**进程**都有自己的页表，所以"1000
个进程映射同一块 100 GiB 共享内存"页表很大——这是数据库使用大页的重要原因之一。

## 观察页表与映射

``` bash
cat /proc/<pid>/maps | head                          # VMA（虚拟区域），不含页表细节，见 进程的虚拟地址空间
sudo cat /proc/<pid>/pagemap | xxd | head            # 每页的映射信息（pfn、present、swapped、soft-dirty；需要 root 才显示 pfn）
grep -E 'AnonPages|Mapped|PageTables|Slab|Hugepages' /proc/meminfo     # 见 free 与 available 文章
vmstat 1                                             # si/so 换页、缺页相关
sudo perf stat -e dTLB-load-misses,iTLB-load-misses -p <pid> -- sleep 5      # TLB miss，见 perf stat 文章
cat /sys/kernel/mm/transparent_hugepage/enabled      # 透明大页
getconf PAGE_SIZE                                    # 页大小（4096）
```

用户态可通过 `/proc/<pid>/pagemap` 把虚拟地址换算为物理页框号（需 CAP\_SYS\_ADMIN），工具
`pagemap`、`page-types` 在内核源码 `tools/vm/` 中。

## 换页（swap）与按需分页

虚拟内存可以超过物理内存，原因是**按需分页（demand paging）**与**换页**：

  - `malloc`/`mmap` 只建立虚拟区域（VMA），**不分配物理页**；首次访问时才触发缺页，内核当场分配，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。
  - 物理内存紧张时，内核把**不常用的匿名页**写到交换区，将其 PTE 设为 Present=0 并记录 swap
    位置；再次访问时缺页，从磁盘读回，见 [内存回收与
    kswapd](0385_Linux_Kernel_Memory_Reclaim.md)、[交换与
    zswap](0386_Linux_Kernel_Memory_zswap.md)、[增加
    Swap](0083_Ubuntu_IncreaseSwap.md)。
  - **文件映射页**可以直接丢弃（有磁盘副本），不需换出，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)。

## 写时复制与共享

页表使得**共享**极其高效：`fork` 时父子页表都指向同一物理页（标为只读），写入时再分离（COW），见 [fork exec
clone](0368_Linux_Kernel_ForkExecClone.md)；共享库的代码页被所有进程共享；`mmap(MAP_SHARED)`
与 [共享内存](0087_Linux_IPC_SharedMemory.md) 也是页表指向同一页。

## 常见问题

1.  **虚拟地址和物理地址是什么关系**：由页表决定的任意映射，不存在固定换算（除了内核的直接映射区）。
2.  **页表很占内存**：大量进程映射大块共享内存时，考虑大页（页表缩小 512 倍）。
3.  **TLB miss 很多导致变慢**：访问模式分散或工作集大；用大页、提高局部性。
4.  **`Segmentation fault` 与页表的关系**：访问的虚拟地址没有有效映射（Present=0 且不在合法
    VMA）或权限不符，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。
5.  **虚拟机里的页表**：客户机页表（GVA→GPA）加宿主页表（GPA→HPA），硬件用 **EPT/NPT** 做两级翻译，TLB
    miss 代价更高，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)。
6.  **32 位系统的 4 GiB 限制**：32 位虚拟地址只有 4 GiB（用户 3 GiB / 内核 1 GiB），PAE
    扩展物理地址但单进程虚拟空间仍受限；64 位基本不再受此困扰。

## 相关文章

  - [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)
  - [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)
  - [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
