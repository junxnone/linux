-----

| Title     | Tools Process State                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:18Z`                               |
| Updated @ | `2026-12-06T03:07:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/560) |

-----

# 进程状态 D 与 Z

`ps`、`top` 的 STAT 列显示进程状态。多数时候是 R（运行）与 S（睡眠），但 **D（不可中断睡眠）** 和 **Z（僵尸）**
意味着需要关注的问题。进程概念见 [进程管理总览](0032_Tools_Process.md)。

## 状态一览

| 状态 | 含义                        | 能否被 kill            |
| -- | ------------------------- | ------------------- |
| R  | 运行或可运行（在运行队列）             | 可以                  |
| S  | 可中断睡眠，等待事件                | 可以                  |
| D  | **不可中断睡眠**，通常在等待磁盘/网络 I/O | **不能**（SIGKILL 也无效） |
| T  | 被停止（SIGSTOP / Ctrl-Z）或被追踪 | 可以（先 SIGCONT）       |
| Z  | 僵尸：已退出，等待父进程回收            | 已经死了，无法 kill        |
| I  | 空闲内核线程                    | —                   |

附加标志：`s` 会话首进程、`+` 前台、`l` 多线程、`<` 高优先级、`N` 低优先级。

## D 状态

``` bash
ps -eo pid,stat,wchan:30,cmd | awk '$2 ~ /^D/'
top -bn1 | awk 'NR>7 && $8=="D"'
cat /proc/PID/wchan; sudo cat /proc/PID/stack
```

**成因**：进程在内核中等待不可被打断的操作，如：

  - NFS、网络存储无响应（软/硬挂载 `hard`）；
  - 磁盘故障、设备超时、存储链路抖动；
  - 内核锁、驱动 bug。

**影响**：D 状态进程计入 **load average**，所以 CPU 空闲而 load 很高，往往就是 D 状态过多，见 [负载与
load average](0304_Linux_Perf_LoadAverage.md)。

**处理**：

1.  用 `wchan` / `stack` 找到阻塞点（如 `nfs_wait`、`io_schedule`）。
2.  恢复根因：修复存储/网络、卸载 `umount -f -l`、重新连通 NFS。
3.  实在不行重启——`kill -9` 对 D 无效，因为它不响应信号。
4.  预防：NFS 使用 `soft,timeo,retrans` 或 `intr`；配置 `hung_task_timeout_secs`
    检测，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。

## Z 状态

``` bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
```

子进程退出后，内核保留其退出码，直到父进程调用 `wait()` 回收。父进程没有回收就成为僵尸。僵尸**不占 CPU 与内存**，只占一个
PID 与进程表项；大量僵尸会耗尽 PID。

**处理**：

``` bash
kill -CHLD <父进程PID>      # 提醒父进程回收，可能有效
kill <父进程PID>             # 父进程退出后，僵尸变孤儿，由 init(1) 回收
```

详见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)。

## 状态转换

``` mermaid
flowchart LR
    R["R 运行"] -->|等待事件| S["S 睡眠"]
    R -->|等待 IO| D["D 不可中断"]
    S -->|事件到达| R
    D -->|IO 完成| R
    R -->|SIGSTOP| T["T 停止"]
    T -->|SIGCONT| R
    R -->|exit| Z["Z 僵尸"]
    Z -->|父进程 wait| X["消失"]
```

图中：D 只能等 I/O 完成才能回到 R，不响应信号；Z 只能等父进程 `wait` 才会消失。

## Reference

  - `man ps` 的 PROCESS STATE CODES 一节
