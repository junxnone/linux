-----

| Title     | Tools OS pidstat                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:42Z`                               |
| Updated @ | `2026-11-29T17:06:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/309) |

-----

# pidstat

`pidstat`（sysstat 包）按**进程或线程**统计资源使用，并以**滚动的时间序列**输出。与 `top`
相比，它的优势是：输出是普通文本行，便于记录、重定向和分析；可以同时观察 CPU、内存、磁盘
I/O、上下文切换，并且按固定间隔给出每个区间的**平均值**。找出"到底是谁在消耗资源"首选它。

## 基本用法

``` bash
pidstat                         # 所有活动进程的 CPU（自开机的平均）
pidstat 1                       # 每秒一次，只显示有活动的进程
pidstat 1 5                     # 每秒一次，共 5 次，最后输出平均值
pidstat -p 1234 1               # 只看 PID 1234
pidstat -p ALL 1                # 包括空闲进程
pidstat -C nginx 1              # 命令名包含 nginx 的进程
pidstat -t 1                    # 同时显示每个线程（TID）
pidstat -u 1                    # CPU（默认）
pidstat -r 1                    # 内存
pidstat -d 1                    # 磁盘 I/O
pidstat -w 1                    # 上下文切换
pidstat -v 1                    # 线程数、文件描述符数
pidstat -s 1                    # 栈使用
pidstat -h 1                    # 所有指标在一行（便于脚本）
pidstat -U 1                    # 显示用户名而不是 UID
```

## CPU 使用（-u）

``` text
10:30:02   UID   PID  %usr %system %guest %wait  %CPU  CPU  Command
10:30:03  1000  4321 85.00   3.00   0.00  2.00 88.00    3  python3
```

| 列                  | 含义                                                                                      |
| ------------------ | --------------------------------------------------------------------------------------- |
| `%usr` / `%system` | 用户态 / 内核态 CPU 占比                                                                        |
| `%guest`           | 运行虚拟客户机的时间                                                                              |
| `%wait`            | **进程在运行队列中等待 CPU 的时间占比**（调度延迟的体现），高说明 CPU 争用，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md) |
| `%CPU`             | 总 CPU 占比；多线程进程可超过 100%（多核）                                                              |
| `CPU`              | 最近运行所在的逻辑 CPU，与 [mpstat](0308_Tools_OS_mpstat.md) 的单核高负载对应                              |

## 内存（-r）

``` text
          UID   PID  minflt/s  majflt/s     VSZ     RSS   %MEM  Command
         1000  4321    120.0       0.5  4096000  812000   10.2  python3
```

| 列          | 含义                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------ |
| `minflt/s` | 每秒**次缺页**（不需要读磁盘，如首次访问已分配的页），一般无碍                                                          |
| `majflt/s` | 每秒**主缺页**（需要从磁盘读取，包括换入），**高说明内存不足或在读文件映射**，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md) |
| `VSZ`      | 虚拟内存大小                                                                                     |
| `RSS`      | 常驻物理内存                                                                                     |
| `%MEM`     | 占物理内存比例                                                                                    |

RSS 持续单调增长是内存泄漏的线索，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。

## 磁盘 I/O（-d）

``` text
          UID   PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command
            0  5678       0.0   20480.0       0.0      12  rsync
```

| 列                     | 含义                                     |
| --------------------- | -------------------------------------- |
| `kB_rd/s` / `kB_wr/s` | 每秒读取 / 写入的 KB 数（实际发往磁盘的）               |
| `kB_ccwr/s`           | 被取消的写入（文件被截断导致页缓存的脏页丢弃）                |
| `iodelay`             | 进程等待块 I/O 完成的**时钟节拍**数（高说明 I/O 延迟影响了它） |

`pidstat -d` 能直接指出"是哪个进程在读写磁盘"，是对 [iostat
详解](0323_Tools_OS_iostat_Detail.md) 的补充（iostat 只知道哪块盘忙，不知道谁造成的）；也可用
[iotop](0324_Tools_OS_iotop.md)。

## 上下文切换（-w）

``` text
          UID   PID  cswch/s nvcswch/s  Command
         1000  4321   120.00     3500.00  python3
```

| 列           | 含义                                       |
| ----------- | ---------------------------------------- |
| `cswch/s`   | 每秒**自愿**上下文切换（进程主动让出 CPU，如等 I/O、锁、sleep） |
| `nvcswch/s` | 每秒**非自愿**上下文切换（时间片用完或被更高优先级抢占，说明 CPU 争用） |

