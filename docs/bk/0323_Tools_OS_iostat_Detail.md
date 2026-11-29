-----

| Title     | Tools OS iostat Detail                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:00Z`                               |
| Updated @ | `2026-11-29T17:20:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/323) |

-----

# iostat 详解

[iostat](0045_Tools_OS_iostat.md) 是 sysstat 包中查看**磁盘 I/O 与 CPU**
的核心工具。基础用法见已有文章，本文聚焦**如何正确读懂 `iostat -x` 的各个指标**——特别是
`%util`、`await`、`aqu-sz` 的含义，以及在 SSD/NVMe 与 RAID 上的解读差异。

## 常用命令

``` bash
iostat -x 1                  # 每秒一次，扩展统计（排查磁盘首选）
iostat -xz 1                 # -z：不显示完全空闲的设备
iostat -xm 1                 # 以 MB 为单位
iostat -xdp sda 1            # 只看磁盘（-d），含其分区（-p）
iostat -x -p ALL 1
iostat -c 1                  # 只显示 CPU
iostat -t -x 1               # 带时间戳
iostat -N 1                  # 显示 LVM/device-mapper 设备的名字
```

**第一份报告是开机以来的平均值**，从第二份起才是当前区间的数据。

## 扩展输出（新版 sysstat）

``` text
Device   r/s   rkB/s  rrqm/s %rrqm r_await rareq-sz   w/s   wkB/s  wrqm/s %wrqm w_await wareq-sz  d/s ... aqu-sz %util
nvme0n1 1200  48000     0.0   0.0    0.35    40.0    800  32000    5.0   0.6    1.20    40.0   0 ...   1.35  42.0
```

| 列                     | 含义                            | 怎么看              |
| --------------------- | ----------------------------- | ---------------- |
| `r/s`、`w/s`           | 每秒读/写**请求数**（合并后发给设备的 IOPS）   | 随机负载的核心指标        |
| `rkB/s`、`wkB/s`       | 每秒读/写数据量                      | 吞吐（带宽）           |
| `rrqm/s`、`wrqm/s`     | 每秒**合并**的读/写请求（调度器把相邻的小请求合并）  | 顺序负载合并多          |
| `r_await`、`w_await`   | 读/写请求的**平均延迟**（ms，含排队 + 服务时间） | 判断磁盘慢的关键         |
| `rareq-sz`、`wareq-sz` | 平均每个请求的大小（KB）                 | 区分大块顺序与小块随机      |
| `aqu-sz`              | 平均**队列长度**（排队 + 正在服务的请求数）     | 饱和度，对应 Little 定律 |
| `%util`               | 设备处于"忙"状态的时间占比                | **见下文：对并行设备不可靠** |
| `d/s` 等               | 丢弃（TRIM）请求统计                  |                  |

旧版 sysstat
的列名：`await`（读写平均）、`avgqu-sz`（队列长度）、`avgrq-sz`（请求大小，单位扇区）、`svctm`（已废弃，不可信）。

## 三个最关键的指标

### 1\. await：延迟

`await`（读+写合计时叫 `await`，新版分为
`r_await`/`w_await`）是请求从提交到完成的**总耗时**，包括在队列中的等待和设备的服务时间，直接对应应用感受到的
I/O 延迟。参考范围：

| 设备       | 正常 await  | 需要关注        |
| -------- | --------- | ----------- |
| NVMe SSD | 0.05–1 ms | \> 5 ms     |
| SATA SSD | 0.1–2 ms  | \> 10 ms    |
| 机械盘      | 5–15 ms   | \> 30–50 ms |
| 网络/云盘    | 1–10 ms   | 视 SLA       |

### 2\. aqu-sz：队列长度（饱和度）

遵循 Little 定律（见 [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)）：

$$ \\text{aqu-sz} = \\text{IOPS} \\times \\text{await} $$

其中：

  - $\\text{aqu-sz}$：平均在设备中的请求数（队列深度）。
  - $\\text{IOPS}$：每秒完成的请求数，即 `r/s + w/s`。
  - $\\text{await}$：平均每个请求的总耗时（秒，注意 iostat 输出为毫秒，需换算）。

例：IOPS = 2000，await = 5 ms = 0.005 s，则 aqu-sz =
10。队列长期很深（远大于设备并行度）说明设备已饱和，请求在排队，`await`
随之升高。

### 3\. %util：利用率（容易误读）

`%util` 表示设备**在这段时间里至少有一个请求在处理**的时间比例。

  - **单队列设备（机械盘、老式 SATA SSD）**：同一时刻只处理一个请求，`%util` ≈ 100% 就意味着**饱和**。
  - **并行设备（NVMe、RAID、多盘阵列、云盘）**：能同时处理很多请求，`%util` 100%
    只表示"一直有请求在处理"，**并不代表已达到性能极限**；此时要看
    `await` 是否升高、`aqu-sz` 是否持续超过设备并行度。

