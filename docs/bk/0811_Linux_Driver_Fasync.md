-----

| Title     | Linux Driver Fasync                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:56Z`                               |
| Updated @ | `2026-12-06T04:08:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/811) |

-----

# 异步通知 fasync

**异步通知（fasync）** 让设备在状态变化时通过**信号（`SIGIO`）**主动通知用户进程，而不需要进程阻塞或轮询。是**信号驱动
I/O** 的驱动侧实现，早于 epoll；现代代码更多用 `poll/epoll`、`eventfd`，但在嵌入式、老接口里仍常见。

## 用户态使用

``` c
#include <fcntl.h>
#include <signal.h>
void sigio_handler(int sig) { /* 设备有数据了：避免做重活，只置标志 */ }

signal(SIGIO, sigio_handler);                    // 或 sigaction
int fd = open("/dev/mydev", O_RDWR);
fcntl(fd, F_SETOWN, getpid());                   // 指定接收 SIGIO 的进程
int flags = fcntl(fd, F_GETFL);
fcntl(fd, F_SETFL, flags | O_ASYNC);             // 启用异步通知（触发驱动的 fasync 方法）
while (1) pause();                               // 等信号
```

可用 `F_SETSIG` 改为实时信号并通过 `siginfo` 得到 fd 与事件（Linux 扩展）。

## 驱动实现

``` c
struct my_dev { struct fasync_struct *async_queue; /* ... */ };

static int my_fasync(int fd, struct file *f, int on) {
    struct my_dev *d = f->private_data;
    return fasync_helper(fd, f, on, &d->async_queue);      // 维护订阅者链表（打开/关闭 O_ASYNC 时调用）
}
static int my_release(struct inode *i, struct file *f) {
    my_fasync(-1, f, 0);                                    // 关闭文件时必须移除，否则悬空
    return 0;
}
static const struct file_operations fops = { .fasync = my_fasync, .release = my_release, /* read, write, poll ... */ };

// 数据到达时（中断或线程中）
static irqreturn_t my_isr(int irq, void *id) {
    struct my_dev *d = id;
    /* 读取数据 */
    kill_fasync(&d->async_queue, SIGIO, POLL_IN);           // 向所有订阅进程发 SIGIO
    return IRQ_HANDLED;
}
```

| API                                  | 说明                                          |
| ------------------------------------ | ------------------------------------------- |
| `fasync_helper(fd, filp, on, &head)` | 增删订阅者                                       |
| `kill_fasync(&head, sig, band)`      | 发信号；`band` 为 `POLL_IN/POLL_OUT/POLL_ERR...` |
| `file_operations.fasync`             | 内核在 `fcntl(F_SETFL, O_ASYNC)` 时调用           |

## 机制

``` mermaid
flowchart LR
    A["用户 fcntl O_ASYNC 与 F_SETOWN"] --> B["内核 调用驱动 fasync fasync_helper 记录 所有者进程"]
    C["设备 中断 数据就绪"] --> D["驱动 kill_fasync 向 订阅者发 SIGIO"]
    D --> E["用户信号处理函数 运行 通知有数据"]
    E --> F["主循环 read 读取数据"]
```

图中：订阅信息保存在驱动的 `fasync_struct` 链表；事件发生时驱动向所有者进程发
`SIGIO`，进程在信号处理函数里**设标志**，随后在主循环里 `read`。

## 对比其他通知方式

| 方式                   | 特点                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| **fasync/SIGIO**     | 异步，进程不用阻塞；信号处理限制多（可重入函数、竞争）                                                                                  |
| 阻塞 `read`            | 简单，占用线程，见 [阻塞与非阻塞 IO](0810_Linux_Driver_BlockingIO.md)                                                       |
| `poll/select/epoll`  | **现代首选**：同步复用，无信号复杂性，见 [poll 与 select](0433_Driver_Char_poll.md)、[epoll](0401_Linux_Kernel_Network_epoll.md) |
| `eventfd`/`signalfd` | 事件 fd，易与事件循环集成，见 [eventfd signalfd timerfd](0758_Linux_IPC_EventFD.md)                                       |
| `uevent`/netlink     | 面向"设备变化"的广播，见 [netlink](0755_Linux_Kernel_Netlink.md)                                                        |
| `io_uring`           | 异步提交与完成                                                                                                      |

## 缺点与注意

| 问题                      | 说明                                                   |
| ----------------------- | ---------------------------------------------------- |
| 信号处理函数中**只能调用异步信号安全函数** | 不能 `printf`/`malloc`，通常只置 `volatile sig_atomic_t` 标志 |
| **信号合并**                | 标准信号不排队，多次事件可能只收到一次；需要读到无数据为止                        |
| 多设备区分困难                 | `SIGIO` 不带 fd 信息（可用 `F_SETSIG`+`SA_SIGINFO`）         |
| 与线程                     | 信号发给进程中任意未屏蔽线程；用 `F_SETOWN_EX` 指定线程                  |
| 容易出竞争                   | 信号在 `read` 与睡眠之间到达（用 `pselect`/`signalfd` 解决）        |
| 不适合高频事件                 | 信号开销大                                                |

所以**新驱动应优先实现 `poll`**；`fasync` 作为兼容保留。例子仍可见于
`/dev/rtc`、`/dev/input`、串口（`tty`）、`socket`（`SIOCSPGRP`/`O_ASYNC`）。

## 测试

``` bash
# 使用上面的用户态程序，随后触发设备事件
echo test > /dev/mydev_trigger      # 模拟
strace -e fcntl,rt_sigaction ./app
cat /proc/<PID>/status | grep -E 'SigCgt|SigBlk'
```

## Reference

  - 《Linux Device Drivers》第 6 章 "Asynchronous Notification"
  - `man 2 fcntl`（`F_SETOWN`、`O_ASYNC`）
