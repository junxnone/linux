-----

| Title     | Linux Kernel Memory mmap                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:22:07Z`                               |
| Updated @ | `2026-11-30T02:22:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/389) |

-----

# mmap 与 brk

用户态向内核"要内存"主要靠两个系统调用：**`brk`**（移动堆的末端）和
**`mmap`**（在地址空间里映射一块区域）。`malloc`
就建立在它们之上；`mmap` 还能把**文件**直接映射成内存，是共享库加载、共享内存、数据库、零拷贝
I/O 的基础。地址空间布局见 [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)。

## brk：堆

``` c
void *cur = sbrk(0);            // 当前堆顶（program break）
sbrk(4096);                     // 堆顶上移 4096 字节，返回旧堆顶
brk(addr);                      // 直接设置堆顶
```

  - 堆是一块**从 `.bss` 之后向上增长**的连续区域，`brk` 只是移动它的**上界**（内核调整
    `mm->brk`）；新增区域按需通过缺页分配物理页，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。
  - 简单但受限：只能**在末尾增减**，中间释放的空洞无法归还操作系统（除非位于最末端）。
  - 现代程序很少直接用 `brk`，由 `malloc`（glibc ptmalloc）封装。

## mmap：通用映射

``` c
#include <sys/mman.h>
void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
int   munmap(void *addr, size_t length);
```

其中：

  - `addr`：期望的起始地址（通常 `NULL` 让内核选择）。
  - `length`：映射长度（按页向上取整）。
  - `prot`：保护权限 `PROT_READ | PROT_WRITE | PROT_EXEC | PROT_NONE`。
  - `flags`：映射类型与行为（见下表）。
  - `fd`、`offset`：被映射的文件与文件内偏移（匿名映射时 `fd=-1`，偏移须按页对齐）。
  - 返回映射起始地址，失败返回 `MAP_FAILED`。

### 四种基本组合

|                           | 私有（`MAP_PRIVATE`）                    | 共享（`MAP_SHARED`）                                                 |
| ------------------------- | ------------------------------------ | ---------------------------------------------------------------- |
| **文件映射**                  | 写时复制，**修改不写回文件**（如加载程序的 `.data`、共享库） | 修改**写回文件**，且对映射同一文件的其他进程**可见**（如数据库、进程间共享文件）                     |
| **匿名映射**（`MAP_ANONYMOUS`） | 私有零页，**大块 `malloc`**、线程栈             | **进程间共享内存**（fork 后父子共享），见 [共享内存](0087_Linux_IPC_SharedMemory.md) |

### 常用 flags

| flag                                | 含义                                                       |
| ----------------------------------- | -------------------------------------------------------- |
| `MAP_FIXED` / `MAP_FIXED_NOREPLACE` | 必须映射到指定地址（前者会覆盖已有映射，危险；后者不覆盖）                            |
| `MAP_POPULATE`                      | 映射时**预先填充页表**（预读文件/预分配），避免之后缺页延迟                         |
| `MAP_HUGETLB`                       | 使用显式大页，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md) |
| `MAP_NORESERVE`                     | 不预留 swap/承诺空间                                            |
| `MAP_GROWSDOWN`、`MAP_STACK`         | 栈相关                                                      |
| `MAP_LOCKED`                        | 锁定在内存（同 `mlock`）                                         |
| `MAP_SYNC`                          | DAX 持久内存同步语义                                             |

## 示例：映射文件

``` c
int fd = open("data.bin", O_RDWR);
struct stat st; fstat(fd, &st);
char *p = mmap(NULL, st.st_size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
close(fd);                               // 映射建立后即可关闭 fd，映射仍有效
p[0] = 'X';                              // 直接像访问数组一样读写文件内容
msync(p, st.st_size, MS_SYNC);           // 强制把修改写回磁盘（否则由内核择机回写）
munmap(p, st.st_size);
```

与 `read/write` 的区别：

``` mermaid
flowchart LR
    subgraph read 系统调用
      A["磁盘"] --> B["页缓存"] -->|"复制 copy_to_user"| C["用户缓冲区"]
    end
    subgraph mmap
      D["磁盘"] --> E["页缓存"] -->|"页表直接映射 同一物理页"| F["进程地址空间"]
    end
```

图中：

  - `read` 要把页缓存的数据**复制**到用户缓冲区；`mmap`
    则让进程页表**直接指向页缓存的那些物理页**，访问时**无复制**，也没有系统调用开销（只有首次缺页）。
  - 因此 mmap 适合**大文件随机访问**、多进程共享同一文件、数据库；但对**小文件/顺序流式读取**，`read`
    配合预读往往同样快甚至更快（缺页处理本身有开销、TLB 压力）。
  - `mmap` 的内容与 `read/write` 看到的是**同一份页缓存**，所以两者一致，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)。

