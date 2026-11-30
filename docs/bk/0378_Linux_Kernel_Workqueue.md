-----

| Title     | Linux Kernel Workqueue                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:15:05Z`                               |
| Updated @ | `2026-11-30T02:15:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/378) |

-----

# tasklet 与 workqueue

中断的**下半部**（见
[硬中断与软中断](0377_Linux_Kernel_IRQ.md)）需要把耗时工作延后执行。内核提供了两种常用的"延迟执行"机制：**tasklet**（运行在软中断上下文，**不能睡眠**）和
**workqueue
工作队列**（运行在内核线程的进程上下文，**可以睡眠**）。选择哪个，核心区别就是"**需不需要睡眠**"。驱动开发中，现在**优先使用
workqueue 或线程化中断**，tasklet 正在被淘汰。

## 对比

| 对比      | tasklet                                                 | workqueue                 |
| ------- | ------------------------------------------------------- | ------------------------- |
| 上下文     | **软中断（原子）上下文**                                          | **进程上下文**（内核线程 `kworker`） |
| 能否睡眠/阻塞 | **不能**（不可 `mutex_lock`、`kmalloc(GFP_KERNEL)`、`msleep`）  | **可以**                    |
| 并发      | 同一个 tasklet **同一时刻只在一个 CPU 运行**；不同 tasklet 可并行          | 按队列属性，可并行                 |
| 延迟      | **很低**（在软中断中，中断返回后很快运行）                                 | 较高（要经过线程调度）               |
| 运行位置    | 提交它的 CPU（默认）                                            | per-CPU 或 unbound（调度器选择）  |
| 适用      | 极短、不睡眠的收尾处理                                             | 需要睡眠/较长/需要获取互斥锁、分配内存、I/O  |
| 现状      | **已不推荐**，计划移除（用 threaded IRQ/workqueue/BH workqueue 替代） | **推荐**                    |

``` mermaid
flowchart TD
    A["中断上半部 hard IRQ 极短"] --> B{"下半部需要睡眠?"}
    B -->|"否 极短 不睡眠"| C["softirq 或 tasklet 原子上下文"]
    B -->|"是 或 较长"| D["workqueue 进程上下文 kworker 可睡眠"]
    B -->|"整个处理本质是线程"| E["threaded IRQ：request_threaded_irq"]
```

