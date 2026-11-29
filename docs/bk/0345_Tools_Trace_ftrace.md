-----

| Title     | Tools Trace ftrace                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:05Z`                               |
| Updated @ | `2026-11-29T17:35:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/345) |

-----

# ftrace 与 trace-cmd

ftrace（function tracer）是 Linux
内核**内置的追踪框架**：可以追踪内核**函数调用**、**函数调用图及耗时**、**调度事件**、**中断延迟**等，通过
`tracefs` 文件系统使用，不需要额外安装。`trace-cmd`
是它的命令行前端，使用更方便。对排查**内核层面**的延迟、调用路径、驱动行为非常有用。原理见
[ftrace 原理](0419_Linux_Kernel_Trace_ftrace.md)。

## 概念

``` mermaid
flowchart LR
    K["内核代码 函数入口被编译器插入 mcount 或 fentry 调用"] --> F["ftrace：动态打开或关闭 patch 成 nop 或跳转"]
    F --> R["环形缓冲区 ring buffer 每个 CPU 一个"]
    R --> U["读取 /sys/kernel/tracing/trace 或 trace_pipe 或 trace-cmd"]
```

图中：

  - 内核编译时在函数入口预留了钩子位置，**不追踪时被替换成空指令（nop），几乎零开销**；开启追踪时才动态 patch
    成跳转，记录到每个 CPU 的环形缓冲区。
  - 通过 `tracefs`（通常挂载在 `/sys/kernel/tracing`）的文件读写即可控制和查看。
  - 关键结论：ftrace 是**内核自带、低开销、无需外部依赖**的追踪方式，适合在没有 eBPF 工具的环境使用。

## 直接使用 tracefs

``` bash
sudo -i
cd /sys/kernel/tracing                       # 旧路径 /sys/kernel/debug/tracing
mount | grep tracefs                         # 确认已挂载（否则 mount -t tracefs nodev /sys/kernel/tracing）
cat available_tracers                        # 可用追踪器：function function_graph nop blk wakeup irqsoff preemptoff ...
cat current_tracer
```

### function 追踪器：谁被调用

``` bash
echo function > current_tracer
echo 'vfs_read vfs_write' > set_ftrace_filter      # 只追踪这些函数（可用通配符 'tcp_*'）
echo 1 > tracing_on
sleep 2
echo 0 > tracing_on
head -30 trace
echo nop > current_tracer; echo > set_ftrace_filter      # 复位
```

输出：

``` text
# TASK-PID     CPU#  TIMESTAMP   FUNCTION
  bash-2345  [001]  1234.567890: vfs_read <-ksys_read
  bash-2345  [001]  1234.567895: vfs_write <-ksys_write
```

格式：`进程-PID CPU 时间戳 函数 <-调用者`。

### function\_graph：调用图与耗时

``` bash
echo function_graph > current_tracer
echo 'vfs_read' > set_graph_function         # 只展开这个函数的调用树
echo 1 > tracing_on; sleep 1; echo 0 > tracing_on
head -40 trace
```

``` text
 1)               |  vfs_read() {
 1)               |    rw_verify_area() {
 1)   0.320 us    |      security_file_permission();
 1)   0.900 us    |    }
 1)   2.100 us    |    ext4_file_read_iter() {
 1) + 18.500 us   |      generic_file_read_iter();
 1) + 21.000 us   |    }
 1) + 25.400 us   |  }
```

| 符号         | 含义                                                                       |
| ---------- | ------------------------------------------------------------------------ |
| 缩进         | 调用层次                                                                     |
| `0.320 us` | 该函数耗时（微秒）                                                                |
| `+`        | 耗时 \> 10 μs；`!` \> 100 μs；`#` \> 1 ms；`*` \> 10 ms；`@` \> 100 ms（视觉提示慢点） |
| `{ … }`    | 函数进入/退出                                                                  |

这能看出**一次调用内部时间花在哪些子函数**，对分析内核路径延迟非常直观。

### 事件追踪

``` bash
ls events/                                         # 事件分类：sched syscalls block net irq ...
echo 1 > events/sched/sched_switch/enable          # 开启调度切换事件
echo 1 > events/syscalls/sys_enter_openat/enable
echo 'comm == "nginx"' > events/sched/sched_switch/filter        # 过滤
cat trace_pipe                                     # 实时流式读取（阻塞），Ctrl+C 退出
```

事件追踪就是 tracepoint，见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)。

### 延迟追踪器

