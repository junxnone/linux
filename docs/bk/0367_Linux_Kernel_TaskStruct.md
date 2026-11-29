-----

| Title     | Linux Kernel TaskStruct                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:08Z`                               |
| Updated @ | `2026-11-29T17:50:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/367) |

-----

# task\_struct

在 Linux 内核里，**进程和线程统一用一个结构体表示：`struct
task_struct`**（任务描述符）。它是内核中最核心、最庞大的数据结构之一（几百个字段），保存一个"可调度实体"的全部信息：状态、PID、调度参数、内存空间、打开的文件、信号、凭证、命名空间、cgroup……理解
`task_struct` 就理解了"内核眼中的进程"。用户视角的进程见 [进程管理总览](0032_Tools_Process.md)。

## 进程与线程：都是 task

Linux 不区分"进程"和"线程"在内核中的表示——**每个线程都是一个独立的
`task_struct`**，线程只是**共享了某些资源**（地址空间、文件表、信号处理）的任务。创建时通过
`clone()` 的标志决定共享什么，见 [fork exec
clone](0368_Linux_Kernel_ForkExecClone.md)。

``` mermaid
flowchart TD
    P["进程（线程组）：tgid = 100"] --> T1["task_struct：pid=100 主线程"]
    P --> T2["task_struct：pid=101 线程 2"]
    P --> T3["task_struct：pid=102 线程 3"]
    T1 --- M["共享 mm_struct 地址空间"]
    T2 --- M
    T3 --- M
    T1 --- F["共享 files_struct 打开的文件"]
    T2 --- F
    T3 --- F
```

图中：

  - 一个进程中的所有线程属于同一个**线程组**，共享同一个 `tgid`（线程组 ID）；用户态看到的 **PID** 实际上是内核的
    `tgid`，用户态看到的 **TID** 是内核的 `pid`（每个任务唯一）。
  - 线程之间共享
    `mm_struct`（地址空间）、`files_struct`（文件描述符表）、`signal_struct`/`sighand_struct`（信号处理）等，因此能读写相同内存、使用同一批文件。
  - `getpid()` 返回 `tgid`，`gettid()` 返回 `pid`；`/proc/<tgid>/task/<tid>/`
    列出各线程，见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

<!-- end list -->

``` bash
ps -eLf | head          # -L 显示线程：LWP 列是线程 ID，见 ps 文章
ls /proc/1234/task/     # 各线程的 tid
```

## 主要字段（简化）

``` c
struct task_struct {
    volatile long           state;          // 运行状态
    void                   *stack;          // 内核栈
    int                     prio, static_prio, normal_prio;  // 优先级
    struct sched_entity     se;             // CFS/EEVDF 调度实体
    struct sched_rt_entity  rt;             // 实时调度实体
    unsigned int            policy;         // 调度策略 SCHED_OTHER FIFO RR DEADLINE
    int                     on_cpu;
    cpumask_t               cpus_mask;      // 允许运行的 CPU（亲和性）
    struct mm_struct       *mm;             // 用户地址空间（内核线程为 NULL）
    pid_t                   pid;            // 任务 ID（用户态的 TID）
    pid_t                   tgid;           // 线程组 ID（用户态的 PID）
    struct task_struct     *real_parent;    // 父进程
    struct list_head        children;       // 子进程链表
    struct list_head        sibling;        // 兄弟链表
    struct task_struct     *group_leader;   // 线程组组长
    const struct cred      *cred;           // 凭证：uid gid capabilities
    struct fs_struct       *fs;             // 根目录 当前目录
    struct files_struct    *files;          // 打开文件表
    struct nsproxy         *nsproxy;        // 命名空间
    struct signal_struct   *signal;         // 信号（线程组共享）
    struct sighand_struct  *sighand;        // 信号处理函数
    sigset_t                blocked;        // 被阻塞的信号
    struct sigpending       pending;        // 待决信号
    char                    comm[16];       // 进程名
    u64                     utime, stime;   // 用户态/内核态 CPU 时间
    ...
};
```

| 字段                   | 作用       | 对应观察方式                                                                                                                            |
| -------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `state`              | 任务状态     | `ps` 的 STAT 列                                                                                                                     |
| `se`、`prio`、`policy` | 调度信息     | [chrt](0012_Tools_chrt.md)、[nice renice](0248_Tools_Process_nice.md)、`/proc/<pid>/sched`                                          |
| `mm`                 | 虚拟地址空间   | `/proc/<pid>/maps`，见 [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)                                                               |
| `files`              | 打开的文件描述符 | `/proc/<pid>/fd`、[lsof](0252_Tools_Process_lsof.md)                                                                               |
| `cred`               | 身份与能力    | `/proc/<pid>/status` 的 Uid/Gid/Cap\*，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md)、[用户组与 id](0205_Linux_Group.md) |
| `nsproxy`            | 命名空间     | `/proc/<pid>/ns/`，见 [namespace](0411_Linux_Kernel_Container_Namespace.md)                                                         |
| `signal`/`pending`   | 信号状态     | `/proc/<pid>/status` 的 Sig\*，见 [信号机制](0370_Linux_Kernel_Signal.md)                                                                |
| `utime`/`stime`      | CPU 时间   | `ps -o utime,stime`、[pidstat](0309_Tools_OS_pidstat.md)                                                                           |
| `cpus_mask`          | CPU 亲和性  | [taskset](0034_Tools_Process_taskset.md)                                                                                          |

`ps`、`top`、`/proc` 展示的信息基本都来自 `task_struct` 的对应字段。

