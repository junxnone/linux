-----

| Title     | Linux Kernel Signal                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:23Z`                               |
| Updated @ | `2026-11-29T17:50:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/370) |

-----

# 信号机制

[信号详解](0249_Tools_Process_Signal.md)
介绍了信号的种类、命令与用法。本文深入**内核如何实现信号**：信号怎么**产生、挂起、递送**，处理函数怎么被调用、怎么返回，以及多线程下的规则。理解这个机制，才能解释"为什么信号可能丢失""为什么
`read` 会被打断""信号处理函数里能做什么"。

## 信号的生命周期

``` mermaid
flowchart TD
    A["产生：kill 系统调用 硬件异常 SIGSEGV 内核事件 SIGCHLD 终端 Ctrl+C 定时器 SIGALRM"] --> B["内核 send_signal：在目标任务的待决队列 pending 里登记"]
    B --> C{"该信号被目标阻塞 blocked 吗"}
    C -->|"是"| D["保持挂起 直到被解除阻塞"]
    C -->|"否"| E["唤醒目标任务 如果它在睡眠且可中断 设置 TIF_SIGPENDING 标志"]
    E --> F["目标任务在返回用户态之前 检查标志 进入 do_signal 递送信号"]
    F --> G{"处理方式"}
    G -->|"默认动作"| H["终止 core dump 忽略 停止 继续"]
    G -->|"忽略"| I["丢弃"]
    G -->|"自定义处理函数"| J["在用户栈上构造信号帧 切到处理函数执行 结束后 rt_sigreturn 恢复原现场"]
```

