-----

| Title     | Linux Kernel AddressSpace                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:28Z`                               |
| Updated @ | `2026-11-29T17:50:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/371) |

-----

# 进程的虚拟地址空间

每个进程都以为自己**独占整个内存**：有一段从 0 开始的、连续的、巨大的地址空间，程序里的指针都是这个空间里的**虚拟地址**。内核与
MMU
硬件把虚拟地址**翻译**成物理地址，这就是**虚拟内存**。它让进程相互隔离、程序不用关心物理内存布局、内存可以超额使用（换页）、文件可以直接映射。翻译机制见
[虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)，本文关注**一个进程的地址空间里有什么、怎么布局**。

## 典型布局（x86-64 用户空间）

``` mermaid
flowchart TD
    A["高地址 0x7fff...：栈 stack 向下增长 局部变量 函数调用帧 环境变量 参数"] --> B["mmap 区 向下增长：共享库 libc.so 匿名映射 文件映射 线程栈 vDSO vvar"]
    B --> C["未映射的大空洞"]
    C --> D["堆 heap 向上增长：malloc brk 分配"]
    D --> E[".bss 未初始化全局数据 与 .data 已初始化全局数据"]
    E --> F[".text 代码段 只读可执行 与 .rodata 只读数据"]
    F --> G["低地址 0x400000 起 程序加载处 0 页不映射 用于捕获空指针"]
```

图中：

  - 从低到高：**代码段
    `.text`**（程序指令，只读可执行）、**`.rodata`**（常量）、**`.data`**（已初始化全局变量）、**`.bss`**（未初始化全局变量，启动时清零）、**堆（heap）**（向上增长，`malloc`
    的来源）、**mmap
    区**（共享库、文件映射、大块匿名内存，通常自上而下分配）、**栈（stack）**（向下增长，局部变量与调用帧）。
  - 地址 0 附近不映射：解引用空指针会触发缺页并被内核转为 SIGSEGV，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。
  - 现代系统默认开启 **ASLR**（地址空间布局随机化）：栈、堆、mmap 基址、共享库、vDSO
    每次运行都有随机偏移，增加攻击难度；PIE
    可执行文件的代码段位置也随机，见
    [vDSO](0365_Linux_Kernel_vDSO.md)。

## 查看进程的地址空间

``` bash
cat /proc/self/maps                       # 当前进程的映射（每行一个区域）
cat /proc/1234/maps | head -20
pmap -x 1234 | head -30                   # 更易读，含 RSS，见 内存泄漏排查
cat /proc/1234/smaps | less               # 每个区域的详细统计（Rss Pss Shared Private Swap…）
cat /proc/1234/status | grep -E 'Vm|Rss'
```

`/proc/<pid>/maps` 的格式：

``` text
地址范围                  权限 偏移     设备  inode      路径
55d8a2c00000-55d8a2c01000 r--p 00000000 08:02 131090     /usr/bin/cat
55d8a2c01000-55d8a2c06000 r-xp 00001000 08:02 131090     /usr/bin/cat
55d8a3e7b000-55d8a3e9c000 rw-p 00000000 00:00 0          [heap]
7f1c3a000000-7f1c3a1bd000 r-xp 00000000 08:02 262150     /lib/x86_64-linux-gnu/libc.so.6
7ffd1a2f0000-7ffd1a311000 rw-p 00000000 00:00 0          [stack]
7ffd1a3f5000-7ffd1a3f9000 r--p 00000000 00:00 0          [vvar]
7ffd1a3f9000-7ffd1a3fb000 r-xp 00000000 00:00 0          [vdso]
```

| 字段                                   | 含义                                     |
| ------------------------------------ | -------------------------------------- |
| 地址范围                                 | 该区域的起止虚拟地址（页对齐）                        |
| 权限                                   | `r` 读、`w` 写、`x` 执行、`p` 私有（写时复制）/`s` 共享 |
| 偏移 / 设备 / inode / 路径                 | 若是**文件映射**，对应文件与文件内偏移；匿名映射则为 `0`、无路径   |
| `[heap]`、`[stack]`、`[vdso]`、`[vvar]` | 特殊区域标记                                 |

