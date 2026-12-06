-----

| Title     | Linux Driver Kthread                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:14Z`                               |
| Updated @ | `2026-12-06T04:08:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/805) |

-----

# kthread 内核线程

**内核线程（kthread）** 是只运行在内核态、没有用户地址空间的任务，由 `kthreadd`（PID
2）创建。驱动用它做**长时间后台工作**：轮询设备、处理队列、周期任务。ps 中以
`[kworker/0:1]`、`[ksoftirqd/0]` 形式出现。

## 创建与停止

``` c
#include <linux/kthread.h>
static struct task_struct *tsk;

static int worker(void *data) {
    while (!kthread_should_stop()) {                  // 检查停止请求
        do_work();
        set_current_state(TASK_INTERRUPTIBLE);
        schedule_timeout(HZ);                          // 睡 1 秒；或 msleep_interruptible / wait_event
        if (kthread_should_park()) kthread_parkme();   // 可选：暂停
    }
    return 0;                                           // 返回值给 kthread_stop
}
// 创建并启动
tsk = kthread_run(worker, NULL, "my_thread/%d", id);   // = kthread_create + wake_up_process
if (IS_ERR(tsk)) return PTR_ERR(tsk);
// 停止（等待线程退出）
kthread_stop(tsk);
```

| API                                    | 说明                          |
| -------------------------------------- | --------------------------- |
| `kthread_create(fn, data, namefmt...)` | 创建但不运行（需 `wake_up_process`） |
| `kthread_run(...)`                     | 创建并运行                       |
| `kthread_should_stop()`                | 线程循环里检查是否被要求停止              |
| `kthread_stop(task)`                   | 请求停止并**等待退出**，返回线程函数返回值     |
| `kthread_bind(task, cpu)`              | 绑定到某 CPU（创建后、运行前）           |
| `kthread_park/unpark`                  | CPU 热插拔时暂停/恢复 per-CPU 线程    |
| `kthread_worker`、`kthread_queue_work`  | **专用工作线程**：在自己的线程里串行执行 work |
| `set_user_nice`、`sched_set_fifo`       | 调整优先级 / 设为实时                |

## 生命周期

``` mermaid
flowchart TD
    A["驱动调用 kthread_create"] --> B["请求 kthreadd PID 2 创建"]
    B --> C["新线程 执行 threadfn 循环"]
    C --> D{"kthread_should_stop"}
    D -->|否| E["工作 休眠 等待事件 唤醒"]
    E --> D
    D -->|是| F["线程函数返回 do_exit"]
    G["驱动 kthread_stop 等待"] --> D
```

图中：线程创建都由 `kthreadd` 代为 `fork`，所以内核线程的父进程是 PID
2；停止是**协作式**的——线程要**自己定期检查**
`kthread_should_stop()`，否则 `kthread_stop` 会一直等待。

## 睡眠与唤醒

不要忙等：

``` c
wait_event_interruptible(wq, kthread_should_stop() || has_data);   // 同时等数据或停止，见 [completion 与 wait queue](0765_Linux_Kernel_Completion.md)
// 另一侧：wake_up_interruptible(&wq);  kthread_stop() 内部也会 wake_up_process
```

信号：内核线程默认不接收信号，需 `allow_signal(SIGKILL)` 才能被中断。

## kthread vs workqueue

| 项目 | kthread                   | workqueue              |
| -- | ------------------------- | ---------------------- |
| 适用 | **长期运行**循环、需要独占线程/优先级/亲和性 | **短任务**异步执行（延后处理）      |
| 管理 | 手动创建/停止                   | 内核线程池（kworker）按需扩缩     |
| 开销 | 每线程一个栈（16KB+）             | 共享                     |
| 顺序 | 自己控制                      | 同一 work 串行，不同 work 可并行 |

通用建议：**能用 workqueue 就别自己建线程**；需要可调优先级/绑核/长期状态机时用 kthread 或
`kthread_worker`，见 [tasklet 与
workqueue](0378_Linux_Kernel_Workqueue.md)。

## 观察

``` bash
ps -eo pid,ppid,cls,rtprio,psr,comm | grep -E '\[|kthread' | head
ps --ppid 2 -o pid,comm | head -30             # PID 2 的子进程即内核线程
cat /proc/<PID>/stack ; cat /proc/<PID>/sched | head
sudo perf top -C 0                              # 看谁占 CPU
top -H                                          # 线程视图
```

CPU 隔离时要把 kthread 移走，见 [isolcpus 与 CPU
隔离](0645_Linux_Perf_isolcpus.md)；任务状态见
[进程状态机](0714_Linux_Kernel_TaskState.md)。

## 注意事项

  - 线程函数退出前要保证**不再访问**被释放的数据；`kthread_stop` 返回后才能释放资源。
  - 不要在线程里持有锁时睡眠无法被唤醒；`schedule()` 前设置好状态以防丢失唤醒。
  - 线程内 `printk` 大量输出会拖垮系统；循环中调用 `cond_resched()` 避免软死锁，见 [watchdog
    与软死锁检测](0727_Linux_Kernel_Watchdog.md)。
  - 模块卸载时必须 `kthread_stop`，否则线程执行已卸载的代码 → 崩溃。
  - 用 `kthread_use_mm()` 才能访问某进程用户内存（如 vhost）。

## Reference

  - [内核文档 kthread](https://docs.kernel.org/core-api/workqueue.html)
  - `include/linux/kthread.h`
