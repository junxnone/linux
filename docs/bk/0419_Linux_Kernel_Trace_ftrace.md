-----

| Title     | Linux Kernel Trace ftrace                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:24Z`                               |
| Updated @ | `2026-11-30T02:49:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/419) |

-----

# ftrace 原理

[ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md) 介绍了怎么用。本文讲 **ftrace
是怎么工作的**：它如何做到"**平时零开销，开启时能追踪几乎任意内核函数的入口与出口**"，以及它的核心组成——函数钩子、环形缓冲区、tracer
插件、事件系统。理解这些，才能明白开销来自哪里、为什么有些函数不能追踪。

## 总体结构

``` mermaid
flowchart TD
    A["编译期：-pg 或 -mfentry 让每个函数入口插入 mcount / fentry 调用"] --> B["启动期：记录所有调用点位置 并 全部改写为 nop 动态 ftrace"]
    B --> C["运行期：启用某 tracer 或过滤函数 时把相关调用点改写为 跳转到 ftrace 蹦床 trampoline"]
    C --> D["蹦床调用已注册的 ftrace_ops 回调 function tracer graph tracer kprobe BPF livepatch"]
    D --> E["回调把记录写入每 CPU 的环形缓冲区 ring buffer"]
    E --> F["用户通过 tracefs trace trace_pipe 或 perf 读取"]
```

图中：

  - **编译期**：内核用 `-pg`（旧 mcount）或 `-mfentry`（新，x86-64/ARM64
    更高效）编译，编译器在**几乎每个函数入口**插入一次对 `__fentry__`
    的调用（约几个字节）。
  - **启动期（动态 ftrace）**：内核启动时把所有这些调用点位置记录下来（`record_mcount`/`objtool`
    生成表），并把它们**全部改写为 `nop`**，所以**不追踪时整个内核几乎没有开销**（一条 5 字节 nop）。
  - **启用时**：只对被选中的函数（`set_ftrace_filter`）把 nop **在线改写**回调用，指向 ftrace
    的**蹦床（trampoline）**，进而调用注册的回调；没被选中的函数仍是 nop。
  - 关键结论：**"动态"=运行时修补代码**，开销按需付出，这就是 ftrace 可以常驻生产内核的原因。

## 函数调用点的修补

``` bash
sudo cat /sys/kernel/tracing/available_filter_functions | wc -l       # 可被追踪的函数数量（数万个）
sudo cat /sys/kernel/tracing/enabled_functions | head                 # 当前被改写为跳转的函数（正在被追踪）
sudo cat /sys/kernel/tracing/touched_functions | head                 # 曾被追踪过的
```

| 概念             | 说明                                                                                                                              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `__fentry__`   | 函数入口的调用点；未启用时为 `nop`，启用时为 `call ftrace_caller`                                                                                  |
| **不可追踪函数**     | 标记 `notrace`/`__init`（初始化后被释放）、内联函数、ftrace 自身及其依赖的函数（避免递归）、某些底层入口（中断入口、`NMI`）、`NOKPROBE` 相关；这些不在 `available_filter_functions` 里 |
| `ftrace_ops`   | 一个"追踪使用者"，含回调函数与**过滤集合**；多个使用者（function tracer、kprobes、BPF、livepatch）可同时作用于同一函数，内核为它们合并/分派                                      |
| 蹦床（trampoline） | 小段汇编，保存寄存器后调用回调再恢复；**只有一个使用者**的函数可以使用**直接调用**的专用蹦床，开销更小                                                                         |
| 代码修补           | 通过 `text_poke` 以安全方式（`int3` 断点中转，同步各 CPU）改写正在运行的指令，保证多核下不执行半条指令                                                                 |

## function\_graph：入口与返回

function tracer 只在**入口**记录；要得到**耗时与调用层次**，**function\_graph**
还要在**函数返回时**得到通知。做法是**劫持返回地址**：

``` mermaid
flowchart TD
    A["进入函数 foo：ftrace 回调 保存原返回地址 到 影子返回栈 并把栈上返回地址改成 return_to_handler"] --> B["foo 执行自身代码 调用其他函数"]
    B --> C["foo 返回 实际跳到 return_to_handler"]
    C --> D["return_to_handler：记录退出时间 计算耗时 从影子栈取回原返回地址"]
    D --> E["跳回原调用者 继续执行"]
```

