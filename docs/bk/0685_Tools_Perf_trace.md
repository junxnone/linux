-----

| Title     | Tools Perf trace                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:24Z`                               |
| Updated @ | `2026-12-06T03:32:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/685) |

-----

# perf trace

`perf trace` 是**更轻量的 `strace`**：用 perf 事件机制追踪系统调用（以及页错误、调度等），**开销远低于
`strace`**（strace 使用 ptrace 逐个停进程），因此可用于生产。可以按进程、系统调用过滤，并统计延迟。系统调用追踪基础见
[strace](0343_Tools_Trace_strace.md)。

## 使用

``` bash
sudo perf trace -p <PID>                         # 追踪某进程的系统调用
sudo perf trace -a -- sleep 5                    # 全系统 5 秒
sudo perf trace -s -p <PID>                      # 汇总：每个系统调用次数、总耗时、平均、最大
sudo perf trace -e openat,read,write ./app       # 只看指定系统调用
sudo perf trace --duration 10 -p <PID>           # 只显示耗时超过 10ms 的
sudo perf trace -F all ls                        # 包括页错误
sudo perf trace --failure -p <PID>               # 只看失败的调用
sudo perf trace -e 'sched:*' -a -- sleep 3       # 也可追踪 tracepoint
sudo perf trace record -o trace.data ./app ; perf trace -i trace.data
```

输出：

``` text
 0.000 ( 0.012 ms): nginx/1234 openat(dfd: CWD, filename: "/etc/hosts", flags: RDONLY|CLOEXEC) = 3
 0.020 ( 0.003 ms): nginx/1234 read(fd: 3, buf: 0x7ffe..., count: 4096) = 220
```

## 与 strace 对比

| 项目       | strace                  | perf trace                        |
| -------- | ----------------------- | --------------------------------- |
| 机制       | ptrace，每次系统调用**停下进程两次** | perf ring buffer，进程不暂停            |
| 开销       | **可使程序慢 10 倍以上**        | 通常 \< 5–10%                       |
| 能否跟已运行进程 | 可以                      | 可以                                |
| 参数解码     | 丰富                      | 较丰富，随版本改善                         |
| 全系统追踪    | 否                       | 是（`-a`）                           |
| 其他事件     | 否                       | 页错误、tracepoint、调度                 |
| 权限       | ptrace 权限               | 需要 perf 权限（`perf_event_paranoid`） |

``` mermaid
flowchart LR
    A["进程执行系统调用"] --> B["strace ptrace 两次停进程 通知 tracer"]
    A --> C["perf trace 事件写入缓冲 进程继续"]
    C --> D["用户态读取 并 解码显示"]
```

图中：`strace` 在每个系统调用入口和出口都要把控制权交给 tracer，所以慢；`perf trace` 只记录事件，不阻塞被追踪进程。

## 排错场景

| 问题       | 方法                                                            |
| -------- | ------------------------------------------------------------- |
| 程序卡住     | `perf trace -p PID` 看最后一个系统调用是什么（`futex`、`epoll_wait`、`read`） |
| 谁在频繁打开文件 | `perf trace -e openat -a --failure`                           |
| 慢系统调用    | `--duration 5`                                                |
| 系统调用分布   | `-s` 汇总，找占时最多的调用                                              |
| 配置文件找不到  | 看 `openat` 返回 `ENOENT`                                        |
| 网络连接失败   | `connect` 返回错误码                                               |

## 注意

  - 需要 root，或设置 `sysctl kernel.perf_event_paranoid=-1`（安全影响）。
  - 容器中使用需要 `CAP_PERFMON`/`SYS_ADMIN`。
  - 对"该用 eBPF"的场景：聚合统计用 [bpftrace
    剖析实战](0679_Linux_Perf_bpftraceCases.md)，更低开销的是
    `syscount`、`opensnoop`（[BCC 工具集](0348_Tools_Trace_BCC.md)）。
  - 与 [火焰图](0340_Tools_Perf_FlameGraph.md)、[perf
    与硬件计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
    搭配。

## Reference

  - `man perf-trace`
