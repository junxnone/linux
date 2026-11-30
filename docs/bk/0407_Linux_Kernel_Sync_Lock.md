-----

| Title     | Linux Kernel Sync Lock                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:41:09Z`                               |
| Updated @ | `2026-11-30T02:41:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/407) |

-----

# 自旋锁与互斥锁

多个 CPU/线程同时访问共享数据会产生**竞态条件**，需要**锁**来保护**临界区**。内核里最常用的两种锁是
**自旋锁（spinlock）**和**互斥锁（mutex）**：前者"忙等"，后者"睡眠等"。选哪个，取决于**临界区多长**以及**当前能不能睡眠**。用户态的对应机制见
[线程与 futex](0369_Linux_Kernel_Futex.md)，无锁方案见
[RCU](0408_Linux_Kernel_Sync_RCU.md)、[原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)。

## 核心区别

| 对比            | 自旋锁 `spinlock_t`            | 互斥锁 `struct mutex`          |
| ------------- | --------------------------- | --------------------------- |
| 拿不到锁时         | **忙等（自旋）**：在 CPU 上循环检查直到成功  | **睡眠**：让出 CPU，被唤醒后重新竞争      |
| 持锁期间能否睡眠      | **绝对不能**（会死锁或 BUG）          | 可以                          |
| 能否用于中断/软中断上下文 | **可以**（配合 `_irqsave`）       | **不可以**（中断上下文不能睡眠）          |
| 持有时抢占         | **禁止抢占**（非 RT 内核）           | 允许被抢占                       |
| 适合的临界区        | **极短**（几十到几百纳秒级：改几个字段、链表操作） | 较长，或可能阻塞（拷贝用户内存、分配内存、I/O）   |
| 开销            | 无竞争极低；竞争时空耗 CPU             | 无竞争低（原子操作）；竞争时睡眠/唤醒有上下文切换代价 |

``` mermaid
flowchart TD
    A["需要保护共享数据"] --> B{"代码在中断 软中断 原子上下文?"}
    B -->|"是"| C["自旋锁 spin_lock_irqsave"]
    B -->|"否 进程上下文"| D{"临界区内可能睡眠 或 较长?"}
    D -->|"是"| E["互斥锁 mutex_lock"]
    D -->|"否 极短"| F["自旋锁 或 互斥锁 均可 常用 spin_lock"]
```

图中：

  - 在**不能睡眠**的上下文（硬中断、软中断、持有其他自旋锁时）只能用自旋锁；在进程上下文且临界区内可能阻塞（`kmalloc(GFP_KERNEL)`、`copy_from_user`、等待
    I/O）必须用互斥锁。
  - 两者都满足条件时，**临界区极短**用自旋锁（避免睡眠唤醒开销），较长用互斥锁（避免其他 CPU 空耗）。

## 自旋锁

``` c
#include <linux/spinlock.h>
static DEFINE_SPINLOCK(my_lock);                 // 或 spinlock_t l; spin_lock_init(&l);

spin_lock(&my_lock);                              // 加锁：禁止抢占，忙等直到获得
/* 临界区：极短，不能睡眠，不能调用可能睡眠的函数 */
spin_unlock(&my_lock);
```

### 与中断配合

如果数据**也会被中断处理函数访问**，进程上下文持锁时若被中断打断，中断处理函数再尝试获取同一把锁就会**死锁**（自己等自己）。因此要**先关本地中断**：

``` c
unsigned long flags;
spin_lock_irqsave(&my_lock, flags);               // 保存中断状态、关本地中断、加锁
...
spin_unlock_irqrestore(&my_lock, flags);

spin_lock_bh(&my_lock);                           // 关下半部（软中断），用于与软中断共享数据，见 硬中断与软中断
spin_unlock_bh(&my_lock);
spin_lock_irq(&my_lock);                          // 关中断（不保存状态，仅用于确知中断已开的场合）
```

| 变体                                    | 用于                                                                         |
| ------------------------------------- | -------------------------------------------------------------------------- |
| `spin_lock`                           | 数据只在进程上下文使用                                                                |
| `spin_lock_bh`                        | 与**软中断/tasklet**共享，见 [tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md) |
| `spin_lock_irq` / `spin_lock_irqsave` | 与**硬中断**共享（`irqsave` 更安全，嵌套时必用）                                            |

### 实现简述

x86 的自旋锁是 **队列自旋锁（qspinlock）**：用一个 32 位字，无竞争时一条原子指令；竞争时各 CPU
在**自己的本地变量**上自旋（排队，MCS 锁思想），避免所有 CPU
争抢同一缓存行（缓存乒乓），保证\*\*公平（FIFO）\*\*与多核扩展性，见
[CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)。

## 互斥锁

``` c
#include <linux/mutex.h>
static DEFINE_MUTEX(my_mutex);                    // 或 struct mutex m; mutex_init(&m);

mutex_lock(&my_mutex);                            // 可能睡眠（TASK_UNINTERRUPTIBLE）
/* 临界区：可以睡眠，可调用 kmalloc(GFP_KERNEL)、copy_from_user 等 */
mutex_unlock(&my_mutex);

mutex_lock_interruptible(&my_mutex);              // 可被信号打断，返回 -EINTR（驱动 ioctl/read 常用，让 Ctrl+C 有效）
mutex_trylock(&my_mutex);                         // 不睡眠，立即返回是否获得
```

