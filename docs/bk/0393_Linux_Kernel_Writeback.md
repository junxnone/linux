-----

| Title     | Linux Kernel Writeback                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:12Z`                               |
| Updated @ | `2026-11-30T02:31:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/393) |

-----

# 页缓存与写回

写文件时，数据先进入[页缓存](0384_Linux_Kernel_Memory_PageCache.md)并标记为**脏页**，随后由内核\*\*异步写回（writeback）\*\*到磁盘。写回机制决定了"写入为什么很快"、"为什么断电会丢数据"、"为什么复制大文件时系统会卡"。用户视角的参数与现象见
[文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)，本文介绍内核实现。

## 写回由谁、何时触发

``` mermaid
flowchart TD
    A["应用 write：数据进页缓存 页标 Dirty"] --> B{"触发条件"}
    B -->|"脏页占比超过 dirty_background_ratio"| C["唤醒 flusher 内核线程 kworker flush 后台写回 不阻塞应用"]
    B -->|"脏页存在超过 dirty_expire_centisecs 约 30 秒"| C
    B -->|"周期唤醒 dirty_writeback_centisecs 约 5 秒"| C
    B -->|"脏页超过 dirty_ratio"| D["写入进程被限流 balance_dirty_pages 暂停等待"]
    B -->|"应用 fsync sync umount"| E["同步写回 等待落盘完成"]
```

图中：

  - 写回主要由**后台 flusher 线程**（每个块设备/回写域 `bdi_writeback` 一个，表现为
    `kworker/uN:M-flush-<major>:<minor>`）完成，三种后台触发：脏页**比例**过高、脏页**太久**、**周期**唤醒。
  - 如果应用写得太快、脏页堆积超过硬阈值，就**限流写入进程**（让它睡眠），把写入速度压到磁盘能承受的水平——这是"拷贝大文件时前台卡顿"的原因。
  - 应用也可以主动同步：`fsync`、`fdatasync`、`sync`、`umount`、`O_SYNC`/`O_DSYNC`。

## 阈值与参数

阈值基于**可用内存**（空闲页 + 可回收页）计算：

$$ \\text{background\_thresh} =
\\frac{\\text{dirty\_background\_ratio}}{100} \\times A, \\qquad
\\text{dirty\_thresh} = \\frac{\\text{dirty\_ratio}}{100} \\times A $$

其中：

  - $A$：可用于缓存的内存量（free + 可回收的文件页，不含不可回收部分）。
  - `dirty_background_ratio`（默认 10）：脏页达到该比例，**后台**开始写回。
  - `dirty_ratio`（默认 20）：达到该比例，**写入者被阻塞**限流。
  - 若设置了
    `dirty_background_bytes`/`dirty_bytes`，则按绝对字节数计算，并使比例参数失效。大内存机器（比如
    256 GiB 的 10% = 25 GiB 脏页）建议用 bytes，否则一次回写可能长达数十秒。

<!-- end list -->

``` bash
sysctl vm.dirty_background_ratio vm.dirty_ratio vm.dirty_expire_centisecs vm.dirty_writeback_centisecs
sudo sysctl vm.dirty_background_bytes=$((256*1024*1024)) vm.dirty_bytes=$((1024*1024*1024))   # 见 sysctl 参数 文章
grep -E 'Dirty|Writeback' /proc/meminfo
cat /proc/vmstat | grep -E 'nr_dirty|nr_writeback|nr_dirtied|nr_written|nr_dirty_threshold|nr_dirty_background_threshold'
```

## 限流：balance\_dirty\_pages

当脏页接近 `dirty_thresh`，写进程每次写入都会在 `balance_dirty_pages()`
里**按需睡眠**，休眠时长根据脏页当前位置、该设备的写回带宽估计和进程自己的脏页贡献计算，**平滑地**把写入速率逼近磁盘速率，而不是突然卡死。简化理解：

  - 脏页远低于阈值：不限流，全速写入（所以开头很快）。
  - 脏页接近阈值：逐步增加睡眠；到达阈值：写入速率 ≈ 磁盘写回速率。

这对应用表现为"开始飞快，之后降到磁盘速度"。在 cgroup 中还有**每个 cgroup 的脏页限额**（cgroup
writeback，与 `memory.high` 配合，cgroup v2），见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)。

## 每设备策略：BDI

每个块设备对应一个 **bdi（backing device info）**，有自己的带宽估计与比例限制：

``` bash
ls /sys/class/bdi/                           # 如 8:0（sda）259:0（nvme0n1）
cat /sys/class/bdi/8:0/read_ahead_kb         # 预读窗口，见 页缓存
cat /sys/class/bdi/8:0/min_ratio /sys/class/bdi/8:0/max_ratio    # 该设备可占全局脏页阈值的比例范围
cat /sys/class/bdi/8:0/stable_pages_required
echo 1 | sudo tee /sys/class/bdi/8:0/strict_limit     # 严格限制慢设备（U 盘/NFS）的脏页，避免它占满全局额度
```

慢速设备（U 盘）上的大量脏页会占用全局阈值，拖累其他设备；设置 `max_ratio`/`strict_limit` 可隔离。这就是"往 U
盘拷文件，整个系统变卡"的缓解方法。

