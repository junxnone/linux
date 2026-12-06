-----

| Title     | Linux Perf ToolsMap                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:22:47Z`                               |
| Updated @ | `2026-12-06T03:22:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/635) |

-----

# 性能工具全景图

Brendan Gregg 的 Linux 性能工具图把工具按**所观测的子系统**排列。排查时先按 [USE
方法](0300_Linux_Perf_USE.md) 决定看哪个资源，再选对应层级的工具：全局观测 → 针对性统计 → 剖析/追踪。

## 按子系统

| 子系统    | 观测（统计）                                     | 剖析/追踪                                         |
| ------ | ------------------------------------------ | --------------------------------------------- |
| CPU    | `top`、`mpstat`、`pidstat`、`vmstat`、`uptime` | `perf`、火焰图、`bpftrace`、`profile`               |
| 内存     | `free`、`vmstat`、`slabtop`、`smem`           | `valgrind`、`memleak`、`perf mem`、`pmap`        |
| 磁盘 I/O | `iostat`、`iotop`、`sar -d`                  | `blktrace`、`biolatency`、`biosnoop`            |
| 文件系统   | `df`、`du`、`lsof`                           | `ext4slower`、`fileslower`、`opensnoop`         |
| 网络     | `ss`、`ip -s`、`sar -n`、`nstat`、`iperf`      | `tcpdump`、`tcplife`、`tcpretrans`、`perf trace` |
| 系统调用   | `strace -c`                                | `strace`、`perf trace`、`bpftrace`              |
| 应用     | 应用自带指标、`py-spy`、`jstack`                   | 语言级 profiler、USDT                             |

``` mermaid
flowchart TD
    A["应用 语言运行时"] --> B["系统库 glibc"]
    B --> C["系统调用接口"]
    C --> D["VFS 文件系统 网络协议栈 调度器 内存管理"]
    D --> E["块设备 网卡驱动"]
    E --> F["硬件 CPU 内存 磁盘 网卡"]
    G["观测点 strace perf bpftrace ftrace iostat sar"] -.-> A
    G -.-> C
    G -.-> D
    G -.-> E
```

图中：每一层都有对应的观测工具；`perf`/`bpftrace` 横跨内核各层，而 `strace` 只在应用与系统调用的边界。

## 分层策略

1.  **60 秒清单**：`uptime`、`dmesg -T | tail`、`vmstat 1`、`mpstat -P
    ALL 1`、`pidstat 1`、`iostat -xz 1`、`free -m`、`sar -n DEV 1`、`sar -n
    TCP,ETCP 1`、`top`。
2.  **定位资源**：CPU 满？内存紧？磁盘忙？网络丢包？
3.  **定位进程与代码**：`pidstat`、`perf
    top`、[火焰图](0340_Tools_Perf_FlameGraph.md)。
4.  **验证假设**：[ftrace](0345_Tools_Trace_ftrace.md)、[eBPF 与
    bpftrace](0347_Tools_Trace_bpftrace.md)。

## 工具选择原则

| 原则        | 说明                                       |
| --------- | ---------------------------------------- |
| 先便宜后昂贵    | 计数器类（`vmstat`）几乎零开销；追踪类可能影响生产            |
| 先全局后局部    | 先看整机，再下钻进程与函数                            |
| 统计 + 剖析结合 | 统计告诉你**哪里异常**，剖析告诉你**为什么**               |
| 注意观测开销    | `strace` 可使程序慢数倍，生产优先用 `perf trace`、eBPF |

## 常用链接

  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)、[排错流程](0302_Linux_Perf_Troubleshooting.md)
  - [perf
    与硬件计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)

## Reference

  - [Linux Performance (Brendan
    Gregg)](https://www.brendangregg.com/linuxperf.html)
