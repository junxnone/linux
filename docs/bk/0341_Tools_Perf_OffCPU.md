-----

| Title     | Tools Perf OffCPU                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:27:36Z`                               |
| Updated @ | `2026-11-29T17:27:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/341) |

-----

# off-CPU 分析

[perf record](0338_Tools_Perf_perfrecord.md) 和
[火焰图](0340_Tools_Perf_FlameGraph.md) 回答"CPU
时间花在哪里"（**on-CPU**）。但很多"程序很慢却不怎么占
CPU"的问题，时间其实花在**等待**上：等磁盘、等网络、等锁、等
`sleep`、被调度器抢占后排队。这些时间在 CPU 采样里**完全看不到**。**off-CPU
分析**就是专门分析任务**不在 CPU 上**（被阻塞/睡眠）的时间，找出"它在等什么"。

## 完整的时间去向

``` mermaid
flowchart LR
    A["任务的墙钟时间"] --> B["on-CPU：正在 CPU 上执行 perf 采样可见"]
    A --> C["off-CPU：不在 CPU 上"]
    C --> D["阻塞等待 I/O 网络 管道 sleep"]
    C --> E["等待锁 futex mutex"]
    C --> F["在运行队列中等 CPU 调度延迟"]
    C --> G["缺页换页 等内存回收"]
```

图中：

  - 任务的总耗时 = **on-CPU 时间 + off-CPU 时间**。传统 CPU 采样只覆盖前者。
  - off-CPU 又分几类：**主动阻塞**（I/O、`sleep`、等锁）、**排队等 CPU**（调度延迟，见
    [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)）、**内存相关等待**（缺页、回收，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)）。
  - 关键结论：**CPU 使用率低而延迟高**时，几乎总是 off-CPU 问题，on-CPU 火焰图再漂亮也找不到原因。

## 什么时候需要

| 现象                                    | 提示                                                          |
| ------------------------------------- | ----------------------------------------------------------- |
| 请求延迟高，但 CPU 使用率低                      | 在等待，不在计算                                                    |
| `perf stat` 显示 `CPUs utilized` 远小于线程数 | 大部分时间在睡眠，见 [perf stat](0337_Tools_Perf_perfstat.md)         |
| 平均负载高但 CPU 空闲，大量 D 状态进程               | 在等 I/O，见 [负载与 load average](0304_Linux_Perf_LoadAverage.md) |
| 偶发长尾延迟                                | 某次等待特别久（锁、I/O、GC 停顿）                                        |
| 多线程程序扩展性差                             | 线程互相等待锁                                                     |

## 如何测量

### 1\. 快速判断：线程在等什么

``` bash
ps -eo pid,tid,stat,wchan:30,cmd | awk '$3 ~ /^D/'          # D 状态线程与其内核等待点（wchan）
cat /proc/<pid>/stack                                        # 该进程当前的内核栈（需要 root）
cat /proc/<pid>/wchan; echo                                  # 睡眠在哪个内核函数
sudo cat /proc/<pid>/task/*/stack | sort | uniq -c | sort -nr | head     # 各线程的内核栈汇总，见 uniq 文章
pidstat -w -t -p <pid> 1                                     # 自愿切换多说明在阻塞，见 pidstat 文章
```

`wchan`（wait channel）是任务睡眠所在的内核函数（如
`io_schedule`、`futex_wait_queue`、`tcp_recvmsg`），一眼能看出大致在等什么。

### 2\. 用 eBPF 测量 off-CPU 时间

核心思路：记录任务**被切出 CPU**（`sched_switch`）的时刻与栈，在**切回** CPU 时计算阻塞时长，按栈汇总：

``` bash
# BCC 工具：offcputime，统计各调用栈阻塞的总时间（微秒）
sudo offcputime-bpfcc -p <pid> 30                         # 对某进程采 30 秒
sudo offcputime-bpfcc -df -p <pid> 30 > out.stacks        # 折叠格式（-f），用于生成火焰图
./flamegraph.pl --color=io --countname=us < out.stacks > offcpu.svg   # 生成 off-CPU 火焰图
sudo offcputime-bpfcc -u -p <pid> 10                      # 只看用户态栈
sudo offcputime-bpfcc -m 1000 -p <pid> 10                 # 只统计阻塞超过 1000 微秒的事件
```

``` bash
# bpftrace 一行脚本：按进程名汇总阻塞时间直方图
sudo bpftrace -e '
tracepoint:sched:sched_switch { @start[args->prev_pid] = nsecs; }
tracepoint:sched:sched_switch /@start[args->next_pid]/ {
    @blocked_us[args->next_comm] = hist((nsecs - @start[args->next_pid]) / 1000);
    delete(@start[args->next_pid]);
}'
```

工具详见 [BCC 工具集](0348_Tools_Trace_BCC.md)、[eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)、[tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)。

### 3\. perf 的方式

