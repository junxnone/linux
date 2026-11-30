-----

| Title     | Linux Kernel BlockLayer                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:22Z`                               |
| Updated @ | `2026-11-30T02:31:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/395) |

-----

# 块层与 I/O 调度

**块层（block layer）**位于文件系统与设备驱动之间：把文件系统提交的 I/O
请求（**bio**）整理成**request**，进行**合并、排序、调度、限流**，再交给驱动下发给磁盘/SSD/NVMe。它决定了
I/O 的**吞吐、延迟与公平性**。上层见 [页缓存与写回](0393_Linux_Kernel_Writeback.md)，驱动见
[NVMe](0396_Linux_Kernel_NVMe.md)，观测见 [iostat
详解](0323_Tools_OS_iostat_Detail.md)、[blktrace](0325_Tools_Perf_blktrace.md)。

## I/O 栈位置

``` mermaid
flowchart TD
    A["应用 read write O_DIRECT"] --> B["VFS 与页缓存"]
    B --> C["文件系统：ext4 xfs btrfs 把文件偏移映射成设备扇区"]
    C --> D["块层：bio → request 合并 调度 blk-mq"]
    D --> E["设备映射层 dm md 可选：LVM RAID 加密"]
    E --> F["块设备驱动：SCSI/SATA NVMe virtio-blk"]
    F --> G["硬件：磁盘 SSD"]
```

图中：

  - 文件系统把读写转成对**块设备**的请求（`bio`：描述一段扇区范围与内存页），提交给块层。
  - 块层可能经过 **device mapper / md** 等堆叠设备（见 [device
    mapper](0397_Linux_Kernel_DeviceMapper.md)），最终到达具体驱动。
  - 关键结论：**文件系统不直接操作硬件**；块层统一提供排队、合并、调度、统计与限流。

## bio 与 request

| 概念                    | 说明                                                                                                               |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **bio**（`struct bio`） | 块层 I/O 的基本单位：目标设备、起始扇区、一组内存段（`bio_vec`：页+偏移+长度）、读写方向、标志（同步 `REQ_SYNC`、`REQ_FUA`、`REQ_PREFLUSH`、`REQ_META`…）、完成回调 |
| **request**           | 一个或多个**相邻 bio 合并**后的请求，发给驱动执行                                                                                    |
| 合并（merge）             | 相邻扇区的小请求合成大请求，减少命令数，提升吞吐（`iostat` 的 `rrqm/s`、`wrqm/s`）                                                           |
| 排序/调度                 | 机械盘按扇区顺序（电梯算法）减少寻道；SSD 排序意义不大                                                                                    |
| plugging              | 提交线程先"插塞"批量积攒请求，拔塞时一并下发，增加合并机会                                                                                   |

## blk-mq：多队列块层

传统单队列块层在高速 NVMe 上成为**锁竞争瓶颈**（单个全局队列 + 锁）。现代
\*\*blk-mq（Multi-Queue）\*\*用两级队列：

``` mermaid
flowchart LR
    C0["CPU 0 软件暂存队列 ctx"] --> H0["硬件调度队列 hctx 0"]
    C1["CPU 1 软件暂存队列"] --> H0
    C2["CPU 2 软件暂存队列"] --> H1["硬件调度队列 hctx 1"]
    C3["CPU 3 软件暂存队列"] --> H1
    H0 --> D0["设备队列 0"]
    H1 --> D1["设备队列 1"]
```

图中：

  - 每个 CPU 有自己的**软件队列**（无需全局锁，提交快、缓存友好）；多个软件队列映射到设备的**硬件队列**（NVMe
    可有几十到上万个队列，通常每核一个）。
  - 请求经（可选的）I/O 调度器后分发到硬件队列，驱动再把它们放入设备提交队列并按门铃（doorbell），见
    [NVMe](0396_Linux_Kernel_NVMe.md)。
  - 完成时的中断也按队列分散到对应 CPU（见
    [硬中断与软中断](0377_Linux_Kernel_IRQ.md)），整条路径几乎无共享状态，因此
    NVMe 能达到百万级 IOPS。

## I/O 调度器

``` bash
cat /sys/block/sda/queue/scheduler          # [mq-deadline] kyber bfq none
cat /sys/block/nvme0n1/queue/scheduler      # [none] mq-deadline kyber bfq
echo bfq | sudo tee /sys/block/sda/queue/scheduler     # 切换（立即生效，重启恢复）
cat /sys/block/sda/queue/rotational         # 1 机械盘 0 SSD
```

| 调度器                         | 策略                                                       | 适用                                          |
| --------------------------- | -------------------------------------------------------- | ------------------------------------------- |
| `none`                      | 不做重排，仅按提交顺序下发（保留合并）                                      | **NVMe/高端 SSD**（设备自己的并行队列更聪明，软件调度反而增加开销），默认 |
| `mq-deadline`               | 读写分别按**截止时间**排队，读优先，防止饿死；同时按扇区排序                         | **机械盘、SATA SSD、虚拟磁盘**的通用选择，多数发行版默认          |
| `bfq`（Budget Fair Queueing） | 按进程分配 I/O **预算**，强调**公平与低延迟**，支持 `ionice` 优先级与 cgroup 权重 | 桌面、交互场景、混合负载（机械盘上体验最佳）                      |
| `kyber`                     | 面向快速设备，只控制读/同步写的**目标延迟**                                 | 高速 SSD 且关心延迟                                |

选择建议：NVMe 用 `none`；机械盘/SATA 用 `mq-deadline` 或桌面场景用 `bfq`；改变后用
[fio](0327_Tools_Benchmark_fio.md) 对比。**`ionice` 仅在
bfq/mq-deadline（部分）下有效，对 `none` 无效**，见
[iotop](0324_Tools_OS_iotop.md)。