图中：

  - 入口时记录时间戳，并把**真正的返回地址**存进每个任务的"返回栈"（`ret_stack`），把栈上的返回地址换成
    `return_to_handler`。
  - 函数返回时先落到 `return_to_handler`，计算 **耗时 = 退出时间 −
    入口时间**，记录一个"退出"事件，再把控制权交还给真正的调用者。
  - 因此 function\_graph 开销约是 function tracer 的 2 倍，且对**不返回的函数**（如
    `do_exit`、`panic` 路径）和被 `longjmp`
    式跳走的场景需要特殊处理；`max_graph_depth`、`graph-time`、`funcgraph-*`
    选项控制显示。

## 环形缓冲区（ring buffer）

追踪数据写入**每个 CPU 一个**的环形缓冲区（无锁写入，避免 CPU 间争用）：

  - 事件按时间戳写入，写满后**覆盖最旧**的数据（`overwrite`
    模式）或停止（`snapshot`/`tracing_on=0`）。
  - 缓冲大小：`buffer_size_kb`（每 CPU），`buffer_total_size_kb`；`echo 8192 >
    buffer_size_kb`。
  - 读取：`trace`（一次性快照，**不消费**）、`trace_pipe`（流式，**消费**并阻塞等待）、`per_cpu/cpuN/trace`、`trace_pipe_raw`（二进制页，供
    `trace-cmd`/`perf` 高效读取，可 `splice` 零拷贝）。
  - **多个实例（instances）**：`mkdir /sys/kernel/tracing/instances/foo`
    创建独立的缓冲与事件配置，互不干扰（多用户/多工具并存）。

<!-- end list -->

``` bash
sudo cat /sys/kernel/tracing/buffer_size_kb /sys/kernel/tracing/buffer_total_size_kb
sudo cat /sys/kernel/tracing/trace_clock             # 时钟：[local] global counter uptime perf mono boot x86-tsc
sudo cat /sys/kernel/tracing/options/overwrite        # 缓冲满时是否覆盖
sudo cat /sys/kernel/tracing/stats                    # 条目数、溢出（overrun）、丢失
```

`trace_clock=local` 最快（每 CPU 时钟，可能略有偏差），`global` 跨 CPU 一致但稍慢；跨 CPU
比较事件先后时需注意。

## tracer 插件

| tracer                                      | 机制                              | 用途                                                                  |
| ------------------------------------------- | ------------------------------- | ------------------------------------------------------------------- |
| `nop`                                       | 不追踪函数（仅事件）                      | 默认                                                                  |
| `function`                                  | 入口回调记录函数与调用者                    | 看"谁调用了谁"，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)         |
| `function_graph`                            | 入口 + 返回劫持                       | 调用树与耗时                                                              |
| `irqsoff` / `preemptoff` / `preemptirqsoff` | 在关中断/关抢占的开始与结束点计时，保存**最长**的一次及栈 | 实时延迟，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                   |
| `wakeup` / `wakeup_rt` / `wakeup_dl`        | 记录高优先级任务从被唤醒到运行的延迟              | 调度延迟，见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md) |
| `hwlat`                                     | 在一个 CPU 上忙循环监测时间戳跳变             | 发现 SMI 等固件延迟                                                        |
| `osnoise`/`timerlat`                        | 测量 OS 噪声（中断、软中断、线程抢占）与定时器唤醒延迟   | 实时分析                                                                |
| `blk`                                       | 块层事件（blktrace 使用）               | 见 [blktrace](0325_Tools_Perf_blktrace.md)                           |
| `mmiotrace`                                 | 记录 MMIO 访问（逆向驱动）                |                                                                     |

## 事件系统与动态事件

  - **trace events**：基于
    [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) 的结构化事件，由
    `TRACE_EVENT` 宏生成记录格式、过滤器与解析代码，出现在 `events/` 目录。
  - **事件过滤器**：内核里的小型表达式解释器，在记录**之前**过滤，减少数据量；`events/sched/sched_switch/filter`。
  - **触发器与直方图（hist triggers）**：在内核中**聚合**统计，无需把全部事件导出：

<!-- end list -->