## 写回一个 inode 的过程

flusher 线程遍历有脏数据的 inode（`b_dirty` 链表，按首次变脏时间排序），对每个 inode 调用文件系统的
`writepages`（`address_space_operations`）：

1.  找出该文件的脏页（xarray 标记）。
2.  由文件系统决定磁盘位置（**延迟分配**：ext4/XFS 等直到写回时才分配实际数据块，使分配更连续），构造 **bio**
    提交到块层，见 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)。
3.  页标记 `Writeback`；I/O 完成回调清除 `Writeback`，页变干净。
4.  元数据（inode、位图）的更新由文件系统日志处理，见 [ext4 实现](0394_Linux_Kernel_ext4.md)。

## 持久性：sync 家族

| 调用                      | 保证                                        |
| ----------------------- | ----------------------------------------- |
| `fsync(fd)`             | 该文件的**数据与必要元数据**已落到稳定存储（含向设备发送 flush/FUA） |
| `fdatasync(fd)`         | 数据与读取数据所必需的元数据（跳过 mtime 等）                |
| `sync()` / `syncfs(fd)` | 所有 / 某文件系统的脏数据                            |
| `sync_file_range()`     | 对文件范围发起写回（**不保证持久**，因为不处理元数据与设备缓存）        |
| `O_SYNC` / `O_DSYNC`    | 每次 `write` 都同步                            |
| `O_DIRECT`              | 绕过页缓存直接 I/O（仍可能需要 `fsync` 来保证元数据）         |

**`write` 返回成功 ≠ 数据在磁盘上。** 要保证持久（数据库事务提交），必须 `fsync`，并且新建文件还要 `fsync`
其**父目录**以持久化目录项。磁盘本身的写缓存也需要**写屏障/flush**：文件系统在提交日志时下发 `FLUSH/FUA`，关闭
barrier（`nobarrier`）会有数据损坏风险，见 [ext4 xfs
btrfs](0261_FileSystem_Types.md)。

## 观察与排错

``` bash
vmstat 1                                           # bo 列：块写出，见 vmstat 文章
iostat -xz 1                                       # 写延迟、队列，见 iostat 详解
ps -eo pid,comm,stat,wchan:30 | grep -E 'flush|kworker'     # 写回线程在做什么
sudo bpftrace -e 'tracepoint:writeback:writeback_dirty_page { @[comm] = count(); }'   # 谁在制造脏页，见 eBPF 与 bpftrace
sudo bpftrace -e 'tracepoint:writeback:balance_dirty_pages { @pause = hist(args->pause); }'    # 限流暂停时长分布
echo 1 | sudo tee /sys/kernel/tracing/events/writeback/enable     # 见 ftrace 与 trace-cmd
sudo perf trace -e 'syscalls:sys_enter_fsync' -a -- sleep 5        # fsync 调用，见 perf record 与 report
```

| 现象                 | 可能原因与对策                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| 复制大文件时前台卡顿         | 脏页堆积到限流；调小 `dirty_*`（用 bytes），或 `ionice`/限速（`rsync --bwlimit`）          |
| 周期性 I/O 尖刺（每 30 秒） | 到期脏页集中写回；降低 `dirty_expire`/`dirty_writeback` 间隔使写回更均匀                   |
| 应用 `fsync` 很慢      | 磁盘延迟高、日志提交竞争、同一文件系统上其他大量写入；换更快的存储/独立日志设备                                |
| 断电后文件为空/旧内容        | 未 `fsync`，元数据已更新但数据未落盘（"truncate-then-write"问题）；用"写临时文件→fsync→rename"模式 |
| U 盘拔出后数据丢          | 未 `umount`/`sync`                                                       |

## 安全的原子更新模式

``` c
fd = open("file.tmp", O_WRONLY|O_CREAT|O_TRUNC, 0644);
write(fd, data, len);
fsync(fd);                       // 数据落盘
close(fd);
rename("file.tmp", "file");      // 原子替换
dirfd = open(".", O_RDONLY); fsync(dirfd); close(dirfd);     // 持久化目录项
```

## 常见问题

1.  **`sync` 命令很慢**：要写出全系统所有脏页，期间 I/O 繁忙。
2.  **`Dirty` 一直很大不下降**：磁盘慢/故障、设备被限流、NFS 服务器无响应，查 [iostat
    详解](0323_Tools_OS_iostat_Detail.md)、[dmesg](0277_Tools_OS_dmesg.md)。
3.  **应该调小 dirty 比例吗**：大内存/慢盘/延迟敏感（数据库）常需要；吞吐型批处理可保持默认，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。
4.  **容器里的写回**：受 cgroup 脏页限额与 `memory.high` 影响，见 [cgroup
    内存限制](0321_Linux_Perf_CgroupMemory.md)。
5.  **`mount -o sync`**：每次写同步，安全但极慢，仅用于可移动设备特殊场景。

## 相关文章

  - [页缓存](0384_Linux_Kernel_Memory_PageCache.md)
  - [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)
  - [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)
  - [ext4 实现](0394_Linux_Kernel_ext4.md)
