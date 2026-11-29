-----

| Title     | Linux Perf Troubleshooting                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:06Z`                               |
| Updated @ | `2026-11-29T17:06:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/302) |

-----

# 排错流程

遇到"系统很慢""服务偶尔超时"时，最忌讳**凭感觉乱改**。有章法的排错流程能让你在最短时间内收敛到根因：先复现与量化，再自上而下缩小范围，一次只改一件事，并验证结果。

## 总体流程

``` mermaid
flowchart TD
    A["1 明确问题：什么慢 慢多少 何时开始 影响范围"] --> B["2 收集信息与基线：与正常时对比"]
    B --> C["3 快速全局检查：uptime top vmstat dmesg 日志"]
    C --> D["4 按 USE 方法检查各资源 利用率 饱和度 错误"]
    D --> E{找到异常资源?}
    E -->|是| F["5 定位到进程 线程 代码：perf strace 火焰图"]
    E -->|否| G["检查应用层：锁 线程池 外部依赖 配置变更"]
    F --> H["6 提出假设并验证：一次只改一个变量"]
    G --> H
    H --> I{问题解决?}
    I -->|否| C
    I -->|是| J["7 记录原因与处理 增加监控 预防复发"]
```

图中：

  - 流程是**循环**的：假设被证伪就回到收集信息，而不是继续猜；每轮都应缩小问题范围。
  - 步骤 3、4 是"自上而下"的广度检查，步骤 5 才进入具体工具的深度分析。
  - 最后一步经常被忽略：把根因、证据和处理记录下来，并补上监控告警，否则同样的问题还会再来。

## 1\. 明确问题

在打开任何工具前先回答：

| 问题                             | 为什么重要       |
| ------------------------------ | ----------- |
| 什么变慢了？（整机、某个接口、某类请求、某个批处理）     | 决定排查方向      |
| 慢到什么程度？（延迟从多少到多少，吞吐下降多少）       | 定量目标，便于验证改善 |
| 什么时候开始？是否与发布、配置、流量变化、硬件变动同时发生？ | 变更是最常见的原因   |
| 持续还是间歇？是否有周期（整点、备份窗口）？         | 间歇问题要抓现场    |
| 影响范围？（所有用户还是部分机器、地区、版本）        | 区分局部与全局     |
| 能否稳定复现？                        | 可复现才能验证修复   |

**先问"最近改了什么"**：发布、配置、内核/驱动更新、数据量增长、证书/DNS 变化，往往一句话就能定位。

## 2\. 全局快速检查（前 60 秒）

用一组命令快速"扫一遍"，对应 [USE 方法](0300_Linux_Perf_USE.md) 的各个资源：

``` bash
uptime                          # 负载趋势，见 uptime 文章
dmesg -T | tail                 # 内核报错：OOM、I/O 错误、网卡掉线，见 dmesg 文章
vmstat 1 5                      # r b swap free si so bi bo in cs us sy id wa st，见 vmstat 文章
mpstat -P ALL 1 3               # 每个 CPU 的使用情况，见 mpstat 文章
pidstat 1 3                     # 每个进程的 CPU，见 pidstat 文章
iostat -xz 1 3                  # 磁盘，见 iostat 详解
free -m                         # 内存，见 free 与 available 文章
sar -n DEV 1 3                  # 网络吞吐，见 sar 网络指标
sar -n TCP,ETCP 1 3             # TCP 重传、连接数
top                             # 综合，见 top 文章
```

读取结论的要点：

| 观察                     | 可能的方向                                                              |
| ---------------------- | ------------------------------------------------------------------ |
| `vmstat` 的 `r` 持续大于核数  | CPU 饱和，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)                  |
| `wa`（iowait）高、`b` 列非 0 | 磁盘/存储瓶颈，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)              |
| `si/so` 非 0            | 内存不足，正在使用交换，见 [OOM 分析](0320_Linux_Perf_OOM.md)                     |
| `us` 高                 | 用户态计算，需要剖析，见 [perf record 与 report](0338_Tools_Perf_perfrecord.md) |
| `sy` 高                 | 内核态：系统调用多、网络/磁盘中断，见 [strace](0343_Tools_Trace_strace.md)           |
| `st` 高                 | 虚拟机被宿主挤占（steal）                                                    |
| 网络重传高、丢包               | 链路或对端问题，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)                 |
| 磁盘 `await` 高           | 存储慢或饱和                                                             |

## 3\. 缩小范围：从资源到进程到代码

