-----

| Title     | Linux Perf bpftraceCases                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:30:34Z`                               |
| Updated @ | `2026-12-07T03:59:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/679) |

-----

# bpftrace 剖析实战

[eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)
介绍了语法。本文给出一组**可直接用于生产排错的单行与短脚本**，回答"谁在做什么、慢在哪"。需要
root 与内核 4.9+（BTF 更好）。

## 语法速查

| 元素                                   | 含义                                                   |
| ------------------------------------ | ---------------------------------------------------- |
| `probe /filter/ { action }`          | 探针 / 过滤条件 / 动作                                       |
| `@map[key] = count()`                | 全局映射聚合（程序结束打印）                                       |
| `$var`                               | 局部变量；`@var` 全局                                       |
| `pid, comm, tid, cpu, nsecs, arg0..` | 内置变量                                                 |
| `hist(x)` / `lhist(x,min,max,step)`  | 2 的幂直方图 / 线性直方图                                      |
| `args->field`                        | tracepoint 参数（`bpftrace -l 'tracepoint:*sched*'` 列出） |
| `retval`、`@start[tid] = nsecs`       | 返回值 / 配对计算耗时                                         |

## CPU 与调度

``` bash
# 谁在使用 CPU（进程采样 99Hz）
sudo bpftrace -e 'profile:hz:99 { @[comm] = count(); }'
# 用户态+内核态调用栈（可喂给火焰图）
sudo bpftrace -e 'profile:hz:99 /pid == 1234/ { @[ustack, kstack] = count(); }'
# 调度延迟：就绪到运行的时间（µs）
sudo bpftrace -e 'tracepoint:sched:sched_wakeup { @q[args->pid] = nsecs; }
 tracepoint:sched:sched_switch /@q[args->next_pid]/ { @us = hist((nsecs - @q[args->next_pid]) / 1000); delete(@q[args->next_pid]); }'
# 上下文切换来源
sudo bpftrace -e 'tracepoint:sched:sched_switch { @[args->prev_comm] = count(); }'
```

## 磁盘与文件

``` bash
# 块 IO 延迟直方图
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @s[args->dev, args->sector] = nsecs; }
 tracepoint:block:block_rq_complete /@s[args->dev, args->sector]/ { @us = hist((nsecs - @s[args->dev, args->sector]) / 1000); delete(@s[args->dev, args->sector]); }'
# 谁打开了什么文件
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
# 各进程读写字节数
sudo bpftrace -e 'tracepoint:syscalls:sys_exit_read /args->ret > 0/ { @r[comm] = sum(args->ret); }'
# 慢 fsync (> 10ms)
sudo bpftrace -e 'kprobe:vfs_fsync_range { @t[tid] = nsecs; } kretprobe:vfs_fsync_range /@t[tid]/ { $d = (nsecs - @t[tid]) / 1000000; if ($d > 10) { printf("%s fsync %d ms\n", comm, $d); } delete(@t[tid]); }'
```

## 系统调用与进程

``` bash
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'            # 系统调用计数
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("%d %s -> ", pid, comm); join(args->argv); }'   # 新进程
sudo bpftrace -e 'tracepoint:sched:sched_process_exit { printf("%s exited\n", comm); }'
```

## 网络

``` bash
# TCP 连接（谁连了谁）
sudo bpftrace -e 'kprobe:tcp_v4_connect { printf("%s pid %d\n", comm, pid); }'
# TCP 重传
sudo bpftrace -e 'tracepoint:tcp:tcp_retransmit_skb { @[ntop(args->saddr), ntop(args->daddr)] = count(); }'
# 收发包大小分布
sudo bpftrace -e 'tracepoint:net:netif_receive_skb { @len = hist(args->len); }'
```

## 内存

``` bash
sudo bpftrace -e 'tracepoint:kmem:mm_page_alloc { @[comm] = count(); }'               # 页分配
sudo bpftrace -e 'tracepoint:exceptions:page_fault_user { @[comm] = count(); }'          # 用户缺页
sudo bpftrace -e 'tracepoint:oom:mark_victim { printf("OOM kill %d %s\n", args->pid, comm); }'
```

## 用户态（uprobe / USDT）

``` bash
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc { @[comm] = sum(arg0); }'       # malloc 字节
sudo bpftrace -e 'uretprobe:/usr/bin/bash:readline { printf("%s\n", str(retval)); }'              # bash 输入的命令
sudo bpftrace -l 'usdt:/usr/sbin/mysqld:*'                                                         # 列出 USDT 探针，见 [USDT 探针](0682_Linux_Trace_USDT.md)
```

## 使用方法

``` mermaid
flowchart LR
    A["症状 变慢 卡顿"] --> B["选子系统 CPU IO 网络 内存"]
    B --> C["列探针 bpftrace -l"]
    C --> D["先 count 找热点 再 hist 看分布"]
    D --> E["配对 start 与 end 算延迟"]
    E --> F["加 pid 过滤 缩小 范围 并写成脚本"]
```

图中：由粗到细——先统计谁最多，再看延迟分布，再按进程过滤；**务必加上过滤条件**，避免对热路径探针产生过大开销。

## 注意

  - 探针开销与事件频率成正比（调度、网络收包探针要谨慎）。
  - map 太大会占内存，必要时 `BPFTRACE_MAP_KEYS_MAX`。
  - 现成工具集更省力：[BCC
    工具集](0348_Tools_Trace_BCC.md)（`biolatency`、`tcpretrans`、`opensnoop`…）、`bpftrace/tools/*.bt`。
  - 内核实现见 [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)。

## Reference

  - [bpftrace
    参考手册](https://github.com/bpftrace/bpftrace/blob/master/docs/reference_guide.md)
  - [BPF Performance
    Tools](https://www.brendangregg.com/bpf-performance-tools-book.html)
