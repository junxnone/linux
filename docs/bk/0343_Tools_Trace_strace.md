-----

| Title     | Tools Trace strace                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:34:55Z`                               |
| Updated @ | `2026-11-29T17:34:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/343) |

-----

# strace

`strace`
追踪一个进程发出的**系统调用**和收到的**信号**：它打开了哪些文件、读写了多少字节、连接了哪个地址、卡在哪个调用上。不需要源码，几乎对任何程序都有效，是排查"程序为什么失败/卡住/慢"最直接的工具——错误信息往往藏在
`ENOENT`、`EACCES` 这些返回值里。

## 系统调用是什么

应用程序不能直接操作硬件或内核数据，需要通过**系统调用**请求内核服务（`open`、`read`、`write`、`connect`……），见
[用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)、[系统调用路径](0364_Linux_Kernel_Syscall.md)。`strace`
拦截这个边界，因此能看到程序与操作系统的全部交互。

``` mermaid
flowchart LR
    A["应用 用户态"] -->|"系统调用 open read write"| B["内核"]
    B -->|"返回值 或 errno"| A
    S["strace（基于 ptrace）"] -.->|"在每次进出时 暂停并记录"| A
```

图中：

  - 应用每次进入内核都会被 strace 通过 `ptrace` **暂停、记录参数与返回值、再放行**，所以能看到完整的调用序列。
  - 同时也意味着**开销很大**：每个系统调用至少多两次上下文切换，被追踪程序可能变慢数倍到数十倍。

## 基本用法

``` bash
strace ls /nonexistent                       # 追踪一条命令
strace -o trace.txt ./myprog                 # 输出到文件（避免与程序自己的输出混在一起）
sudo strace -p 1234                          # 附加到正在运行的进程（Ctrl+C 退出，不影响进程）
strace -f ./myprog                           # -f：同时追踪子进程/线程（fork、clone）
strace -ff -o trace ./myprog                 # 每个子进程单独一个文件 trace.PID
strace -tt -T ./myprog                       # -tt 微秒级时间戳；-T 显示每个调用耗时
strace -c ./myprog                           # -c：统计汇总（次数、耗时、错误数）
strace -s 200 ./myprog                       # 字符串显示长度（默认 32，会被截断）
strace -y ./myprog                           # 在文件描述符后显示对应路径
strace -yy ./myprog                          # 对套接字显示地址端口
```

## 过滤：只看关心的调用

``` bash
strace -e trace=openat,read ./myprog         # 只看指定调用
strace -e trace=file ./myprog                # 一类调用：file（涉及路径）、process、network、signal、memory、desc、ipc
strace -e trace=network -f ./myprog          # 网络相关：socket connect send recv
strace -e trace=%file -e status=failed ./myprog     # 只显示失败的文件调用（较新版本）
strace -e signal=none ./myprog               # 不显示信号
strace -e inject=openat:error=ENOENT ./myprog        # 故障注入：让 openat 返回错误（测试容错）
strace -z ./myprog                           # 只显示成功的调用；-Z 只显示失败的
```

| 类别        | 包含的调用                                                    |
| --------- | -------------------------------------------------------- |
| `file`    | `open`、`openat`、`stat`、`access`、`readlink`、`unlink` …    |
| `network` | `socket`、`connect`、`bind`、`accept`、`sendto`、`recvfrom` … |
| `process` | `fork`、`clone`、`execve`、`exit`、`wait4`                   |
| `memory`  | `mmap`、`munmap`、`brk`、`mprotect`                         |
| `desc`    | `read`、`write`、`close`、`dup`、`poll`、`epoll_wait`         |
| `signal`  | `kill`、`rt_sigaction`                                    |

## 读懂输出

