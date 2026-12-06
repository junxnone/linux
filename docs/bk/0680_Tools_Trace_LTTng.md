-----

| Title     | Tools Trace LTTng                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:31:49Z`                               |
| Updated @ | `2026-12-06T03:31:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/680) |

-----

# LTTng

**LTTng** 是高性能的内核+用户态**追踪框架**：事件写入无锁环形缓冲，开销极低（适合长时间在生产追踪），数据以 **CTF**
格式保存，用 **Babeltrace**、**Trace Compass** 分析。与
[ftrace](0345_Tools_Trace_ftrace.md)、[eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md) 互补，强项是**内核与应用统一时间线**。

## 使用

``` bash
sudo apt install lttng-tools lttng-modules-dkms babeltrace2
lttng create demo --output=/tmp/trace
lttng enable-event --kernel sched_switch,sched_wakeup,syscall_entry_openat
lttng enable-event --kernel --syscall --all
lttng enable-event --userspace 'my_app:*'
lttng add-context --kernel --type=pid --type=procname
lttng start ; sleep 10 ; lttng stop ; lttng destroy
babeltrace2 /tmp/trace | head
```

| 概念        | 说明                         |
| --------- | -------------------------- |
| session   | 一次追踪会话                     |
| channel   | 事件缓冲的分组与大小                 |
| event     | 追踪点、系统调用、kprobe            |
| context   | 附加字段（pid、cpu、perf 计数器）     |
| live mode | `lttng create --live` 实时查看 |

## 用户态追踪

在应用中定义 tracepoint（`lttng-ust`），也可对 glibc 的 malloc 等做 `LD_PRELOAD`
追踪：`lttng-ust-libc-wrapper`。

## 数据流

``` mermaid
flowchart LR
    A["内核 tracepoint kprobe 系统调用"] --> B["LTTng 内核模块 per-CPU 环形缓冲"]
    C["应用 lttng-ust tracepoint"] --> D["用户态 session 守护进程 与 缓冲"]
    B --> E["lttng-consumerd 写 CTF 文件"]
    D --> E
    E --> F["Babeltrace Trace Compass 时间线 分析"]
```

图中：每个 CPU 独立缓冲避免锁竞争；两路事件在**同一时钟**下合并，所以能看清应用某次请求与内核调度、IO 的因果关系。

## 与其他追踪的比较

| 工具           | 特点                                |
| ------------ | --------------------------------- |
| ftrace       | 内核内置，无需安装，函数/事件追踪                 |
| perf         | 采样 + 事件                           |
| bpftrace/BCC | 在线聚合，灵活，适合快速排查                    |
| **LTTng**    | 全量事件**落盘**，长时间低开销，**离线分析**，实时系统常用 |

## 注意

  - 需要内核模块（`lttng-modules`），要与内核版本匹配。
  - 事件量大时缓冲溢出会丢事件（`Discarded events`），调大 channel 的 `--subbuf-size`。
  - 分析工具 Trace Compass 能图形化显示 CPU/进程状态、IRQ。

## Reference

  - [LTTng 文档](https://lttng.org/docs/)
