-----

| Title     | Linux Kernel Trace Tracepoint                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:18Z`                               |
| Updated @ | `2026-11-30T02:49:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/418) |

-----

# tracepoint

**tracepoint（跟踪点）**是内核代码中**预先埋好的静态探针**：开发者在有意义的位置（调度切换、系统调用、块
I/O、网络收发、内存分配……）放置一个 `trace_xxx()` 调用，平时**几乎零开销**，需要时被
ftrace、perf、eBPF 等工具**启用并读取其参数**。它是**稳定、有文档**的内核观测接口，优先于不稳定的
kprobe。动态探针见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)。

## 为什么用 tracepoint

| 对比  | tracepoint（静态）          | kprobe（动态）       |
| --- | ----------------------- | ---------------- |
| 位置  | 开发者预定义                  | 几乎任意函数           |
| 稳定性 | 相对稳定（视为准 ABI，名称/字段尽量不变） | 函数名/参数随版本变，内联后消失 |
| 开销  | **未启用时近乎零**（静态键 + nop）  | 启用才有             |
| 参数  | 已定义好字段与类型，可直接按名读取       | 需按寄存器/调用约定取参     |
| 适用  | **长期、可移植**的观测与监控        | 临时调试             |

## 零开销的实现

``` mermaid
flowchart TD
    A["内核代码：trace_sched_switch(prev, next)"] --> B{"静态键 static key 是否启用"}
    B -->|"未启用 默认"| C["编译为一条 nop 空指令 几乎无开销"]
    B -->|"启用 有人订阅"| D["指令被运行时改写为跳转 调用已注册的探针回调"]
    D --> E["ftrace 记录 或 perf 采样 或 eBPF 程序执行"]
```

图中：

  - 每个 tracepoint 用\*\*静态键（static key / jump label）\*\*保护：未启用时那段调用被编译成
    **`nop`**（甚至不加载参数），CPU 流水线几乎看不到它，所以内核可以放心地在热路径上埋成百上千个点。
  - 一旦有人注册回调，内核**在运行时把该处的 `nop` 改写为跳转指令**（代码修补，`text_poke`）；取消订阅后改回。
  - 回调函数可以是 ftrace 事件记录、`perf` 事件、eBPF 程序等，由各自的机制接收参数。

## 定义一个 tracepoint（内核/驱动开发）

在头文件 `include/trace/events/mydrv.h` 用 `TRACE_EVENT` 宏声明：

``` c
#undef TRACE_SYSTEM
#define TRACE_SYSTEM mydrv
#if !defined(_TRACE_MYDRV_H) || defined(TRACE_HEADER_MULTI_READ)
#define _TRACE_MYDRV_H
#include <linux/tracepoint.h>

TRACE_EVENT(mydrv_xmit,                                    // 事件名：trace_mydrv_xmit()
    TP_PROTO(struct net_device *dev, unsigned int len),    // 调用点传入的参数
    TP_ARGS(dev, len),
    TP_STRUCT__entry(                                      // 记录在环形缓冲区里的字段
        __string(name, dev->name)
        __field(unsigned int, len)
    ),
    TP_fast_assign(                                        // 如何从参数填充字段
        __assign_str(name, dev->name);
        __entry->len = len;
    ),
    TP_printk("dev=%s len=%u", __get_str(name), __entry->len)    // 文本格式
);
#endif
#include <trace/define_trace.h>
```

在 `.c` 文件中：

``` c
#define CREATE_TRACE_POINTS          // 只在一个 .c 文件中定义，生成实际代码
#include <trace/events/mydrv.h>
...
trace_mydrv_xmit(dev, skb->len);     // 调用点（未启用时为 nop）
```

编译后，该事件自动出现在 tracefs 的 `events/mydrv/mydrv_xmit/`，并可被 perf、bpftrace 使用。

## 查看与使用

### 通过 tracefs（ftrace）

``` bash
sudo ls /sys/kernel/tracing/events/                          # 子系统：sched syscalls block net irq kmem tcp ext4 ...
sudo ls /sys/kernel/tracing/events/sched/
sudo cat /sys/kernel/tracing/events/sched/sched_switch/format      # 字段定义与 print fmt
# name: sched_switch
# format:
#   field:char prev_comm[16];  offset:8;  size:16;
#   field:pid_t prev_pid;      offset:24; size:4;
#   field:int prev_prio; ... field:long prev_state; field:char next_comm[16]; field:pid_t next_pid;
echo 1 | sudo tee /sys/kernel/tracing/events/sched/sched_switch/enable     # 启用
sudo cat /sys/kernel/tracing/trace_pipe                                     # 实时读取
echo 'next_comm == "nginx"' | sudo tee /sys/kernel/tracing/events/sched/sched_switch/filter     # 过滤
echo 0 | sudo tee /sys/kernel/tracing/events/enable                         # 关闭全部
```

### 通过 perf

``` bash
sudo perf list tracepoint | head -30                          # 所有 tracepoint 名
sudo perf stat -e sched:sched_switch -a -- sleep 5            # 统计次数，见 perf stat 文章
sudo perf record -e syscalls:sys_enter_openat -a -g -- sleep 5 && sudo perf script | head
sudo perf trace -e 'sched:sched_process_exec'                 # 见 perf record 与 report
```

