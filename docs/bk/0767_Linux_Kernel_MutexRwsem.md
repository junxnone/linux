-----

| Title     | Linux Kernel MutexRwsem                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:56:15Z`                               |
| Updated @ | `2026-12-06T03:56:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/767) |

-----

# mutex 与 rwsem 实现

**mutex** 与 **rwsem（读写信号量）** 是内核中**可睡眠**的锁，用于临界区较长、可能阻塞的场景。区别于
[自旋锁](0407_Linux_Kernel_Sync_Lock.md)（忙等、不可睡眠）。理解其实现有助于分析锁竞争、`mmap_lock`、`i_rwsem`
瓶颈。

## 对比

| 项目    | spinlock     | **mutex**    | **rwsem**                           |
| ----- | ------------ | ------------ | ----------------------------------- |
| 等待方式  | 自旋           | **先自旋后睡眠**   | 先自旋后睡眠                              |
| 可睡眠   | 否            | 是            | 是                                   |
| 中断上下文 | 可（`irqsave`） | **不可**       | 不可                                  |
| 同时持有者 | 1            | 1（且必须同一任务解锁） | 多读者 **或** 1 写者                      |
| 典型用途  | 短临界区、中断      | 通用阻塞互斥       | 读多写少：`mmap_lock`、`i_rwsem`、`cgroup` |

## mutex 实现要点

``` c
struct mutex { atomic_long_t owner; raw_spinlock_t wait_lock; struct list_head wait_list; ... };
```

`owner` 字段同时保存**持有者 task 指针**和标志位（`MUTEX_FLAG_WAITERS` 等）。

``` mermaid
flowchart TD
    A["mutex_lock"] --> B["快速路径 cmpxchg owner 从 0 到 current 成功即得锁"]
    B -->|失败| C["中速路径 乐观自旋 osq_lock 若持有者正在运行则 自旋等待 不睡眠"]
    C -->|持有者睡眠 或 超时 或 需要调度| D["慢速路径 加入 wait_list 设置 WAITERS 标志 schedule 睡眠"]
    E["mutex_unlock"] --> F["快速 cmpxchg owner 到 0 若无等待者"]
    F -->|有等待者| G["唤醒 wait_list 队首 handoff"]
```

图中：三层路径——**无竞争时一次原子操作**；有竞争且持有者在另一 CPU
运行时**乐观自旋**（避免睡眠唤醒的开销，因为持有者很快会释放）；否则**睡眠**。**乐观自旋（optimistic
spinning）** 与 **MCS 锁（OSQ）** 避免多个自旋者在同一缓存行争抢。

## 使用规则

``` c
DEFINE_MUTEX(my_lock);
mutex_lock(&my_lock);
/* 临界区，可睡眠（如 kmalloc GFP_KERNEL、copy_from_user） */
mutex_unlock(&my_lock);
mutex_lock_interruptible(&my_lock);       // 可被信号打断，返回 -EINTR
mutex_trylock(&my_lock);
```

| 规则                 | 说明                          |
| ------------------ | --------------------------- |
| 只能在进程上下文使用         | 中断/软中断不可                    |
| 必须由**加锁者解锁**       | 不允许跨任务                      |
| 不可递归               | 重复 lock 死锁                  |
| 持锁不可退出             | 内核任务退出前必须释放                 |
| 不能在持有 spinlock 时使用 | 会睡眠                         |
| 初始化                | `DEFINE_MUTEX`/`mutex_init` |

## rwsem

``` c
struct rw_semaphore { atomic_long_t count; atomic_long_t owner; struct optimistic_spin_queue osq; raw_spinlock_t wait_lock; struct list_head wait_list; };
```

`count` 编码：低位为**读者计数**，高位为**写者标志/等待者标志**。

``` c
DECLARE_RWSEM(sem);
down_read(&sem);   /* 读 */   up_read(&sem);
down_write(&sem);  /* 写 */   up_write(&sem);
down_read_trylock / down_write_trylock / downgrade_write(&sem);   // 写锁降级为读锁
```

| 特性                | 说明                                                         |
| ----------------- | ---------------------------------------------------------- |
| 多读者并发             | 读者之间不互斥                                                    |
| 写者独占              | 等所有读者退出；后到的读者在有写者等待时**排队**，防止写者饥饿                          |
| **读者自旋**          | 写者在运行时读者可乐观自旋；v5.x 起读者持有者信息有限                              |
| `downgrade_write` | 写者完成修改后降为读锁，不放开（无空隙）                                       |
| 内存序               | acquire/release，见 [内核内存模型 LKMM](0764_Linux_Kernel_LKMM.md) |

## 典型热点：mmap\_lock

`mm->mmap_lock`（rwsem）保护进程地址空间：缺页读锁、`mmap/munmap` 写锁。**多线程大量缺页 + 偶尔
`mmap`** 会被写者阻塞，导致整体卡顿；5.x 起有 per-VMA 锁（`CONFIG_PER_VMA_LOCK`）缓解。排查：

``` bash
sudo bpftrace -e 'kprobe:down_write { @[comm, kstack(3)] = count(); }'
sudo perf lock record -a -- sleep 5 ; sudo perf lock report        # 锁竞争统计
sudo cat /proc/lock_stat                                            # 需 CONFIG_LOCK_STAT
echo 1 | sudo tee /proc/sys/kernel/lock_stat
```

## 调试与验证

| 工具                                  | 作用                                                                        |
| ----------------------------------- | ------------------------------------------------------------------------- |
| **lockdep**（`CONFIG_PROVE_LOCKING`） | 检测锁顺序**潜在死锁**、递归、上下文错误，见 [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md) |
| `CONFIG_DEBUG_MUTEXES`              | mutex 误用检测                                                                |
| hung task                           | 任务在 D 状态等待锁，见 [watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md)            |
| `perf lock`、`lock_stat`             | 竞争统计（等待次数、时间）                                                             |
| `echo w > sysrq-trigger`            | 看谁卡在 `mutex_lock`/`down_read`                                             |

D 状态栈里出现 `__mutex_lock_slowpath`、`rwsem_down_read_slowpath`
就是**锁竞争**的直接证据，见 [进程状态 D 与
Z](0560_Tools_Process_State.md)。

## 选择指南

| 场景             | 选择                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------- |
| 极短临界区、中断可能进入   | spinlock                                                                                 |
| 可能睡眠、较长        | **mutex**                                                                                |
| 读极多写极少         | rwsem（或更好用 [RCU](0408_Linux_Kernel_Sync_RCU.md)、[seqlock](0762_Linux_Kernel_Seqlock.md)） |
| 等待事件           | [completion 与 wait queue](0765_Linux_Kernel_Completion.md)                               |
| PREEMPT\_RT 内核 | spinlock 被转换为 rt\_mutex，见 PREEMPT\_RT                                                    |

## Reference

  - [内核文档
    mutex-design](https://docs.kernel.org/locking/mutex-design.html)
  - [内核文档 locking](https://docs.kernel.org/locking/index.html)
