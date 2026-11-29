-----

| Title     | Tools Benchmark sysbench                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:26:53Z`                               |
| Updated @ | `2026-11-29T17:26:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/333) |

-----

# sysbench

sysbench 是一个脚本化的多线程基准测试工具，可以快速测试 **CPU、内存、磁盘 I/O、线程调度、互斥锁**，还能通过 Lua
脚本测试 **MySQL/PostgreSQL
数据库（OLTP）**。它的优点是**简单、参数少、结果好比较**，适合做服务器选型、对比云主机规格、验证调优效果。更精细的磁盘测试用
[fio](0327_Tools_Benchmark_fio.md)。

## 安装

``` bash
sudo apt install sysbench           # Debian / Ubuntu
sudo dnf install sysbench           # RedHat 系（EPEL）
sysbench --version
sysbench --help                     # 列出内置测试：cpu memory fileio threads mutex
```

## 通用选项

``` bash
sysbench <test> [选项] <prepare|run|cleanup>
```

| 选项                    | 含义                           |
| --------------------- | ---------------------------- |
| `--threads=N`         | 并发线程数（默认 1）                  |
| `--time=S`            | 运行时间（秒，默认 10）                |
| `--events=N`          | 事件上限（0 为不限，与 `--time` 二选一生效） |
| `--report-interval=S` | 每隔 S 秒输出一次中间结果（观察稳定性）        |
| `--percentile=N`      | 延迟百分位（默认 95）                 |

## CPU 测试

``` bash
sysbench cpu --cpu-max-prime=20000 --threads=1 run             # 单线程
sysbench cpu --cpu-max-prime=20000 --threads=$(nproc) run      # 所有核
```

测试内容是**计算不超过指定数值的所有质数**，纯整数运算。

``` text
CPU speed:
    events per second:  1450.23
General statistics:
    total time:                          10.0003s
    total number of events:              14504
Latency (ms):
         min:                                    0.68
         avg:                                    0.69
         max:                                    1.20
         95th percentile:                        0.70
```

| 指标                                      | 含义                               |
| --------------------------------------- | -------------------------------- |
| `events per second`                     | **每秒完成的"事件"数（越高越好）**，主要的对比指标     |
| `total time` / `total number of events` | 总用时 / 总事件数                       |
| `Latency`                               | 单个事件的耗时统计，`95th percentile` 反映长尾 |
| `Threads fairness`                      | 各线程完成事件数的差异，越接近越公平               |

评估扩展性：用 1 线程与 N 线程的结果比较——理想情况 N 线程的 events/s 接近 N 倍；若明显低于，可能是超线程（逻辑核 ≠
物理核）、频率降低（见 [turbostat](0314_Tools_OS_turbostat.md)）、NUMA 或虚拟机限制。

## 内存测试

``` bash
sysbench memory --memory-block-size=1M --memory-total-size=50G --threads=4 run
sysbench memory --memory-oper=read  --memory-access-mode=seq  run     # 读，顺序
sysbench memory --memory-oper=write --memory-access-mode=rnd  run     # 写，随机
```

输出的 `MiB transferred (xxxx MiB/sec)` 就是带宽；注意它**只能反映粗略水平**，要测真实峰值带宽请使用
STREAM/MLC，见 [内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md)。

## 磁盘（fileio）测试

``` bash
cd /data/testdir                                                   # 在要测试的文件系统上
sysbench fileio --file-total-size=10G --file-num=16 prepare        # 1. 创建测试文件
sysbench fileio --file-total-size=10G --file-num=16 --file-test-mode=rndrw \
        --file-io-mode=sync --file-fsync-freq=0 --threads=8 --time=60 --report-interval=10 run    # 2. 运行
sysbench fileio --file-total-size=10G --file-num=16 cleanup        # 3. 清理
```

| 选项                          | 含义                                                                          |
| --------------------------- | --------------------------------------------------------------------------- |
| `--file-total-size`         | 总大小（**应大于内存**，否则命中页缓存）                                                      |
| `--file-test-mode`          | `seqwr` 顺序写、`seqrewr` 顺序重写、`seqrd` 顺序读、`rndrd` 随机读、`rndwr` 随机写、`rndrw` 随机读写 |
| `--file-io-mode`            | `sync`（同步）、`async`、`mmap`                                                   |
| `--file-extra-flags=direct` | 使用 `O_DIRECT` 绕过页缓存，见 [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)  |
| `--file-fsync-freq=N`       | 每 N 次请求 `fsync` 一次；`--file-fsync-all=on` 每次都同步                              |
| `--file-block-size=16384`   | 块大小（默认 16 KiB）                                                              |

