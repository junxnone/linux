-----

| Title     | Tools Benchmark fio                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:21Z`                               |
| Updated @ | `2026-11-29T17:20:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/327) |

-----

# fio

fio（Flexible I/O Tester）是 Linux 下**最强大的磁盘 I/O
基准测试工具**：可以精确定义读写模式（顺序/随机、读/写比例、块大小、队列深度、线程数），测量
IOPS、带宽和延迟分布。评估新硬盘、对比文件系统/调度器、验证云盘规格、复现应用 I/O
特征，都靠它。**测试写入会破坏数据，务必指定正确的文件/设备，不要在有数据的磁盘上直接测。**

## 基本用法

``` bash
sudo apt install fio
fio --name=test --filename=/data/fio.bin --size=2G --rw=randread --bs=4k \
    --iodepth=32 --numjobs=4 --ioengine=libaio --direct=1 \
    --runtime=60 --time_based --group_reporting
```

关键参数：

| 参数                           | 含义                                                                               |
| ---------------------------- | -------------------------------------------------------------------------------- |
| `--name`                     | 作业名                                                                              |
| `--filename`                 | 测试目标：**文件**（安全）或块设备（`/dev/nvme0n1`，**会覆盖数据**）                                    |
| `--size`                     | 每个作业使用的数据量                                                                       |
| `--rw`                       | 访问模式：`read`、`write`、`randread`、`randwrite`、`rw`/`readwrite`（顺序混合）、`randrw`（随机混合） |
| `--rwmixread`                | 混合模式中读的百分比（如 70 = 7:3）                                                           |
| `--bs`                       | 块大小：随机测 `4k`，顺序测 `1M`                                                            |
| `--iodepth`                  | 每个作业的**队列深度**（同时在途的 I/O 数）                                                       |
| `--numjobs`                  | 并行作业（线程/进程）数                                                                     |
| `--ioengine`                 | I/O 引擎：`libaio`（异步，常用）、`io_uring`（新）、`psync`（同步）、`sync`                          |
| `--direct=1`                 | **绕过页缓存**（`O_DIRECT`），测真实磁盘；见 [文件系统缓存](0326_Linux_Perf_PageCache.md)             |
| `--runtime` + `--time_based` | 按时间运行（而不是按数据量）                                                                   |
| `--ramp_time`                | 预热时间，不计入结果                                                                       |
| `--group_reporting`          | 把多个作业合并报告                                                                        |
| `--output-format=json`       | JSON 输出，配合 [jq](0232_Tools_Text_jq.md)                                           |

## 四类典型测试

| 目的       | 命令要点                                              | 关注指标            |
| -------- | ------------------------------------------------- | --------------- |
| 顺序读带宽    | `--rw=read --bs=1M --iodepth=16`                  | **BW**（MB/s）    |
| 顺序写带宽    | `--rw=write --bs=1M --iodepth=16`                 | BW              |
| 随机读 IOPS | `--rw=randread --bs=4k --iodepth=32 --numjobs=4`  | **IOPS**、延迟     |
| 随机写 IOPS | `--rw=randwrite --bs=4k --iodepth=32 --numjobs=4` | IOPS、延迟         |
| 混合（数据库式） | `--rw=randrw --rwmixread=70 --bs=8k`              | IOPS 与读写延迟      |
| 纯延迟      | `--rw=randread --bs=4k --iodepth=1 --numjobs=1`   | **延迟**（p50/p99） |

注意：**测延迟要用队列深度 1**；测最大 IOPS/带宽要用较大的队列深度和并发。两者要分别测，见
[延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)。

## 解读输出

``` text
test: (groupid=0, jobs=4): err= 0: pid=4321
  read: IOPS=285k, BW=1114MiB/s (1168MB/s)(65.3GiB/60001msec)
    slat (usec): min=1, max=300, avg=3.2, stdev=2.1
    clat (usec): min=20, max=12000, avg=445.8, stdev=180.3
     lat (usec): min=25, max=12010, avg=449.0, stdev=180.4
    clat percentiles (usec):
     |  1.00th=[  120],  50.00th=[  420],  90.00th=[  650],
     | 99.00th=[ 1100],  99.90th=[ 2800],  99.99th=[ 6500]
  cpu          : usr=8.5%, sys=35%, ctx=17000000
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=100.0%
Run status group 0: READ: bw=1114MiB/s, io=65.3GiB, run=60001msec
Disk stats: nvme0n1: ios=17000000/0, util=99.2%
```

| 项                  | 含义                                                             |
| ------------------ | -------------------------------------------------------------- |
| `IOPS` / `BW`      | 每秒 I/O 数 / 带宽，主要结果                                             |
| `slat`             | 提交延迟：应用把 I/O 提交给内核的耗时                                          |
| `clat`             | **完成延迟**：从提交到完成的时间（主要关注）                                       |
| `lat`              | 总延迟 = slat + clat                                              |
| `clat percentiles` | **延迟百分位**：p50（中位数）、p99、p99.9、p99.99，尾延迟判断                      |
| `IO depths`        | 实际维持的队列深度分布                                                    |
| `cpu`              | fio 自己消耗的 CPU；`sys` 高说明内核路径占比大                                 |
| `Disk stats`       | 来自内核的设备统计，`util` 见 [iostat 详解](0323_Tools_OS_iostat_Detail.md) |

