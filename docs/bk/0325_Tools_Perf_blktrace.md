-----

| Title     | Tools Perf blktrace                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:11Z`                               |
| Updated @ | `2026-11-29T17:20:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/325) |

-----

# blktrace

`iostat` 给出的是**聚合**数据（平均延迟、队列长度）。当你需要知道**每一个 I/O
请求**在块层经历了什么——什么时候提交、在队列里等了多久、什么时候下发给设备、设备花了多久完成——就要用
**blktrace**：它追踪块设备层的每个事件，配合 `blkparse` 解析，是分析磁盘延迟、调度器行为和 I/O 模式的利器。

## I/O 请求在块层的生命周期

``` mermaid
flowchart LR
    Q["Q Queued 请求进入块层"] --> G["G Get request 分配请求结构"]
    G --> M["M/F Merge 与相邻请求合并"]
    M --> I["I Inserted 插入调度队列"]
    I --> D["D Dispatched 下发给驱动 设备"]
    D --> C["C Complete 设备完成"]
```

图中：

  - **Q**：上层（文件系统）提交了 I/O；**I**：进入 I/O
    调度器队列；**D**：调度器把它发给设备驱动；**C**：设备完成。
  - 相邻的两个事件之间的时间差就是各阶段的耗时：
      - Q → I/D：在块层（调度器）内排队与合并的时间；
      - **D → C**：设备实际服务的时间（**设备延迟**）；
      - Q → C：请求总耗时（对应 `iostat` 的 `await`，见 [iostat
        详解](0323_Tools_OS_iostat_Detail.md)）。
  - 关键结论：blktrace 能把延迟拆分到**块层排队**还是**设备慢**，这是 `iostat` 做不到的。

## 安装与基本使用

``` bash
sudo apt install blktrace            # 提供 blktrace、blkparse、btt、btrace、blkiomon
sudo mount -t debugfs none /sys/kernel/debug 2>/dev/null     # blktrace 需要 debugfs（通常已挂载）

# 实时追踪并解析（btrace = blktrace | blkparse 的简写）
sudo btrace /dev/nvme0n1

# 追踪 30 秒，保存原始数据（每个 CPU 一个文件）
sudo blktrace -d /dev/nvme0n1 -o trace -w 30
blkparse -i trace | less             # 解析
blkparse -i trace -d trace.bin       # 同时输出二进制，供 btt 分析

# 管道方式
sudo blktrace -d /dev/sda -o - | blkparse -i -
```

## blkparse 输出

``` text
259,0  3   12   0.000100000  4321  Q  WS 123456 + 8 [mysqld]
259,0  3   13   0.000102000  4321  G  WS 123456 + 8 [mysqld]
259,0  3   14   0.000105000  4321  I  WS 123456 + 8 [mysqld]
259,0  3   15   0.000110000  4321  D  WS 123456 + 8 [mysqld]
259,0  1   16   0.000850000     0  C  WS 123456 + 8 [0]
```

| 字段            | 含义                                                                     |
| ------------- | ---------------------------------------------------------------------- |
| `259,0`       | 设备主、次设备号                                                               |
| `3`           | 处理该事件的 CPU                                                             |
| `12`          | 序号                                                                     |
| `0.000100000` | 时间戳（秒，相对追踪开始）                                                          |
| `4321`        | 发起进程 PID                                                               |
| `Q G I D C`   | 事件类型（见上图）；还有 `M` 后合并、`F` 前合并、`P/U` 插拔（plug/unplug）、`S` 睡眠等待请求等         |
| `WS`          | **RWBS 标志**：`R` 读、`W` 写、`D` 丢弃、`S` 同步、`M` 元数据、`A` 预读、`F` 刷新（flush/FUA） |
| `123456 + 8`  | 起始扇区 + 扇区数（8 扇区 = 4 KiB）                                               |
| `[mysqld]`    | 进程名                                                                    |

上例中，请求在 `D`（0.000110）下发、`C`（0.000850）完成：**设备服务时间约 0.74 ms**，而 Q→D 只有
0.01 ms，说明块层排队很短，延迟主要在设备。