## 相关调用

| 调用                               | 作用                                                                                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `munmap`                         | 解除映射（可部分解除，会拆分 VMA）                                                                                                                        |
| `mprotect`                       | 修改区域权限（JIT、guard page 用）                                                                                                                   |
| `mremap`                         | 调整映射大小/位置（`realloc` 大块的实现）                                                                                                                 |
| `msync`                          | 同步映射文件的脏页到磁盘（`MS_SYNC`/`MS_ASYNC`/`MS_INVALIDATE`）                                                                                         |
| `madvise`                        | 给内核**访问模式提示**：`MADV_SEQUENTIAL/RANDOM/WILLNEED`（预读）、`MADV_DONTNEED`（丢弃，匿名页清零）、`MADV_FREE`（可延迟回收）、`MADV_HUGEPAGE`（建议 THP）、`MADV_POPULATE_*` |
| `mlock` / `mlockall`             | **锁定**页在物理内存中，不被换出（实时、密钥保护），受 `RLIMIT_MEMLOCK` 限制，见 [ulimit](0041_Tools_OS_ulimit.md)                                                      |
| `mincore`                        | 查询页是否在内存                                                                                                                                   |
| `remap_file_pages`、`userfaultfd` | 高级：非线性映射、用户态缺页处理（虚拟机热迁移、GC）                                                                                                                |

## malloc 如何用它们

glibc 的 ptmalloc：

``` mermaid
flowchart TD
    A["malloc size"] --> B{"size 小于 mmap 阈值 默认 128 KiB 动态调整"}
    B -->|"是 小块"| C["在堆（主 arena：brk 扩展；线程 arena：mmap 的大区）里切分 空闲链表复用"]
    B -->|"否 大块"| D["直接 mmap 匿名映射 free 时 munmap 立即归还 OS"]
```

图中：

  - **小块**从堆里分配，`free` 后留在 malloc 的空闲链表里供复用，**不一定归还操作系统**，所以 RSS 不会随
    `free` 下降（不是泄漏），见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。
  - **大块**（≥ 阈值）直接 `mmap`，`free` 时 `munmap`，立刻归还；阈值会根据释放历史动态上调（最大 32
    MiB），`mallopt(M_MMAP_THRESHOLD, ...)` 可调。
  - 多线程程序每线程可能有独立 arena，导致内存占用偏高：`MALLOC_ARENA_MAX=2`，或换
    jemalloc/tcmalloc。

## 观察

``` bash
strace -e trace=brk,mmap,munmap,mremap ./app 2>&1 | head -30       # 见 strace 文章
cat /proc/<pid>/maps                                                # 映射一览
pmap -x <pid> | tail                                                # 见 内存泄漏排查
cat /proc/sys/vm/max_map_count                                      # 每进程映射数上限（默认 65530）
ltrace -e malloc+free ./app                                         # 见 ltrace 文章
```

`vm.max_map_count` 过小会导致 `mmap` 返回 `ENOMEM`（Elasticsearch、JVM 大量映射时需调大到
262144），见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。

## 注意事项

1.  **访问超出文件末尾的映射页** → `SIGBUS`（文件被截断后常见）。
2.  **脏页写回时机**：`MAP_SHARED` 的修改由内核回写，崩溃/断电可能丢失；关键数据用 `msync`。
3.  **映射是虚拟的**：不占物理内存，直到访问；`VSZ` 大不代表占用高，见
    [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)。
4.  **MAP\_PRIVATE 文件映射的写入**触发 COW，占用匿名内存，不会改文件。
5.  **32 位**地址空间小，大文件需分段映射；64 位基本无此限制。
6.  **mmap 文件做 I/O 的延迟**：首次访问缺页读盘，延迟不可预测，对延迟敏感时先预热或 `MAP_POPULATE`。

## 常见问题

1.  **`mmap: Cannot allocate
    memory`**：地址空间碎片/`max_map_count`/`overcommit`
    限制/`RLIMIT_AS`。
2.  **`free` 后 RSS 不降**：见上，分配器行为；`malloc_trim(0)`。
3.  **`munmap` 后访问崩溃**：悬空指针，应置空。
4.  **`MAP_FIXED` 覆盖了重要映射**：用 `MAP_FIXED_NOREPLACE`。
5.  **多进程共享内存同步**：配合进程共享的互斥锁/信号量，见 [线程与
    futex](0369_Linux_Kernel_Futex.md)、[信号量](0088_Linux_IPC_Semaphore.md)。

## 相关文章

  - [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)
  - [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)
  - [页缓存](0384_Linux_Kernel_Memory_PageCache.md)
  - [共享内存](0087_Linux_IPC_SharedMemory.md)