图中：

  - **产生**与**递送**是两个独立的时刻：信号产生时只是**登记**；真正执行处理要等到目标任务**即将从内核返回用户态**（系统调用返回、中断返回）时检查并递送。所以信号处理是**异步**的，但**一定发生在用户态入口处**。
  - 被阻塞的信号保持挂起；解除阻塞（`sigprocmask`/`pthread_sigmask`）后立即递送。
  - 如果目标在**可中断睡眠**（S 状态）中，信号会唤醒它并使其系统调用提前返回 `EINTR`（或被重启）；在**不可中断睡眠**（D
    状态）中则要等 I/O 完成才处理，见
    [task\_struct](0367_Linux_Kernel_TaskStruct.md)、[死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。

## 内核数据结构

每个任务（`task_struct`）里与信号相关的字段：

| 字段                       | 含义                                            |
| ------------------------ | --------------------------------------------- |
| `blocked`                | 被阻塞（屏蔽）的信号集合                                  |
| `pending`                | **线程私有**待决信号（发给特定线程的，如 `tgkill`、同步异常 SIGSEGV） |
| `signal->shared_pending` | **进程范围**待决信号（发给进程的，如 `kill(pid, sig)`），线程组共享  |
| `sighand->action[64]`    | 各信号的处理方式（`sigaction`：处理函数、标志、掩码），线程组共享        |
| `TIF_SIGPENDING`         | 标志：有待递送信号，返回用户态前检查                            |

信号编号 1–31 是**标准信号**，34–64 是**实时信号**（SIGRTMIN–SIGRTMAX）。

## 标准信号 vs 实时信号

| 特性   | 标准信号（1–31）                    | 实时信号（34–64）                     |
| ---- | ----------------------------- | ------------------------------- |
| 排队   | **不排队**：同一信号在待决期间多次到达只记一次（位图） | **排队**：每次都保留，按顺序递送              |
| 附带数据 | 无（`siginfo_t` 有基本信息）          | 可携带值（`sigqueue` 传递 `sigval`）    |
| 优先级  | 编号小的优先                        | 编号小的优先，且先于标准信号                  |
| 用途   | 通知事件（SIGINT、SIGTERM、SIGCHLD）  | 应用间可靠通知、线程库内部（NPTL 用到 SIGRTMIN） |

因为标准信号**不排队**，快速连续的多个 `SIGCHLD`（多个子进程同时退出）可能合并成一次递送，所以处理函数里应**循环
`waitpid(-1, NULL, WNOHANG)`** 回收所有已退出的子进程，见
[僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)。

## 处理函数如何被调用

``` mermaid
sequenceDiagram
    participant U as 用户态 正在运行的代码
    participant K as 内核
    participant H as 信号处理函数
    U->>K: 系统调用或中断 进入内核
    K->>K: 返回用户态前 do_signal 发现待决信号
    K->>U: 在用户栈上构造 信号帧 保存原寄存器 设置返回地址为 sigreturn 跳板
    K-->>H: 把 RIP 指向处理函数 参数为信号编号
    H->>H: 处理函数执行
    H->>K: 返回到 sigreturn 跳板 触发 rt_sigreturn 系统调用
    K->>U: 从信号帧恢复原寄存器 继续被打断的代码
```

图中：

  - 内核在**用户栈**上压入一个"信号帧"（保存被打断时的全部寄存器、信号掩码等），并把返回地址设为一小段 **sigreturn
    跳板代码**（在 vDSO 或 libc 中，见
    [vDSO](0365_Linux_Kernel_vDSO.md)），然后让 CPU 去执行处理函数。
  - 处理函数返回时执行跳板，发起 `rt_sigreturn` 系统调用，内核据此**从信号帧恢复原状态**，程序就像没被打断一样继续。
  - 处理期间，该信号默认被**临时阻塞**（避免重入），除非设置了 `SA_NODEFER`；还可通过 `sa_mask`
    额外阻塞其他信号。

## sigaction 与常用标志

``` c
struct sigaction sa = { .sa_handler = on_sigint, .sa_flags = SA_RESTART };
sigemptyset(&sa.sa_mask);
sigaction(SIGINT, &sa, NULL);
```

| 标志             | 含义                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------- |
| `SA_RESTART`   | 被信号中断的**慢速系统调用自动重启**，而不是返回 `EINTR`（如 `read`、`accept`、`wait`；`nanosleep`、`poll`/`select` 等不重启） |
| `SA_SIGINFO`   | 使用三参数处理函数，获得 `siginfo_t`（发送者 PID、si\_code、出错地址 `si_addr`）                                     |
| `SA_NODEFER`   | 处理期间不自动阻塞该信号                                                                                  |
| `SA_RESETHAND` | 处理一次后恢复默认动作                                                                                   |
| `SA_ONSTACK`   | 在备用信号栈（`sigaltstack`）上运行，栈溢出导致的 SIGSEGV 时必需                                                   |
| `SA_NOCLDWAIT` | 子进程退出不变僵尸（自动回收）                                                                               |

用 `sigaction` 而不是旧的 `signal()`（语义在不同系统上不一致）。

## 异步信号安全（Async-Signal-Safe）

信号处理函数可能在**程序任意位置**被调用，包括
`malloc`、`printf`、持有锁的过程中。如果处理函数里再调用这些**不可重入**的函数，会造成死锁或数据破坏。因此处理函数里**只能调用"异步信号安全"函数**：

| 安全（可以用）                                                                                                         | 不安全（不要用）                                                      |
| --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `write`、`_exit`、`signal`/`sigaction`、`kill`、`sigprocmask`、`waitpid`、`open/close/read`（`man 7 signal-safety` 列表） | `printf`、`malloc/free`、`exit`、`pthread_mutex_lock`、绝大多数 C 库函数 |

最佳实践：处理函数里**只设置一个 `volatile sig_atomic_t` 标志**或向管道写一个字节（self-pipe
trick），主循环检查标志再做真正处理；或用 **`signalfd`**、**`sigwaitinfo`**
把信号转成可读事件，在事件循环中统一处理：

``` c
volatile sig_atomic_t got_term = 0;
void on_term(int s) { got_term = 1; }
// 主循环：while (!got_term) { ... }
// 或：signalfd + epoll，信号变成文件描述符可读事件，见 epoll 文章
```

事件循环见 [epoll](0401_Linux_Kernel_Network_epoll.md)。

## 多线程中的信号

| 规则                  | 说明                                                             |
| ------------------- | -------------------------------------------------------------- |
| 处理函数与动作**进程共享**     | 一个线程 `sigaction` 影响所有线程                                        |
| 信号掩码**每线程独立**       | `pthread_sigmask` 设置各线程阻塞集                                     |
| 发给**进程**的信号（`kill`） | 内核选择**任意一个未阻塞该信号**的线程递送                                        |
| 发给**线程**的信号         | `pthread_kill`、`tgkill`、同步异常（SIGSEGV/SIGFPE 总是发给触发的线程）         |
| 推荐做法                | 在**所有线程**里阻塞这些信号，创建**一个专门的信号处理线程**用 `sigwait` 同步等待，把信号处理变成普通代码 |

线程创建见 [线程与 futex](0369_Linux_Kernel_Futex.md)。

## 信号与系统调用

阻塞中的系统调用被信号打断时：

| 情况                            | 行为                                                                               |
| ----------------------------- | -------------------------------------------------------------------------------- |
| 处理函数设置了 `SA_RESTART` 且是可重启的调用 | 处理完自动重新执行（对应用透明）                                                                 |
| 否则                            | 返回 `-1`，`errno = EINTR`，应用需检查并重试                                                 |
| 内核内部                          | 返回 `-ERESTARTSYS`/`-ERESTARTNOHAND`/`-ERESTART_RESTARTBLOCK`，在递送信号时决定重启或转为 EINTR |

``` c
while ((n = read(fd, buf, len)) == -1 && errno == EINTR) ;    // 手工重试的惯用写法
```

`strace` 能看到 `--- SIGCHLD {si_signo=SIGCHLD, ...} ---` 与 `= ?
ERESTARTSYS (To be restarted if SA_RESTART is set)`，见
[strace](0343_Tools_Trace_strace.md)。

## 特殊信号与限制

| 信号                             | 特殊之处                                                                                                                                |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| `SIGKILL`、`SIGSTOP`            | 不能被捕获、阻塞、忽略；由内核直接处理                                                                                                                 |
| `SIGSEGV/SIGBUS/SIGFPE/SIGILL` | 同步信号，由异常触发（缺页处理失败等，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)），忽略后程序会死循环；通常导致 core，见 [core dump](0349_Linux_Debug_CoreDump.md) |
| `SIGCHLD`                      | 子进程状态变化；默认忽略；设为 `SIG_IGN` 或 `SA_NOCLDWAIT` 则自动回收子进程                                                                                 |
| `SIGPIPE`                      | 写入已关闭的管道/套接字；网络服务常 `signal(SIGPIPE, SIG_IGN)` 以便得到 `EPIPE` 错误码                                                                      |
| PID 1                          | 内核对 init 进程**没有显式处理函数的信号一律忽略**（防止误杀），所以容器里 PID 1 不处理 SIGTERM 则 `docker stop` 无效，见 [init 与 systemd](0362_Linux_Boot_Init.md)         |
| 命名空间                           | PID 命名空间的 init 只接受来自父命名空间的 `SIGKILL`/`SIGSTOP`，见 [namespace](0411_Linux_Kernel_Container_Namespace.md)                              |