## 用 btt 做统计分析

对海量事件，用 `btt` 直接汇总：

``` bash
blkparse -i trace -d trace.bin -q > /dev/null           # 生成二进制
btt -i trace.bin | less                                  # 各阶段延迟统计
btt -i trace.bin -q q2c.lat                              # 输出 Q2C 延迟分布数据
```

`btt` 报告的关键阶段：

| 阶段        | 含义                       |
| --------- | ------------------------ |
| Q2Q       | 相邻请求提交的间隔（到达速率）          |
| Q2G       | 分配请求结构的等待（请求队列耗尽时增大）     |
| G2I / Q2M | 在块层的处理与合并                |
| I2D       | 在调度器队列中**等待下发**的时间（调度排队） |
| **D2C**   | **设备服务时间**（硬件延迟）         |
| **Q2C**   | 总延迟，对应应用看到的 I/O 耗时       |

读法：若 `D2C` 占大头，设备本身慢（或饱和）；若 `I2D`/`Q2G`
很大，是软件队列拥塞，考虑调整调度器、`nr_requests`、队列深度。

## 常见分析

| 问题        | 看什么                                        |
| --------- | ------------------------------------------ |
| 随机还是顺序    | 请求的起始扇区是否连续递增；请求大小分布                       |
| 请求大小      | `+ N` 的分布，小块（4 KiB）居多说明随机小 I/O             |
| 同步 vs 异步  | RWBS 中的 `S`；大量 `WS`（同步写）会直接增加应用延迟          |
| 谁在制造 I/O  | 进程名与 PID 列；写入常来自 `jbd2`（日志）或 `kworker`（回写） |
| flush/FUA | 带 `F` 标志的请求代价高，常来自 `fsync`/日志提交            |
| 合并效果      | `M`、`F`（合并）事件占比                            |

## 更现代的替代：BCC / bpftrace

blktrace 需要写文件、再解析，使用不便且数据量大。eBPF 工具能**在内核里聚合**，开销更小，输出更直观：

``` bash
sudo biolatency-bpfcc -D 1 5        # I/O 延迟直方图，按设备，见 BCC 工具集文章
sudo biosnoop-bpfcc                 # 每个 I/O 的进程、扇区、大小、延迟（类似 blktrace 的简化）
sudo biotop-bpfcc                   # 按进程的 I/O 排行（类似 iotop）
sudo bitesize-bpfcc                 # 请求大小分布
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @[comm] = count(); }'
```

见 [BCC 工具集](0348_Tools_Trace_BCC.md)、[eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)。**日常用 BCC，需要完整事件序列或离线分析时用
blktrace。**

## 注意事项

1.  追踪会产生**大量数据**（高 IOPS 时每秒几十万事件）；限制时间 `-w` 与设备，输出到非被测磁盘（建议 tmpfs，如
    `/dev/shm`），避免追踪本身干扰测试。
2.  需要 root 与 debugfs；容器内通常无权限。
3.  追踪的是**块层**，看不到文件系统、页缓存层面的行为；要关联到文件，需配合 `iosnoop`/`fatrace`/`lsof`。
4.  对 NVMe 多队列设备，请求可能在不同 CPU/队列上并行，事件交错显示是正常的。

## 常见问题

1.  **`BLKTRACESETUP: No such file or directory`**：debugfs 没挂载，执行 `mount
    -t debugfs debugfs /sys/kernel/debug`。
2.  **`blkparse` 输出乱序**：每个 CPU 一个文件，blkparse 会合并排序；确保一起用 `-i trace`（前缀）。
3.  **看到的扇区数与应用写入不一致**：文件系统日志、元数据、对齐、写放大。
4.  **想只看某进程**：`blkparse` 输出 grep，或用 BCC 的 `-p`，见
    [grep](0025_Tools_Text_grep.md)。
5.  **长时间追踪磁盘被占满**：写到 `/dev/shm`，并限时。

## 相关文章

  - [iostat 详解](0323_Tools_OS_iostat_Detail.md)
  - [iotop](0324_Tools_OS_iotop.md)
  - [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)
  - [追踪基础设施：tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
