-----

| Title     | Linux Kernel Futex                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:18Z`                               |
| Updated @ | `2026-11-29T17:50:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/369) |

-----

# 线程与 futex

用户态的锁、条件变量、信号量、屏障——`pthread_mutex_lock`、`pthread_cond_wait`、`sem_wait`——在
Linux 上几乎都建立在同一个内核机制之上：**futex**（Fast Userspace
muTEX，快速用户空间互斥）。它的核心思想是：**没有竞争时，完全在用户态用原子操作完成（不进内核）；只有发生竞争、需要睡眠或唤醒时，才通过
`futex` 系统调用求助内核。** 这让绝大多数加锁解锁极其高效。线程本身的创建见 [fork exec
clone](0368_Linux_Kernel_ForkExecClone.md)。

## Linux 线程模型

Linux 采用 **1:1 线程模型**：每个用户态线程对应一个内核 `task_struct`（见
[task\_struct](0367_Linux_Kernel_TaskStruct.md)），由内核调度器直接调度；线程库是
**NPTL**（Native POSIX Thread Library，glibc 的一部分）。

``` mermaid
flowchart TD
    A["pthread_create"] --> B["glibc NPTL：分配线程栈 TLS"]
    B --> C["clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD | CLONE_SETTLS | ...)"]
    C --> D["内核创建新 task_struct 共享地址空间与文件表 同一线程组 tgid"]
    D --> E["内核调度器像调度进程一样调度该线程"]
```

图中：

  - 线程创建就是带一堆"共享"标志的
    `clone`；每个线程有独立的**栈**和**线程局部存储（TLS）**，但共享堆、全局变量、文件描述符。
  - 因为 1:1，线程可以被内核调度到不同 CPU 并行运行；阻塞在系统调用的线程不会阻塞同进程的其他线程。
  - 观察：`ps -eLf`（LWP 列）、`top -H`、`ls /proc/<pid>/task`，见 [ps 与
    pstree](0246_Tools_Process_ps.md)。

## 为什么需要 futex

同步原语若每次都要进内核（系统调用，约 100 ns+），在高并发下代价太大；若完全在用户态用自旋，则竞争时空转浪费 CPU。futex
取两者之长。

### 互斥锁的快速路径与慢速路径

``` mermaid
flowchart TD
    A["pthread_mutex_lock"] --> B{"用户态原子操作 CAS 把 0 改为 1 成功?"}
    B -->|"成功 无竞争"| C["获得锁 完全在用户态 无系统调用 约 20 ns"]
    B -->|"失败 锁已被持有"| D["把状态标记为 有等待者 2"]
    D --> E["futex(FUTEX_WAIT) 系统调用：内核把线程放入该地址对应的等待队列 睡眠"]
    F["持有者 pthread_mutex_unlock：原子把状态置 0"] --> G{"有等待者吗"}
    G -->|"没有"| H["结束 无系统调用"]
    G -->|"有"| I["futex(FUTEX_WAKE) 唤醒一个等待者 重新竞争"]
```

图中：

  - 锁的状态放在**用户态的一个 32 位整数**里（futex 变量）。加锁先用原子
    \*\*CAS（compare-and-swap）\*\*尝试改状态：成功（无竞争）直接返回，**不进内核**。
  - 失败说明有人持锁：线程调用 `futex(addr, FUTEX_WAIT, val)`，内核**检查 `*addr` 是否仍等于
    `val`**（原子地避免"丢失唤醒"），然后让线程睡眠在以 `addr` 为键的等待队列上。
  - 解锁时，如果状态表明有等待者，才调用 `FUTEX_WAKE` 唤醒；没有等待者就不需要系统调用。
  - 关键结论：**无竞争路径零系统调用**，所以多线程程序里 `strace` 看到大量 `futex` 调用，意味着**存在竞争**。

## futex 系统调用

``` c
long futex(uint32_t *uaddr, int op, uint32_t val,
           const struct timespec *timeout, uint32_t *uaddr2, uint32_t val3);
```

其中：

  - `uaddr`：用户态 futex 变量的地址（内核以其**物理页+偏移**或进程私有地址哈希到等待队列）。
  - `op`：操作类型，常用：

