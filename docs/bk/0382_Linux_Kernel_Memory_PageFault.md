-----

| Title     | Linux Kernel Memory PageFault                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:15:25Z`                               |
| Updated @ | `2026-11-30T02:15:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/382) |

-----

# 缺页异常

**缺页异常（page fault）**是 CPU
在翻译虚拟地址时发现"**这个页当前不可用**"而触发的**同步异常**，交给内核处理。名字里带"异常"，但它**大多数情况下是正常、必要的机制**：内核的**按需分页、写时复制、文件映射、换入换出、栈扩展**都靠它实现。只有**非法访问**才会导致程序崩溃（SIGSEGV）。虚拟内存的整体机制见
[虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)。

## 什么时候发生

MMU 翻译地址时遇到以下情形之一，就触发缺页异常：

| 情形                           | PTE 状态                      |
| ---------------------------- | --------------------------- |
| 页**还没有分配**物理内存（按需分页）         | Present = 0（PTE 为空）         |
| 页**已被换出**到交换区                | Present = 0，PTE 内记录 swap 位置 |
| 页是**文件映射**，还没读入页缓存           | Present = 0                 |
| **写**一个只读的页（写时复制、或非法写）       | Present = 1 但 R/W = 0       |
| 用户态访问**内核页** / 在 **NX 页上执行** | 权限位不符                       |
| 访问**根本不存在**的地址（空指针、野指针）      | 地址不在任何 VMA 内                |

CPU 把出错的**虚拟地址**（x86 放在 `CR2` 寄存器）和**错误码**（读/写、用户/内核、是否 Present
等）交给内核的缺页处理程序。

## 处理流程

``` mermaid
flowchart TD
    A["CPU 访问虚拟地址 页表不允许 触发 page fault 异常 CR2=出错地址"] --> B["内核 exc_page_fault → handle_mm_fault"]
    B --> C{"地址属于某个 VMA 吗"}
    C -->|"否"| D{"是栈扩展范围 紧邻栈 VMA 下方?"}
    D -->|"是"| E["扩展栈 VMA 分配页 继续"]
    D -->|"否"| F["非法访问：向进程发送 SIGSEGV"]
    C -->|"是"| G{"访问类型与 VMA 权限相符吗 例如写只读 VMA"}
    G -->|"否"| F
    G -->|"是"| H{"PTE 状态"}
    H -->|"PTE 为空 匿名区域"| I["do_anonymous_page：分配零页"]
    H -->|"PTE 为空 文件映射"| J["do_read_fault/do_fault：从页缓存取页 必要时读盘"]
    H -->|"已换出"| K["do_swap_page：从交换区读回"]
    H -->|"写保护 COW 页"| L["do_wp_page / do_cow_fault：复制页后让写继续"]
    I --> M["设置 PTE 返回用户态 重新执行出错指令"]
    J --> M
    K --> M
    L --> M
```

图中：

  - 内核先根据出错地址查 **VMA**（见
    [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)）：不在任何
    VMA 且不是合法的栈扩展 → **SIGSEGV**；在 VMA 但权限不符 → 也是 SIGSEGV。
  - 合法访问则根据 PTE 的状态走不同分支：**匿名页首次访问**分配零页、**文件页**从页缓存读、**换出页**从 swap
    读回、**写时复制**复制页。
  - 处理完成后更新页表，**返回用户态，重新执行引起缺页的那条指令**，程序毫不知情地继续运行——所以缺页对应用透明。

## 缺页的分类

| 类型                      | 含义                                     | 代价              | 例子                                 |
| ----------------------- | -------------------------------------- | --------------- | ---------------------------------- |
| **次缺页（minor fault）**    | 需要的数据**已在内存中**，只需建立/修正页表映射，**无磁盘 I/O** | 约 0.1–几 μs      | 匿名页首次访问（分配零页）、页缓存已有该页、COW 复制、共享页映射 |
| **主缺页（major fault）**    | 需要**从磁盘读取**数据（文件页不在缓存、换入 swap）         | **毫秒级**（磁盘 I/O） | 首次读取大文件映射、从 swap 换回                |
| **无效缺页（invalid fault）** | 访问非法地址或权限错误                            | —               | 空指针、野指针、写只读区域 → **SIGSEGV/SIGBUS** |