### 通过 bpftrace / BCC

``` bash
sudo bpftrace -l 'tracepoint:syscalls:sys_enter_*' | head
sudo bpftrace -lv 'tracepoint:sched:sched_switch'             # 显示 args 字段
sudo bpftrace -e 'tracepoint:sched:sched_process_exec { printf("%s -> %s\n", comm, str(args->filename)); }'
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @[args->rwbs] = count(); }'
```

使用 `args->字段名` 读取参数，字段由 `format` 定义，比 kprobe 按寄存器取参**可读、稳定**，见 [eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)、[BCC
工具集](0348_Tools_Trace_BCC.md)。

### raw tracepoint

eBPF 的
\*\*`raw_tracepoint`/`BPF_PROG_TYPE_TRACING`（fentry/tp\_btf）\*\*直接接收原始参数（不经格式化拷贝），开销更低，适合超高频事件（`sched_switch`、`sys_enter`），代价是需要自己按
BTF 解析参数。

## 常用 tracepoint 一览

| 子系统                            | 典型事件                                                                                          | 用途                                                                                              |
| ------------------------------ | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `sched`                        | `sched_switch`、`sched_wakeup`、`sched_process_fork/exec/exit`、`sched_migrate_task`             | 调度、上下文切换，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)、[运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)   |
| `syscalls`                     | `sys_enter_*`、`sys_exit_*`（每个系统调用一对）、`raw_syscalls:sys_enter`                                 | 系统调用追踪，见 [strace](0343_Tools_Trace_strace.md)                                                   |
| `block`                        | `block_rq_issue/complete`、`block_bio_queue`                                                   | 块 I/O，见 [blktrace](0325_Tools_Perf_blktrace.md)、[块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)   |
| `net` / `tcp` / `sock` / `skb` | `net_dev_xmit`、`netif_receive_skb`、`tcp_retransmit_skb`、`inet_sock_set_state`、`skb:kfree_skb` | 网络、丢包位置，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)、[sk\_buff](0398_Linux_Kernel_Network_SKB.md) |
| `kmem`                         | `kmalloc`、`kfree`、`mm_page_alloc`、`mm_page_free`                                              | 内存分配，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)                                      |
| `vmscan` / `oom`               | `mm_vmscan_direct_reclaim_begin`、`oom:mark_victim`                                            | 内存回收与 OOM，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)                                 |
| `irq` / `timer` / `workqueue`  | `irq_handler_entry/exit`、`softirq_entry`、`hrtimer_start`、`workqueue_execute_start`            | 中断与定时，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)、[hrtimer](0380_Linux_Kernel_hrtimer.md)             |
| `writeback` / `ext4` / `xfs`   | `writeback_dirty_page`、`ext4_sync_file_enter`                                                 | 文件系统，见 [页缓存与写回](0393_Linux_Kernel_Writeback.md)                                                 |
| `signal`                       | `signal_generate`、`signal_deliver`                                                            | 信号，见 [信号机制](0370_Linux_Kernel_Signal.md)                                                        |
| `power` / `thermal`            | `cpu_frequency`、`cpu_idle`                                                                    | 功耗                                                                                              |
| `exceptions`                   | `page_fault_user/kernel`                                                                      | 缺页，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)                                              |

## 注意事项

1.  **稳定性并非绝对**：tracepoint 是"尽力保持"的
    ABI，字段在大版本间偶有增删，**升级内核后脚本需验证**；`syscalls`
    与 `sched` 的字段较稳定。
2.  **高频事件的开销**：启用 `sched_switch`/`sys_enter`
    后每次事件都执行回调，繁忙系统上可能显著增加开销；用过滤与内核内聚合（eBPF），见
    [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。
3.  **能力/权限**：需要 root 或 `CAP_PERFMON`/`CAP_BPF`；`perf_event_paranoid`
    限制，见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。
4.  **tracefs 路径**：`/sys/kernel/tracing`（新）或
    `/sys/kernel/debug/tracing`（旧），见 [ftrace 与
    trace-cmd](0345_Tools_Trace_ftrace.md)。
5.  **Secure Boot lockdown** 下部分追踪能力受限，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## 常见问题

1.  **事件列表里找不到某个 tracepoint**：内核未编译对应子系统/配置；`perf list` 与 `events/`
    目录为准。
2.  **`bpftrace` 提示 `No such tracepoint`**：名称拼写、版本差异，用 `bpftrace -l` 搜索。
3.  **想在自己的驱动里加 tracepoint**：见上文 `TRACE_EVENT`，注意 `CREATE_TRACE_POINTS`
    只定义一次；out-of-tree 模块需 `define_trace.h` 路径设置。
4.  **tracepoint 与 `trace_printk` 的区别**：`trace_printk`
    是临时调试写缓冲，**不应留在正式代码**；tracepoint
    是结构化、可订阅的正式接口。
5.  **事件很多不知选哪个**：先 `perf trace -s` 或 `bpftrace` 按子系统计数，找出活跃事件。

## 相关文章

  - [ftrace 原理](0419_Linux_Kernel_Trace_ftrace.md)
  - [perf events](0420_Linux_Kernel_Trace_PerfEvents.md)
  - [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)
  - [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)
