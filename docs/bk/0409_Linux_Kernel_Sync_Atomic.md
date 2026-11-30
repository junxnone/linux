-----

| Title     | Linux Kernel Sync Atomic                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:41:20Z`                               |
| Updated @ | `2026-11-30T02:41:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/409) |

-----

# 原子操作与内存屏障

多核并发程序里，即使不加锁，也有两个微妙的问题：**操作不是原子的**（`counter++`
是读-改-写三步，会被其他核交错）和**内存访问会被重排序**（编译器与
CPU 都可能改变读写的实际顺序，其他核看到的顺序与代码顺序不同）。**原子操作**解决前者，**内存屏障（memory
barrier）与内存序**解决后者。这是无锁编程、锁的实现、[RCU](0408_Linux_Kernel_Sync_RCU.md)
的基础。锁见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 问题一：非原子的读-改-写

``` c
counter++;      // 编译成：load counter → add 1 → store counter
```

两个线程同时执行，可能都读到 5，各自加 1，各自写回 6——**丢失一次更新**。解决：用 **CPU 提供的原子指令**（x86 的
`lock xadd`、`lock cmpxchg`；ARM 的 `ldxr/stxr` 或 LSE 的
`ldadd`），保证"读-改-写"整体不可分割。

### 内核的原子类型与操作

``` c
#include <linux/atomic.h>
atomic_t cnt = ATOMIC_INIT(0);
atomic_inc(&cnt);                       // 原子加 1
atomic_dec_and_test(&cnt);              // 减 1 并返回是否为 0（引用计数释放对象的惯用法）
atomic_add_return(5, &cnt);             // 加 5 并返回新值
atomic_cmpxchg(&cnt, old, new);         // 比较并交换 CAS：若当前值 == old 则设为 new，返回原值
atomic_read(&cnt); atomic_set(&cnt, 0);
atomic64_t, atomic_long_t               // 64 位 / long 版本
set_bit(nr, addr); clear_bit(); test_and_set_bit()     // 位操作（原子）
refcount_t r;  refcount_inc(&r); refcount_dec_and_test(&r);    // 带溢出/下溢保护的引用计数（推荐代替 atomic_t 做引用计数）
```

用户态（C11）：`<stdatomic.h>`（`atomic_fetch_add`、`atomic_compare_exchange_strong`、`atomic_load_explicit(...,
memory_order_acquire)`）；GCC `__atomic_*` 内建；C++ `std::atomic`。

### CAS（比较并交换）与无锁算法

CAS 是无锁数据结构的基石：

``` c
do {
    old = READ_ONCE(head);
    node->next = old;
} while (cmpxchg(&head, old, node) != old);        // 无锁栈 push：失败（别人先改了 head）则重试
```

注意 **ABA 问题**：值从 A 变 B 又变回 A，CAS 误以为没变；用带版本号的指针（tagged pointer）或 hazard
pointer/RCU 避免。

## 问题二：重排序与可见性

编译器和 CPU 为提速会**重排序**内存访问，**单线程看不出差别**，多线程下却能被其他核观察到：

``` c
// 线程 A                 // 线程 B
data = 42;                 while (!flag) ;
flag = 1;                  use(data);        // 可能读到旧的 data！
```

即使 A 先写 `data` 后写 `flag`，B 看到 `flag == 1` 时，`data` 的写入**可能还没对 B 可见**（CPU
的写缓冲、乱序执行；编译器也可能交换两条独立的存储）。

### 内存模型的强弱

| 架构                   | 重排序                                    | 说明                          |
| -------------------- | -------------------------------------- | --------------------------- |
| x86（TSO）             | 较强：只允许 **store → load** 重排（"写后读"，因写缓冲） | 许多并发 bug 在 x86 上侥幸正确        |
| ARM / POWER / RISC-V | **弱序**：读读、读写、写写、写读均可能重排                | 同一代码在 ARM 上才暴露 bug，必须正确使用屏障 |

## 内存屏障

屏障限制其前后的内存访问不能越过它重排序：

| 内核屏障                                | 作用                                                               |
| ----------------------------------- | ---------------------------------------------------------------- |
| `barrier()`                         | **编译器屏障**：阻止编译器跨越它重排，不影响 CPU                                     |
| `smp_mb()`                          | **全屏障**：此前的读写在此后的读写之前完成（x86 `mfence`/`lock` 指令）                  |
| `smp_rmb()`                         | 读屏障：此前的读在此后的读之前                                                  |
| `smp_wmb()`                         | 写屏障：此前的写在此后的写之前                                                  |
| `smp_load_acquire(p)`               | **获取**读：此后的读写不会重排到它**之前**                                        |
| `smp_store_release(p, v)`           | **释放**写：此前的读写不会重排到它**之后**                                        |
| `READ_ONCE(x)` / `WRITE_ONCE(x, v)` | 强制**一次、完整**的访问，防止编译器拆分、合并、重复读取（对并发访问的普通变量必用）                     |
| `mb()` `rmb()` `wmb()`              | 针对 I/O/设备（MMIO）的屏障（含 UP 内核），见 [DMA](0442_Driver_Hardware_DMA.md) |

