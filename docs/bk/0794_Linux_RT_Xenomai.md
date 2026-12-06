-----

| Title     | Linux RT Xenomai                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:49Z`                               |
| Updated @ | `2026-12-06T04:04:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/794) |

-----

# Xenomai 与双内核

**Xenomai** 是 Linux 上的**硬实时框架**，采用**协同内核（co-kernel）/双内核**思想：在 Linux
内核旁运行一个**实时微内核（Cobalt）**，实时任务由它调度，**优先级高于整个 Linux**；Linux
作为"最低优先级的任务"运行。早于 [PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md)
的主线化，工业控制中仍有应用。同类：RTAI、RTLinux。

## 架构

``` mermaid
flowchart TD
    A["硬件 中断"] --> B["I-pipe 或 Dovetail 中断管线 先到 实时域"]
    B --> C["Cobalt 实时核 调度 实时线程 优先级最高 延迟 几微秒"]
    C -->|空闲时| D["Linux 内核 作为 最低优先级 任务运行 普通进程"]
    E["实时应用 Alchemy POSIX 皮肤"] --> C
    E -.切换 调用 Linux 系统调用 触发 模式切换.-> D
```

图中：**中断先交给实时域**（I-pipe/Dovetail 把中断分发到 Cobalt），Linux 只在实时任务空闲时运行；实时线程不受
Linux 内核中**关中断、锁、大临界区**的影响，所以延迟极低且确定。

## 两种方案对比

| 项目        | **PREEMPT\_RT**（单内核）      | **Xenomai Cobalt**（双内核）                                  |
| --------- | ------------------------- | -------------------------------------------------------- |
| 实时性（最坏延迟） | 约 20–100 µs（调优后）          | **约 5–30 µs**，更稳定                                        |
| 编程模型      | 标准 POSIX/Linux API，`chrt` | 实时 API（POSIX skin、Alchemy、RTDM）；普通 Linux 系统调用会触发**模式切换** |
| 驱动        | 标准 Linux 驱动（需 RT 友好）      | **RTDM**（Real-Time Driver Model）专用驱动                     |
| 维护        | 主线，社区大                    | 补丁/内核版本绑定，需跟随                                            |
| 调试工具      | ftrace、perf、gdb           | Xenomai 工具、`xeno-test`、`latency`；调试难度更高                  |
| 生态        | 通用软件可直接用                  | 需要移植实时代码                                                 |
| 趋势        | **主流**                    | 保持特定场景                                                   |

另一种思路 **Dovetail + EVL（Xenomai 4）**：基于 Linux 的**核心内**实时辅助内核，维护成本更低，不需要完整
I-pipe。

## 使用示例（Xenomai 3，POSIX skin）

``` bash
# 内核打 Xenomai (Cobalt) 补丁并启用 CONFIG_XENOMAI；安装用户库 libcobalt
sudo xeno-config --posix --cflags ; sudo xeno-config --posix --ldflags
gcc rt_task.c $(xeno-config --posix --cflags) $(xeno-config --posix --ldflags) -o rt_task
sudo /usr/xenomai/bin/latency                  # 延迟测试工具
cat /proc/xenomai/sched/stat ; cat /proc/xenomai/latency
```

``` c
#include <pthread.h>
#include <time.h>
void *task(void *a) {
    struct timespec next; clock_gettime(CLOCK_MONOTONIC, &next);
    for (;;) {
        next.tv_nsec += 100000;               // 100µs 周期
        if (next.tv_nsec >= 1000000000) { next.tv_nsec -= 1000000000; next.tv_sec++; }
        clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next, NULL);   // 链接 cobalt 后走实时核
        /* 实时处理（避免触发 Linux 系统调用） */
    }
}
/* pthread_attr_setschedpolicy(&attr, SCHED_FIFO) 在 Cobalt 下创建实时线程 */
```

## 模式切换

| 模式                 | 说明                                                                |
| ------------------ | ----------------------------------------------------------------- |
| **primary（主模式）**   | 线程由 Cobalt 调度，**硬实时**                                             |
| **secondary（次模式）** | 调用 Linux 系统调用（`printf`、`open`、`malloc` 可能）时线程**迁到 Linux 域**，失去硬实时 |

开发中用 `SIGDEBUG` 捕获**意外的模式切换**，这是 Xenomai 编程最重要的调试手段：`cat
/proc/xenomai/sched/stat` 的 MSW 列。实时线程应尽量只调用 Xenomai 提供的实时服务（RTDM
设备、IPC）。

## 适用场景

  - 需要**微秒级、极低抖动**的运动控制、机器人、PLC（EtherCAT 主站 IgH + RTDM）。
  - 旧系统已建立在 Xenomai 上。
  - 新项目：**优先评估 PREEMPT\_RT**（主线、生态好、维护简单），调优方法见
    [实时系统调优](0793_Linux_RT_Tuning.md)、[cyclictest
    延迟测量](0792_Linux_RT_Cyclictest.md)；真正硬实时关键部分再用微控制器/FPGA/PREEMPT\_RT
    + 隔离核。

## 注意

  - 内核版本、补丁、驱动需匹配；升级内核代价大。
  - 双内核增加**系统复杂度与调试难度**；普通性能分析工具（perf、ftrace）对实时域支持有限。
  - 安全：实时域的 bug 能破坏整个系统。

## Reference

  - [Xenomai](https://xenomai.org/)
  - [EVL core](https://evlproject.org/)