权限组合说明了内容性质：`r-xp` 是代码、`rw-p` 是数据/堆/栈、`r--p` 是只读数据。**W^X
原则**：现代系统避免同时可写可执行的区域（防止代码注入）。

## 内核中的表示：mm\_struct 与 VMA

``` mermaid
flowchart LR
    T["task_struct.mm"] --> M["mm_struct：进程的整个地址空间 pgd 页表根 各段边界 start_brk brk start_stack"]
    M --> V1["vm_area_struct：.text 区域"]
    M --> V2["vm_area_struct：heap"]
    M --> V3["vm_area_struct：libc 映射"]
    M --> V4["vm_area_struct：stack"]
    M --> PT["pgd：页表（虚拟地址 → 物理页）"]
```

图中：

  - 进程的地址空间由 `mm_struct` 描述；其中每一段连续、权限相同的区域是一个
    **`vm_area_struct`（VMA）**，`/proc/<pid>/maps` 的每一行就是一个
    VMA。线程共享同一个 `mm_struct`，见
    [task\_struct](0367_Linux_Kernel_TaskStruct.md)。
  - 内核用数据结构（较新版本是 **maple tree**，旧版是红黑树+链表）按地址快速查找
    VMA；缺页时据此判断该地址是否合法、应如何处理。
  - `pgd` 指向页表根，MMU 据此翻译地址，详见
    [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)。
  - 关键结论：**VMA 是"逻辑上这个地址范围是什么"，页表是"实际映射到哪个物理页"**；VMA 存在不代表物理页已分配（按需分配）。

## 主要区域如何增长

### 堆（heap）

