-----

| Title     | Linux Kernel LockFree                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:56:09Z`                               |
| Updated @ | `2026-12-06T03:56:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/766) |

-----

# 无锁队列

**无锁（lock-free）队列**用\*\*原子操作（CAS）\*\*代替互斥锁，避免锁竞争、优先级反转、持锁线程被抢占导致整体停滞。内核里有多种实现（`kfifo`、`llist`、`ptr_ring`、BPF
ring buffer、io\_uring 环），用户态有 Michael-Scott
队列、`moodycamel::ConcurrentQueue`、`Disruptor`。理论基础见 [内核内存模型
LKMM](0764_Linux_Kernel_LKMM.md)。

## 进度保证

| 级别               | 含义                        |
| ---------------- | ------------------------- |
| **wait-free**    | 每个线程**有限步**完成，最强          |
| **lock-free**    | 系统整体**总有线程**取得进展，单个线程可能饥饿 |
| obstruction-free | 无竞争时单线程有限步                |
| 阻塞（锁）            | 持锁线程停滞则他人停滞               |

## 单生产者单消费者（SPSC）环形队列

最简单也最快：生产者只改 `head`，消费者只改 `tail`，**不需要 CAS**，只需正确的内存序。

``` c
struct spsc { char *buf; size_t mask; _Atomic size_t head ____cacheline_aligned; _Atomic size_t tail ____cacheline_aligned; };
bool push(struct spsc *q, char v) {
    size_t h = atomic_load_explicit(&q->head, memory_order_relaxed);
    size_t t = atomic_load_explicit(&q->tail, memory_order_acquire);
    if (((h + 1) & q->mask) == (t & q->mask)) return false;        // 满
    q->buf[h & q->mask] = v;
    atomic_store_explicit(&q->head, h + 1, memory_order_release);  // 发布
    return true;
}
bool pop(struct spsc *q, char *v) {
    size_t t = atomic_load_explicit(&q->tail, memory_order_relaxed);
    size_t h = atomic_load_explicit(&q->head, memory_order_acquire);
    if (t == h) return false;                                       // 空
    *v = q->buf[t & q->mask];
    atomic_store_explicit(&q->tail, t + 1, memory_order_release);
    return true;
}
```

`head`/`tail` 放在**不同缓存行**避免伪共享，见 [perf c2c
伪共享](0676_Linux_Perf_perfc2c.md)。内核 `kfifo`、io\_uring 的
SQ/CQ、`virtio` vring、BPF ringbuf 都是这类结构，见
[io\_uring](0402_Linux_Kernel_Network_iouring.md)。

## 多生产者：CAS 链表（Treiber 栈 / llist）

``` c
// 内核 llist：多生产者无锁入栈，单消费者批量取走
#include <linux/llist.h>
static LLIST_HEAD(list);
llist_add(&node->llnode, &list);                    // 生产者（内部 cmpxchg）
struct llist_node *first = llist_del_all(&list);     // 消费者一次取走全部（xchg NULL）
struct llist_node *rev = llist_reverse_order(first); // 恢复 FIFO 顺序
```

核心 CAS 循环：

``` c
do { new->next = old = head; } while (!atomic_compare_exchange_weak(&head, &old, new));
```

## ABA 问题

``` mermaid
flowchart LR
    A["线程1 读到 head=A 准备 CAS A 到 B"] --> B["被抢占"]
    B --> C["线程2 弹出 A 弹出 B 再压入 A 内容已变"]
    C --> D["线程1 CAS 成功 head 仍是 A 但 A.next 已失效 结构损坏"]
```

图中：CAS 只比较**值是否相同**，无法发现值被改过又改回。对策：**带版本号的指针**（双宽 CAS）、**危险指针（hazard
pointer）**、**RCU/epoch 回收**、避免立即复用节点，见
[RCU](0408_Linux_Kernel_Sync_RCU.md)。

## 内存回收

无锁结构的难点是**何时释放节点**（别的线程可能还在读）：

| 方案                      | 说明                      |
| ----------------------- | ----------------------- |
| RCU / 宽限期               | 内核首选                    |
| hazard pointers         | 读者声明正在使用的指针             |
| epoch-based reclamation | 按代回收（`crossbeam-epoch`） |
| 引用计数                    | 开销较大                    |
| 不回收（对象池复用）              | 要处理 ABA                 |

## 性能与取舍

| 项目   | 说明                                                                                           |
| ---- | -------------------------------------------------------------------------------------------- |
| 优点   | 无死锁/优先级反转、在中断/NMI 上下文可用、竞争低时吞吐高                                                              |
| 缺点   | **实现和验证极难**；竞争严重时 CAS 重试浪费；内存序易错；不一定比好锁快                                                     |
| 缓存影响 | 多个 CPU 反复 CAS 同一缓存行，**弹跳**严重 → 分片、per-CPU 队列、批量化，见 [per-CPU 变量](0763_Linux_Kernel_PerCPU.md) |
| 建议   | 先用成熟库/内核 API（`kfifo`、`llist`、`ptr_ring`、`xarray`），再考虑自研                                      |

## 选择

| 场景         | 方案                                                  |
| ---------- | --------------------------------------------------- |
| 一个线程写一个线程读 | **SPSC 环形缓冲**（最快最简单）                                |
| 多写一读       | `llist`、MPSC 队列（Vyukov）                             |
| 多写多读       | MPMC（Michael-Scott、bounded MPMC 数组队列）或锁 + 批处理       |
| 内核↔用户态高速通道 | io\_uring、BPF ringbuf、perf ring buffer              |
| 跨进程        | 共享内存 + SPSC，见 [共享内存性能对比](0761_Linux_IPC_ShmPerf.md) |

## 验证

  - 内核：`KCSAN`、lockdep、litmus tests（[LKMM](0764_Linux_Kernel_LKMM.md)）。
  - 用户态：ThreadSanitizer（`-fsanitize=thread`，见 [Valgrind 与 sanitizer
    入门](0552_Tools_Dev_Sanitizer.md)）、`CDSChecker`、压力测试 + 随机延迟注入。

## Reference

  - 《The Art of Multiprocessor Programming》
  - [Dmitry Vyukov 的无锁队列](https://www.1024cores.net/)
