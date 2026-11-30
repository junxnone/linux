-----

| Title     | Linux Kernel Sync Lockdep                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:41:26Z`                               |
| Updated @ | `2026-11-30T02:41:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/410) |

-----

# 死锁与 lockdep

**死锁**是多个任务互相等待对方持有的锁，谁也无法继续。内核里的死锁往往**很少发生、难以复现**（依赖精确的时序），一旦发生整个系统可能卡死。**lockdep**（locking
correctness
validator，锁正确性验证器）是内核内置的**运行时锁分析工具**：它不需要真的发生死锁，只要代码**走过**了产生死锁风险的加锁顺序，就能**提前报告**。用户态死锁的排查见
[死锁与卡死排查](0352_Linux_Debug_Deadlock.md)，锁基础见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 死锁的四个必要条件

1.  **互斥**：资源（锁）同一时刻只能被一个任务持有。
2.  **持有并等待**：任务持有一些锁的同时等待别的锁。
3.  **不可抢占**：锁不能被强行夺走。
4.  **循环等待**：存在任务等待链形成环。

破坏任一条件就能避免死锁；工程上最常用的是破坏**循环等待**：**所有路径按同一全局顺序加锁**。

## 常见的死锁模式

| 模式            | 描述                                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **ABBA**      | 线程 1：先 A 后 B；线程 2：先 B 后 A → 各持一把等另一把                                                                                                 |
| **自死锁（递归加锁）** | 已持有锁 L 又请求 L（非递归锁），如函数 A 持锁调用函数 B，B 又取同一把锁                                                                                           |
| **中断死锁**      | 进程上下文 `spin_lock(L)`（未关中断）→ 中断到来 → 中断处理函数也 `spin_lock(L)` → 自己等自己；解决：共享的锁用 `spin_lock_irqsave`，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md) |
| **读写锁升级**     | 持读锁时请求写锁（需要等所有读者，包括自己）                                                                                                               |
| **睡眠持自旋锁**    | 持自旋锁调用可能睡眠的函数，被睡眠的任务无法释放锁，其他 CPU 空转                                                                                                  |
| **锁与等待/内存回收** | 持锁时分配内存触发回收，回收路径又需要该锁（`GFP_KERNEL` vs `GFP_NOFS/NOIO`，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)）                         |

``` mermaid
flowchart LR
    T1["线程 1 持有 锁 A"] -->|"请求"| LB["锁 B"]
    LB -->|"被持有"| T2["线程 2 持有 锁 B"]
    T2 -->|"请求"| LA["锁 A"]
    LA -->|"被持有"| T1
```

图中：线程 1 持 A 请求 B，线程 2 持 B 请求 A，形成**等待环**，两者都永远无法前进（经典 ABBA）。

## lockdep 的工作原理

lockdep 不关注"某一次具体的锁实例"，而是把锁分成**锁类（lock
class）**（通常按定义该锁的代码位置/初始化位置归类，同一类型的所有实例属于同一类），并记录：

1.  **加锁顺序图**：每次在持有锁类 A 的情况下获取锁类 B，就记录一条依赖边 `A → B`。
2.  **环检测**：如果新边使依赖图中**出现环**（如已有 A→B，现在出现 B→A），就报告**可能的死锁（possible
    circular locking dependency）**——**即使这次运行并没有真的死锁**。
3.  **上下文状态**：对每个锁类跟踪它被用于哪些上下文（进程、softirq、hardirq）以及中断是否开启，检测**中断不安全**的使用（见上"中断死锁"）。
4.  还检查：释放未持有的锁、重复解锁、持锁返回用户态、`might_sleep()` 在原子上下文等。

关键点：**只要代码路径被执行到一次，lockdep 就能推断潜在死锁**，不需要触发真实的并发竞争，这是它强大的原因。

## 启用与使用

内核配置（调试内核，开销较大，**不用于生产**）：

``` text
CONFIG_PROVE_LOCKING=y         # 启用 lockdep 死锁检测
CONFIG_LOCKDEP=y
CONFIG_DEBUG_LOCK_ALLOC=y
CONFIG_DEBUG_SPINLOCK=y
CONFIG_DEBUG_MUTEXES=y
CONFIG_PROVE_RCU=y             # RCU 使用检查，见 RCU 文章
CONFIG_LOCK_STAT=y             # 锁竞争统计
```

配置方法见 [内核配置 menuconfig](0354_Linux_Kernel_Config.md)（`Kernel hacking →
Lock Debugging`）。运行时：

``` bash
cat /proc/lockdep_stats               # 锁类数、依赖边数、链数等统计
cat /proc/lockdep_chains | head       # 已记录的锁依赖链
cat /proc/lockdep | head              # 锁类及依赖
cat /proc/lock_stat | head -40        # 锁竞争统计（CONFIG_LOCK_STAT）
echo 0 | sudo tee /proc/sys/kernel/lock_stat      # 开关
dmesg -T | grep -A30 'possible circular locking'   # 读报告，见 dmesg 文章
```

## 读懂 lockdep 报告

