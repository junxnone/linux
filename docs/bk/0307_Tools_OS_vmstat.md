-----

| Title     | Tools OS vmstat                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:32Z`                               |
| Updated @ | `2026-11-29T17:06:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/307) |

-----

# vmstat

`vmstat`（virtual memory statistics）以**一行一个时间点**的形式，汇总显示进程、内存、交换、块
I/O、中断、上下文切换和 CPU 使用情况。它的特点是**极轻量、信息密度高**，一条命令就能同时判断 CPU、内存和 I/O
哪个出了问题，是"前 60 秒"排查的核心命令。

## 基本用法

``` bash
vmstat                 # 开机以来的平均值（只一行，参考价值有限）
vmstat 1               # 每 1 秒输出一行，Ctrl+C 停止
vmstat 1 10            # 每秒一次，共 10 次
vmstat -w 1            # 宽格式，列更清晰
vmstat -S M 1          # 内存单位用 MB（k/K/m/M）
vmstat -a 1            # 显示活跃/非活跃内存，替代 buff/cache
vmstat -s              # 内存与事件的计数汇总
vmstat -d              # 各磁盘统计
vmstat -D              # 磁盘总览
vmstat -t 1            # 每行附带时间戳
```

**注意：第一行是自开机以来的平均值，不代表当前状态，要看第二行起的数据。**

## 输出各列

``` text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  0      0 812340  90112 3012044    0    0     5    20  310  620  8  3 88  1  0
```

| 分组     | 列       | 含义                            | 关注点                                                        |
| ------ | ------- | ----------------------------- | ---------------------------------------------------------- |
| procs  | `r`     | **运行队列**长度：正在运行 + 等待 CPU 的进程数 | 持续大于 CPU 核数 → CPU 饱和                                       |
|        | `b`     | 处于**不可中断睡眠**（D，等 I/O）的进程数     | 持续大于 0 → I/O 等待，见 [负载](0304_Linux_Perf_LoadAverage.md)     |
| memory | `swpd`  | 已使用的交换空间                      | 持续增长说明内存紧张                                                 |
|        | `free`  | 空闲内存                          | 低不一定有问题，缓存会占用，见 [free 与 available](0316_Tools_OS_free.md)  |
|        | `buff`  | 块设备缓冲                         |                                                            |
|        | `cache` | 页缓存                           | 可被回收                                                       |
| swap   | `si`    | 每秒从交换区**换入**的数据量（KB/s）        | **持续非 0 说明内存不足并在换页**                                       |
|        | `so`    | 每秒**换出**到交换区的数据量              | 同上，更严重                                                     |
| io     | `bi`    | 每秒从块设备**读入**的块数               | 磁盘读负载                                                      |
|        | `bo`    | 每秒**写出**到块设备的块数               | 磁盘写负载                                                      |
| system | `in`    | 每秒中断数（含时钟中断）                  | 异常高可能是硬件或网络风暴                                              |
|        | `cs`    | 每秒**上下文切换**数                  | 异常高可能是线程过多/锁竞争，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md) |
| cpu    | `us`    | 用户态 CPU 时间百分比                 | 应用计算                                                       |
|        | `sy`    | 内核态 CPU 时间百分比                 | 系统调用、网络、中断处理                                               |
|        | `id`    | 空闲                            |                                                            |
|        | `wa`    | 等待 I/O 的 CPU 空闲百分比            | 高 → 存储瓶颈                                                   |
|        | `st`    | 被虚拟化宿主"偷走"的时间                 | 高 → 虚拟机被其他租户挤占                                             |

cpu 的几列相加为 100%，见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)。

## 判读流程

``` mermaid
flowchart TD
    A["vmstat 1 观察几行"] --> B{"r 大于 CPU 核数"}
    B -->|是| C["CPU 饱和：us 高 → 应用计算；sy 高 → 内核或系统调用"]
    B -->|否| D{"b 大 且 wa 高"}
    D -->|是| E["I/O 瓶颈：iostat -x 看哪块盘 iotop 看哪个进程"]
    D -->|否| F{"si so 持续非 0"}
    F -->|是| G["内存不足在换页：free 与 smem 查谁占内存"]
    F -->|否| H{"st 高"}
    H -->|是| I["虚拟机被宿主挤占 联系云厂商 / 迁移"]
    H -->|否| J["看 cs in 是否异常 再进入应用层排查"]
```

