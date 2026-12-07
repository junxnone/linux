-----

| Title     | Linux Kernel Completion                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:56:01Z`                               |
| Updated @ | `2026-12-07T03:50:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/765) |

-----

# completion 与 wait queue

内核里一个线程常需要**等待某个事件发生**（IO 完成、中断到达、另一个线程初始化完毕）。内核提供 **等待队列（wait queue）**
作为通用睡眠/唤醒机制，**completion** 是建立在它之上、专为"**一次性事件完成**"设计的轻量接口。任务状态见
[进程状态机](0714_Linux_Kernel_TaskState.md)。

## wait queue

``` c
#include <linux/wait.h>
static DECLARE_WAIT_QUEUE_HEAD(wq);
static int ready;

// 等待者（睡眠，条件满足才返回）
wait_event_interruptible(wq, ready);             // 可被信号唤醒，返回 -ERESTARTSYS
wait_event_timeout(wq, ready, HZ);               // 最多等 1 秒
wait_event_killable(wq, ready);                  // 只被致命信号打断

// 唤醒者
ready = 1;
wake_up_interruptible(&wq);                      // 唤醒等待该队列的任务
wake_up_all(&wq) / wake_up(&wq)
```

`wait_event` 宏的内部要点（避免**丢失唤醒**）：

``` mermaid
flowchart TD
    A["wait_event cond"] --> B["先检查条件 成立直接返回"]
    B --> C["prepare_to_wait 加入队列 并 设置任务状态为 INTERRUPTIBLE"]
    C --> D["再检查条件 防止 在加入前已被唤醒"]
    D -->|仍不成立| E["schedule 让出 CPU"]
    E --> F["被唤醒 回到循环 重新检查条件"]
    D -->|成立| G["finish_wait 恢复 RUNNING 返回"]
```

图中：**先设置状态再检查条件**，才不会漏掉在两者之间到来的唤醒；`wake_up` 把任务状态改回 `TASK_RUNNING`
并加入运行队列，被唤醒后**必须重新检查条件**（虚假唤醒、惊群）。

| 概念                  | 说明                                                                |
| ------------------- | ----------------------------------------------------------------- |
| `wait_queue_head_t` | 队列头（含自旋锁与链表）                                                      |
| `wait_queue_entry`  | 每个等待者一项，带唤醒回调（`func`），`poll/epoll` 就是借此挂接                         |
| **独占等待**（exclusive） | `prepare_to_wait_exclusive`：唤醒时**只叫醒一个**，避免惊群（如 `accept`）         |
| `poll_wait()`       | 驱动 `poll` 实现中把调用者挂到队列，见 [poll 与 select](0433_Driver_Char_poll.md) |

## completion

``` c
#include <linux/completion.h>
DECLARE_COMPLETION(done);               // 或 init_completion(&c)

// 等待
wait_for_completion(&done);                       // 不可中断
wait_for_completion_interruptible(&done);
wait_for_completion_timeout(&done, msecs_to_jiffies(500));  // 返回剩余 jiffies，0 表示超时
// 完成
complete(&done);                                  // 唤醒一个等待者
complete_all(&done);                              // 唤醒所有，之后后续等待立刻返回
reinit_completion(&done);                         // 复用前重置
```

典型：线程 A 启动工作线程并等待其初始化完毕；DMA 完成中断里 `complete()`；`kthread_stop`、模块卸载等。

| 项目    | wait queue          | completion                            |
| ----- | ------------------- | ------------------------------------- |
| 抽象    | 任意条件                | **单个事件已发生**（计数 done）                  |
| 使用复杂度 | 需维护条件变量             | 简单：`wait_for_completion` / `complete` |
| 顺序保证  | 自己负责                | 内部保证 `complete` 前的写在 `wait` 返回后可见     |
| 典型    | 驱动 read/poll、缓冲区空/满 | 初始化同步、IO 完成通知、线程汇合                    |

## 与信号量/mutex 区别

  - completion/waitqueue 表达"**等待事件**"，不是保护临界区；mutex/semaphore 用于互斥，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。
  - completion 可以**在持有 completion 的情况下被释放**（对象生命周期管理常用
    `wait_for_completion` 等待引用归零），而 mutex 不允许持锁释放自身。

## 使用示例：字符设备阻塞读

``` c
static ssize_t my_read(struct file *f, char __user *buf, size_t n, loff_t *off) {
    if (wait_event_interruptible(dev->wq, dev->has_data))    // 阻塞直到有数据
        return -ERESTARTSYS;
    /* copy_to_user ... */
    dev->has_data = 0;
    return n;
}
static irqreturn_t my_isr(int irq, void *id) { dev->has_data = 1; wake_up_interruptible(&dev->wq); return IRQ_HANDLED; }
```

阻塞/非阻塞选项见 [阻塞与非阻塞 IO](0810_Linux_Driver_BlockingIO.md)，等待队列见
[等待队列](0806_Linux_Driver_WaitQueue.md)。

## 调试

``` bash
echo w | sudo tee /proc/sysrq-trigger ; dmesg | tail -50     # D 状态任务栈（卡在 wait_for_completion）
cat /proc/<PID>/stack ; cat /proc/<PID>/wchan
```

`INFO: task xxx blocked for more than 120 seconds` + 栈里
`wait_for_completion` → 对应的 `complete()` 没被调用（硬件无响应/逻辑漏洞），见 [watchdog
与软死锁检测](0727_Linux_Kernel_Watchdog.md)、[死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。

## Reference

  - [内核文档 completion](https://docs.kernel.org/scheduler/completion.html)
  - 《Linux Device Drivers》第 6 章