输出关注 `reads/s`、`writes/s`、`fsyncs/s`、`read, MiB/s`、`written, MiB/s`
以及延迟。**磁盘测试更推荐 fio**（队列深度、引擎、延迟分布等控制更精细）。

## 线程与锁测试

``` bash
sysbench threads --threads=64 --thread-yields=100 --thread-locks=4 run      # 线程调度：频繁让出与锁
sysbench mutex --threads=64 --mutex-num=4096 --mutex-locks=50000 run        # 互斥锁竞争
```

用于观察**调度器与锁在高并发下的表现**，对比不同内核/调度参数；结果中 `Latency` 与 `Threads fairness`
重要。相关概念见
[上下文切换](0312_Linux_Perf_ContextSwitch.md)、[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 数据库 OLTP 测试

``` bash
# MySQL 例子（需先创建数据库 sbtest 与用户）
sysbench oltp_read_write --mysql-host=127.0.0.1 --mysql-user=sbtest --mysql-password=pw \
        --mysql-db=sbtest --tables=10 --table-size=1000000 --threads=32 --time=120 prepare
sysbench oltp_read_write --mysql-host=127.0.0.1 --mysql-user=sbtest --mysql-password=pw \
        --mysql-db=sbtest --tables=10 --table-size=1000000 --threads=32 --time=120 \
        --report-interval=10 run
```

关键输出：`transactions: xxx (xxx per sec.)`（**TPS**）、`queries: ...
(QPS)`、`95th percentile` 延迟。预置场景有
`oltp_read_only`、`oltp_read_write`、`oltp_point_select`、`oltp_write_only`
等。PostgreSQL 用 `--db-driver=pgsql`。

## 测试流程

``` mermaid
flowchart TD
    A["确定要测什么 CPU 内存 磁盘 数据库"] --> B["记录环境 硬件 内核 频率 governor"]
    B --> C["prepare 准备数据 磁盘与数据库"]
    C --> D["run：固定参数 --time 足够长 --report-interval 观察稳定性"]
    D --> E["多次重复 取中位数 记录波动"]
    E --> F["cleanup 清理 并与基线对比"]
```

图中：

  - 流程强调**可复现**：固定参数、记录环境、多次运行，才能让数字有比较意义。
  - 观察 `--report-interval` 的中间结果：开头与结尾差异大，说明未进入稳态（缓存预热、SSD 垃圾回收、突发额度耗尽）。
  - 对比方法见 [基线与对比](0303_Linux_Perf_Baseline.md)，测试陷阱见
    [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## 解读与对比

| 场景         | 建议                                                                           |
| ---------- | ---------------------------------------------------------------------------- |
| 对比两台机器/云规格 | 同参数同时长；多次取中位数；记录 CPU 型号、频率、核数                                                |
| 验证调优效果     | 调整前后用**完全相同**的命令；一次只改一项                                                      |
| 判断 CPU 扩展性 | 1 线程 vs N 线程；对比物理核数与逻辑核数                                                     |
| 云主机性能不稳定   | 观察不同时间段的差异（共享宿主、突发积分用尽），见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md) 的 `steal` |
| 磁盘测试       | `--file-total-size` 大于内存，或使用 `direct`；SSD 预热稳态                               |

## 局限

  - sysbench 的 CPU 测试是**简单的整数运算**，不代表真实应用（浮点、SIMD、缓存、分支行为不同），不能据此推断业务性能。
  - 单一指标不能代表整机，应结合业务自身的压测。
  - 对 NVMe 高端设备，sysbench fileio 可能先成为瓶颈；使用
    [fio](0327_Tools_Benchmark_fio.md)。

## 常见问题

1.  **结果每次差异很大**：频率变化、其他进程、虚拟机邻居；固定 governor、关闭后台任务，见
    [turbostat](0314_Tools_OS_turbostat.md)。
2.  **`fileio` 结果高得不合理**：命中页缓存，加大文件或 `direct`。
3.  **`--threads` 越多反而越慢**：超过核数后的上下文切换开销，或锁竞争。
4.  **没有数据库驱动**：安装 `libmysqlclient`/`libpq` 对应版本的 sysbench，或使用官方包。
5.  **想看更详细的分布**：加 `--histogram=on` 输出延迟直方图。

## 相关文章

  - [Benchmark](0129_Tools_Benchmark.md)
  - [fio](0327_Tools_Benchmark_fio.md)
  - [stress-ng](0334_Tools_Benchmark_stressng.md)
  - [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)