``` text
======================================================
WARNING: possible circular locking dependency detected
6.8.0 #1 Not tainted
------------------------------------------------------
kworker/1:0/42 is trying to acquire lock:
 (&dev->lock){+.+.}-{3:3}, at: foo_handler+0x2a/0x90 [mydrv]
but task is already holding lock:
 (&hw->mutex){+.+.}-{3:3}, at: bar_work+0x1c/0x60 [mydrv]
which lock already depends on the new lock.

the existing dependency chain (in reverse order) is:
-> #1 (&hw->mutex){+.+.}-{3:3}:
       __mutex_lock+0x6f/0x8d0
       foo_start+0x30/0x80 [mydrv]          ← 先持 dev->lock 再取 hw->mutex 的路径
-> #0 (&dev->lock){+.+.}-{3:3}:
       __mutex_lock+0x6f/0x8d0
       foo_handler+0x2a/0x90 [mydrv]
other info that might help us debug this:
 Possible unsafe locking scenario:
       CPU0                    CPU1
       ----                    ----
  lock(&dev->lock);
                               lock(&hw->mutex);
                               lock(&dev->lock);
  lock(&hw->mutex);
 *** DEADLOCK ***
```

| 部分                                                | 含义                                                                                      |
| ------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `trying to acquire lock` / `already holding lock` | 当前任务正在请求的锁与已持有的锁（锁类名通常是 `&结构体->成员`）                                                     |
| `{+.+.}`                                          | 锁的使用状态位：`+` 在该上下文**用过**且开中断、`-` 用过但关中断、`.` 没用过；四位依次对应 hardirq、softirq 及其"读"变体；用于检测中断不安全 |
| `{3:3}`                                           | 锁的"类型"（等待类型）                                                                            |
| dependency chain                                  | 已记录的依赖链，每一项带**调用栈**，显示在哪里建立了 A→B 的顺序                                                    |
| `Possible unsafe locking scenario`                | 用时序图展示死锁场景（CPU0/CPU1 交错）                                                                |

读法：把"当前请求的路径"和"依赖链里相反方向的路径"对照，找到**不一致的加锁顺序**，统一顺序（或避免嵌套持锁）即可修复。

## 修复思路

| 问题            | 做法                                                                                  |
| ------------- | ----------------------------------------------------------------------------------- |
| ABBA 顺序不一致    | 规定全局加锁顺序并在注释中说明；调整代码使所有路径同序                                                         |
| 自死锁           | 提供"已持锁"版本的内部函数（命名 `_locked`），公共函数加锁后调用它                                             |
| 中断死锁          | 共享数据的锁用 `spin_lock_irqsave`/`_bh`                                                   |
| 需要同一类锁的多个实例嵌套 | 用 `mutex_lock_nested(&m, SINGLE_DEPTH_NESTING)` / `spin_lock_nested` 告知 lockdep（子类） |
| lockdep 误报    | 谨慎：先确认确实无风险，用 `lockdep_set_class`/子类/`lockdep_off`（极少使用）；多数情况是真问题                   |
| 缩小临界区/减少嵌套    | 拆解持锁时调用外部函数的结构                                                                      |

## 与其他调试工具

| 工具                                   | 作用                                                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `CONFIG_DETECT_HUNG_TASK`（hung task） | 检测任务 **D 状态超过 120 秒**，打印栈，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)                                          |
| soft/hard lockup 检测、NMI watchdog     | 检测 CPU 长时间不让出/中断被关，可配合 panic + [kdump 与 crash](0351_Linux_Debug_kdump.md)                                    |
| `CONFIG_DEBUG_ATOMIC_SLEEP`          | 在原子上下文睡眠时报 `BUG: sleeping function called from invalid context`，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md) |
| KCSAN                                | 数据竞争检测，见 [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)                                                       |
| KASAN                                | 内存越界/UAF，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)                                                     |
| `sysrq-w`、`sysrq-l`                  | 卡死时打印阻塞任务/各 CPU 栈                                                                                            |
| `perf lock`、`/proc/lock_stat`        | 锁竞争性能分析                                                                                                      |

## 用户态的类似工具

用户态没有 lockdep，但有：

| 工具                                       | 说明                                                |
| ---------------------------------------- | ------------------------------------------------- |
| **Helgrind / DRD**（valgrind）             | 检测锁顺序违规与数据竞争，见 [valgrind](0319_Tools_valgrind.md) |
| **ThreadSanitizer**（`-fsanitize=thread`） | 检测数据竞争与锁序反转（lock-order-inversion），开销约 5–15 倍      |
| Java `jstack`/`jcmd Thread.print`        | 直接提示 "Found one Java-level deadlock"              |
| gdb 查看各线程栈与 mutex 持有者                    | 见 [gdb 调试](0350_Linux_Debug_gdb.md)               |

## 常见问题

1.  **lockdep 报告了但系统运行正常**：它报告的是**潜在**死锁，需要特定时序才会真正发生；仍应修复。
2.  **lockdep 只报一次**：首次报告后会关闭自身（避免刷屏和内部状态不一致），需重启内核复现其他问题。
3.  **生产内核能开吗**：开销较大（内存与 CPU），仅用于开发/测试内核；生产用 `hung_task` 与 NMI watchdog
    兜底。
4.  **同一类锁嵌套被误报**：如树形结构父子节点各持同类锁，使用 `*_nested` 注解。
5.  **如何避免设计上的死锁**：减少持锁嵌套、明确锁层次、使用无锁/RCU 结构，见
    [RCU](0408_Linux_Kernel_Sync_RCU.md)。

## 相关文章

  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
  - [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)
  - [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)
  - [RCU](0408_Linux_Kernel_Sync_RCU.md)