``` text
openat(AT_FDCWD, "/etc/myapp.conf", O_RDONLY) = -1 ENOENT (No such file or directory)
openat(AT_FDCWD, "/home/alice/.myapp.conf", O_RDONLY) = 3
read(3, "port=8080\nhost=0.0.0.0\n", 4096) = 23
connect(4, {sa_family=AF_INET, sin_port=htons(5432), sin_addr=inet_addr("10.0.0.5")}, 16) = -1 ETIMEDOUT (Connection timed out) <30.001234>
write(1, "ready\n", 6)                  = 6
+++ exited with 0 +++
```

格式：`系统调用名(参数...) = 返回值 [错误名 (错误描述)] <耗时>`

| 要素                | 含义                                                    |
| ----------------- | ----------------------------------------------------- |
| 返回值 `= 3`         | 成功，如打开文件得到文件描述符 3，`read` 返回读到的字节数                     |
| `= -1 ENOENT`     | **失败**：返回 -1 并设置 `errno`；`ENOENT` 文件不存在，`EACCES` 权限不足 |
| `<30.001234>`     | 该调用耗时（需 `-T`），定位**卡在哪个调用**的关键                         |
| `{sa_family=...}` | 结构体参数被解码                                              |

常见的 errno：

| errno                        | 含义           | 常见原因                                                                                                  |
| ---------------------------- | ------------ | ----------------------------------------------------------------------------------------------------- |
| `ENOENT`                     | 没有该文件或目录     | 路径错误、配置文件不存在；程序会尝试多个路径，前面的 ENOENT 往往是正常的                                                              |
| `EACCES` / `EPERM`           | 权限不足 / 操作不允许 | 文件权限、SELinux/AppArmor，见 [权限](0184_Linux_Permission.md)、[SELinux 与 AppArmor](0288_Security_SELinux.md) |
| `EAGAIN`                     | 资源暂时不可用      | 非阻塞 I/O 无数据，正常                                                                                        |
| `ETIMEDOUT` / `ECONNREFUSED` | 连接超时 / 被拒绝   | 网络/防火墙/服务未监听，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)                           |
| `EMFILE` / `ENFILE`          | 打开文件过多       | 文件描述符限制，见 [ulimit](0041_Tools_OS_ulimit.md)、[lsof](0252_Tools_Process_lsof.md)                        |
| `ENOMEM`                     | 内存不足         | 见 [OOM 分析](0320_Linux_Perf_OOM.md)                                                                    |
| `EINTR`                      | 被信号中断        | 通常会重试                                                                                                 |

## 典型排查场景

``` mermaid
flowchart TD
    A["程序异常"] --> B{"现象"}
    B -->|"报错但信息不明确 找不到配置"| C["strace -e trace=file -f 看 ENOENT EACCES 的路径"]
    B -->|"卡住不动 无响应"| D["strace -p PID -T 看停在哪个调用 如 futex read connect"]
    B -->|"运行慢"| E["strace -c 看耗时分布 strace -T 找慢调用"]
    B -->|"连接问题"| F["strace -e trace=network -f 看 connect 目标与结果"]
    B -->|"闪退"| G["strace 最后几行 看 exit 前的调用与信号"]
```

图中：

  - 不同症状对应不同的 strace 用法：**找文件**用 `trace=file`，**卡住**用 `-p -T`
    看当前阻塞的调用，**慢**用 `-c` 汇总再用 `-T` 精确定位。
  - 先尝试较"轻"的过滤追踪，避免输出海量内容。

### 例：程序找不到配置

``` bash
strace -f -e trace=openat,stat -o /tmp/t.txt ./myapp
grep ENOENT /tmp/t.txt | head              # 它在找哪些文件？见 grep 文章
```

### 例：进程卡住

``` bash
sudo strace -p 1234 -T -tt
# 12:00:01.123 futex(0x7f..., FUTEX_WAIT_PRIVATE, 0, NULL) = ?      ← 卡在等锁
# 12:00:05.000 read(5, ..., 4096) <unfinished ...>                  ← 卡在等某个连接的数据
sudo ls -l /proc/1234/fd/5                  # 看 fd 5 是什么（管道/套接字/文件）
```