<!-- end list -->

``` mermaid
flowchart TD
    A["iostat -x 1 看到 %util 很高"] --> B{"设备类型"}
    B -->|"机械盘 / 单队列"| C["util 约 100 视为饱和：看 await 与 aqu-sz"]
    B -->|"NVMe / RAID / 云盘"| D["util 不可靠：以 await 是否上升 与 aqu-sz 是否过深 为准"]
    C --> E["找出谁在读写 pidstat -d 或 iotop"]
    D --> E
```

图中：

  - 判断顺序：先确认设备类型，再选择可靠的指标；对现代并行设备不要仅凭 `%util` 判断。
  - 得出结论后，定位具体进程用
    [iotop](0324_Tools_OS_iotop.md)、[pidstat](0309_Tools_OS_pidstat.md)
    `-d`。

## 判断流程示例

| 现象                                         | 解读                                                                   |
| ------------------------------------------ | -------------------------------------------------------------------- |
| `r/s`、`w/s` 高、`rareq-sz` 小（4–16 KB）        | **随机 I/O**，瓶颈通常在 IOPS 与延迟                                            |
| `rkB/s` 高、`rareq-sz` 大（128 KB+）、`rrqm/s` 高 | **顺序 I/O**，瓶颈通常在带宽                                                   |
| `await` 随 `aqu-sz` 一起上升                    | 设备过载，请求排队                                                            |
| `await` 高但 `aqu-sz` 小、`r/s` 很低             | 设备本身慢（机械盘寻道、坏盘、降速），查 SMART，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md) |
| `w_await` 远高于 `r_await`                    | 写入受阻：写缓存、同步写（`fsync`）、RAID 校验、SSD 垃圾回收                               |
| `%util` 低但应用卡                              | 问题不在磁盘：在锁、网络或 CPU，见 [排错流程](0302_Linux_Perf_Troubleshooting.md)       |
| 全局 CPU `%iowait` 高                         | 有进程在等 I/O，见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)                 |

## 在特殊设备上的解读

  - **LVM / device-mapper**：`dm-0` 等逻辑设备会与底层物理设备**重复统计**，用 `iostat -N`
    看名字，关注物理盘的数据避免重复计算，见 [LVM](0131_Linux_LVM.md)。
  - **RAID（md）**：`md0` 是阵列整体视图，成员盘各自的 `await`/`util` 能发现**某块盘拖后腿**，见
    [RAID](0262_FileSystem_RAID.md)。
  - **虚拟机/云盘**：`await` 包含网络与后端存储延迟，且可能被限速（IOPS/吞吐上限）——触顶表现为吞吐恒定、`await`
    上升。
  - **NFS**：`iostat` 看不到，用 `nfsiostat`，见
    [NFS](0238_Tools_Remote_NFS.md)。

## 配合其他命令

``` bash
iostat -xz 1 3                          # 先看是哪块盘
sudo pidstat -d 1 3                     # 再看哪个进程（kB_rd/s kB_wr/s iodelay），见 pidstat 文章
sudo iotop -oPa                         # 或 iotop，见 iotop 文章
sudo blktrace -d /dev/nvme0n1 -o - | blkparse -i -     # 请求级追踪，见 blktrace 文章
cat /sys/block/nvme0n1/queue/scheduler  # I/O 调度器；none / mq-deadline / bfq，见 块层与 I/O 调度
cat /sys/block/nvme0n1/queue/nr_requests
sar -d -p 1 3                           # 历史数据，见 sar 文章
```

块层调度器见 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)；基准测试用
[fio](0327_Tools_Benchmark_fio.md) 复现负载。

## 常见问题

1.  **`%util` 100% 磁盘就满了吗**：对 NVMe/RAID 不一定，看 `await` 与 `aqu-sz`。
2.  **`svctm` 去哪了**：已被废弃且不准，新版本移除；用 `await` 与 `aqu-sz`。
3.  **iostat 数据与应用感受不一致**：应用侧可能有文件系统缓存、`fsync` 延迟、排队在更上层；用应用自身指标对照，见
    [页缓存与写回](0393_Linux_Kernel_Writeback.md)。
4.  **`kB_read` 与 `rkB/s` 区别**：前者是累计量，后者是每秒速率；`-x` 输出以速率为主。
5.  **小于一个块的写入合并**：`wrqm/s` 高说明合并良好；随机小写入合并少。

## 相关文章

  - [iostat](0045_Tools_OS_iostat.md)
  - [iotop](0324_Tools_OS_iotop.md)
  - [USE 方法](0300_Linux_Perf_USE.md)
  - [fio](0327_Tools_Benchmark_fio.md)