图中：

  - 判断顺序：先问"**下半部要不要睡眠**"：要 → workqueue 或线程化中断；不要且极短 → tasklet/softirq。
  - 因为 tasklet 与 softirq 都在原子上下文，**一切可能睡眠的调用都被禁止**，违反会触发 `BUG:
    scheduling while atomic`，见
    [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。

## tasklet

``` c
#include <linux/interrupt.h>

static void my_tasklet_fn(struct tasklet_struct *t) {
    /* 原子上下文：不能睡眠；快速处理 */
}
DECLARE_TASKLET(my_tasklet, my_tasklet_fn);      // 5.x+ 新接口：参数是 struct tasklet_struct *

static irqreturn_t my_isr(int irq, void *dev) {
    tasklet_schedule(&my_tasklet);              // 在中断上半部调度（登记到当前 CPU 的 tasklet 链表）
    return IRQ_HANDLED;
}
/* 退出时 */
tasklet_kill(&my_tasklet);                      // 等待执行完并确保不再调度
```

特点：

  - `tasklet_schedule` 把 tasklet 挂到当前 CPU 的链表，并触发
    `TASKLET_SOFTIRQ`；在软中断处理时运行。
  - 若同一个 tasklet 已在**另一个 CPU 运行**，会推迟到它结束（串行化），所以 tasklet
    之间的**数据不需要额外锁**（对同一 tasklet
    本身）；但与其他上下文共享的数据仍需自旋锁。
  - 缺点：绑定于软中断，**处理时间过长会增加整个系统的延迟与抖动**（不可抢占，阻塞同 CPU 上其他软中断与用户任务）。

## workqueue

工作队列把\*\*工作项（work\_struct）**交给内核**工作线程池（kworker）\*\*在进程上下文执行。现在的实现是
**cmwq**（Concurrency Managed Workqueue，并发管理工作队列），由内核自动管理工作线程数量。

``` c
#include <linux/workqueue.h>

struct my_dev {
    struct work_struct work;
    struct delayed_work dwork;
    /* ... */
};

static void my_work_fn(struct work_struct *w) {
    struct my_dev *d = container_of(w, struct my_dev, work);
    /* 进程上下文：可睡眠，可 mutex_lock、kmalloc(GFP_KERNEL)、I/O */
}

INIT_WORK(&d->work, my_work_fn);
schedule_work(&d->work);                         // 提交到系统默认工作队列（system_wq）

INIT_DELAYED_WORK(&d->dwork, my_work_fn_delayed);
schedule_delayed_work(&d->dwork, msecs_to_jiffies(500));    // 延迟 500 ms 后执行

cancel_work_sync(&d->work);                      // 取消并等待执行完（驱动退出时必须）
cancel_delayed_work_sync(&d->dwork);
flush_work(&d->work);                            // 等待已提交的工作完成
```

自建专用队列（需要更多控制时）：

``` c
struct workqueue_struct *wq = alloc_workqueue("mydrv", WQ_UNBOUND | WQ_MEM_RECLAIM, 0);
queue_work(wq, &d->work);
destroy_workqueue(wq);
```

| 标志                 | 含义                                                                                                       |
| ------------------ | -------------------------------------------------------------------------------------------------------- |
| `WQ_UNBOUND`       | 不绑定到提交者的 CPU，由调度器选择（适合长时间、CPU 密集的工作，让调度器均衡）                                                              |
| `WQ_HIGHPRI`       | 使用高优先级的工作线程（nice -20）                                                                                    |
| `WQ_MEM_RECLAIM`   | 保证内存回收路径上也能进展（有"救援线程"），用于**内存回收/写回路径**上的驱动（块、文件系统），见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md) |
| `WQ_FREEZABLE`     | 系统挂起时被冻结                                                                                                 |
| `WQ_CPU_INTENSIVE` | CPU 密集型，不计入并发管理，避免阻塞其他工作                                                                                 |
| `max_active`       | 同时活跃的工作数上限                                                                                               |

默认的系统队列：`system_wq`（通用）、`system_highpri_wq`、`system_long_wq`（耗时长）、`system_unbound_wq`、`system_freezable_wq`
等。**短小的工作**用 `schedule_work`；**可能阻塞很久的工作**不要占用共享的系统队列（会拖累其他驱动），应使用自己的队列。

## kworker 线程

``` bash
ps -eo pid,comm | grep kworker | head
# 123  kworker/0:1-events      CPU 0 上 bound 的 worker，池 0 号，所属 events 队列
# 456  kworker/u16:2-flush-8:0 unbound 的 worker（u16 = unbound 池），当前执行 flush（写回）
top -H                                      # kworker 占用高时，查看它在执行什么
cat /proc/<kworker pid>/stack               # 当前内核栈（root），看正在执行哪个 work 函数，见 死锁与卡死排查
cat /sys/kernel/debug/workqueue/... 2>/dev/null          # 部分内核提供
ls /sys/devices/virtual/workqueue/          # unbound 队列的属性（cpumask、nice）
```

线程名格式：`kworker/<CPU>:<id>-<队列名>`（bound）或
`kworker/u<池编号>:<id>-<队列名>`（unbound）。`kworker` 占 CPU
高时是常见疑难：需要找出**是哪个工作函数**在运行：

``` bash
sudo perf record -g -a -- sleep 10 && sudo perf report --no-children --sort symbol | head -30      # 见 perf record 与 report
sudo bpftrace -e 'tracepoint:workqueue:workqueue_execute_start { @[ksym(args->function)] = count(); }'  # 哪些 work 函数在执行，见 eBPF 与 bpftrace
echo 1 | sudo tee /sys/kernel/tracing/events/workqueue/enable            # ftrace 事件，见 ftrace 与 trace-cmd
```