``` c
void *p = malloc(100);            // 小块：glibc 在 [heap] 内分配，不够时用 brk 系统调用扩展
void *q = malloc(1<<20);          // 大块（默认 >= 128 KiB）：glibc 直接 mmap 匿名内存
free(q);                          // munmap 归还给 OS；小块 free 后常留在堆里复用
```

  - `brk`/`sbrk` 移动"堆顶"（`mm->brk`）；`malloc` 的实现（ptmalloc）管理空闲块，不一定每次
    `free` 都归还给 OS，所以 **RSS 不降不一定是泄漏**，见
    [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。
  - 详细接口见 [mmap 与 brk](0389_Linux_Kernel_Memory_mmap.md)。

### mmap 区

通过 `mmap()` 创建的映射：**文件映射**（共享库、数据文件）和**匿名映射**（大块内存、线程栈、`malloc` 大块）。共享库的
`.text` 在不同进程间**共享同一物理页**，节省内存；`MAP_SHARED` 的映射可用于进程间共享内存，见
[共享内存](0087_Linux_IPC_SharedMemory.md)。

### 栈（stack）

  - 主线程栈**向下增长**，按需自动扩展（访问栈下方的页会触发缺页并扩栈），上限由 `ulimit -s`（默认 8 MiB）限制；超过则
    SIGSEGV（栈溢出，如无限递归），见 [ulimit](0041_Tools_OS_ulimit.md)。
  - 其他线程的栈在 mmap 区（默认 8 MiB，`pthread_attr_setstacksize` 调整），两端有 **guard
    page**（不可访问页）以捕获溢出，见 [线程与 futex](0369_Linux_Kernel_Futex.md)。
  - 栈顶存放环境变量、命令行参数和 **auxiliary vector**（`AT_*`，含 vDSO
    地址、页大小、随机数种子）：`LD_SHOW_AUXV=1
    /bin/true`。

## 虚拟空间远大于物理内存

``` bash
ps -o pid,vsz,rss,cmd -p 1234          # VSZ 虚拟大小 / RSS 常驻物理内存，见 ps 文章
grep -E 'VmSize|VmRSS|VmData|VmStk|VmExe|VmLib|VmSwap' /proc/1234/status
```

| 指标                             | 含义                                                           |
| ------------------------------ | ------------------------------------------------------------ |
| **VSZ / VmSize**               | 进程**已声明**的虚拟地址空间总量（包括从未使用、已换出的），常远大于实际                       |
| **RSS / VmRSS**                | 当前驻留在物理内存的页（含共享库页）                                           |
| **PSS**                        | 把共享页按共享者数分摊后的占用，见 [slabtop 与 smem](0317_Tools_OS_slabtop.md) |
| VmData / VmStk / VmExe / VmLib | 数据段、栈、代码、库的大小                                                |
| VmSwap                         | 被换出到交换区的部分                                                   |

原因：虚拟内存是**按需分配**（demand paging）——`malloc`/`mmap` 只建立
VMA，**首次访问**才通过缺页分配物理页；所以 `VSZ`
大不代表占用大。内存超额承诺（`vm.overcommit_memory`）允许分配总量大于物理内存，见
[sysctl 参数](0357_Linux_Kernel_sysctl.md)、[OOM
分析](0320_Linux_Perf_OOM.md)。

## 内核空间

x86-64 的高半部分（`0xffff800000000000` 以上）是**内核空间**，所有进程共享同一份映射：

| 区域                | 内容                                 |
| ----------------- | ---------------------------------- |
| 直接映射区（direct map） | 整个物理内存的线性映射，内核用 `__va`/`__pa` 快速转换 |
| vmalloc 区         | 内核的虚拟连续（物理不连续）分配                   |
| 内核代码/模块区          | 内核映像与模块                            |
| fixmap、vsyscall   | 固定映射、历史遗留                          |

用户进程不能访问这部分（权限位 U/S），见
[用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)。KPTI
下用户态运行时只保留极少量内核映射。

## 创建与销毁

  - `fork`：复制 `mm_struct` 与页表（写时复制），见 [fork exec
    clone](0368_Linux_Kernel_ForkExecClone.md)。
  - `exec`：丢弃旧地址空间，建立新的：加载 ELF 各段（`PT_LOAD`）、动态链接器、栈。
  - `exit`：释放 `mm_struct`，所有页（私有页）归还系统，文件映射页减引用。

<!-- end list -->

``` bash
readelf -l /bin/cat | head -30           # ELF 程序头：哪些段被映射（LOAD）
readelf -S /bin/cat | grep -E '\.text|\.data|\.bss'     # 节：text data bss
size /bin/cat                              # text data bss 大小
```

## 常用的调试观察

``` bash
sudo gdb -p 1234 -batch -ex 'info proc mappings'      # gdb 看映射，见 gdb 调试 文章
setarch -R ./myprog                                    # 关闭 ASLR 运行（调试便于复现地址）
cat /proc/sys/kernel/randomize_va_space                # 2：完全随机（栈 堆 mmap vDSO）
valgrind ./myprog                                      # 越界访问检测，见 valgrind 文章
```

## 常见问题

1.  **段错误（SIGSEGV）**：访问了不属于任何 VMA 的地址、权限不符（写只读页）、空指针、栈溢出；`dmesg`
    会记录出错地址，见 [dmesg](0277_Tools_OS_dmesg.md)、[core
    dump](0349_Linux_Debug_CoreDump.md)。
2.  **进程 VSZ 很大（几十 GB）正常吗**：多线程/Java/Go 程序预留大量虚拟地址（线程栈、堆预留、arena），只要 RSS
    不大就不用担心；容器限额看 cgroup 统计，见 [cgroup
    内存限制](0321_Linux_Perf_CgroupMemory.md)。
3.  **`mmap` 失败 `ENOMEM`**：虚拟地址空间碎片、`vm.max_map_count` 上限（默认
    65530，Elasticsearch 需调大）、overcommit 策略。
4.  **栈溢出（无限递归）**：`ulimit -s` 默认 8 MiB 耗尽；调试时见 `Segmentation fault`
    并有大量重复栈帧。
5.  **RSS 不随 `free` 下降**：堆内碎片/分配器缓存，用 `malloc_trim` 或 jemalloc 参数。
6.  **想看哪些库被映射**：`ldd`、`/proc/<pid>/maps`，见 [ldd](0124_Tools_ldd.md)。

## 相关文章

  - [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)
  - [mmap 与 brk](0389_Linux_Kernel_Memory_mmap.md)
  - [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)
  - [task\_struct](0367_Linux_Kernel_TaskStruct.md)