| 操作                                  | 含义                                      |
| ----------------------------------- | --------------------------------------- |
| `FUTEX_WAIT`                        | 若 `*uaddr == val`，则睡眠等待；否则立即返回 `EAGAIN` |
| `FUTEX_WAKE`                        | 唤醒最多 `val` 个等待在 `uaddr` 上的线程            |
| `FUTEX_REQUEUE` / `CMP_REQUEUE`     | 把等待者从一个 futex 转移到另一个（条件变量广播，避免"惊群"）     |
| `FUTEX_LOCK_PI` / `UNLOCK_PI`       | **优先级继承**锁，防止优先级反转（实时系统）                |
| `FUTEX_WAIT_BITSET` / `WAKE_BITSET` | 带位掩码选择性唤醒，支持绝对超时                        |
| `FUTEX_PRIVATE_FLAG`                | 仅进程内使用，更快（不需要跨进程的页映射查找）                 |

  - `timeout`：超时；`val`：WAIT 时的期望值、WAKE 时唤醒数量。

### 内核实现要点

内核维护一个 **futex 哈希表**：以 futex 地址（`mm`+地址 或
物理页+偏移）计算哈希，找到哈希桶，桶内是等待者链表（`futex_q`）；WAIT
时先**在桶锁保护下**重新检查值再入队，保证"检查值与睡眠"的原子性，避免唤醒丢失。

## 用户态同步原语如何构建

| 原语                  | 与 futex 的关系                                                                       |
| ------------------- | --------------------------------------------------------------------------------- |
| `pthread_mutex_t`   | 一个 futex 变量（状态 0/1/2），上述快慢路径                                                      |
| `pthread_cond_t`    | futex 序号 + 互斥锁：`wait` 睡在条件变量的 futex 上，`signal/broadcast` 唤醒（或 REQUEUE 到互斥锁）       |
| `sem_t`（POSIX 信号量）  | futex 计数                                                                          |
| `pthread_rwlock_t`  | 多个 futex 与计数                                                                      |
| `pthread_barrier_t` | 计数 + futex 唤醒                                                                     |
| `pthread_join`      | 等待内核清除线程 TID（`CLONE_CHILD_CLEARTID` + futex 唤醒）                                   |
| 其他语言运行时             | Java（HotSpot 的 monitor/park）、Go（runtime 的 `futexsleep`）、Rust 标准库 `Mutex` 都用 futex |

POSIX 与 System V IPC 信号量（跨进程，经内核对象）的区别见
[信号量](0088_Linux_IPC_Semaphore.md)、[POSIX 与 System
V](0082_Linux_POSIX与SystemV.md)；POSIX
的互斥锁/信号量放在**共享内存**里（`PTHREAD_PROCESS_SHARED`）就可跨进程使用，见
[共享内存](0087_Linux_IPC_SharedMemory.md)。

## 示例：用 futex 实现简易互斥锁

``` c
#include <linux/futex.h>
#include <sys/syscall.h>
#include <stdatomic.h>
#include <unistd.h>

static atomic_int lock = 0;      // 0 空闲 1 已锁 2 已锁且有等待者

static long futex(atomic_int *u, int op, int val) {
    return syscall(SYS_futex, u, op | FUTEX_PRIVATE_FLAG, val, NULL, NULL, 0);
}
void mutex_lock(void) {
    int c = 0;
    if (atomic_compare_exchange_strong(&lock, &c, 1)) return;     // 快路径：0 → 1
    if (c != 2) c = atomic_exchange(&lock, 2);                     // 标记有等待者
    while (c != 0) {
        futex(&lock, FUTEX_WAIT, 2);                               // 慢路径：睡眠
        c = atomic_exchange(&lock, 2);
    }
}
void mutex_unlock(void) {
    if (atomic_exchange(&lock, 0) == 2)                            // 有等待者才系统调用
        futex(&lock, FUTEX_WAKE, 1);
}
```

要点：用原子操作维护状态，只有"曾有等待者"时才进内核；`FUTEX_PRIVATE_FLAG` 表示仅本进程使用。原子操作与内存屏障见
[原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)。

## 观察与诊断

