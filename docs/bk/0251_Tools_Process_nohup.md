-----

| Title     | Tools Process nohup                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:29:04Z`                               |
| Updated @ | `2026-11-29T16:29:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/251) |

-----

# nohup 与 disown

通过 ssh 或终端启动的长任务，一旦终端关闭，Shell 会向它发送 SIGHUP，任务就被杀掉。`nohup` 和 `disown`
是让任务**在退出登录后继续运行**的两种基本方法。

## 问题的来源

``` mermaid
flowchart LR
    A[关闭终端或 ssh 断开] --> B[内核向会话首进程 Shell 发 SIGHUP]
    B --> C[Shell 向其作业发送 SIGHUP]
    C --> D[作业被终止]
```

图中：

  - 终端断开会导致控制终端挂起（hangup），Shell 收到 SIGHUP 后再转发给它启动的后台作业。
  - 作业默认遇 SIGHUP 终止，因此长任务会中途消失。
  - 解决思路：让作业忽略 SIGHUP（nohup），或让它不再属于 Shell
    的作业表（disown），或脱离终端（setsid、tmux、systemd）。

## nohup：启动时忽略 SIGHUP

``` bash
nohup ./long_task.sh &                       # 输出写入 nohup.out
nohup ./long_task.sh > out.log 2>&1 &        # 推荐：显式重定向
nohup python3 train.py --epochs 100 > train.log 2>&1 &
echo $!                                      # 打印后台进程 PID
```

要点：

  - `nohup` 让命令忽略 SIGHUP；如果 stdout 是终端，输出自动追加到 `nohup.out`。
  - 末尾的 `&` 放入后台，否则仍然占用前台。
  - 推荐同时重定向 stdout 和 stderr，并让 stdin 脱离终端：`nohup cmd > log 2>&1 <
    /dev/null &`，重定向见 [重定向](0183_Tools_Shell_Redirect.md)。

## disown：对已运行的作业补救

忘了加 nohup 的任务怎么办？

``` bash
./long_task.sh                    # 已经在前台跑了
# 按 Ctrl+Z 暂停
bg                                # 放到后台继续运行
disown -h %1                      # 标记：退出时不向它发送 SIGHUP
# 或 disown %1 把它从作业表中移除
exit                              # 此时可以放心退出
```

| 命令             | 作用                                   |
| -------------- | ------------------------------------ |
| `disown %1`    | 从作业表移除，Shell 退出时不再管它（也不会被 `jobs` 看到） |
| `disown -h %1` | 保留在作业表，但 Shell 退出时**不发送 SIGHUP**     |
| `disown -a`    | 对所有作业                                |
| `disown -r`    | 仅对运行中的作业                             |

作业控制命令（`jobs`、`bg`、`fg`）见 [作业控制](0213_Tools_Shell_JobControl.md)。

**注意**：disown 只解决"Shell 转发 SIGHUP"的问题。若进程的输出仍指向已关闭的终端，之后写入会报错或收到
SIGPIPE/SIGHUP 并死亡。所以长任务**应先重定向输出**。

## setsid：创建新会话

``` bash
setsid ./long_task.sh > out.log 2>&1 < /dev/null &
```

`setsid` 让进程运行在新的会话中，没有控制终端，因此不会收到终端的 SIGHUP。

## 方法对比

| 方法                                                                        | 时机    | 重新连接查看交互         | 适用                                         |
| ------------------------------------------------------------------------- | ----- | ---------------- | ------------------------------------------ |
| `nohup cmd &`                                                             | 启动时   | 否，只能看日志          | 简单的一次性任务                                   |
| `disown`                                                                  | 运行后补救 | 否                | 忘记加 nohup 时                                |
| `setsid`                                                                  | 启动时   | 否                | 脚本里启动脱离终端的进程                               |
| [tmux](0051_Tools_Remote_tmux.md) / [screen](0237_Tools_Remote_screen.md) | 启动前   | **是**，可重新 attach | 需要交互或观察进度                                  |
| [systemd](0187_Linux_systemd.md) 服务 / `systemd-run`                       | 任意    | 通过 journal 查看    | 长期服务、需要自动重启                                |
| [crontab](0071_Tools_TaskSchedule_crontab.md) / `at`                      | 定时    | 否                | 计划任务，见 [at](0037_Tools_TaskSchedule_at.md) |

``` bash
systemd-run --user --unit=mytask ./long_task.sh       # 作为临时用户服务运行
journalctl --user -u mytask -f                        # 看日志，见 journalctl 文章
```

## 查看与管理后台任务

``` bash
pgrep -af long_task                 # 找进程
ps -o pid,ppid,stat,etime,cmd -C python3
tail -f train.log                   # 追踪日志，见 cat less head tail 文章
kill -TERM <pid>                    # 结束，见信号详解
ls -l /proc/<pid>/fd                # 查看它正打开的文件，输出指向哪
```

被 nohup 的进程的父进程会变成 PID 1（systemd），见
[僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)。

## 常见问题

1.  **`nohup: ignoring input and appending output to
    'nohup.out'`**：这是提示信息，不是错误；用重定向可消除。
2.  **退出后任务还是没了**：忘了 `&` 放入后台，或进程写已关闭的终端。重定向输出并加 `< /dev/null`。
3.  **nohup.out 越来越大**：重定向到日志并配合
    [logrotate](0276_Tools_OS_logrotate.md)。
4.  **`disown` 后看不到作业了**：正常，用 `pgrep`/`ps` 找；可以用 `disown -h` 保留作业表。
5.  **需要在远程长期运行并随时查看**：使用 tmux 而不是 nohup。
6.  **想让任务开机自启**：写成 systemd 服务，见
    [开机自启](0256_Linux_systemd_Autostart.md)。

## 相关文章

  - [作业控制](0213_Tools_Shell_JobControl.md)
  - [信号详解](0249_Tools_Process_Signal.md)
  - [进程管理总览](0032_Tools_Process.md)