规则：

  - **谁加锁谁解锁**（同一任务），不能在中断上下文使用；不能递归加锁（会死锁）。
  - 获取失败时会先**乐观自旋**（持有者正在其他 CPU 上运行时，短暂自旋等它释放，避免睡眠开销），再睡眠——这是现代 mutex
    的"自适应"实现，见 [线程与 futex](0369_Linux_Kernel_Futex.md) 中用户态的类似做法。
  - 持有者睡眠或被抢占时，等待者直接睡眠；唤醒按 FIFO 顺序。

## 其他常用同步原语

| 原语                          | 说明                                                                    |
| --------------------------- | --------------------------------------------------------------------- |
| `rwlock_t` / `rw_semaphore` | **读写锁**：多个读者并发、写者独占；读多写少时适用（`down_read`/`down_write`）；有写者饥饿等问题        |
| `seqlock_t`                 | **序列锁**：读者**不阻塞写者**，读完检查序号是否变化，变了就重读；适合**小数据、读极多写极少**（如 `jiffies`、时间） |
| `semaphore`                 | 计数信号量，可睡眠；多数场景被 mutex/completion 取代                                   |
| `completion`                | **等待某事件完成**（一个线程 `wait_for_completion`，另一个 `complete`），用于线程同步而非保护数据   |
| `atomic_t` / `refcount_t`   | 原子计数/引用计数，见 [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)             |
| RCU                         | 读侧**无锁**，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)                       |
| per-CPU 变量                  | 每个 CPU 一份，无需锁（访问时禁止抢占）                                                |
| `local_lock`                | PREEMPT\_RT 友好的 per-CPU 保护                                            |

## PREEMPT\_RT 下的变化

在 `PREEMPT_RT` 内核（见
[抢占模型](0374_Linux_Kernel_Sched_Preempt.md)），为了让内核可抢占，**`spinlock_t`
与 `rwlock_t` 被替换成可睡眠的 `rt_mutex`**（带优先级继承），所以持 `spinlock_t`
时也**可以被抢占**；真正不可睡眠的场景要用 **`raw_spinlock_t`**。这意味着 RT
内核里"持有 spinlock 时不能睡眠"的规则仍要遵守（代码要在两种内核都正确），但实际延迟更可控，见 [实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 锁的使用规范

1.  **加锁顺序一致**：多把锁时，所有路径都按**同一全局顺序**获取，避免 **ABBA 死锁**，见 [死锁与
    lockdep](0410_Linux_Kernel_Sync_Lockdep.md)。
2.  **临界区尽量小**：持锁时间越短竞争越少；耗时操作（I/O、拷贝）移出临界区。
3.  **不要在持有自旋锁时**调用可能睡眠的函数（`mutex_lock`、`kmalloc(GFP_KERNEL)`、`copy_*_user`、`msleep`）：触发
    `BUG: sleeping function called from invalid context` / `scheduling
    while atomic`。
4.  **中断共享数据用 `irqsave`**，否则可能自死锁。
5.  **文档化锁保护的数据**（注释写明"某锁保护哪些字段"），并使用 **lockdep** 自动检查。
6.  **避免锁内回调**未知代码，可能再加锁。

## 观察与调试

``` bash
# 内核锁竞争统计（需 CONFIG_LOCK_STAT）
cat /proc/lock_stat | head -50
echo 1 | sudo tee /proc/sys/kernel/lock_stat
# perf 看锁竞争
sudo perf lock record -a -- sleep 10 && sudo perf lock report      # 见 perf record 与 report
sudo bpftrace -e 'kprobe:mutex_lock { @[kstack(5)] = count(); }'    # 见 eBPF 与 bpftrace
# 用户态锁竞争用 strace -e futex / off-CPU，见 线程与 futex
dmesg -T | grep -iE 'lockdep|possible circular|soft lockup|hung_task'      # 见 dmesg 文章
```

自旋锁持有过久会导致其他 CPU 空转，触发 **soft lockup**（`BUG: soft lockup - CPU#N stuck
for 22s!`），日志会指出卡在哪个自旋锁，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。

## 常见问题

1.  **自旋锁里能 `printk` 吗**：可以（`printk` 设计为原子上下文安全），但大量输出会拉长持锁时间。
2.  **为什么不统一用 mutex**：mutex 不能用于中断/原子上下文，且睡眠唤醒对极短临界区代价过高。
3.  **`mutex` 被信号打断**：用 `mutex_lock_interruptible` 并检查返回值。
4.  **读写锁一定比互斥锁快吗**：不一定，读锁本身也要原子修改共享计数器（缓存乒乓）；读极多时用 RCU/seqlock。
5.  **单核（UP）内核里的自旋锁**：退化为"禁止抢占"（无需真自旋），语义规则不变。
6.  **用户态 pthread 自旋锁**：`pthread_spin_lock`，仅适用于临界区极短且线程数 ≤ 核数时，否则浪费
    CPU，通常用 `pthread_mutex`，见 [线程与 futex](0369_Linux_Kernel_Futex.md)。

## 相关文章

  - [RCU](0408_Linux_Kernel_Sync_RCU.md)
  - [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)
  - [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md)
  - [线程与 futex](0369_Linux_Kernel_Futex.md)
