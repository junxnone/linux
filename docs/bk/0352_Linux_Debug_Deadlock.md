-----

| Title     | Linux Debug Deadlock                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:41Z`                               |
| Updated @ | `2026-11-29T17:35:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/352) |

-----

# 死锁与卡死排查

"进程卡住不动了"是最让人头疼的故障之一：CPU 不高、没有报错、也不退出。原因可能是**死锁**（互相等待）、**等待
I/O**（磁盘/网络/NFS
无响应）、**无限循环**、**资源耗尽**、**活锁**……排查的关键是回答：**它在等什么？等的对象是谁？**

## 先判断卡死的类型

``` mermaid
flowchart TD
    A["进程卡住 无响应"] --> B["ps / top：CPU 使用率与状态"]
    B --> C{"状态与 CPU"}
    C -->|"CPU 约 100% 状态 R"| D["忙循环 或 自旋 活锁：perf top 多次 gdb bt 看是否总在同一位置"]
    C -->|"CPU 低 状态 S 睡眠"| E["在等待某事件：strace 看卡在哪个系统调用 gdb 看线程栈"]
    C -->|"状态 D 不可中断睡眠"| F["在等 I/O：磁盘 NFS 网络文件系统 驱动：查 /proc/PID/stack 与 dmesg"]
    C -->|"状态 T 已停止"| G["被信号暂停：kill -CONT"]
    C -->|"状态 Z 僵尸"| H["已退出等父进程回收：见僵尸进程"]
    E --> I{"卡在 futex 锁？"}
    I -->|是| J["多线程 gdb thread apply all bt：是否循环等待 即死锁"]
    I -->|否| K["看 fd 对应什么：对端无响应 管道无写入 等"]
```

图中：

  - 第一步根据 **进程状态与 CPU 占用**分流：忙等/自旋（R、CPU 高）、阻塞等待（S、CPU 低）、不可中断 I/O
    等待（D）。
  - 阻塞在 `futex` 的多线程程序，要查**是否存在锁的循环等待**——这就是死锁。
  - 进程状态含义见 [ps 与 pstree](0246_Tools_Process_ps.md)，D 状态与负载见 [负载与 load
    average](0304_Linux_Perf_LoadAverage.md)。

## 步骤一：基本信息

``` bash
ps -o pid,ppid,stat,wchan:32,pcpu,etime,cmd -p 1234          # 状态、内核等待点 wchan、运行时长
top -H -p 1234                                                # 线程视图，见 top 文章
cat /proc/1234/status | grep -E 'State|Threads|voluntary'
pidstat -w -t -p 1234 1 3                                     # 上下文切换：几乎为 0 说明完全没在运行，见 pidstat
ls -l /proc/1234/fd | head -20                                # 打开的文件/套接字/管道
cat /proc/1234/wchan; echo                                    # 睡眠在内核的哪个位置
sudo cat /proc/1234/stack                                     # 内核栈（需要 root），显示卡在内核哪条路径
```

`State` 与 `wchan` 常常直接给出线索：

| wchan / 内核栈                                       | 含义                                                         |
| ------------------------------------------------- | ---------------------------------------------------------- |
| `futex_wait_queue`、`futex_wait`                   | 用户态锁/条件变量等待                                                |
| `do_epoll_wait`、`poll_schedule_timeout`           | 等待 I/O 事件（可能正常空闲）                                          |
| `io_schedule`、`wait_on_page_bit`、`blk_*`、`jbd2_*` | 等磁盘/文件系统 I/O，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md) |
| `nfs_*`、`rpc_wait_bit_killable`                   | 等 NFS，服务器无响应，见 [NFS](0238_Tools_Remote_NFS.md)             |
| `sk_wait_data`、`tcp_recvmsg`                      | 等网络对端数据                                                    |
| `pipe_wait`                                       | 等管道，对方没写/没读，见 [管道与 FIFO](0404_Linux_IPC_Pipe.md)           |
| `do_wait` / `wait4`                               | 等子进程结束                                                     |
| `rwsem_down_*`、`mutex_lock`                       | 内核中的锁等待，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)        |

## 步骤二：看用户态栈

