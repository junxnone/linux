-----

| Title     | Linux Driver WaitQueue                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:21Z`                               |
| Updated @ | `2026-12-07T03:48:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/806) |

-----

# 等待队列

**等待队列（wait queue）**
是驱动实现**阻塞等待**的基础：进程在某个条件不满足时**睡眠**挂在队列上，条件满足时由另一方**唤醒**。`read()`
阻塞、`poll/select`、互斥等待、`completion` 都建立在它之上。原理与 API 的细节见 [completion 与
wait queue](0765_Linux_Kernel_Completion.md)，本文聚焦驱动用法。

## 典型用法：阻塞读

``` c
struct my_dev {
    wait_queue_head_t rq;          // 读等待队列
    spinlock_t lock;
    char buf[256]; size_t len;
};
init_waitqueue_head(&d->rq);       // 或 DECLARE_WAIT_QUEUE_HEAD

static ssize_t my_read(struct file *f, char __user *ubuf, size_t n, loff_t *off) {
    struct my_dev *d = f->private_data;
    if (wait_event_interruptible(d->rq, d->len > 0))          // 条件为真才返回 0；被信号打断返回 -ERESTARTSYS
        return -ERESTARTSYS;
    spin_lock(&d->lock);
    n = min(n, d->len);
    if (copy_to_user(ubuf, d->buf, n)) { spin_unlock(&d->lock); return -EFAULT; }
    d->len = 0;
    spin_unlock(&d->lock);
    return n;
}
static irqreturn_t my_isr(int irq, void *id) {
    struct my_dev *d = id;
    /* 读硬件放入 buf，更新 len */
    wake_up_interruptible(&d->rq);                              // 唤醒读者
    return IRQ_HANDLED;
}
```

## 等待宏

| 宏                                       | 说明                     |
| --------------------------------------- | ---------------------- |
| `wait_event(wq, cond)`                  | 不可中断睡眠（D 状态，不被信号唤醒，慎用） |
| `wait_event_interruptible(wq, cond)`    | **推荐**：可被信号打断          |
| `wait_event_killable(wq, cond)`         | 仅致命信号打断                |
| `wait_event_timeout(wq, cond, jiffies)` | 带超时，返回剩余时间（0 表示超时）     |
| `wait_event_interruptible_timeout`      | 以上组合                   |
| `wait_event_interruptible_exclusive`    | **独占等待**：唤醒时只叫醒一个，避免惊群 |
| `wait_event_interruptible_locked`       | 条件检查在锁保护下              |

**条件必须是"可重新检查的状态"**（标志、计数），不能是一次性事件，因为被唤醒后宏会重新检查条件。

## 唤醒

| 宏                                   | 说明                    |
| ----------------------------------- | --------------------- |
| `wake_up(&wq)`                      | 唤醒所有非独占等待者 + 1 个独占等待者 |
| `wake_up_interruptible(&wq)`        | 只唤醒可中断睡眠者             |
| `wake_up_all` / `wake_up_nr(wq, n)` | 唤醒全部 / n 个            |
| `wake_up_interruptible_sync`        | 同步唤醒（提示唤醒者即将睡眠，减少迁移）  |

**先改状态后唤醒**（`has_data = 1;` 再 `wake_up`），顺序错会丢唤醒。

## 与 poll/select 配合

``` c
static __poll_t my_poll(struct file *f, poll_table *wait) {
    struct my_dev *d = f->private_data;
    poll_wait(f, &d->rq, wait);                  // 把调用者挂到队列（不睡眠），由 poll 框架睡眠
    return d->len ? (EPOLLIN | EPOLLRDNORM) : 0;
}
```

详见 [poll 与 select](0433_Driver_Char_poll.md)，阻塞与非阻塞见 [阻塞与非阻塞
IO](0810_Linux_Driver_BlockingIO.md)。

## 丢失唤醒的防范

``` mermaid
flowchart TD
    A["wait_event 展开 for 循环"] --> B["prepare_to_wait 加入队列 设置状态 INTERRUPTIBLE"]
    B --> C["再次检查条件"]
    C -->|成立| D["finish_wait 返回"]
    C -->|不成立| E["schedule 睡眠"]
    E --> F["被 wake_up 唤醒 回到 prepare_to_wait"]
    G["另一线程 先 设置条件 再 wake_up"] -.必须 在条件设置之后.-> E
```

图中：宏内部**先入队并设状态、再检查条件**，保证条件在入队后变真时不会错过唤醒；唤醒者必须**先让条件成立再唤醒**。

## 并发与锁

  - 条件检查不能睡眠；复杂条件在锁保护下判断（`wait_event_interruptible_locked`），或在唤醒者持锁时更新。
  - 唤醒函数可在**中断/自旋锁上下文**调用；`wait_event` 只能在进程上下文。
  - 多个等待者的**公平性**：非独占等待者都被叫醒（惊群），高并发场景用 `exclusive`。

## 调试

``` bash
cat /proc/<PID>/wchan ; cat /proc/<PID>/stack              # 卡在 wait_event 的哪个函数
echo w | sudo tee /proc/sysrq-trigger                       # D 状态栈，见 [Magic SysRq](0686_Linux_Debug_SysRq.md)
sudo bpftool ... ; sudo trace-cmd record -e sched:sched_wakeup -e sched:sched_switch
```

`INFO: task xxx blocked for more than 120 seconds`（栈含 `wait_event`）→
唤醒者没有执行，见 [watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md)。

## Reference

  - [内核文档 waitqueue](https://docs.kernel.org/driver-api/basics.html)
  - 《Linux Device Drivers》第 6 章 "Sleeping"