``` mermaid
flowchart LR
    S["系统级：哪个资源异常"] --> P["进程级：哪个进程在用 pidstat top"]
    P --> T["线程级：top -H pidstat -t"]
    T --> F["函数级：perf record 火焰图"]
    F --> L["代码行与调用链 / 系统调用 strace"]
```

图中：

  - 由粗到细：资源 → 进程 → 线程 → 函数 → 代码行/系统调用，每一步用对应层次的工具，不要一上来就看代码。
  - 对 CPU 密集用 [perf](0338_Tools_Perf_perfrecord.md) 与
    [火焰图](0340_Tools_Perf_FlameGraph.md)；对"在等什么"用 [off-CPU
    分析](0341_Tools_Perf_OffCPU.md) 与
    [strace](0343_Tools_Trace_strace.md)。

## 4\. 分类决策表

| 症状          | 首先检查               | 常用工具                                                                                    |
| ----------- | ------------------ | --------------------------------------------------------------------------------------- |
| CPU 高       | 哪个进程、用户态还是内核态      | `top`、`pidstat`、`perf top`，见 [perf top](0339_Tools_Perf_perftop.md)                     |
| 负载高但 CPU 不高 | 大量进程等 I/O（D 状态）    | `vmstat`、`iostat`、`ps` 看 D 状态                                                           |
| 内存不足/被 OOM  | 谁在吃内存、有无泄漏         | `free`、`smem`、`slabtop`，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)                       |
| 磁盘慢         | 利用率、队列、延迟、错误       | `iostat -x`、`iotop`、`blktrace`、`smartctl`                                               |
| 网络慢/超时      | 带宽、重传、DNS、对端       | `ss -ti`、`mtr`、`tcpdump`，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md) |
| 偶发卡顿        | 与周期任务/GC/日志刷盘的相关性  | `sar` 历史数据、[eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)                              |
| 进程卡死无响应     | 是否死锁、等待外部资源        | `gdb`、`strace -p`、`/proc/<pid>/stack`，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)         |
| 崩溃          | core dump、日志、dmesg | [core dump](0349_Linux_Debug_CoreDump.md)、[gdb 调试](0350_Linux_Debug_gdb.md)             |

## 5\. 验证假设的原则

1.  **一次只改一个变量**，改完立即测量；同时改多项就不知道哪项有效。
2.  **有对照**：与基线、与健康的同类机器对比，见 [基线与对比](0303_Linux_Perf_Baseline.md)。
3.  **以数据为准**：用同一指标前后对比（延迟百分位、吞吐），不是"感觉快了"。
4.  **优先排查便宜、可逆的**：重启服务、回滚变更比深入剖析快；但重启前**先保留现场**（`jstack`、`gcore`、`perf`
    采样、日志）。
5.  **可观测性不要影响现场**：`strace`、`perf` 有开销，`strace` 甚至会显著拖慢进程，生产环境谨慎使用。

## 保留现场的清单

问题复现时，先抓这些数据再处理：

``` bash
mkdir -p /tmp/incident-$(date +%F-%H%M) && cd $_
(date; uptime; vmstat 1 10; mpstat -P ALL 1 5; iostat -xz 1 5; free -m; ss -s) > sys.txt 2>&1
ps -eo pid,ppid,stat,pcpu,pmem,rss,wchan:20,cmd --sort=-pcpu | head -30 > ps.txt
dmesg -T | tail -200 > dmesg.txt
journalctl --since '30 min ago' --no-pager > journal.txt
sudo perf record -F 99 -a -g -- sleep 30       # 全局 CPU 采样，见 perf 文章
tar czf ../incident.tgz .                      # 打包备查，见 tar 文章
```

脚本化后可挂在告警触发上自动执行，见 [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)；打包见
[tar](0189_Tools_File_tar.md)。

## 常见错误做法

| 做法      | 问题                                                      |
| ------- | ------------------------------------------------------- |
| 一上来就重启  | 丢失现场，问题复发时仍不知原因                                         |
| 一次改多个参数 | 无法归因                                                    |
| 只看平均值   | 掩盖尖峰与长尾，见 [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md) |
| 只看单一工具  | 每个工具有盲区，要交叉验证                                           |
| 不对比基线   | 不知道什么是"正常"                                              |
| 盲目调内核参数 | 缺乏依据，可能适得其反，见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)  |
| 没有复盘    | 同类问题重复出现                                                |

## 相关文章

  - [USE 方法](0300_Linux_Perf_USE.md)
  - [基线与对比](0303_Linux_Perf_Baseline.md)
  - [全局观测：top](0009_Tools_Process_top.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
