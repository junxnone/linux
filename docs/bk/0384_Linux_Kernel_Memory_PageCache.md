-----

| Title     | Linux Kernel Memory PageCache                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:21:42Z`                               |
| Updated @ | `2026-11-30T02:21:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/384) |

-----

# 页缓存

**页缓存（page
cache）**是内核用空闲内存缓存**文件内容**的机制：读文件先查缓存，命中就不访问磁盘；写文件先写缓存（标记脏页），稍后异步落盘。它让
Linux 的文件 I/O
绝大多数在内存速度下完成。本文从**内核实现**角度介绍；用户视角（`free`、`drop_caches`、调参）见
[文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)。

## 组织方式

每个\*\*文件（inode）**有一个 `address_space` 对象，里面用 **xarray**（旧版 radix
tree）按**页索引（文件偏移 / 页大小）\*\*存放该文件已缓存的页（现在以
**folio**——一组连续页——为单位管理）。

``` mermaid
flowchart TD
    A["file / inode"] --> B["i_mapping：address_space"]
    B --> C["xarray：页索引 到 folio"]
    C --> D["folio 页 0"]
    C --> E["folio 页 1"]
    C --> F["folio 页 N"]
    B --> G["a_ops：readahead writepages dirty_folio 等 由文件系统提供"]
```

图中：

  - 查找某文件偏移是否在缓存里，就是在该文件 `address_space` 的 xarray 里按页号查找，复杂度很低。
  - `a_ops`（address\_space\_operations）由具体文件系统实现，决定**缓存未命中时如何读盘、脏页如何写回**，见
    [VFS](0391_Linux_Kernel_VFS.md)。
  - 块设备本身也有页缓存（`Buffers`，缓存裸设备/元数据）；现在二者统一用页缓存实现。

## 读路径

``` mermaid
flowchart TD
    A["read fd buf n 或 mmap 缺页"] --> B["在 address_space 中查找页"]
    B --> C{"命中?"}
    C -->|"是"| D["复制到用户缓冲 或 映射到进程页表 微秒级"]
    C -->|"否"| E["分配页 放入缓存 通过 a_ops 提交读 IO 并 触发预读 readahead"]
    E --> F["等待 IO 完成 页标记 Uptodate"]
    F --> D
```

图中：

  - 命中直接从内存复制；未命中才读盘，并把页留在缓存，供下次命中。
  - **预读（readahead）**：检测到**顺序读**模式时，一次提前读入后续若干页（窗口随成功自适应增大），把随机的小 I/O
    变成大块顺序 I/O，大幅提升顺序读性能；可用 `blockdev --getra
    /dev/sda`、`posix_fadvise` 调整。
  - `mmap` 的文件映射缺页也走同一缓存，所以 `read` 与 `mmap` 看到的是**同一份页**，见 [mmap 与
    brk](0389_Linux_Kernel_Memory_mmap.md)、[缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## 写路径与脏页

``` mermaid
flowchart TD
    A["write fd buf n"] --> B["找到或分配缓存页 把数据复制进页"]
    B --> C["页标记 Dirty 脏页 更新 inode 大小与时间"]
    C --> D["write 立即返回 数据尚在内存"]
    D --> E["回写 writeback：内核线程按时间或比例触发 把脏页写盘"]
    D --> F["fsync fdatasync：应用强制同步落盘"]
```

图中：

  - 写入只改缓存页并标记脏，**调用立即返回**（这就是"写很快"）；真正落盘由后台**回写**完成，或应用调用 `fsync` 强制。
  - 回写由 `kworker` 的
    `flush`（writeback）线程执行，触发条件是脏页占比（`vm.dirty_background_ratio`）、脏页存在时长（`dirty_expire_centisecs`），详见
    [页缓存与写回](0393_Linux_Kernel_Writeback.md)。
  - 超过 `vm.dirty_ratio`
    时，写进程自己会被**阻塞限流**（balance\_dirty\_pages），防止脏页无限增长。
  - 断电会丢失未回写的脏页；日志文件系统保证**元数据一致性**，数据持久靠 `fsync`，见 [ext4
    实现](0394_Linux_Kernel_ext4.md)。

## 页的状态与 LRU

每个缓存页（`folio`）有状态标志：

| 标志                      | 含义            |
| ----------------------- | ------------- |
| `Uptodate`              | 内容有效（已从磁盘读入）  |
| `Dirty`                 | 已被修改，待写回      |
| `Writeback`             | 正在写回          |
| `Referenced` / `Active` | 近期被访问（热）      |
| `Locked`                | 正在 I/O，访问者需等待 |

缓存页挂在 **LRU 链表**（按"最近最少使用"淘汰）：分 **active/inactive**
两条（文件页与匿名页各一套）。新读入的页先在
inactive，**再次被访问**才晋升 active，避免一次性大文件扫描冲掉热数据。较新内核（6.1+）提供更精细的
**MGLRU**（多代 LRU，`/sys/kernel/mm/lru_gen/enabled`），回收时优先丢弃 inactive
的**干净**页（直接丢，不需写盘），见 [内存回收与
kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。

## 观察

``` bash
grep -E '^(Cached|Buffers|Dirty|Writeback|Active\(file\)|Inactive\(file\)|Mapped|Shmem)' /proc/meminfo
fincore /path/file                        # 该文件有多少页在缓存（util-linux）
vmtouch -v /path/file                     # 同上，可预载/驱逐
vmstat 1                                  # cache、bi/bo，见 vmstat 文章
sudo cachestat-bpfcc 1                    # 命中率（BCC，见 BCC 工具集）
sudo bpftrace -e 'kprobe:mark_page_accessed { @[comm] = count(); }'
cat /proc/sys/vm/dirty_background_ratio /proc/sys/vm/dirty_ratio
```

## 与应用的关系

| 需求       | 做法                                                                                        |
| -------- | ----------------------------------------------------------------------------------------- |
| 默认文件 I/O | 走页缓存，系统自动管理                                                                               |
| 数据库自己管缓存 | `O_DIRECT` 绕过页缓存，避免双重缓存，需自行对齐                                                             |
| 提示访问模式   | `posix_fadvise(SEQUENTIAL/RANDOM/WILLNEED/DONTNEED)`、`readahead()`、`madvise`              |
| 保证持久     | `fsync`/`fdatasync`/`O_SYNC`/`sync_file_range`                                            |
| 避免缓存污染   | 一次性大文件用 `DONTNEED` 或 `O_DIRECT`                                                           |
| 限制缓存占用   | cgroup `memory.max`/`memory.high`（页缓存计入），见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md) |

## 常见问题

1.  **写入速度先快后慢**：先写缓存，脏页达阈值后受磁盘限速。
2.  **`free` 里 `Cached` 很大**：缓存可回收，见 [free 与
    available](0316_Tools_OS_free.md)。
3.  **读性能测试不准**：命中缓存，需 `drop_caches` 或 `O_DIRECT`，见
    [fio](0327_Tools_Benchmark_fio.md)。
4.  **多进程共享同一文件的页**：缓存按文件而非按进程，所以共享库、重复读取的数据只占一份。
5.  **NFS 的缓存一致性**：客户端缓存有超时/属性缓存，`noac`/`actimeo` 调整，见
    [NFS](0238_Tools_Remote_NFS.md)。

## 相关文章

  - [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)
  - [页缓存与写回](0393_Linux_Kernel_Writeback.md)
  - [VFS](0391_Linux_Kernel_VFS.md)
  - [free 与 available](0316_Tools_OS_free.md)
