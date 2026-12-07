-----

| Title     | Linux Kernel Seqlock                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:40Z`                               |
| Updated @ | `2026-12-07T03:54:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/762) |

-----

# seqlock

**seqlock（顺序锁）**
是**读多写少、读者不阻塞写者**的同步原语：写者修改数据前后各递增一个**序列号**；读者读取前后检查序列号，若变化或为奇数说明读到了不一致状态，就**重试**。读者**无锁、不写共享内存**，写者优先。内核用于
`jiffies`、系统时间（`xtime`）、`dcache` 重命名序列等。同步总览见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[RCU](0408_Linux_Kernel_Sync_RCU.md)。

## 原理

``` mermaid
flowchart TD
    W["写者 write_seqlock 序列号加 1 变奇数"] --> W2["修改数据"]
    W2 --> W3["write_sequnlock 序列号再加 1 变偶数"]
    R["读者 read_seqbegin 读序列号 若奇数 忙等"] --> R2["读数据"]
    R2 --> R3["read_seqretry 序列号变了吗"]
    R3 -->|变了 或 开始时为奇数| R
    R3 -->|未变| R4["读到一致快照 完成"]
```

图中：序列号**奇数表示写者正在写**；读者读完检查序列号，**与开始时不同就说明期间有写**，丢弃结果重读。读者从不阻塞写者，也不会让写者等待。

## API

``` c
#include <linux/seqlock.h>
static DEFINE_SEQLOCK(my_lock);          // 内部含自旋锁（写者之间互斥）+ 序列号
struct { u64 sec; u32 nsec; } t;

// 写
write_seqlock(&my_lock);
t.sec = new_sec; t.nsec = new_nsec;
write_sequnlock(&my_lock);

// 读
unsigned seq;
u64 sec; u32 nsec;
do {
    seq = read_seqbegin(&my_lock);
    sec = t.sec; nsec = t.nsec;
} while (read_seqretry(&my_lock, seq));
```

| API                                   | 说明                                                        |
| ------------------------------------- | --------------------------------------------------------- |
| `seqlock_t`                           | 序列号 + 自旋锁（写者互斥）                                           |
| `seqcount_t`                          | **只有序列号**，写者的互斥由调用者负责（更轻、可与其他锁配合，如 `seqcount_spinlock_t`） |
| `write_seqlock_irqsave`               | 中断上下文写者                                                   |
| `read_seqbegin_or_lock`               | 读者重试后转为**加锁读**，避免写者很频繁时读者饥饿                               |
| `raw_seqcount_*` / `seqcount_latch_t` | 用于 NMI 安全的读（时间戳 `sched_clock`）                            |

## 适用条件

| 条件                       | 说明                                                                                                   |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| 读远多于写                    | 写者多时读者反复重试                                                                                           |
| 数据**简单、可重复读取**           | 读者可能读到**不一致的中间值**，读完才验证，所以读期间**不能解引用被保护的指针**（写者可能已释放）→ 保护指针型数据用 [RCU](0408_Linux_Kernel_Sync_RCU.md) |
| 读临界区**无副作用**             | 重试要安全                                                                                                |
| 写者可以阻塞读者的一致性但**不能被读者阻塞** | 写者延迟必须有保证（例如时间更新）                                                                                    |

## 对比

| 机制                    | 读者开销                 | 写者与读者          | 适合                                              |
| --------------------- | -------------------- | -------------- | ----------------------------------------------- |
| `spinlock` / `rwlock` | 读者要写锁变量（缓存行颠簸），可阻塞写者 | 互斥/读写互斥        | 临界区复杂                                           |
| **seqlock**           | 读者**不写共享数据**，只读序列号   | 写者不等读者，读者可能重试  | 小而频繁读的数据（时间、统计）                                 |
| **RCU**               | 读者几乎零开销、不重试          | 写者复制更新，延迟回收旧版本 | 指针型数据结构（链表、路由表）                                 |
| `percpu` 计数           | 读需汇总                 | 写本地无冲突         | 计数器，见 [per-CPU 变量](0763_Linux_Kernel_PerCPU.md) |

## 经典例子：`gettimeofday`

内核 `timekeeper` 用 seqcount 保护时间结构；**vDSO**（用户态
`clock_gettime`）用同样的序列号协议**无系统调用读取内核时间**，见
[vDSO](0365_Linux_Kernel_vDSO.md)：

``` c
do {
    seq = vdso_read_begin(vd);
    ns = vd->basetime + ((rdtsc() - vd->cycle_last) * vd->mult >> vd->shift);
} while (vdso_read_retry(vd, seq));
```

时钟源见 [clocksource 与 clockevent](0725_Linux_Kernel_Clocksource.md)。

## 内存屏障

读写之间需要正确的内存序：`write_seqlock` 后加 `smp_wmb()`，读者在 `read_seqbegin` 后有
`smp_rmb()`，以保证"先看到序列号变化再看到数据"。实现已内置，但**自己用 `seqcount` 访问数据时数据读取要用
`READ_ONCE`/`data_race`** 标注，见 [内核内存模型 LKMM](0764_Linux_Kernel_LKMM.md)。

## 调试

`CONFIG_DEBUG_LOCK_ALLOC`、lockdep 对 seqcount（`seqcount_LOCKNAME_t`）有校验；见
[死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md)。

## Reference

  - [内核文档 seqlock](https://docs.kernel.org/locking/seqlock.html)