``` bash
echo 'hist:keys=next_comm:vals=hitcount:sort=hitcount.descending' | sudo tee /sys/kernel/tracing/events/sched/sched_switch/trigger
sudo cat /sys/kernel/tracing/events/sched/sched_switch/hist | head -20       # 按下一个任务名统计的切换次数直方
echo '!hist:keys=next_comm' | sudo tee /sys/kernel/tracing/events/sched/sched_switch/trigger     # 移除
```

  - **动态事件**：`kprobe_events`、`uprobe_events`、`synthetic_events`（合并多个事件的字段生成新事件，如计算延迟）、`eprobe_events`，见
    [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)。kprobes 在函数入口常复用 ftrace
    的调用点（"**ftrace-based kprobe**"）以获得更低开销。

## ftrace 的其他使用者

ftrace 的"可在运行时安全修改函数入口"能力被多个子系统复用：

| 使用者                               | 用途                                                                                     |
| --------------------------------- | -------------------------------------------------------------------------------------- |
| **kprobes**                       | 函数入口探针优化为 ftrace 调用                                                                    |
| **eBPF（fentry/fexit/fmod\_ret）**  | BPF 程序挂到函数入口/出口，通过**直接调用蹦床**，开销远低于 kprobe，见 [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md) |
| **livepatch（实时补丁）**               | 把有漏洞的函数入口重定向到新版本，实现不重启打补丁                                                              |
| **perf**（`function` 事件）           | 通过 perf 接口使用 ftrace 事件                                                                 |
| **ftrace\_direct**/BPF trampoline | 单一使用者直接蹦床                                                                              |

## 开销

| 场景                      | 开销                                  |
| ----------------------- | ----------------------------------- |
| 编译进内核但未启用               | 几乎为零（一条 nop；少量代码体积）                 |
| 启用 function tracer 全部函数 | **非常高**（每个函数调用一次回调 + 写缓冲），可能慢数倍到十几倍 |
| 启用 function\_graph 全部函数 | 更高                                  |
| 启用少量过滤的函数 / 少量事件        | 低                                   |
| 启用 hist trigger（内核聚合）   | 低到中，远低于导出全部事件                       |

因此**务必缩小范围**：`set_ftrace_filter` 指定函数、`set_ftrace_pid`
指定进程、事件过滤、限定时间窗口，见
[采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 控制接口文件速查

| 文件                                               | 作用                                                  |
| ------------------------------------------------ | --------------------------------------------------- |
| `current_tracer`、`available_tracers`             | 选择 tracer                                           |
| `tracing_on`                                     | 总开关（0/1），不卸载 tracer                                 |
| `set_ftrace_filter` / `set_ftrace_notrace`       | 只追踪/排除这些函数（支持通配符，`:mod:模块名`）                        |
| `set_graph_function` / `set_graph_notrace`       | function\_graph 的根函数/排除                             |
| `set_ftrace_pid` / `set_event_pid`               | 只追踪这些进程                                             |
| `trace_options` / `options/`                     | 输出格式选项（`funcgraph-proc`、`stacktrace`、`sym-offset`…） |
| `events/…/` 下的 enable、filter、trigger、hist、format | 事件控制                                                |
| `kprobe_events`、`uprobe_events`                  | 动态探针                                                |
| `buffer_size_kb`、`snapshot`                      | 缓冲大小与快照                                             |
| `tracing_max_latency`                            | 延迟 tracer 记录的最大值                                    |
| `README`                                         | 文件内置的帮助                                             |

## 常见问题

1.  **为什么有些函数追踪不到**：被内联、`notrace`、`__init`、ftrace 自身相关，不在
    `available_filter_functions`。
2.  **追踪后系统变慢**：追踪范围太大，立即 `echo 0 > tracing_on` 并 `echo nop >
    current_tracer`。
3.  **缓冲区溢出丢事件**：增大 `buffer_size_kb`，或用 `trace-cmd`/`trace_pipe_raw`
    及时导出，加过滤。
4.  **function\_graph 看不到某些函数的返回**：函数不返回/被异常路径跳出；或 `max_graph_depth` 限制。
5.  **多个人同时用 ftrace 冲突**：用 `instances` 创建独立实例。
6.  **要在 Secure Boot 下使用**：lockdown 可能限制，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## 相关文章

  - [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)
  - [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
  - [perf events](0420_Linux_Kernel_Trace_PerfEvents.md)
  - [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)