## 观察信号状态

``` bash
grep -E 'Sig|Shd' /proc/<pid>/status
# SigQ:   0/62987          排队的实时信号数 / 上限
# SigPnd: 0000000000000000 线程私有待决信号（位图）
# ShdPnd: 0000000000000000 进程共享待决信号
# SigBlk: 0000000000010000 被阻塞的信号
# SigIgn: 0000000000384004 被忽略的信号
# SigCgt: 0000000180014a07 被捕获（有自定义处理函数）的信号
kill -l | head                                  # 编号对应名称，见 信号详解
sudo bpftrace -e 'tracepoint:signal:signal_generate { printf("%s -> pid %d sig %d\n", comm, args->pid, args->sig); }'   # 谁发了什么信号，见 eBPF 与 bpftrace
sudo killsnoop-bpfcc                            # 见 BCC 工具集
```

位图中第 N 位（从 1 开始，LSB 是信号 1）为 1 表示该信号处于相应状态，例如 `SigCgt` 的 `...a07` 中最低位
`7`=二进制 `0111` → 信号 1、2、3（SIGHUP、SIGINT、SIGQUIT）被捕获。

## 与其他机制的关系

  - **ptrace**：被调试进程收到信号时先通知调试器（`strace`、`gdb` 看到信号），调试器可以修改或抑制。
  - **cgroup freezer**、`SIGSTOP`/`SIGCONT`：作业控制，见
    [作业控制](0213_Tools_Shell_JobControl.md)。
  - **seccomp 的 `SIGSYS`**：违反过滤规则时发出，见
    [seccomp](0366_Linux_Kernel_seccomp.md)。
  - **定时器**：`setitimer`/`timer_create` 到期发 `SIGALRM`/自定义信号，见
    [时钟与定时器](0379_Linux_Kernel_Clock.md)、[hrtimer](0380_Linux_Kernel_hrtimer.md)。
  - **管道/事件**：`signalfd`、`pidfd_send_signal` 提供基于文件描述符的现代接口，避免 PID 复用竞态。

## 常见问题

1.  **信号"丢失"**：标准信号不排队，连续多次只递送一次；需要可靠计数用实时信号或其他 IPC，见 [IPC
    总览](0086_Linux_IPC.md)。
2.  **处理函数里 `printf` 偶发死锁**：不是异步信号安全，改用 `write` 或设置标志。
3.  **`read`/`accept` 突然返回 `EINTR`**：被信号打断；设置 `SA_RESTART` 或循环重试。
4.  **多线程程序信号总是由主线程处理**：并不保证；用 `pthread_sigmask` 阻塞并专线程 `sigwait`。
5.  **`kill -9` 不能被程序处理**：SIGKILL 由内核直接终止，应用无机会清理；清理依赖 SIGTERM，见
    [信号详解](0249_Tools_Process_Signal.md)。
6.  **子进程成僵尸**：没处理 SIGCHLD/没 `wait`；`SA_NOCLDWAIT` 或循环 `waitpid`。

## 相关文章

  - [信号详解](0249_Tools_Process_Signal.md)
  - [kill](0019_Tools_Process_kill.md)
  - [task\_struct](0367_Linux_Kernel_TaskStruct.md)
  - [系统调用路径](0364_Linux_Kernel_Syscall.md)
