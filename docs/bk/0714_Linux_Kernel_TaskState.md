-----

| Title     | Linux Kernel TaskState                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:38Z`                               |
| Updated @ | `2026-12-07T03:55:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/714) |

-----

# 进程状态机

Linux 内核用 `task_struct` 的状态字段描述任务的生命周期。理解状态转换，有助于读懂 `ps`/`top` 的 STAT
列、分析卡死与僵尸。用户层视角见 [进程状态 D 与 Z](0560_Tools_Process_State.md)，结构见
[task\_struct](0367_Linux_Kernel_TaskStruct.md)。

## 内核状态

| 状态（内核宏）                | ps 显示 | 含义                                                        |
| ---------------------- | ----- | --------------------------------------------------------- |
| `TASK_RUNNING`         | R     | 正在运行或在运行队列中等待 CPU                                         |
| `TASK_INTERRUPTIBLE`   | S     | 可中断睡眠，等待事件，可被信号唤醒                                         |
| `TASK_UNINTERRUPTIBLE` | D     | 不可中断睡眠，信号无法唤醒（等 I/O、锁）                                    |
| `TASK_KILLABLE`        | S/D   | 只能被**致命信号**唤醒（`TASK_WAKEKILL` + UNINTERRUPTIBLE），减少"杀不掉"  |
| `__TASK_STOPPED`       | T     | 被 SIGSTOP/Ctrl-Z 停止                                       |
| `__TASK_TRACED`        | t     | 被 ptrace 调试器停止，见 [ptrace 原理](0710_Linux_Kernel_ptrace.md) |
| `EXIT_ZOMBIE`          | Z     | 已退出，等父进程回收                                                |
| `EXIT_DEAD`            | X     | 最终状态（回收中）                                                 |
| `TASK_IDLE`            | I     | 空闲内核线程（不计入负载）                                             |

## 状态转换

``` mermaid
stateDiagram-v2
    [*] --> RUNNING: fork 创建 加入运行队列
    RUNNING --> RUNNING: 被调度 或 时间片到被抢占
    RUNNING --> INTERRUPTIBLE: 等待事件 sleep read socket
    INTERRUPTIBLE --> RUNNING: 事件到达 或 信号
    RUNNING --> UNINTERRUPTIBLE: 等待磁盘 IO 内核锁
    UNINTERRUPTIBLE --> RUNNING: IO 完成
    RUNNING --> STOPPED: SIGSTOP
    STOPPED --> RUNNING: SIGCONT
    RUNNING --> ZOMBIE: exit
    ZOMBIE --> [*]: 父进程 wait
```

图中：任务在 **RUNNING（可运行/运行中）** 与各类**睡眠**之间转换；退出后变僵尸，直到父进程 `wait` 回收。

## 睡眠与唤醒

``` c
// 典型内核等待写法（概念）
set_current_state(TASK_INTERRUPTIBLE);
if (!condition)
    schedule();                       // 让出 CPU，直到被 wake_up
__set_current_state(TASK_RUNNING);
// 另一方：
wake_up_process(task);                // 或 wake_up(&wait_queue)，见 [等待队列](0806_Linux_Driver_WaitQueue.md)
```

内核用**等待队列**与 `wait_event()` 宏封装此模式，避免"丢失唤醒"。调度见 [CFS 与
EEVDF](0372_Linux_Kernel_Sched_CFS.md)。

## 观察

``` bash
ps -eo pid,stat,wchan:25,cmd | head          # STAT 与阻塞在哪个内核函数
cat /proc/<PID>/status | grep State
cat /proc/<PID>/stack                        # 内核栈（root）
cat /proc/loadavg                            # R + D 构成 load，见 [负载与 load average](0304_Linux_Perf_LoadAverage.md)
vmstat 1                                     # r 运行队列、b 阻塞(D) 数
```

`R` 与 `D` 的任务数量构成 **load average**；这也是 NFS 挂死导致 load 飙高的原因。

## 常见问题

| 现象             | 对应状态与处理                                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| `kill -9` 杀不掉  | 处于 D，等待 IO 完成；修复存储/网络；`TASK_KILLABLE` 的路径可被杀                                                             |
| 大量 Z           | 父进程不 wait，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)                                                    |
| 进程停在 T         | 被 `SIGSTOP` 或终端 Ctrl-Z，`kill -CONT`                                                                      |
| `hung_task` 日志 | D 状态超过 120s：`INFO: task xxx blocked for more than 120 seconds`，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md) |

## Reference

  - [内核 task
    states](https://elixir.bootlin.com/linux/latest/source/include/linux/sched.h)
  - `man 5 proc`