停在 `futex` 表示等待锁/条件变量（线程同步）；停在 `read`/`recvfrom`/`poll` 表示等待 I/O 数据；停在
`connect` 表示连接对端过程。结合 `lsof`、`ss`，见
[lsof](0252_Tools_Process_lsof.md)、[ss](0266_Tools_Networks_ss.md)。

### 例：统计汇总

``` bash
strace -c -f ./myprog
```

``` text
% time     seconds  usecs/call     calls    errors syscall
 62.15    0.310000          31     10000           write
 30.40    0.152000          15     10000           read
  5.10    0.025000           2     12000      2000 openat
```

| 列                  | 含义                   |
| ------------------ | -------------------- |
| `% time`           | 该系统调用占**系统调用总耗时**的比例 |
| `calls` / `errors` | 调用次数 / 出错次数          |
| `usecs/call`       | 平均每次耗时               |

看到某个调用次数异常多（如数万次 `write` 每次几个字节），就是改善点：**合并写入、使用缓冲**；大量失败的 `openat`
说明在反复探测不存在的路径。

## 开销与替代

`strace` 的 ptrace 机制开销很大，**不建议在生产高负载服务上长时间使用**：

| 工具                                         | 说明                                                                                  |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| `strace -c`/`-e` 过滤                        | 过滤能减少输出，但 ptrace 的停顿开销依然存在（部分新版本支持 `--seccomp-bpf` 降低开销）                            |
| `strace --seccomp-bpf -f -e trace=openat`  | 借助 seccomp-bpf，只对被追踪的调用才停下，开销大降                                                     |
| `perf trace`                               | 基于 perf 事件，开销低，类似 strace 输出，见 [perf record 与 report](0338_Tools_Perf_perfrecord.md) |
| BCC `opensnoop`、`execsnoop`、`tcpconnect` 等 | eBPF，几乎无开销，见 [BCC 工具集](0348_Tools_Trace_BCC.md)                                     |
| `bpftrace`                                 | 自定义，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)                               |
| `ltrace`                                   | 追踪**库函数**调用，见 [ltrace](0344_Tools_Trace_ltrace.md)                                  |
| `gdb`                                      | 断点调试，见 [gdb](0243_Tools_gdb.md)                                                     |

选择原则：**排查一次性问题、开发测试环境用 strace；生产环境高负载服务优先 perf trace/eBPF**，见
[采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 实用技巧

``` bash
strace -f -o t.txt -e trace=execve ./script.sh && grep execve t.txt | head      # 追踪脚本启动了哪些外部命令
strace -f -e trace=openat,execve -o t.txt make 2>&1 | tail                       # 看构建过程访问了什么
strace -e trace=write -e write=1,2 ./myprog                                      # 完整显示写到 stdout/stderr 的数据
strace -p 1234 -e trace=none -e signal=all                                       # 只看信号
sudo strace -f -p $(pgrep -o nginx) -e trace=accept4,epoll_wait -T              # 看服务在做什么
```

## 常见问题

1.  **`ptrace: Operation not permitted`**：权限不足，需要 root；或
    `kernel.yama.ptrace_scope` 限制，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)；容器内缺 `SYS_PTRACE`。
2.  **附加到进程后进程变慢甚至超时**：strace 的开销，尽量缩短时间、加过滤。
3.  **输出被截断**：`-s 1024` 增大字符串长度。
4.  **多线程/多进程输出交错**：用 `-f -ff -o` 分文件，或 `-tt` 排序。
5.  **看不懂参数**：对照 `man 2 openat`，见 [帮助系统](0201_Tools_Shell_Help.md)。
6.  **程序不是被追踪到才有问题（海森堡 bug）**：ptrace 改变了时序，竞态问题可能消失/出现。

## 相关文章

  - [ltrace](0344_Tools_Trace_ltrace.md)
  - [gdb](0243_Tools_gdb.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
  - [lsof](0252_Tools_Process_lsof.md)