``` bash
sudo strace -p 1234 -f -T -tt                                  # 看卡在哪个系统调用，见 strace 文章
sudo gdb -p 1234 -batch -ex 'thread apply all bt' -ex detach   # 所有线程栈，见 gdb 调试
eu-stack -p 1234                                                # elfutils，更轻量（apt install elfutils）
pstack 1234
```

重复抓取 2–3 次（间隔几秒）：**每次都在同一位置**，说明是真卡死；位置在变化则是忙/慢而不是死锁。

## 死锁的识别

死锁需同时满足四个条件（Coffman 条件）：**互斥**、**持有并等待**、**不可抢占**、**循环等待**。典型形态：

``` mermaid
flowchart LR
    T1["线程 A 持有锁 1 等待锁 2"] -->|"等待"| L2["锁 2"]
    L2 -->|"被持有"| T2["线程 B 持有锁 2 等待锁 1"]
    T2 -->|"等待"| L1["锁 1"]
    L1 -->|"被持有"| T1
```

图中：

  - 线程 A 拿着锁 1 去申请锁 2，线程 B 拿着锁 2 去申请锁 1，**互相等待，形成环**，谁也无法继续。
  - 在 gdb 的线程栈里表现为：两个（或多个）线程都阻塞在
    `pthread_mutex_lock`/`__lll_lock_wait`；检查各自 `mutex` 的 `__owner`
    字段，可以构建出等待图并找到环。

<!-- end list -->

``` text
(gdb) thread 3
(gdb) bt
#0  __lll_lock_wait () at lowlevellock.S:135
#1  pthread_mutex_lock (mutex=0x55555576a020) at pthread_mutex_lock.c:80
#2  transfer (from=0x..., to=0x...) at bank.c:21
(gdb) p ((pthread_mutex_t *)0x55555576a020)->__data.__owner     # 该锁的持有者线程 ID（LWP）
(gdb) info threads                                              # 对照线程 LWP，找出持有者在哪个线程
```

把"线程 → 等待的锁 → 持有者线程"画出来，如果形成环，即为死锁。

### 预防死锁的编码原则

| 原则                 | 说明                                             |
| ------------------ | ---------------------------------------------- |
| 固定加锁顺序             | 所有线程按相同的全局顺序获取多把锁                              |
| 缩小临界区、少用嵌套锁        | 减少同时持有多把锁的场景                                   |
| 避免在持锁时调用外部/回调代码    | 外部代码可能再次加锁                                     |
| 使用 `trylock`/带超时的锁 | 获取失败则释放已持有的锁再重试                                |
| 使用工具检测             | 开发/测试期用 Helgrind、ThreadSanitizer、`lockdep`（内核） |

## 其他"卡死"原因

| 类型              | 特征                      | 排查                                                                                                                       |
| --------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| I/O 等待（D 状态）    | `wa` 高、进程 D、杀不掉         | `dmesg` 查 I/O 超时、`hung task` 警告；磁盘/RAID/NFS 状态，见 [dmesg](0277_Tools_OS_dmesg.md)、[SMART 磁盘健康](0263_Tools_OS_smartctl.md) |
| 网络对端无响应         | 停在 `recv`/`connect`，无超时 | `ss -ti`、`tcpdump`，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)；应用应设置超时                                |
| 管道/队列阻塞         | 生产者消费者互相等待              | 检查 `/proc/PID/fd` 对应的管道另一端，见 [管道](0185_Tools_Shell_Pipe.md)                                                              |
| 资源耗尽            | 文件描述符、线程数、连接池耗尽         | `ulimit -n`、`ls /proc/PID/fd \| wc -l`，见 [lsof](0252_Tools_Process_lsof.md)、[ulimit](0041_Tools_OS_ulimit.md)            |
| 信号被阻塞/暂停        | 状态 T                    | `kill -CONT`                                                                                                             |
| 活锁/忙等           | CPU 100% 但无进展           | `perf top`，见 [perf top](0339_Tools_Perf_perftop.md)                                                                      |
| 内存颠簸（thrashing） | 大量换页，系统整体极慢             | `vmstat` 的 `si/so`，见 [free 与 available](0316_Tools_OS_free.md)                                                           |
| 调度/优先级问题        | 高优先级实时任务占满 CPU          | 见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)                                                           |
| 外部依赖卡住（数据库、DNS） | 等待外部响应                  | 链路追踪、`strace -T`、[DNS 配置与 dig](0269_Tools_Networks_DNS.md)                                                               |

