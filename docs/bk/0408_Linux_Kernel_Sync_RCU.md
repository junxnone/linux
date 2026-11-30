-----

| Title     | Linux Kernel Sync RCU                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:41:14Z`                               |
| Updated @ | `2026-11-30T02:41:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/408) |

-----

# RCU

**RCU**（Read-Copy-Update，读-复制-更新）是 Linux
内核中一种**读侧几乎零开销、无锁**的同步机制，适用于**读极多、写极少**的数据结构（路由表、进程链表、文件系统的
dentry 缓存、网络设备列表、设备树、`task_struct` 遍历）。读者**不加锁、不原子操作、不阻塞**；写者通过"**复制 →
修改副本 → 原子替换指针 → 等待旧读者全部离开 → 释放旧数据**"来更新。其他同步机制见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 核心思想

``` mermaid
flowchart TD
    A["旧数据 A 被许多读者同时读取"] --> B["写者：复制 A 得到 A'"]
    B --> C["写者：修改 A'"]
    C --> D["写者：原子地把指针从 A 切换到 A'  新读者看到 A'"]
    D --> E["等待宽限期 grace period：直到所有在切换之前开始读取 A 的读者都退出读侧临界区"]
    E --> F["释放 A 的内存 此时没有任何人还在使用"]
```

图中：

  - **读者永不阻塞**，也不会看到"改了一半"的数据：要么读到旧版本 A，要么读到新版本 A'，指针替换是**原子**的。
  - **写者**需要等一个**宽限期**：确保**切换前就开始读的**读者都已读完，才能安全释放旧数据；这段等待由内核基础设施自动检测（不是睡眠固定时间）。
  - 关键结论：**把"等所有读者读完"的开销全部转移给写者**，换取读侧无锁、无写共享缓存行、可扩展到数百核。

## 读侧：临界区与指针访问

``` c
#include <linux/rcupdate.h>

rcu_read_lock();                              // 进入读侧临界区（非抢占内核几乎是空操作/关抢占；可抢占 RCU 只增计数）
p = rcu_dereference(gp);                      // 读取受 RCU 保护的指针（带必要的内存屏障与编译器约束）
if (p) use(p->field);                         // 在临界区内可安全访问 *p
rcu_read_unlock();                            // 离开；此后不得再使用 p
```

读侧规则：

  - 临界区内**不能睡眠**（经典 RCU）——`rcu_read_lock()` 保证 p
    指向的对象不会被释放；**离开临界区后指针失效**，不要保存使用。
  - `rcu_dereference()` 用于读取指针，保证在弱内存序架构（ARM、Alpha）上读到完整初始化的对象，见
    [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)。
  - 临界区**可以嵌套**，**很短**（长时间持有会推迟宽限期，增加写者等待和内存占用）。
  - 读者可以和写者**同时**运行；链表遍历用 `list_for_each_entry_rcu()`。
  - 变体：`SRCU`（可睡眠的 RCU）、`RCU-bh`/`RCU-sched`（已合并到统一 RCU）、`Tasks RCU`（用于
    tracing 回收）。

## 写侧：更新与回收

``` c
struct foo *new = kmalloc(sizeof(*new), GFP_KERNEL);
*new = *old;                                   // 复制
new->val = 42;                                 // 修改副本
spin_lock(&update_lock);                       // 写者之间仍需互斥（RCU 只解决读写并发，不解决写写并发）
rcu_assign_pointer(gp, new);                   // 发布：带写屏障的原子指针赋值
spin_unlock(&update_lock);

synchronize_rcu();                             // 阻塞等待宽限期结束（可能睡眠，几毫秒）
kfree(old);                                    // 此时无读者再引用 old，可以释放

// 或异步：不阻塞，宽限期后回调释放
call_rcu(&old->rcu_head, free_foo_cb);         // 或 kfree_rcu(old, rcu_head);
```

| API                        | 作用                                |
| -------------------------- | --------------------------------- |
| `rcu_assign_pointer(p, v)` | 发布新指针（含 `smp_store_release` 语义）   |
| `synchronize_rcu()`        | **同步等待**宽限期结束（会睡眠，不能在原子上下文调用）     |
| `call_rcu(head, fn)`       | **异步**：宽限期后在软中断/线程中调用回调释放         |
| `kfree_rcu(ptr, field)`    | 宽限期后直接 `kfree` 的简写                |
| `rcu_barrier()`            | 等待所有已登记的 `call_rcu` 回调执行完（模块卸载时用） |

## 宽限期怎么判定

**宽限期（grace period）**是一段时间：开始时存在的所有读侧临界区在其结束前**都已退出**。

  - **非抢占内核**：读侧临界区内**不能被抢占、不能睡眠**，所以只要一个 CPU
    **发生一次上下文切换**（或进入空闲/用户态），就说明它不在读侧临界区里——所有
    CPU 都经历过**静止状态（quiescent state）**，宽限期即结束。
  - **可抢占内核（PREEMPT）**：读者可被抢占，内核跟踪被抢占的读者（链表/计数）；宽限期要等这些读者出来。
  - 实现上用**层次化的树状结构**（`rcu_node`）汇总各 CPU
    的静止状态，避免全局锁；`rcu_sched`/`rcu_preempt`
    线程（`rcuog`、`rcuop`）负责推进与回调，`RCU_SOFTIRQ` 处理回调，见
    [硬中断与软中断](0377_Linux_Kernel_IRQ.md)。