## 任务状态

| 状态（内核）                 | `ps` 显示 | 含义                                                                 |
| ---------------------- | ------- | ------------------------------------------------------------------ |
| `TASK_RUNNING`         | `R`     | 正在运行，或在运行队列里等待 CPU，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)      |
| `TASK_INTERRUPTIBLE`   | `S`     | 可中断睡眠：等待事件，可被信号唤醒                                                  |
| `TASK_UNINTERRUPTIBLE` | `D`     | **不可中断睡眠**：多在等 I/O，不响应信号，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md) |
| `__TASK_STOPPED`       | `T`     | 被停止（SIGSTOP/Ctrl+Z）                                                |
| `__TASK_TRACED`        | `t`     | 被调试器跟踪                                                             |
| `EXIT_ZOMBIE`          | `Z`     | 已退出，等父进程回收，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)             |
| `EXIT_DEAD`            | —       | 最终状态，即将释放                                                          |
| `TASK_KILLABLE`        | `D`     | 不可中断但**能被致命信号杀死**（如 NFS 等待）                                        |

## 进程之间的关系

``` mermaid
flowchart TD
    I["init PID 1"] --> A["子进程 A"]
    I --> B["子进程 B"]
    A --> A1["A 的子进程"]
    A --> A2["A 的子进程"]
```

图中：

  - 每个任务有 `real_parent`、`children`、`sibling` 指针，组成一棵**进程树**；根是 PID 1，见
    [init 与 systemd](0362_Linux_Boot_Init.md)；`pstree` 显示的就是它，见 [ps 与
    pstree](0246_Tools_Process_ps.md)。
  - 内核还用**哈希表**按 PID 快速查找任务（`find_task_by_vpid`），并通过 `for_each_process`
    遍历所有进程。
  - 孤儿进程被重新挂到 init（或 subreaper）名下。

## 内核栈与 thread\_info

每个任务有自己的**内核栈**（x86-64 默认 16 KiB），系统调用/中断在它上面执行。内核栈底（或开头）放有
`thread_info`（较新内核中很精简，部分字段移入 `task_struct`）。**`current` 宏**返回"当前正在 CPU
上运行的 `task_struct` 指针"：

``` c
struct task_struct *p = current;                 // 当前进程
pr_info("pid=%d comm=%s\n", current->pid, current->comm);    // 驱动里常用，见 printk 文章
```

x86-64 通过**每 CPU 变量**（`gs` 段寄存器）快速取得
`current`，所以访问开销极小。内核栈很小，**不能在内核里定义大数组、深递归**，否则栈溢出（有
`CONFIG_VMAP_STACK` 与 guard page 保护）。

## 内核线程

没有用户空间的任务：`mm == NULL`，用于后台工作（`kthreadd` 的后代）：

``` bash
ps -ef | grep '\[' | head          # 方括号命令：[kthreadd] [kworker/0:1] [ksoftirqd/0] [rcu_sched]
```

它们执行内存回收（`kswapd`）、写回（`kworker`）、软中断（`ksoftirqd`）等，见 [内存回收与
kswapd](0385_Linux_Kernel_Memory_Reclaim.md)、[tasklet 与
workqueue](0378_Linux_Kernel_Workqueue.md)。

## 在驱动/内核代码中使用

``` c
#include <linux/sched.h>
printk(KERN_INFO "current: %s [%d] tgid=%d\n", current->comm, current->pid, current->tgid);
struct task_struct *t;
rcu_read_lock();
for_each_process(t)                                  // 遍历所有进程（需持 RCU 读锁），见 RCU 文章
    pr_info("%s %d\n", t->comm, t->pid);
rcu_read_unlock();
```

内核模块写法见 [最小内核模块](0424_Driver_Module_Hello.md)；遍历与引用计数需要遵守锁规则，见
[RCU](0408_Linux_Kernel_Sync_RCU.md)。

## 用 crash/gdb/bpftrace 查看

``` bash
sudo bpftrace -e 'kprobe:do_nanosleep { printf("%s %d\n", comm, pid); }'          # 见 eBPF 与 bpftrace
sudo bpftrace -e 'BEGIN { $t = (struct task_struct *)curtask; printf("%s\n", $t->comm); }'   # 需要 BTF
# crash 工具：crash> struct task_struct <地址>    见 kdump 与 crash
```

## 常见问题

1.  **`task_struct` 有多大**：约 6–10
    KiB（随配置变化），所以创建大量线程占内核内存：`/proc/slabinfo`
    的 `task_struct` 缓存，见 [slabtop 与 smem](0317_Tools_OS_slabtop.md)。
2.  **进程数/线程数上限**：`kernel.pid_max`、`kernel.threads-max`、`ulimit
    -u`、cgroup 的 `pids.max`，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)、[ulimit](0041_Tools_OS_ulimit.md)。
3.  **容器里的 PID 与宿主机不同**：PID 命名空间，同一个 `task_struct` 在不同命名空间里有不同的 PID 值，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)。
4.  **线程的 `/proc/<tid>` 能直接访问**：能（但不在 `ls /proc`
    列表里），`/proc/<tid>/status` 的 `Tgid` 指明所属进程。
5.  **想知道任务为什么睡眠**：`/proc/<pid>/wchan`、`/proc/<pid>/stack`，见
    [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。

## 相关文章

  - [fork exec clone](0368_Linux_Kernel_ForkExecClone.md)
  - [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)
  - [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)
  - [进程管理总览](0032_Tools_Process.md)
