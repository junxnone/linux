-----

| Title     | Tools Trace bpftrace                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:15Z`                               |
| Updated @ | `2026-11-29T17:35:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/347) |

-----

# eBPF 与 bpftrace

**eBPF**（extended Berkeley Packet Filter）让你把一小段**经过安全验证的程序**加载到 Linux
内核中运行，挂载在
tracepoint、kprobe/uprobe、网络、调度等位置，**在内核里聚合数据、只把结果交给用户态**，因此能以极低开销做**生产环境的实时观测**。**bpftrace**
是它的高级脚本语言，类似 `awk`/DTrace，一行命令就能回答"谁在调用 X、耗时分布如何"这类问题。内核实现原理见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 为什么 eBPF 改变了观测

``` mermaid
flowchart LR
    A["内核事件 tracepoint kprobe uprobe perf"] --> B["eBPF 程序 内核内执行 过滤 计数 直方图 聚合"]
    B --> C["BPF map 在内核中保存统计"]
    C --> D["用户态读取汇总结果 低数据量"]
```

图中：

  - 传统追踪（strace、tcpdump、perf record）把**每个事件**都送到用户态再处理，数据量大、开销高。
  - eBPF 在**内核里就地聚合**（计数、求和、直方图），只传输摘要，开销可降低几个数量级，所以可以在**繁忙的生产环境**使用。
  - 程序加载前经**验证器**检查（不会死循环、不会越界访问），因此安全，不会让内核崩溃。
  - 关键结论：eBPF = 内核中的可编程观测点 + 内核内聚合，见
    [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 安装与要求

``` bash
sudo apt install bpftrace linux-headers-$(uname -r)
bpftrace --version
uname -r                          # 内核建议 >= 4.9（更好 5.x 及以上）；某些特性需更新内核
sudo bpftrace -l | wc -l          # 可用探针总数
```

需要 root（或 `CAP_BPF`/`CAP_PERFMON`）。内核应启用
`CONFIG_BPF_SYSCALL`、`CONFIG_DEBUG_INFO_BTF`（BTF 让探针可读结构体字段，不依赖内核头文件）。

## 探针类型

| 探针                  | 语法                                                         | 说明                                                              |
| ------------------- | ---------------------------------------------------------- | --------------------------------------------------------------- |
| tracepoint          | `tracepoint:sched:sched_switch`                            | 内核静态探针，稳定，见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) |
| kprobe / kretprobe  | `kprobe:vfs_read`                                          | 内核函数入口/返回，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)        |
| uprobe / uretprobe  | `uprobe:/bin/bash:readline`                                | 用户态函数入口/返回                                                      |
| USDT                | `usdt:/path:provider:probe`                                | 用户态静态探针（程序内置）                                                   |
| software / hardware | `software:page-faults:100`、`hardware:cache-misses:1000000` | 事件采样                                                            |
| interval / profile  | `interval:s:1`、`profile:hz:99`                             | 定时器：周期输出、CPU 采样                                                 |
| BEGIN / END         | `BEGIN { ... }` `END { ... }`                              | 启动/结束时执行                                                        |

``` bash
sudo bpftrace -l 'tracepoint:syscalls:sys_enter_*' | head
sudo bpftrace -l 'kprobe:tcp_*' | head
sudo bpftrace -lv 'tracepoint:sched:sched_switch'          # 显示该探针可用的参数字段
```

## 语言基础

``` text
探针 /过滤条件/ { 动作 }
```

| 元素                                      | 含义                              |
| --------------------------------------- | ------------------------------- |
| `pid`、`tid`、`comm`、`uid`                | 当前进程的 PID、线程 ID、进程名、UID         |
| `nsecs`、`elapsed`                       | 纳秒时间戳、自 bpftrace 启动的纳秒数         |
| `arg0..argN`、`args->field`、`retval`     | kprobe 参数 / tracepoint 字段 / 返回值 |
| `kstack`、`ustack`                       | 内核/用户调用栈                        |
| `@name`                                 | **全局 map 变量**（聚合结果，退出时自动打印）     |
| `@name[key]`                            | map，以 key 分组                    |
| `$var`                                  | 局部变量                            |
| `count()`、`sum(x)`、`avg(x)`、`min`、`max` | 聚合函数                            |
| `hist(x)`、`lhist(x,min,max,step)`       | 2 的幂直方图 / 线性直方图                 |
| `printf()`、`str()`、`time()`             | 输出、读取字符串                        |
| `delete(@x[k])`、`clear(@x)`             | 删除/清空                           |

## 经典单行脚本

``` bash
# 1. 谁在打开文件（实时）
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'

# 2. 按进程统计系统调用次数
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# 3. 各系统调用的总次数（Top）
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* { @[probe] = count(); }'

# 4. vfs_read 返回大小的直方图（按进程）
sudo bpftrace -e 'kretprobe:vfs_read { @bytes[comm] = hist(retval); }'

# 5. read 系统调用延迟（入口记录时间，返回时相减），单位 μs
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_read { @s[tid] = nsecs; }
                  tracepoint:syscalls:sys_exit_read /@s[tid]/ { @us = hist((nsecs - @s[tid]) / 1000); delete(@s[tid]); }'

# 6. 磁盘 I/O 大小分布
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @bytes = hist(args->bytes); }'

# 7. CPU 采样 99 Hz，按内核栈统计（用于火焰图）
sudo bpftrace -e 'profile:hz:99 { @[kstack] = count(); }'

# 8. 新进程执行（谁在启动程序）
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("%s -> %s\n", comm, str(args->filename)); }'

# 9. TCP 连接（主动连接的目的）
sudo bpftrace -e 'kprobe:tcp_connect { printf("%s pid=%d\n", comm, pid); }'

# 10. 调度：被切出 CPU 最频繁的进程
sudo bpftrace -e 'tracepoint:sched:sched_switch { @[args->prev_comm] = count(); }'
```