``` bash
strace -f -e trace=futex -p <pid> -T            # 看 futex 调用及等待时长，见 strace 文章
strace -c -f ./myprog                            # futex 占比高说明锁竞争
sudo cat /proc/<pid>/task/*/stack | grep futex | sort | uniq -c       # 各线程是否卡在 futex_wait
pidstat -w -t -p <pid> 1                         # 自愿上下文切换高，见 pidstat 文章
sudo perf trace -s -p <pid>                      # 系统调用汇总
sudo perf lock record -p <pid> -- sleep 10 && sudo perf lock report      # 内核锁；用户态可用 offcpu 分析
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_futex { @[args->op & 127] = count(); }'    # 各类 futex 操作次数
sudo offcputime-bpfcc -p <pid> 10                 # 阻塞时间与栈，见 off-CPU 分析
```

`gdb` 中 `thread apply all bt` 看多个线程是否停在
`pthread_mutex_lock`/`__lll_lock_wait`，是**死锁/争用**的主要线索，见 [gdb
调试](0350_Linux_Debug_gdb.md)、[死锁与卡死排查](0352_Linux_Debug_Deadlock.md)、[上下文切换](0312_Linux_Perf_ContextSwitch.md)。

## 高级特性

| 特性                               | 说明                                                                                                                                                                      |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **优先级继承（PI）**                    | `PTHREAD_PRIO_INHERIT` 互斥锁基于 `FUTEX_LOCK_PI`：低优先级线程持锁时临时提升到等待者的最高优先级，避免高优先级任务被中优先级任务"间接"阻塞（优先级反转），实时系统必需，见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md) |
| **健壮锁（robust futex）**            | 持锁线程异常死亡时，内核通过 `robust_list` 标记锁为 `OWNER_DIED` 并唤醒等待者，避免永久死锁（`PTHREAD_MUTEX_ROBUST`）                                                                                    |
| **futex2 / futex\_waitv**（5.16+） | 可同时等待多个 futex，支持不同大小，用于 Wine/Proton 游戏兼容                                                                                                                                |
| **私有与共享**                        | 私有 futex 只在进程内，哈希键用 `mm+addr`，更快；共享 futex 跨进程，键用物理页                                                                                                                     |

## 与自旋锁的区别

|     | futex 互斥锁（睡眠锁）  | 自旋锁                                                      |
| --- | --------------- | -------------------------------------------------------- |
| 竞争时 | 线程**睡眠**让出 CPU  | 线程**忙等**空转                                               |
| 适合  | 临界区较长、竞争可能持续    | 临界区极短、不能睡眠的场景（如中断上下文）                                    |
| 开销  | 睡眠/唤醒有上下文切换     | 占用 CPU                                                   |
| 用户态 | `pthread_mutex` | `pthread_spin_lock`                                      |
| 内核  | `mutex`         | `spinlock_t`，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md) |

glibc 的默认互斥锁在竞争时先短暂**自旋**再睡眠（自适应，`PTHREAD_MUTEX_ADAPTIVE_NP`），结合两者优点。

## 常见问题

1.  **`strace` 里一堆 `futex`
    调用**：线程在争抢/等待锁或条件变量；是多线程程序的正常现象，数量多+耗时长才说明竞争严重。
2.  **线程数越多越慢**：锁竞争导致大量睡眠唤醒，见
    [上下文切换](0312_Linux_Perf_ContextSwitch.md)；减少共享、缩小临界区、分片、用无锁结构或
    [RCU](0408_Linux_Kernel_Sync_RCU.md)。
3.  **进程挂死在 `futex_wait`**：死锁或等待永不触发的事件（丢失唤醒），用 gdb 看所有线程栈，见
    [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。
4.  **`fork` 后子进程死锁**：多线程程序 fork，子进程中锁状态被复制但持有者线程不存在，见 [fork exec
    clone](0368_Linux_Kernel_ForkExecClone.md)。
5.  **条件变量"惊群"**：`pthread_cond_broadcast` 唤醒所有等待者，只有一个能继续；glibc 用
    requeue 优化。
6.  **优先级反转**：用 PI 互斥锁或避免低优先级持有高优先级共享资源。

## 相关文章

  - [fork exec clone](0368_Linux_Kernel_ForkExecClone.md)
  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
  - [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)
  - [信号量](0088_Linux_IPC_Semaphore.md)