| tracer                          | 记录什么                                                           |
| ------------------------------- | -------------------------------------------------------------- |
| `irqsoff`                       | 中断被禁用的**最长时间**及其调用路径                                           |
| `preemptoff` / `preemptirqsoff` | 抢占被禁用的最长时间，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)        |
| `wakeup` / `wakeup_rt`          | 任务被唤醒到真正运行的**调度延迟**，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md) |
| `hwlat`                         | 硬件/固件导致的延迟（SMI）                                                |

``` bash
echo irqsoff > current_tracer; echo 1 > tracing_on; sleep 10; echo 0 > tracing_on
cat trace | head -50                                # 显示中断关闭最久的一次及其栈
```

用于实时系统分析最坏延迟（RT 内核调优）。

## trace-cmd：更方便的前端

``` bash
sudo apt install trace-cmd kernelshark
sudo trace-cmd record -p function_graph -g vfs_read -F ls /etc        # 追踪一个命令
sudo trace-cmd record -e sched:sched_switch -e sched:sched_wakeup sleep 5     # 记录事件
sudo trace-cmd record -P 1234 -e block                                # 针对某进程
sudo trace-cmd record -p function -l 'tcp_*' -o trace.dat sleep 3     # 过滤函数
trace-cmd report | less                                               # 查看 trace.dat
trace-cmd report --cpu 1 | head
trace-cmd list -e | grep sched                                        # 可用事件
trace-cmd list -f | grep -c .                                         # 可追踪函数数量
kernelshark trace.dat                                                 # 图形界面时间线分析
trace-cmd reset                                                       # 复位 ftrace
```

| 选项                    | 含义                                  |
| --------------------- | ----------------------------------- |
| `-p TRACER`           | 使用的追踪器（`function`、`function_graph`） |
| `-e EVENT`            | 记录的事件                               |
| `-l FUNC` / `-g FUNC` | 函数过滤 / function\_graph 的根函数         |
| `-P PID` / `-F cmd`   | 追踪指定进程 / 运行命令并追踪它                   |
| `-o file`             | 输出文件（默认 `trace.dat`）                |
| `-b KB`               | 每个 CPU 的缓冲区大小                       |

`trace-cmd record` 把数据存成 `trace.dat`，可拷到其他机器用 `report`/KernelShark
分析，适合现场采集、离线分析。

## 使用建议

``` mermaid
flowchart TD
    A["内核层面问题：延迟 调用路径 驱动行为"] --> B["缩小范围：用 set_ftrace_filter 或事件过滤"]
    B --> C["选择 tracer：function 看谁被调用 function_graph 看耗时 事件看行为"]
    C --> D["限定时间窗口 开启 关闭 tracing_on"]
    D --> E["读取 trace 或 trace-cmd report 分析"]
    E --> F["复位 避免遗留追踪影响性能"]
```

图中：

  - 全量追踪所有函数会产生海量数据并显著拖慢系统，**务必先缩小到特定函数、事件、进程**，且限定时间窗口。
  - 结束后复位（`echo nop > current_tracer`、`trace-cmd reset`），否则可能遗留开销。

## 与其他工具的对比

| 工具                                            | 特点                                                                                  |
| --------------------------------------------- | ----------------------------------------------------------------------------------- |
| ftrace / trace-cmd                            | 内核自带；函数调用图、调度/中断延迟；适合内核问题与实时调优                                                      |
| `perf`                                        | 采样与事件统计，见 [perf record 与 report](0338_Tools_Perf_perfrecord.md)；perf 也可使用 ftrace 事件 |
| [eBPF/bpftrace](0347_Tools_Trace_bpftrace.md) | 可编程，可在内核中聚合；功能更强大，学习曲线较高                                                            |
| `strace`                                      | 用户态视角的系统调用，见 [strace](0343_Tools_Trace_strace.md)                                   |
| `kprobe`/`uprobe`                             | 动态探针，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)；ftrace 也可通过 `kprobe_events` 使用  |

## 常见问题

1.  **没有 `/sys/kernel/tracing`**：tracefs 未挂载或内核未启用
    `CONFIG_FTRACE`；`mount -t tracefs nodev /sys/kernel/tracing`。
2.  **`trace` 文件为空**：`tracing_on` 为 0，或过滤条件无匹配；`echo 1 > tracing_on`。
3.  **系统变慢**：追踪了过多函数；缩小过滤范围，缩短时间。
4.  **函数不在 `available_filter_functions` 中**：被内联、标记为 `notrace` 或不可追踪（如
    `__init`）。
5.  **安全限制**：Secure Boot/lockdown 模式下可能禁止 tracefs 写入，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。
6.  **多用户并发使用冲突**：ftrace 是全局的，使用前确认没人在用；用 `trace-cmd -B`
    使用独立实例（instances）。

## 相关文章

  - [ftrace 原理](0419_Linux_Kernel_Trace_ftrace.md)
  - [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
  - [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