``` bash
sudo perf record -e sched:sched_switch -e sched:sched_stat_sleep -e sched:sched_stat_blocked -a -g -- sleep 10
sudo perf sched record -- sleep 10 && sudo perf sched latency          # 调度延迟，见 perf 文章
sudo perf trace -s -p <pid>                                            # 系统调用时间汇总（含阻塞型调用耗时）
```

`sched_stat_*` 跟踪点需要内核开启调度统计（`kernel.sched_schedstats=1`）。off-CPU
事件的频率很高（每次睡眠/唤醒），开销远大于 CPU 采样，**应限定进程与时长**，见
[采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 读 off-CPU 火焰图

off-CPU 火焰图的**宽度表示阻塞的总时间**（而不是采样次数），底部是入口、顶部是阻塞点：

``` text
                    [ futex_wait / schedule ]       ← 等待在锁/条件变量
              [ pthread_cond_wait ]
        [ worker_loop ]
 [ start_thread ──────────────────────────────  ]
```

| 顶部（阻塞点）出现                                       | 含义                | 下一步                                                                                               |
| ----------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------- |
| `futex_wait`、`pthread_mutex_lock`               | 等待锁/条件变量          | 锁竞争：缩小临界区、拆分锁，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[线程与 futex](0369_Linux_Kernel_Futex.md) |
| `io_schedule`、`blk_*`、`ext4_*`                  | 等磁盘 I/O           | 看 [iostat 详解](0323_Tools_OS_iostat_Detail.md)、[blktrace](0325_Tools_Perf_blktrace.md)             |
| `tcp_recvmsg`、`sk_wait_data`、`epoll_wait`       | 等网络数据/对端响应        | 若是服务端空闲等待，正常；客户端调用外部服务时要看对端延迟，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)      |
| `nanosleep`、`clock_nanosleep`                   | 主动 `sleep`        | 是否有不必要的 sleep/轮询                                                                                  |
| `do_page_fault`、`wait_on_page_*`、`mem_cgroup_*` | 缺页、内存回收、cgroup 限流 | 内存压力，见 [OOM 分析](0320_Linux_Perf_OOM.md)、[cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)            |
| `schedule` 在 `rq` 相关                            | 排队等 CPU           | CPU 饱和，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)                                                 |

注意：**空闲的工作线程（等待任务的线程池线程）也会产生大量 off-CPU
时间**，这并不是问题；要聚焦于**请求路径上的线程**以及与延迟相关的阻塞。

## 与 on-CPU 结合

``` mermaid
flowchart TD
    A["请求变慢"] --> B["先看 on-CPU 火焰图：CPU 是否有热点"]
    B -->|"CPU 密集 占比高"| C["优化 CPU 热点 perf record"]
    B -->|"CPU 占比低 时间不在这里"| D["off-CPU 分析：阻塞在 I/O 锁 网络 调度"]
    D --> E["定位到具体等待点与调用路径"]
    E --> F["针对性优化：减少同步 I/O 缩短临界区 异步化 调整并发"]
```

图中：

  - 先用 on-CPU 排除"CPU 计算慢"的可能，再用 off-CPU 找"等待慢"。两者合起来覆盖任务的全部时间。
  - 实际工作中常对同一时间窗口各采一份，比较哪一类时间占大头，决定优化方向。

## 注意事项

1.  **开销**：跟踪每次上下文切换，在高切换率系统上开销大；限定 PID、缩短时间，或用 eBPF 内核内聚合。
2.  **栈信息**：用户态栈需要帧指针/符号，见 [perf record 与
    report](0338_Tools_Perf_perfrecord.md)。
3.  **阻塞原因与根因**：off-CPU 只告诉你"在等什么"，不告诉你"为什么对方慢"；如等网络响应，根因在对端，需要对端的数据。
4.  **异步/事件驱动程序**：单线程事件循环中，等待可能隐藏在 `epoll_wait`，需要结合应用层追踪（如请求的分布式追踪）。
5.  **时间线**：off-CPU 火焰图只给汇总，不含时间顺序；需要事件序列用 [ftrace 与
    trace-cmd](0345_Tools_Trace_ftrace.md)/`perf trace`。

## 常见问题

1.  **off-CPU 火焰图里大部分是 `epoll_wait`/`futex_wait` 空闲线程**：过滤掉与请求无关的线程，或只看
    `-p` 指定的工作线程、过滤短时间。
2.  **看不到用户态栈**：缺帧指针，见 [火焰图](0340_Tools_Perf_FlameGraph.md) 的栈信息前提。
3.  **没有 `offcputime`**：安装 BCC（`bpfcc-tools`），或用 bpftrace 自己写。
4.  **和 `strace -T`/`-c` 的区别**：strace 能看每个系统调用耗时但开销大；off-CPU
    通过内核事件，开销较小且包含**调度等待**。
5.  **内核太旧不支持 eBPF**：用 `perf sched`、`/proc/<pid>/stack` 采样法替代，见 [eBPF
    原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 相关文章

  - [火焰图](0340_Tools_Perf_FlameGraph.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)