常见 `kworker` 繁忙原因：`flush-*`（脏页写回，见 [文件系统缓存与
drop\_caches](0326_Linux_Perf_PageCache.md)）、`events_freezable_power_`（电源管理）、`kblockd`（块层）、网络、ACPI/EC
轮询、显卡驱动。

## 线程化中断（threaded IRQ）

如果整个处理本来就适合在线程里做：

``` c
request_threaded_irq(irq, quick_check_handler, thread_fn, IRQF_ONESHOT, "mydev", dev);
// quick_check_handler：硬中断上下文，只判断/应答，返回 IRQ_WAKE_THREAD
// thread_fn：在专属的 irq/N-mydev 内核线程里运行，可睡眠、可设置实时优先级
```

优点：延迟可控（可设优先级）、可睡眠、无需手工管理工作项；**PREEMPT\_RT 下所有中断默认线程化**，见
[抢占模型](0374_Linux_Kernel_Sched_Preempt.md)、[实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 选型建议（驱动）

| 需求                   | 选择                                                                      |
| -------------------- | ----------------------------------------------------------------------- |
| 需要睡眠/互斥锁/大块分配/阻塞 I/O | workqueue 或 threaded IRQ                                                |
| 需要延迟若干时间再执行          | `delayed_work` / timer，见 [时钟与定时器](0379_Linux_Kernel_Clock.md)           |
| 极短、不睡眠、对延迟极敏感        | softirq/tasklet（新代码尽量避免）                                                |
| 每个设备需要顺序处理、不想与其他驱动争用 | 自己的 `alloc_workqueue`                                                   |
| 需要实时优先级              | 线程化中断，并设置线程优先级                                                          |
| 周期性任务                | `hrtimer`、`delayed_work` 重新提交，见 [hrtimer](0380_Linux_Kernel_hrtimer.md) |

## 并发与同步注意

  - 工作函数与驱动的其他路径（中断处理、用户态 ioctl）可能**并发**执行，共享数据要用锁保护，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。
  - **同一个 work 不会同时在多个 CPU 上执行**（对同一个
    `work_struct`），但可以被重新提交；`schedule_work`
    对已在队列中的 work **返回 false 并忽略**（不重复入队）。
  - **模块卸载时**必须 `cancel_work_sync`/`flush_workqueue`，否则工作函数可能在模块代码被卸载后执行
    → 内核崩溃，见 [insmod rmmod modprobe](0425_Driver_Module_Tools.md)。
  - 工作函数里用 `container_of` 取得外层结构体，注意对象的**生命周期**（引用计数）。

## 常见问题

1.  **在 tasklet/中断里调用 `mutex_lock` 崩溃**：原子上下文不能睡眠，改用 workqueue。
2.  **`BUG: workqueue lockup`/work 卡住**：某个工作函数长时间阻塞，拖住了同池的其他工作；增加
    `WQ_UNBOUND`、拆分工作、查死锁，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。
3.  **模块卸载后内核 oops**：忘记取消/等待 pending 的 work，见 [oops 与 panic
    分析](0462_Driver_Debug_Oops.md)。
4.  **`kworker` 占 100% CPU**：定位正在执行的 work 函数（perf/ftrace），常见为驱动 bug
    或硬件反复触发。
5.  **想知道某 work 的延迟**：ftrace `workqueue_queue_work` 与
    `workqueue_execute_start` 事件时间差。
6.  **tasklet 要不要继续用**：新驱动不建议；旧驱动迁移到 threaded IRQ/BH workqueue（较新内核提供
    `system_bh_wq`）。

## 相关文章

  - [硬中断与软中断](0377_Linux_Kernel_IRQ.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)
  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