观察：

``` bash
ps -o pid,min_flt,maj_flt,cmd -p <pid>              # 累计次缺页 / 主缺页，见 ps 文章
/usr/bin/time -v ./myprog 2>&1 | grep -E 'faults'    # Minor (reclaiming a frame) page faults / Major (requiring I/O) page faults
cat /proc/<pid>/stat | awk '{print "minflt=" $10, "majflt=" $12}'
pidstat -r 1                                          # minflt/s majflt/s，见 pidstat 文章
sar -B 1                                              # fault/s majflt/s pgscank/s ... 见 sar 文章
perf stat -e page-faults,minor-faults,major-faults ./myprog        # 见 perf stat 文章
grep -E 'pgfault|pgmajfault' /proc/vmstat             # 系统累计
```

**怎么解读**：

  - **次缺页数很高很常见**，尤其程序启动、大量 `malloc` 后首次写入、`fork`
    之后写入时（COW）。每次几百纳秒到几微秒，数量大（每秒几十万）才可能成为开销。
  - **主缺页**表示发生了磁盘 I/O，**延迟敏感**：持续出现说明工作集超出物理内存（正在换页）或在读冷文件，需要关注 [free 与
    available](0316_Tools_OS_free.md)、[vmstat](0307_Tools_OS_vmstat.md)
    的 `si/so`。

## 典型场景

### 1\. 按需分页（demand paging）

``` c
char *p = malloc(1 << 30);      // 申请 1 GiB：只建立 VMA，RSS 几乎不变
memset(p, 1, 1 << 30);          // 首次写入每一页：每页一次 次缺页 → 分配物理页（共 262144 次）
```

`malloc` 立刻返回并不意味着内存已被占用；`RSS` 随首次访问逐页增长。这也是内存"超额分配"可行的基础，见 [OOM
分析](0320_Linux_Perf_OOM.md)、[sysctl 参数](0357_Linux_Kernel_sysctl.md)
的 `overcommit`。

### 2\. 写时复制（COW）

`fork` 后父子共享物理页并标为只读；任一方首次**写**时触发缺页，内核复制该页给写入者，见 [fork exec
clone](0368_Linux_Kernel_ForkExecClone.md)。

### 3\. 文件映射与程序加载

`exec` 一个程序、`mmap`
一个文件时，只建立映射，**并不读入文件**；访问某页时才触发缺页，从**页缓存**取（若未缓存则读磁盘，主缺页）。所以大程序启动后只加载"实际用到的页"。**预读**会批量读取相邻页以减少缺页次数，见
[页缓存](0384_Linux_Kernel_Memory_PageCache.md)、[mmap 与
brk](0389_Linux_Kernel_Memory_mmap.md)。

### 4\. 栈自动扩展

访问栈下方紧邻的地址会触发缺页，内核检查在 `ulimit -s` 范围内则**扩展栈**；超出则 SIGSEGV（栈溢出，如无限递归）。

### 5\. 换入（swap-in）

匿名页曾被换出，再次访问触发缺页，从 swap 读回，见 [交换与
zswap](0386_Linux_Kernel_Memory_zswap.md)。

## 非法访问：SIGSEGV 与 SIGBUS

| 信号          | 原因                                             |
| ----------- | ---------------------------------------------- |
| **SIGSEGV** | 地址不在有效 VMA，或权限不符（写只读、执行不可执行、用户态访问内核地址）         |
| **SIGBUS**  | 地址有效但**无法提供数据**：映射的文件被截断（访问超过文件末尾）、硬件内存错误、对齐问题 |

内核记录：

``` bash
dmesg -T | grep -i segfault
# myprog[1234]: segfault at 0 ip 0000555555555139 sp 00007ffe... error 6 in myprog[555555554000+1000]
```