## 内核层面的卡死：hung task 与 lockup

内核有检测机制，卡死时会在日志中留下线索：

``` bash
dmesg -T | grep -iE 'hung_task|blocked for more than|soft lockup|hard lockup|rcu_sched.*stall'
```

| 日志                                                     | 含义                                                           |
| ------------------------------------------------------ | ------------------------------------------------------------ |
| `INFO: task xxx:123 blocked for more than 120 seconds` | **hung task**：某任务处于 D 状态超过 120 秒，通常给出它的**内核栈**，指向卡在哪个 I/O 或锁 |
| `BUG: soft lockup - CPU#2 stuck for 22s!`              | CPU 长时间在内核态不让出（死循环/长时间自旋）                                    |
| `NMI watchdog: Watchdog detected hard LOCKUP`          | 硬锁死：中断也被长时间禁用                                                |
| `rcu: INFO: rcu_sched self-detected stall`             | RCU 停顿，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)                |

内核栈指明了卡死的位置；**抓取现场的手段**：

``` bash
echo w | sudo tee /proc/sysrq-trigger         # 把所有 D 状态任务的栈打印到 dmesg（sysrq-w）
echo l | sudo tee /proc/sysrq-trigger         # 所有 CPU 的栈（sysrq-l）
echo t | sudo tee /proc/sysrq-trigger         # 所有任务（输出很多）
sudo sysctl -w kernel.hung_task_panic=1       # hung task 时直接 panic 触发 kdump
sudo sysctl -w kernel.softlockup_panic=1
```

系统完全卡死、命令都无法执行时，用 **kdump + 手动触发**（`echo c > /proc/sysrq-trigger` 或虚拟机
NMI）取得内存转储，再用 `crash` 分析，见 [kdump 与
crash](0351_Linux_Debug_kdump.md)。内核死锁的检测与调试（lockdep）见 [死锁与
lockdep](0410_Linux_Kernel_Sync_Lockdep.md)。

## 保留现场再处理

处理前**先保留证据**，否则重启后无从分析：

``` bash
d=/tmp/hang-$(date +%F-%H%M%S); mkdir -p $d && cd $d
ps -eLo pid,tid,stat,wchan:32,pcpu,cmd > ps.txt
sudo gdb -p 1234 -batch -ex 'thread apply all bt full' -ex detach > gdb.txt 2>&1
sudo cat /proc/1234/stack > kstack.txt
ls -l /proc/1234/fd > fd.txt
gcore -o core 1234                                   # 抓 core（进程继续），见 core dump 文章
dmesg -T > dmesg.txt
sudo strace -f -p 1234 -T -tt -o strace.txt & sleep 5; kill %1
```

然后再重启服务恢复。写成脚本，在监控发现卡死时自动执行，见
[错误处理](0219_Tools_Shell_Script_ErrorHandling.md)、[排错流程](0302_Linux_Perf_Troubleshooting.md)。

## 常见问题

1.  **`kill -9` 杀不掉**：D 状态（等 I/O）或僵尸；见
    [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)，D
    状态要解决底层 I/O 问题。
2.  **gdb attach 后进程也卡住**：进程本就在 D 状态，ptrace 无法立即生效。
3.  **看不出谁持有锁**：需要符号与 mutex 结构；使用 `gdb` 的 `info threads` + 检查
    `__owner`，或 Java `jstack` 会直接报告 "Found one Java-level deadlock"。
4.  **数据库/Java 应用的死锁**：使用其自带的死锁检测（`SHOW ENGINE INNODB
    STATUS`、`jstack`、`jcmd Thread.print`）。
5.  **间歇性卡死**：配置 `hung_task`、监控、自动收集现场脚本，等待复现。
6.  **容器内卡死**：宿主机上用 `nsenter`、查看 cgroup 冻结状态与 OOM。

## 相关文章

  - [gdb 调试](0350_Linux_Debug_gdb.md)
  - [strace](0343_Tools_Trace_strace.md)
  - [kdump 与 crash](0351_Linux_Debug_kdump.md)
  - [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md)
