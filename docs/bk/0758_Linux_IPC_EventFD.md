-----

| Title     | Linux IPC EventFD                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:12Z`                               |
| Updated @ | `2026-12-07T03:49:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/758) |

-----

# eventfd signalfd timerfd

Linux
提供一族把**事件/信号/定时器**变成**文件描述符**的接口：**eventfd**（计数事件通知）、**signalfd**（用
fd 接收信号）、**timerfd**（用 fd 接收定时器到期）。它们可以与 `epoll`/`poll`/`io_uring`
统一在**同一个事件循环**中处理，是"一切皆文件"（见 [Unix
哲学与一切皆文件](0474_Linux_Basic_Philosophy.md)）的体现。

## 对比

| 接口                   | 作用                                                        | 读到什么                      |
| -------------------- | --------------------------------------------------------- | ------------------------- |
| `eventfd`            | 线程/进程间**计数通知**                                            | 8 字节计数值（累计）               |
| `signalfd`           | 以 fd 接收**信号**，避免异步信号处理函数                                  | `struct signalfd_siginfo` |
| `timerfd`            | 以 fd 接收**定时器**                                            | 8 字节：自上次读取以来**到期次数**      |
| `pidfd`（相关）          | 以 fd 引用进程，`waitid`/信号                                     | 进程退出事件                    |
| `inotify`、`fanotify` | 文件事件，见 [inotify 与 fanotify](0748_Linux_Kernel_Inotify.md) |                           |

## eventfd

``` c
int efd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);          // 初始计数 0
// 生产者
uint64_t one = 1; write(efd, &one, 8);                     // 计数 += 1
// 消费者（配合 epoll 等待可读）
uint64_t cnt; read(efd, &cnt, 8);                          // 读出累计值并清零（非 EFD_SEMAPHORE）
```

  - 默认模式：`read` 返回当前计数并**清零**；`EFD_SEMAPHORE` 模式：每次 `read` 返回 1 并**减
    1**。
  - 用途：线程池唤醒、事件循环跨线程通知、**KVM/vhost 的
    irqfd/ioeventfd**（内核与用户态/虚拟机间的轻量信号），见
    [vhost 与 vhost-user](0787_Linux_Virt_Vhost.md)；BPF ring buffer 通知。

## signalfd

``` c
sigset_t mask; sigemptyset(&mask); sigaddset(&mask, SIGINT); sigaddset(&mask, SIGTERM);
sigprocmask(SIG_BLOCK, &mask, NULL);                       // 必须先屏蔽，否则仍走默认动作
int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);
struct signalfd_siginfo si; read(sfd, &si, sizeof si);     // si.ssi_signo、ssi_pid
```

好处：**避免异步信号处理函数的重入与可用函数限制**，在事件循环里同步处理；与
[信号机制](0370_Linux_Kernel_Signal.md) 配合。限制：信号仍要先 `sigprocmask`
屏蔽，且子线程继承屏蔽集。

## timerfd

``` c
int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);
struct itimerspec its = { .it_value = {1, 0}, .it_interval = {0, 500000000} };   // 1 秒后首次，之后每 0.5 秒
timerfd_settime(tfd, 0, &its, NULL);
uint64_t expirations; read(tfd, &expirations, 8);         // 到期次数（若错过多次，值 > 1）
```

支持 `CLOCK_REALTIME`（可配合 `TFD_TIMER_CANCEL_ON_SET`
检测系统时间被改）、`CLOCK_BOOTTIME`（含睡眠）、`CLOCK_*_ALARM`（可唤醒系统）。内核高精度定时器见
[hrtimer](0380_Linux_Kernel_hrtimer.md)。

## 统一事件循环

``` mermaid
flowchart LR
    A["socket 网络事件"] --> E["epoll_wait 同一事件循环"]
    B["eventfd 线程间通知"] --> E
    C["signalfd 信号"] --> E
    D["timerfd 定时器"] --> E
    F["pidfd 子进程退出"] --> E
    E --> G["统一分发处理"]
```

图中：所有事件源都是 fd，注册到同一个 `epoll`，无需信号处理函数、`alarm()`、条件变量，代码简单、可预测，见
[epoll](0401_Linux_Kernel_Network_epoll.md)、[io\_uring](0402_Linux_Kernel_Network_iouring.md)。

## 实现要点

  - 它们在内核里都是**匿名 inode 文件**（`anon_inode`），`/proc/<pid>/fd` 显示为
    `anon_inode:[eventfd]`、`[signalfd]`、`[timerfd]`。
  - 等待队列 + 唤醒：写 eventfd 时唤醒 `poll`/`epoll` 等待者，见
    [等待队列](0806_Linux_Driver_WaitQueue.md)、[completion 与 wait
    queue](0765_Linux_Kernel_Completion.md)。
  - 查看：`ls -l /proc/<pid>/fd`，`cat
    /proc/<pid>/fdinfo/<fd>`（eventfd-count、timerfd 间隔）。

## 典型应用

| 软件                                      | 使用                              |
| --------------------------------------- | ------------------------------- |
| systemd、libuv、libevent、Tokio、Go runtime | 事件循环里用 timerfd/signalfd/eventfd |
| QEMU/KVM                                | eventfd 作 irqfd/ioeventfd       |
| Nginx/Redis                             | 跨线程唤醒（eventfd）、定时器              |
| Wayland 合成器                             | 统一输入/信号/定时                      |

## Reference

  - `man 2 eventfd`、`man 2 signalfd`、`man 2 timerfd_create`