运行后按 `Ctrl+C`，bpftrace 会自动打印所有 `@` map 的内容：

``` text
@us:
[1]                  120 |@@@@@@@@@@|
[2, 4)               830 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
[4, 8)               210 |@@@@@@@@@|
[1K, 2K)               4 |           |
```

`hist` 输出以 2 的幂分桶（`[2, 4)` 表示 2 到 4
微秒），柱状图显示次数分布，能直观看到**延迟的长尾**。这类直方图能代替平均值，见
[延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)。

## 写成脚本文件

``` text
#!/usr/bin/env bpftrace
// vfslat.bt：统计 vfs_read 延迟
kprobe:vfs_read { @start[tid] = nsecs; }
kretprobe:vfs_read /@start[tid]/ {
    @latency_us = hist((nsecs - @start[tid]) / 1000);
    delete(@start[tid]);
}
interval:s:5 { print(@latency_us); clear(@latency_us); }
END { clear(@start); }
```

``` bash
chmod +x vfslat.bt && sudo ./vfslat.bt
sudo bpftrace -c './myprog' script.bt       # 只追踪某个命令
sudo bpftrace -p 1234 script.bt              # 限定进程（部分探针）
```

## 分析流程

``` mermaid
flowchart TD
    A["提出问题：谁在做 X 耗时如何"] --> B["bpftrace -l 找到合适的探针"]
    B --> C["先写计数 count 验证探针会触发"]
    C --> D["再加过滤 /pid==1234/ 与聚合 hist sum"]
    D --> E["观察结果 缩小范围或换探针"]
    E --> F["稳定后固化为脚本 或 用现成 BCC 工具"]
```

图中：

  - 先验证"探针会不会触发"（计数），再逐步增加过滤和聚合，避免一开始就写复杂脚本。
  - 常见需求已经有现成工具（见 [BCC 工具集](0348_Tools_Trace_BCC.md)），自己写 bpftrace
    用于**定制问题**。

## 与其他方案对比

| 方案                        | 特点                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| bpftrace                  | 脚本语言，上手快，适合一行命令/临时分析                                                                       |
| BCC                       | Python/C 工具集，现成工具丰富（`execsnoop`、`biolatency`…），适合直接使用，见 [BCC 工具集](0348_Tools_Trace_BCC.md) |
| libbpf + CO-RE（C/Rust/Go） | 生产级、可分发的 eBPF 程序，低依赖                                                                       |
| perf                      | 采样/计数/跟踪，见 [perf record 与 report](0338_Tools_Perf_perfrecord.md)；eBPF 可与之互补                |
| ftrace                    | 内核自带函数追踪，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)                                |
| strace                    | 用户态视角，开销高，见 [strace](0343_Tools_Trace_strace.md)                                           |

eBPF 的应用不止观测：还用于**网络**（XDP、tc、Cilium、负载均衡）、**安全**（Falco、Tetragon、seccomp
之外的运行时检测）、**调度**（sched\_ext）。

## 注意事项

1.  **权限与安全**：加载 eBPF
    需要特权；生产环境应限制谁能运行（`kernel.unprivileged_bpf_disabled=1`）。
2.  **开销虽小但非零**：对每秒数百万次的事件（如所有 `sys_enter`）开销仍明显；先限定进程或探针。
3.  **探针稳定性**：kprobe 依赖内核版本，tracepoint 更稳；多内核版本部署优先 tracepoint 与 CO-RE。
4.  **map 大小限制**：key 过多（如按 PID×栈）会耗尽
    map，注意聚合粒度（`BPFTRACE_MAP_KEYS_MAX`）。
5.  **字符串/栈符号化**：用户栈需要符号与帧指针，见 [火焰图](0340_Tools_Perf_FlameGraph.md)。
6.  **容器**：在宿主机运行可观察所有容器进程，需要特权；容器内需 `CAP_BPF` 等，见 [Docker
    基础](0295_Linux_Container_Docker.md)。

## 常见问题

1.  **`ERROR: Could not resolve symbol`**：符号不存在/被内联，用 `bpftrace -l` 确认。
2.  **`Permission denied`/`Operation not permitted`**：非
    root、lockdown、`kernel.unprivileged_bpf_disabled`，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。
3.  **缺少 BTF**：旧内核无 `/sys/kernel/btf/vmlinux`，需要内核头文件 `linux-headers`。
4.  **输出为空**：探针没触发或过滤条件过严，先用 `count()` 验证。
5.  **结果看不懂**：从简单的 `count()`、`hist()` 开始，对照
    [基线与对比](0303_Linux_Perf_Baseline.md)。

## 相关文章

  - [BCC 工具集](0348_Tools_Trace_BCC.md)
  - [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)
  - [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