**一定要看百分位而不只是平均值**：平均延迟 445 μs，但 p99.99 达到 6.5 ms，对延迟敏感的应用来说才是问题。

## 用作业文件

复杂场景写成配置文件 `job.fio`：

``` ini
[global]
ioengine=libaio
direct=1
runtime=60
time_based
group_reporting
filename=/data/fio.bin
size=4G

[randread-4k]
rw=randread
bs=4k
iodepth=32
numjobs=4

[seqwrite-1m]
stonewall                 ; 等前面的作业结束再开始（串行）
rw=write
bs=1M
iodepth=8
numjobs=1
```

``` bash
fio job.fio
fio job.fio --output-format=json --output=result.json
```

`[global]` 段是所有作业的默认值，`stonewall` 让作业串行执行，用来把多种测试组合在一起。

## 测试流程

``` mermaid
flowchart TD
    A["确定要回答的问题：带宽 IOPS 还是延迟"] --> B["选择目标：测试文件在目标文件系统上 或 裸设备（会清数据）"]
    B --> C["设计负载：块大小 读写比例 队列深度 并发 direct=1"]
    C --> D["预热与稳定：ramp_time 先填满写入 SSD 才有稳态"]
    D --> E["运行并记录：JSON 结果 + iostat 同时观察"]
    E --> F["多次重复 取稳定值 并与基线对比"]
```

图中：

  - 先明确问题再设计负载：想知道"数据库跑在这块盘上够不够快"，就用接近数据库的块大小与读写比例。
  - 预热很重要：新 SSD
    在"全新状态"下性能虚高，写满后因垃圾回收降到**稳态**；云盘有突发额度（burst），需要运行足够长以越过突发窗口。
  - 测试同时开 `iostat -x 1` 观察，交叉验证，见 [iostat
    详解](0323_Tools_OS_iostat_Detail.md)；对比与记录见
    [基线与对比](0303_Linux_Perf_Baseline.md)。

## 结果受哪些因素影响

| 因素        | 说明                                                                          |
| --------- | --------------------------------------------------------------------------- |
| 页缓存       | 不加 `--direct=1`，测到的是内存速度                                                    |
| 队列深度与并发   | 并行设备（NVMe）需要足够深的队列才能跑满                                                      |
| 文件系统与挂载选项 | ext4/xfs 的日志、`noatime`、barrier；见 [ext4 xfs btrfs](0261_FileSystem_Types.md) |
| I/O 调度器   | `none`/`mq-deadline`/`bfq`，见 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)  |
| SSD 状态    | 剩余空间、写入历史、过度配置、温度                                                           |
| CPU 频率与绑核 | 高 IOPS 时 CPU 可能成瓶颈，见 [turbostat](0314_Tools_OS_turbostat.md)                |
| 虚拟化/云盘    | IOPS 与带宽配额、突发额度、共享存储抖动                                                      |
| 测试文件大小    | 太小全在设备缓存/控制器缓存，建议大于缓存与内存                                                    |

## 实用技巧

``` bash
fio --name=lat --rw=randread --bs=4k --iodepth=1 --direct=1 --size=1G --filename=/data/t --runtime=30 --time_based --lat_percentiles=1
fio --name=w --rw=randwrite --bs=4k --iodepth=64 --numjobs=8 --size=10G --filename=/data/t --fsync=1    # 每次写后 fsync，模拟数据库
fio --name=trace --read_iolog=trace.log ...            # 回放 blktrace 记录的 I/O（见 blktrace 文章）
fio --enghelp                                          # 列出可用引擎
fio --showcmd job.fio                                  # 把作业转成命令行
cat /sys/block/nvme0n1/queue/scheduler                 # 记录测试时的调度器
rm /data/fio.bin                                       # 测试后清理
```

测试结果应与环境信息（硬件、内核、文件系统、挂载选项、参数）一起保存，见
[Benchmark](0129_Tools_Benchmark.md)、[基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## 常见问题

1.  **IOPS 高得离谱**：没有 `--direct=1`，命中页缓存。
2.  **结果前后不一致**：SSD 预热/稳态、突发额度、温度降频、后台任务；增加 `ramp_time` 与运行时间，多次重复。
3.  **直接测块设备提示 `Device or resource busy`**：设备被挂载/占用；不要对有数据的设备测写入。
4.  **`io_uring` 引擎不可用**：内核版本太低，或被限制（安全设置），改用 `libaio`，见
    [io\_uring](0402_Linux_Kernel_Network_iouring.md)。
5.  **队列深度没有达到设定值**：设备或内核限制；`IO depths` 分布能看出。
6.  **测试文件占满磁盘**：`--size`、`numjobs` 总量要小于可用空间，检查 [du
    df](0226_Tools_File_DiskUsage.md)。
7.  **想测文件系统而不是裸设备**：用 `--directory` 与 `--size`，让 fio 创建文件。

## 相关文章

  - [Benchmark](0129_Tools_Benchmark.md)
  - [iostat 详解](0323_Tools_OS_iostat_Detail.md)
  - [基线与对比](0303_Linux_Perf_Baseline.md)
  - [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)