`segfault at 0` 表示出错地址是 0（空指针）；`error 6` 是错误码位：bit0=0 页不存在、bit1=1
写访问、bit2=1 用户态 → 用户态对**不存在的页的写**（`error 4` 是读，`error 7`
是对已存在页的写权限违例）。结合 `ip`（出错指令地址）用 `addr2line` 或
[gdb](0243_Tools_gdb.md)/[core dump](0349_Linux_Debug_CoreDump.md)
定位代码，见 [valgrind](0319_Tools_valgrind.md)。

## 缺页的性能影响与优化

| 问题                    | 优化                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 大量次缺页（启动、大块首次写入）      | 预先"触碰"内存（`MAP_POPULATE`、`madvise(MADV_POPULATE_WRITE)`、`mlockall`）；使用**大页**（每页覆盖 2 MiB，缺页次数减少 512 倍），见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md) |
| 延迟敏感程序被缺页打扰           | `mlockall(MCL_CURRENT\|MCL_FUTURE)` 锁定内存并预触碰，见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)                                            |
| 主缺页多（读冷文件）            | 预热（`vmtouch -t`、`cat file > /dev/null`）、`readahead`、`posix_fadvise(WILLNEED)`，见 [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)                   |
| 内存紧张导致换页              | 增加内存、限制工作集、调整 `vm.swappiness`，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)                                                                    |
| `fork` 后 COW 缺页多      | 子进程尽快 `exec`；Redis 等使用大页后 COW 单位变大（要权衡）                                                                                                                |
| 缺页路径的锁竞争（`mmap_lock`） | 多线程同时缺页/`mmap` 竞争进程级锁；新内核用 **per-VMA 锁**（6.4+）改善                                                                                                       |

## 追踪缺页

``` bash
sudo perf record -e page-faults -c 1 -g -p <pid> -- sleep 5 && sudo perf report    # 哪些代码触发缺页，见 perf record 与 report
sudo perf trace -F all -p <pid>                                                     # 缺页事件（-F all）
sudo bpftrace -e 'software:page-faults:1 { @[comm, ustack] = count(); }'            # 按进程/用户栈统计，见 eBPF 与 bpftrace
sudo bpftrace -e 'tracepoint:exceptions:page_fault_user { @[comm] = count(); }'
sudo trace-cmd record -e exceptions:page_fault_user -p <pid> sleep 3                # 见 ftrace 与 trace-cmd
```

## 与内核代码中的缺页

内核态也可能缺页：访问用户指针时（`copy_from_user`）用户页可能未映射/已换出，内核通过\*\*异常表（exception
table）\*\*机制捕获，转为返回 `-EFAULT`，而不是崩溃，见 [copy\_to\_user 与
copy\_from\_user](0432_Driver_Char_CopyUser.md)；内核自己的非法访问才是 **oops**，见
[oops 与 panic 分析](0462_Driver_Debug_Oops.md)。

## 常见问题

1.  **缺页异常是 bug 吗**：绝大多数不是，是正常机制；只有导致 SIGSEGV 的无效缺页才是程序错误。
2.  **`majflt` 持续增长**：在频繁读磁盘（映射文件冷、或在换页），查 `iostat`、`vmstat`，见 [iostat
    详解](0323_Tools_OS_iostat_Detail.md)。
3.  **程序启动慢**：大量主缺页（二进制/库不在缓存），第二次启动变快就是页缓存的效果。
4.  **Java/大堆程序启动后 RSS 逐步上升**：按需分页，可用 `-XX:+AlwaysPreTouch` 预先触碰。
5.  **`SIGBUS` 在 mmap 文件上**：文件被别的进程截断后访问已被移除的页；需要处理或避免。
6.  **透明大页造成偶发延迟**：缺页时的大页整理（compaction）耗时，对延迟敏感的服务可关闭 THP，见
    [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)。

## 相关文章

  - [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)
  - [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)
  - [mmap 与 brk](0389_Linux_Kernel_Memory_mmap.md)
  - [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)