非自愿切换很高说明该进程在争抢 CPU；自愿切换很高说明它频繁阻塞（大量锁/IO 等待）。见
[上下文切换](0312_Linux_Perf_ContextSwitch.md)。

## 线程级分析

``` bash
pidstat -t -p 4321 1               # 进程 4321 的各线程
pidstat -t -u -p 4321 1 | sort -k8 -nr | head
top -H -p 4321                     # 线程视图，见 top 文章
```

多线程服务里某个线程占满一个核（`%CPU` 100）时，需要定位线程：在线程级输出里记下 `TID`，再用 `perf`、`gdb` 或
`jstack`（Java，需把 TID 转成 16 进制）进一步分析，见 [perf record 与
report](0338_Tools_Perf_perfrecord.md)、[gdb](0243_Tools_gdb.md)。

## 工作方式与流程

``` mermaid
flowchart LR
    K["/proc/PID/stat status io sched"] -->|"每个间隔读取两次"| D["计算两次读取的差值 除以时间"]
    D --> O["输出该区间内各进程的 CPU 内存 IO 切换速率"]
```

图中：

  - pidstat 读取 `/proc/<PID>/`
    下的累计计数器，对**两次采样的差值**除以时间，得到每秒速率，因此每一行是该区间内的**实际活动**，而不是
    `ps` 那样自进程创建以来的平均。
  - 这也是它比 `ps aux` 的 `%CPU` 更适合观察"当前谁在忙"的原因，`proc` 文件见 [proc 与 sys
    文件系统](0358_Linux_Kernel_ProcSys.md)。

## 实用组合

``` bash
# 按 CPU 找出最忙的进程（观察 5 秒平均）
pidstat -u 1 5 | awk '/^Average/ && $NF != "Command"' | sort -k8 -nr | head

# 一行输出所有指标，便于采集日志
pidstat -h -u -r -d -w -p 4321 5 > pidstat.log &

# 对某个服务持续监控内存增长
pidstat -r -C nginx 60                 # 每分钟一次，看 RSS 趋势

# 记录并保存带时间的结果，之后用 awk 处理
pidstat -h -u 1 60 > cpu.txt
awk '$NF=="python3" {s+=$9} END {print "avg CPU", s/NR}' cpu.txt     # 见 awk 文章
```

## 与其他工具的分工

| 想知道      | 使用                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| 哪个资源有问题  | [vmstat](0307_Tools_OS_vmstat.md)、[iostat 详解](0323_Tools_OS_iostat_Detail.md)、[mpstat](0308_Tools_OS_mpstat.md) |
| 谁在占用该资源  | **pidstat**、[top](0009_Tools_Process_top.md)、[htop](0247_Tools_Process_htop.md)                                 |
| 进程内部在做什么 | [perf record 与 report](0338_Tools_Perf_perfrecord.md)、[strace](0343_Tools_Trace_strace.md)                      |

## 常见问题

1.  **输出只有活动进程**：加 `-p ALL` 显示所有进程。
2.  **%CPU 超过 100%**：多线程，占用了多个核；除以核数可得到整机占比，或用 `-I`（IRIX/Solaris 模式）调整。
3.  **看不到磁盘 I/O 数据**：`-d` 需要内核开启 I/O
    记账（`CONFIG_TASK_IO_ACCOUNTING`），通常已启用；容器内只能看到自己的。
4.  **线程 TID 与 Java 线程号对不上**：`jstack` 中 `nid` 是 **16 进制**的 TID，需转换。
5.  **短命进程漏掉**：pidstat 按间隔采样，生命周期短于一个间隔的进程可能看不到，用 `execsnoop`（见 [BCC
    工具集](0348_Tools_Trace_BCC.md)）追踪。
6.  **进程已退出的数据**：用 `-p PID` 持续记录，之后分析。

## 相关文章

  - [vmstat](0307_Tools_OS_vmstat.md)、[mpstat](0308_Tools_OS_mpstat.md)
  - [iostat](0045_Tools_OS_iostat.md)、[sar](0048_Tools_Networks_sar.md)
  - [top](0009_Tools_Process_top.md)
  - [进程管理总览](0032_Tools_Process.md)
