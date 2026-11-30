-----

| Title     | Driver Char poll                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:09Z`                               |
| Updated @ | `2026-11-30T03:16:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/433) |

-----

# poll 与 select

设备驱动的 `read` 在没有数据时该怎么办？要么**阻塞**睡眠，要么返回 `-EAGAIN`。而用户程序常常要**同时等待多个
fd**（串口、网络、定时器、输入设备），这就需要 `select/poll/epoll` 多路复用。驱动要支持它们，必须实现
[file\_operations](0429_Driver_Char_FileOperations.md) 的 **`.poll`**
回调，并配合**等待队列**。epoll 在用户态与网络中的使用见
[epoll](0401_Linux_Kernel_Network_epoll.md)。

## 阻塞 read 与等待队列

``` c
static DECLARE_WAIT_QUEUE_HEAD(my_wq);      // 等待队列头
static bool data_ready;

static ssize_t my_read(struct file *f, char __user *buf, size_t n, loff_t *pos)
{
    if (!data_ready) {
        if (f->f_flags & O_NONBLOCK)
            return -EAGAIN;                                   // 非阻塞：直接返回
        if (wait_event_interruptible(my_wq, data_ready))      // 阻塞：睡眠，可被信号打断
            return -ERESTARTSYS;
    }
    /* copy_to_user ... 见 copy_to_user 文章 */
    data_ready = false;
    return n;
}

// 数据到达（例如中断处理程序/下半部）
static irqreturn_t my_isr(int irq, void *dev)
{
    data_ready = true;
    wake_up_interruptible(&my_wq);                            // 唤醒等待者
    return IRQ_HANDLED;
}
```

要点：条件检查与睡眠由 `wait_event_*` 宏原子处理，避免"丢失唤醒"；睡眠必须可被信号中断（`-ERESTARTSYS`），见
[信号机制](0370_Linux_Kernel_Signal.md)；唤醒方常在中断上下文，见
[中断处理](0441_Driver_Hardware_IRQ.md)。

## 实现 .poll

``` c
#include <linux/poll.h>

static __poll_t my_poll(struct file *f, poll_table *wait)
{
    __poll_t mask = 0;
    poll_wait(f, &my_wq, wait);              // 注册等待队列（不睡眠！只登记）
    if (data_ready)      mask |= EPOLLIN  | EPOLLRDNORM;     // 可读
    if (space_available) mask |= EPOLLOUT | EPOLLWRNORM;     // 可写
    if (dev_error)       mask |= EPOLLERR;
    if (dev_gone)        mask |= EPOLLHUP;
    return mask;
}
```

``` mermaid
flowchart TD
    A["用户 poll fds timeout"] --> B["内核对每个 fd 调用 f_op->poll"]
    B --> C["驱动 poll_wait 把当前进程挂入等待队列 并返回当前就绪掩码"]
    C --> D{"有任一 fd 就绪?"}
    D -->|"是"| E["返回就绪事件给用户"]
    D -->|"否"| F["进程睡眠"]
    F -->|"驱动 wake_up"| B
    F -->|"超时或信号"| G["返回 0 或 EINTR"]
```

图中：

  - `poll` 系统调用会**多次调用**驱动的 `.poll`：第一次用来**登记等待队列**并取得当前状态；被 `wake_up`
    唤醒后再调用一次，重新计算就绪掩码。
  - `poll_wait()` **本身不阻塞**，只是把进程挂到队列；真正的睡眠由内核的 poll 核心完成。
  - 掩码为 0 表示"都没就绪"，核心会让进程睡眠；因此 `.poll` 必须**如实反映状态**，否则会丢事件或忙等。

| 事件位                      | 含义                            |
| ------------------------ | ----------------------------- |
| `EPOLLIN / EPOLLRDNORM`  | 有数据可读                         |
| `EPOLLOUT / EPOLLWRNORM` | 可写不阻塞                         |
| `EPOLLPRI`               | 紧急/带外数据（如 GPIO 边沿、sysfs 属性变化） |
| `EPOLLERR / EPOLLHUP`    | 错误 / 设备挂断                     |

表中为驱动常用的事件位，用户态 `poll` 的 `revents` 与之对应。

## 用户态使用

``` c
struct pollfd fds[2] = { {.fd = dev_fd, .events = POLLIN}, {.fd = STDIN_FILENO, .events = POLLIN} };
int r = poll(fds, 2, 1000);                       // 超时 1000 ms
if (r > 0 && (fds[0].revents & POLLIN)) read(dev_fd, buf, sizeof buf);
```

``` bash
strace -e trace=poll,ppoll,epoll_wait ./app        # 见 strace 文章
```

`epoll` 对边沿触发（`EPOLLET`）要求驱动在状态**变化**时才唤醒；驱动的 `.poll` 同样为 `epoll`
服务，无需另外实现。

## 异步通知 fasync（SIGIO）

``` c
static int my_fasync(int fd, struct file *f, int on) { return fasync_helper(fd, f, on, &async_queue); }
// 数据到达时：kill_fasync(&async_queue, SIGIO, POLL_IN);
```

用户程序 `fcntl(fd, F_SETOWN, getpid()); fcntl(fd, F_SETFL, flags |
O_ASYNC);` 后收到 `SIGIO`；比 poll 简单但只适合少量 fd。

## 常见问题

1.  **`poll` 永远不返回**：驱动忘了在数据到达时 `wake_up`，或 `.poll` 没有 `poll_wait`。
2.  **CPU 100%**：`.poll` 总是返回就绪（状态没清除），导致忙循环。
3.  **`read` 返回 0 当 EOF**：设备"没数据"应阻塞/`EAGAIN`，不要返回 0。
4.  **唤醒丢失**：用 `wait_event_*` 宏，不要手写 `set_current_state` +
    `schedule`，除非很熟。
5.  **多个等待者**：`wake_up_interruptible` 唤醒全部；需要只唤醒一个用
    `wake_up_interruptible_nr` 或独占等待。

## 相关文章

  - [file\_operations](0429_Driver_Char_FileOperations.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [epoll](0401_Linux_Kernel_Network_epoll.md)
  - [信号机制](0370_Linux_Kernel_Signal.md)