### acquire/release：最常用的配对

``` c
// 生产者                          // 消费者
data = 42;                          if (smp_load_acquire(&flag)) {
smp_store_release(&flag, 1);            use(data);        // 保证看到 data == 42
                                     }
```

**release** 写保证"之前的所有写"在它**之前**对其他核可见；**acquire**
读保证"之后的所有读写"在它**之后**才发生。二者配对构成一个**同步点**，是锁的获取/释放、发布指针（`rcu_assign_pointer`
即 release、`rcu_dereference` 带依赖序）的语义，比全屏障更便宜。

``` mermaid
flowchart LR
    A["线程 A：写数据 data"] --> B["store-release flag=1"]
    B -.->|"同步（happens-before）"| C["线程 B：load-acquire flag 读到 1"]
    C --> D["线程 B：读数据 data 保证看到 A 写入的值"]
```

图中：

  - release/acquire 对在两个线程间建立 **happens-before** 关系：A 在 release 之前的所有写，对
    B 在 acquire 之后的读**可见**。
  - 这比"在每个共享访问前后加全屏障"高效得多，所以现代并发库（锁、队列、RCU）都基于它。

## C11/C++11 内存序

`<stdatomic.h>` 的 `memory_order`：

| 内存序                                            | 含义                            |
| ---------------------------------------------- | ----------------------------- |
| `memory_order_relaxed`                         | 只保证原子性，**不保证顺序**（计数器、统计）      |
| `memory_order_acquire` / `release` / `acq_rel` | 如上，配对同步                       |
| `memory_order_seq_cst`（默认）                     | 最强：所有线程看到**同一个全局顺序**（最慢也最易推理） |
| `memory_order_consume`                         | 依赖序（实际被当作 acquire 实现）         |

经验：不确定就用默认 `seq_cst`；性能关键处再换成 acquire/release；纯计数用 `relaxed`。

## 锁已包含屏障

获取锁隐含 **acquire**、释放锁隐含
**release**：持锁期间的访问不会泄漏到临界区外，也保证后续持锁者能看到前者的修改。所以**正确使用锁就不需要显式屏障**；只有写无锁代码或与硬件交互时才需要，见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 与硬件设备交互

访问设备寄存器（MMIO）、DMA 缓冲区时，普通屏障不够，要用 I/O 访问器和屏障：

``` c
writel(val, regs + CTRL);       // 带必要屏障的 MMIO 写（writel 保证之前的普通写已完成）
writel_relaxed(val, addr);       // 无屏障版本（需要时配 wmb）
val = readl(regs + STATUS);
dma_wmb(); dma_rmb();            // DMA 描述符与数据的顺序：先写完缓冲，再写描述符"拥有位"，再通知设备
```

驱动常见错误：描述符的"所有权位"在数据写完前就对设备可见，见
[DMA](0442_Driver_Hardware_DMA.md)、[中断处理](0441_Driver_Hardware_IRQ.md)。

## 查找并发 bug 的工具

| 工具                                      | 作用                                                              |
| --------------------------------------- | --------------------------------------------------------------- |
| **KCSAN**（Kernel Concurrency Sanitizer） | 内核数据竞争检测器，报告缺少 `READ_ONCE/WRITE_ONCE`/锁的并发访问                    |
| **lockdep**                             | 检测锁顺序/中断安全使用，见 [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md) |
| ThreadSanitizer（`-fsanitize=thread`）    | 用户态数据竞争检测                                                       |
| Helgrind                                | valgrind 的线程检测，见 [valgrind](0319_Tools_valgrind.md)             |
| `herd7` / LKMM                          | 内核内存模型（Linux-Kernel Memory Model）形式化工具                          |

## 常见问题

1.  **`volatile` 能保证线程安全吗**：不能。它只阻止编译器优化某些访问，**不保证原子性与 CPU 顺序**；用户态应使用
    `atomic`，内核用 `READ_ONCE/WRITE_ONCE` 或原子类型。
2.  **x86 上测试正确，ARM 上出错**：x86 内存序较强，掩盖了缺失的屏障；在弱序架构上验证。
3.  **什么时候需要手写屏障**：实现自己的无锁结构、与设备交互、写同步原语；普通业务用锁即可。
4.  **引用计数用 `atomic_t` 还是 `refcount_t`**：用 `refcount_t`（检测溢出/下溢，防
    use-after-free 利用）。
5.  **无锁一定比锁快吗**：不一定；高竞争下 CAS 重试与缓存乒乓也很慢，需测量，见 [CPU 缓存与 perf
    计数器](0315_Linux_Perf_CPUCache.md)。
6.  **伪共享**：多个原子变量在同一缓存行，互相拖慢；对齐/填充，见同一文章。

## 相关文章

  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
  - [RCU](0408_Linux_Kernel_Sync_RCU.md)
  - [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md)
  - [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)