<!-- end list -->

``` bash
ps -eo pid,comm | grep -E 'rcu_|rcuog|rcuop'          # RCU 内核线程
cat /sys/kernel/rcu_expedited 2>/dev/null
dmesg -T | grep -i rcu                                 # RCU stall 警告，见 dmesg 文章
cat /proc/interrupts | grep -i rcu 2>/dev/null
```

## 与读写锁的对比

| 对比       | 读写锁 `rwlock`                      | RCU                                |
| -------- | --------------------------------- | ---------------------------------- |
| 读侧开销     | 原子修改共享计数器 → **缓存行在核间乒乓**，读多核时不可扩展 | **几乎为零**（可抢占 RCU 仅增减本 CPU 计数），线性扩展 |
| 读者是否阻塞写者 | 是                                 | **否**（写者等宽限期，不阻塞新读者）               |
| 写者是否阻塞读者 | 是                                 | **否**（读者继续读旧版本）                    |
| 写侧开销     | 低                                 | **高**（复制、等待宽限期、延迟释放）               |
| 读到的数据    | 一致、最新                             | 旧版本或新版本（不保证"最新"，不能有"读到最新"的强要求）     |
| 内存       | 就地修改                              | 新旧版本并存，旧版本延迟释放，占用更多内存              |
| 适用       | 读写均衡、需要强一致读                       | **读极多、写极少、可容忍读到稍旧数据**              |

## 典型使用（链表）

读侧：

``` c
rcu_read_lock();
list_for_each_entry_rcu(p, &head, list) {
    if (p->key == key) { r = p->val; break; }
}
rcu_read_unlock();
```

删除一个节点（写侧）：

``` c
spin_lock(&list_lock);
list_del_rcu(&p->list);                    // 从链表摘除（读者可能仍持有它）
spin_unlock(&list_lock);
kfree_rcu(p, rcu);                         // 宽限期后释放
```

插入：`list_add_rcu()`；哈希表 `hlist_*_rcu`。

## 使用中常见错误

| 错误                                               | 后果                                   |
| ------------------------------------------------ | ------------------------------------ |
| 读侧临界区内睡眠（经典 RCU）                                 | 破坏宽限期假设，可能 use-after-free；需要睡眠用 SRCU |
| 离开 `rcu_read_unlock()` 后继续使用指针                   | use-after-free                       |
| 写者之间没有互斥                                         | 并发更新丢失                               |
| 不用 `rcu_dereference`/`rcu_assign_pointer`，直接读写指针 | 弱序架构上看到未初始化对象；编译器优化问题                |
| 在原子上下文调用 `synchronize_rcu()`                     | 睡眠 → BUG；用 `call_rcu`                |
| 读侧持有过久                                           | 宽限期延长，内存堆积，甚至 **RCU stall** 警告       |

内核提供检查：`CONFIG_PROVE_RCU`（`lockdep` 检查在没有 `rcu_read_lock` 时使用
`rcu_dereference`）、`CONFIG_RCU_STALL_COMMON` 报告宽限期过长：

``` text
rcu: INFO: rcu_sched self-detected stall on CPU
rcu:     3-....: (21000 ticks this GP) ...
```

RCU stall 常见原因：某 CPU 长时间在内核里不进入静止状态（死循环、长时间关抢占/中断），见
[死锁与卡死排查](0352_Linux_Debug_Deadlock.md)、[ftrace 与
trace-cmd](0345_Tools_Trace_ftrace.md)。

## 与 NO\_HZ/隔离 CPU

回调处理会打扰实时/隔离核：`rcu_nocbs=2-7` 把这些 CPU 的 RCU 回调卸载到其他核的 `rcuo` 线程，见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)、[CPU 亲和与 NUMA
调度](0375_Linux_Kernel_Sched_Affinity.md)。

## 用户态 RCU

`liburcu`（Userspace
RCU）把这套思想带到用户态（`urcu`、`rcu_read_lock()`、`call_rcu`），用于
LTTng、数据库路由表、DPDK 等；也可以借助 epoch-based 回收、hazard pointer 等类似技术。

## 常见问题

1.  **RCU 读者读到的是旧数据可以吗**：设计如此；要求"必须读到最新"的场景不适用（或需额外的版本检查）。
2.  **`synchronize_rcu()` 要等多久**：通常几毫秒到几十毫秒；有
    `synchronize_rcu_expedited()`（强制加速，打扰所有 CPU，延迟敏感场景慎用）。
3.  **`call_rcu` 回调积压导致内存占用高**：宽限期被长读者/卡住的 CPU 拖慢；检查 RCU stall、读侧是否过长。
4.  **内核哪些地方用 RCU**：路由表、`dentry`/`inode` 查找（rcu-walk，见 [inode 与
    dentry](0392_Linux_Kernel_InodeDentry.md)）、`task_struct`
    遍历、网络设备、netfilter 规则、模块列表、文件描述符表等。
5.  **RCU 与引用计数的关系**：RCU
    保证"在临界区内对象不被释放"；要在临界区外继续用对象，需要在内部**原子地取得引用**（`refcount_inc_not_zero`）。

## 相关文章

  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
  - [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)
  - [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md)
  - [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md)