图中：

  - 一屏 `vmstat` 数据就能把问题归类到 CPU、I/O、内存、虚拟化或应用层，然后再换专用工具深入。
  - 看**趋势**而不是单行：问题往往表现为某几列持续偏离。
  - 关键结论：`r`、`b`、`si/so`、`wa`、`st` 这五项最能说明问题。

## 典型场景的样子

| 场景        | vmstat 表现                                   |
| --------- | ------------------------------------------- |
| CPU 密集计算  | `r` ≈ 核数或更大，`us` 高，`id` 低                   |
| 磁盘瓶颈      | `b` 大于 0，`wa` 高，`bi/bo` 大，`us/sy` 低         |
| 内存不足      | `si/so` 持续非 0，`swpd` 增长，`free` 很小，`wa` 可能上升 |
| 大量小包/系统调用 | `sy` 高，`in`、`cs` 高                          |
| 线程过多、锁竞争  | `cs` 很高，`r` 大，`us`/`sy` 不一定很高               |
| 空闲系统      | `r=0`，`id` 接近 100，`si/so=0`                 |
| 虚拟机被限制    | `st` 明显非 0                                  |

## 磁盘与统计

``` bash
vmstat -d              # 各磁盘：读写次数、扇区、耗时
vmstat -D              # 磁盘汇总
vmstat -s | head       # 内存各项总量、CPU 时间累计、中断/上下文切换总数
vmstat -p /dev/sda1    # 某分区的读写统计
```

更细致的磁盘分析用 [iostat 详解](0323_Tools_OS_iostat_Detail.md)；`vmstat -s`
的计数是**开机以来**的累计值，常用于对比前后差值。

## 与其他工具对比

| 工具                                                                    | 特点                                                 |
| --------------------------------------------------------------------- | -------------------------------------------------- |
| `vmstat`                                                              | 全局、轻量、一行一时间点，适合快速判断类别                              |
| [top](0009_Tools_Process_top.md) / [htop](0247_Tools_Process_htop.md) | 以**进程**为中心，实时刷新                                    |
| [mpstat](0308_Tools_OS_mpstat.md)                                     | **每个 CPU** 的使用率，发现单核打满                             |
| [pidstat](0309_Tools_OS_pidstat.md)                                   | **每个进程**的 CPU、内存、I/O、切换                            |
| [iostat](0045_Tools_OS_iostat.md)                                     | 磁盘详细指标                                             |
| [sar](0048_Tools_Networks_sar.md)                                     | 历史数据与多种资源，可回溯                                      |
| `free`                                                                | 内存使用情况，见 [free 与 available](0316_Tools_OS_free.md) |

`vmstat` 看到类别后，换 `pidstat`/`top` 找进程、`iostat` 找磁盘、`perf` 找代码，见
[排错流程](0302_Linux_Perf_Troubleshooting.md)。

## 使用技巧

``` bash
vmstat 1 | awk 'NR>2 {print strftime("%T"), $0}'            # 加时间戳
vmstat -t -w 5 > vmstat.log &                                # 后台长期记录，见 作业控制 文章
vmstat 1 | awk 'NR>2 && $1>8 {print "high runq:", $0}'       # 条件过滤（运行队列大于 8）
watch -n 1 vmstat                                            # 配合 watch，见 watch 文章
```

## 常见问题

1.  **第一行数据不对**：它是开机以来的平均值，忽略；从第二行起才是当前周期的数据。
2.  **`free` 很小是否内存不足**：不一定，缓存占用的内存可回收；看 `si/so` 是否持续非 0 才是真正压力，见 [free
    与 available](0316_Tools_OS_free.md)。
3.  **`bi/bo` 的单位**：块（通常 1024 字节），不同版本略有差异，换算见 `man vmstat`。
4.  **`wa` 高但磁盘不忙**：可能在等网络文件系统（NFS）或慢速设备，见
    [NFS](0238_Tools_Remote_NFS.md)。
5.  **多核机器 `us` 只有 12%（8 核）却卡**：可能是单线程应用占满 1 个核，用
    [mpstat](0308_Tools_OS_mpstat.md) 看每核。
6.  **`st` 一直高**：虚拟机资源被宿主机超卖。

## 相关文章

  - [负载与 load average](0304_Linux_Perf_LoadAverage.md)
  - [mpstat](0308_Tools_OS_mpstat.md)、[pidstat](0309_Tools_OS_pidstat.md)
  - [排错流程](0302_Linux_Perf_Troubleshooting.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
