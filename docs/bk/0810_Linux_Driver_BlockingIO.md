-----

| Title     | Linux Driver BlockingIO                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:49Z`                               |
| Updated @ | `2026-12-07T03:45:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/810) |

-----

# 阻塞与非阻塞 IO

字符设备的 `read/write` 在**没有数据/没有空间**时有两种行为：**阻塞**（进程睡眠等待）或**非阻塞**（立即返回
`-EAGAIN`）。驱动要同时支持两种，并配合 `poll/select/epoll`。基础见
[file\_operations](0429_Driver_Char_FileOperations.md)、[等待队列](0806_Linux_Driver_WaitQueue.md)。

## 用户态视角

``` c
int fd = open("/dev/mydev", O_RDWR);                   // 默认阻塞
int fd2 = open("/dev/mydev", O_RDWR | O_NONBLOCK);     // 非阻塞
fcntl(fd, F_SETFL, fcntl(fd, F_GETFL) | O_NONBLOCK);   // 运行时切换
ssize_t n = read(fd2, buf, 100);
if (n < 0 && errno == EAGAIN) { /* 暂时没数据，用 poll/epoll 等待 */ }
```

| 模式   | 无数据时 `read`                     | 适用              |
| ---- | ------------------------------- | --------------- |
| 阻塞   | 睡眠直到有数据或被信号打断（`EINTR`）          | 简单程序、专用线程       |
| 非阻塞  | 立即返回 `-1`/`EAGAIN`              | 事件循环（epoll），高并发 |
| 多路复用 | `poll`/`select`/`epoll` 等待就绪后再读 | 同时处理多个设备/连接     |

## 驱动实现模板

``` c
static ssize_t my_read(struct file *f, char __user *ubuf, size_t n, loff_t *off) {
    struct my_dev *d = f->private_data;
    spin_lock(&d->lock);
    while (d->len == 0) {                                  // 无数据
        spin_unlock(&d->lock);
        if (f->f_flags & O_NONBLOCK) return -EAGAIN;       // 非阻塞：立即返回
        if (wait_event_interruptible(d->rq, d->len > 0))   // 阻塞：睡眠等待
            return -ERESTARTSYS;                            // 被信号打断，让内核重启系统调用或返回 EINTR
        spin_lock(&d->lock);                                // 唤醒后重新加锁检查（可能被别人抢走）
    }
    n = min(n, d->len);
    /* copy_to_user 前需放锁或使用 mutex；这里简化 */
    spin_unlock(&d->lock);
    return n;
}
static ssize_t my_write(struct file *f, const char __user *ubuf, size_t n, loff_t *off) {
    /* 缓冲满：非阻塞返回 -EAGAIN，阻塞则 wait_event_interruptible(d->wq, space > 0) */
}
static __poll_t my_poll(struct file *f, poll_table *wait) {
    struct my_dev *d = f->private_data; __poll_t m = 0;
    poll_wait(f, &d->rq, wait); poll_wait(f, &d->wq, wait);
    if (d->len > 0) m |= EPOLLIN | EPOLLRDNORM;            // 可读
    if (space_avail(d)) m |= EPOLLOUT | EPOLLWRNORM;       // 可写
    return m;
}
```

要点：

| 要点                        | 说明                                                                               |
| ------------------------- | -------------------------------------------------------------------------------- |
| `f->f_flags & O_NONBLOCK` | 判断模式（`f_flags` 即 open/fcntl 的标志）                                                 |
| 返回 `-ERESTARTSYS`         | 被信号打断；内核会按 `SA_RESTART` 决定重启或返回 `EINTR`                                          |
| **唤醒后重新检查条件**             | 多个读者可能竞争同一数据                                                                     |
| 锁与睡眠                      | **不能持自旋锁睡眠**；用 mutex 或睡前释放，见 [mutex 与 rwsem 实现](0767_Linux_Kernel_MutexRwsem.md) |
| 实现 `poll`                 | 否则 `select/epoll` 对该设备永远"不就绪"，见 [poll 与 select](0433_Driver_Char_poll.md)        |
| 边缘触发兼容                    | `epoll` ET 要求读到 `EAGAIN` 为止，驱动需正确返回                                              |
| `EPOLLHUP`/`EPOLLERR`     | 设备断开/出错时返回，通知用户态                                                                 |

## 流程

``` mermaid
flowchart TD
    A["用户 read"] --> B{"有数据"}
    B -->|是| C["copy_to_user 返回字节数"]
    B -->|否| D{"O_NONBLOCK"}
    D -->|是| E["返回 EAGAIN"]
    D -->|否| F["加入等待队列 睡眠"]
    F --> G["数据到达 中断 wake_up"]
    G --> B
    F -.信号.-> H["返回 ERESTARTSYS"]
```

图中：阻塞与非阻塞只在"**无数据时怎么办**"分叉；唤醒后回到检查点循环，**不是**直接读取。

## 更多模式

| 需求             | 机制                                                                                      |
| -------------- | --------------------------------------------------------------------------------------- |
| **异步通知**（信号驱动） | `fasync` + `kill_fasync`，见 [异步通知 fasync](0811_Linux_Driver_Fasync.md)                   |
| 事件 fd          | [eventfd signalfd timerfd](0758_Linux_IPC_EventFD.md)                                   |
| io\_uring      | 驱动实现 `uring_cmd` 或 `read_iter` 支持异步，见 [io\_uring](0402_Linux_Kernel_Network_iouring.md) |
| 超时读            | 用户 `poll(fd, 1, timeout)`；内核 `wait_event_interruptible_timeout`                         |
| 记录边界           | 设备按消息返回，一次 `read` 一条                                                                    |

## 测试

``` bash
# 阻塞读
cat /dev/mydev &                                  # 无数据时挂起（进程 S 状态，/proc/PID/wchan 显示等待函数）
echo hi > /dev/mydev
# 非阻塞 + poll（Python）
python3 - <<'EOF'
import os, select
fd = os.open('/dev/mydev', os.O_RDONLY | os.O_NONBLOCK)
p = select.poll(); p.register(fd, select.POLLIN)
print(p.poll(2000))
EOF
```

## 常见错误

| 问题                             | 后果                                        |
| ------------------------------ | ----------------------------------------- |
| 没实现 `poll`                     | epoll/select 无效或永远阻塞                      |
| 持自旋锁调用 `wait_event`            | `scheduling while atomic`                 |
| 只 `wake_up` 一个但有多个等待者且条件对所有成立  | 部分读者无法醒（用 `wake_up_all` 或 `exclusive` 设计） |
| 忽略 `ERESTARTSYS` 直接返回 `-EINTR` | 应用 `SA_RESTART` 行为不一致                     |
| 唤醒前未更新条件                       | 丢失唤醒                                      |
| 写路径不处理缓冲满                      | 数据丢失或死循环                                  |

## Reference

  - [内核文档 poll/wait](https://docs.kernel.org/driver-api/basics.html)
  - 《Linux Device Drivers》第 6 章