持久化：udev 规则 `/etc/udev/rules.d/60-ioscheduler.rules`：

``` text
ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="1", ATTR{queue/scheduler}="mq-deadline"
ACTION=="add|change", KERNEL=="nvme[0-9]n[0-9]", ATTR{queue/scheduler}="none"
```

见 [udev 规则](0438_Driver_Model_udev.md)。

## 队列参数

``` bash
ls /sys/block/sda/queue/
cat /sys/block/sda/queue/nr_requests        # 队列深度上限（软件）
cat /sys/block/sda/queue/read_ahead_kb      # 预读窗口，见 页缓存
cat /sys/block/sda/queue/max_sectors_kb     # 单个请求最大 KB（受设备限制 max_hw_sectors_kb）
cat /sys/block/sda/queue/logical_block_size /sys/block/sda/queue/physical_block_size   # 逻辑/物理扇区（512/4096）
cat /sys/block/sda/queue/discard_max_bytes  # TRIM 支持
cat /sys/block/sda/queue/write_cache        # write back / write through（设备写缓存）
cat /sys/block/nvme0n1/queue/nr_hw_queues   # 硬件队列数
cat /sys/block/sda/queue/io_poll /sys/block/nvme0n1/queue/io_poll_delay      # 轮询完成（低延迟）
cat /sys/block/sda/queue/add_random /sys/block/sda/queue/nomerges            # 合并/熵选项
```

| 参数               | 作用与调整                                        |
| ---------------- | -------------------------------------------- |
| `nr_requests`    | 增大可容纳更多排队请求（吞吐↑、延迟可能↑）；与 `queue_depth`（设备）配合 |
| `read_ahead_kb`  | 顺序读大文件时调大（如 4096–16384）提升吞吐；随机负载保持小          |
| `max_sectors_kb` | 限制单请求大小，减少尾延迟                                |
| `rotational`     | 内核据此调整策略；虚拟盘有时被误报，可手工设置                      |
| `nomerges`       | 0 允许合并；1 仅简单合并；2 完全不合并（极低延迟）                 |
| `wbt_lat_usec`   | \*\*写回限流（WBT）\*\*目标延迟：限制后台写入对读的干扰            |

## 限流与优先级

  - **cgroup v2 `io` 控制器**：`io.max`（按设备限制
    rbps/wbps/riops/wiops）、`io.weight`（需 bfq 或
    `io.cost`）、`io.latency`（延迟目标），见 [cgroup
    v2](0412_Linux_Kernel_Container_cgroupv2.md)。
  - **`ionice`**：进程 I/O 优先级（需调度器支持）。
  - **WBT（writeback throttling）**：后台回写被限速，防止长时间占满队列影响读延迟。
  - systemd：`IOWeight=`、`IOReadBandwidthMax=`，见 [unit
    文件编写](0254_Linux_systemd_Unit.md)。

<!-- end list -->

``` bash
echo "8:0 rbps=104857600 wbps=52428800" | sudo tee /sys/fs/cgroup/myapp/io.max      # 限速 100 MB/s 读 50 MB/s 写
sudo systemctl set-property myapp.service IOWriteBandwidthMax="/dev/sda 50M"
```

## 完成路径与错误

  - 设备完成 I/O 后触发中断（或轮询），在对应 CPU 上执行 **`blk_mq_complete_request`** → 调用
    bio 完成回调 → 文件系统更新页状态、唤醒等待者。
  - 超时（`/sys/block/sda/device/timeout`，默认 30 秒）会触发驱动**重置/重试**；持续失败则请求返回
    `-EIO`，上层看到 `Input/output error`，`dmesg` 有 `blk_update_request: I/O
    error`、`Buffer I/O error`，见 [dmesg](0277_Tools_OS_dmesg.md)、[SMART
    磁盘健康](0263_Tools_OS_smartctl.md)。
  - 错误处理策略：文件系统挂载选项 `errors=remount-ro/continue/panic`。

## 观察

``` bash
iostat -xz 1                                 # 队列、await、util，见 iostat 详解
sudo blktrace -d /dev/sda -o - | blkparse -i -        # 每个请求的 Q G I D C，见 blktrace
sudo biolatency-bpfcc -D 1 5                 # I/O 延迟直方图，见 BCC 工具集
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @[comm] = count(); }'
cat /sys/block/sda/stat                      # 原始计数：读写次数、扇区、io_ticks、time_in_queue
ls /sys/kernel/debug/block/sda/ 2>/dev/null  # blk-mq 内部状态（debugfs）
```

## 常见问题

1.  **NVMe 该用什么调度器**：`none`（默认）；`mq-deadline` 反而增加开销。
2.  **机械盘上随机读写很慢**：先看 `await` 与 `aqu-sz`；`mq-deadline`/`bfq`、增大
    `read_ahead_kb`（顺序时）有帮助，但物理寻道是极限。
3.  **`ionice` 没效果**：调度器是 `none`，改 `bfq`。
4.  **虚拟机磁盘 `rotational=1`**：影响策略，可设为 0，并选合适调度器（virtio 常用
    `none`，由宿主机调度）。
5.  **请求被拆分得很小**：`max_sectors_kb` 太小、对齐不好、文件系统/LVM 条带；对比 `iostat` 的
    `rareq-sz`。
6.  **想看系统有多少 I/O 在排队**：`aqu-sz` 与 `/sys/block/*/inflight`。

## 相关文章

  - [页缓存与写回](0393_Linux_Kernel_Writeback.md)
  - [NVMe](0396_Linux_Kernel_NVMe.md)
  - [device mapper](0397_Linux_Kernel_DeviceMapper.md)
  - [iostat 详解](0323_Tools_OS_iostat_Detail.md)
