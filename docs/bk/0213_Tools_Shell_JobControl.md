-----

| Title     | Tools Shell JobControl                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:03Z`                               |
| Updated @ | `2026-11-29T16:13:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/213) |

-----

# 作业控制

作业控制（job control）让你在一个终端里同时管理多个任务：把命令放到后台、暂停、恢复、切回前台。适合在没有 tmux
的情况下临时处理长时间任务。

## 前台与后台

| 操作       | 说明                                   |
| -------- | ------------------------------------ |
| `cmd`    | 前台运行，占用终端，直到结束                       |
| `cmd &`  | 后台运行，立即返回提示符                         |
| `Ctrl+C` | 向前台作业发送 SIGINT，终止                    |
| `Ctrl+Z` | 向前台作业发送 SIGTSTP，**暂停**并放入后台（stopped） |
| `bg`     | 让已暂停的作业在后台继续运行                       |
| `fg`     | 把后台作业调回前台                            |
| `jobs`   | 列出当前 Shell 的作业                       |

``` bash
sleep 300 &            # [1] 12345
jobs                   # [1]+  Running   sleep 300 &
fg %1                  # 调回前台
# 按 Ctrl+Z 暂停
bg %1                  # 在后台继续运行
kill %1                # 终止作业 1
```

## 作业状态流转

``` mermaid
stateDiagram-v2
    [*] --> Foreground: cmd
    [*] --> Background: cmd &
    Foreground --> Stopped: Ctrl+Z
    Stopped --> Background: bg
    Stopped --> Foreground: fg
    Background --> Foreground: fg
    Foreground --> [*]: 结束 或 Ctrl+C
    Background --> [*]: 结束 或 kill
```

图中：

  - 三种状态：前台运行、后台运行、已暂停（Stopped）。
  - 箭头上的文字是触发动作；注意 Stopped 的作业**不消耗 CPU**，需要 `bg` 或 `fg` 才继续。
  - 关键结论：忘了加 `&` 的长任务，可以 `Ctrl+Z` 然后 `bg` 补救。

## 作业标识

`%` 开头引用作业，用于 `fg`、`bg`、`kill`：

| 写法          | 含义             |
| ----------- | -------------- |
| `%1`        | 作业号 1          |
| `%+` 或 `%%` | 当前作业（最近操作的）    |
| `%-`        | 上一个作业          |
| `%name`     | 命令以 name 开头的作业 |
| `%?str`     | 命令中包含 str 的作业  |

`jobs -l` 同时显示 PID，`jobs -p` 只输出 PID。

## 后台进程的输出

后台进程依然会向终端输出，打乱你的输入。通常重定向到文件：

``` bash
long_cmd > out.log 2>&1 &
```

重定向见 [重定向](0183_Tools_Shell_Redirect.md)。

## 退出终端后任务会怎样

关闭终端时，Shell 会向其作业发送 SIGHUP，默认导致它们终止。让任务在退出后继续运行：

| 方法                | 说明                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------- |
| `nohup cmd &`     | 忽略 SIGHUP，输出写入 `nohup.out`                                                                |
| `disown -h %1`    | 把已运行的作业从 Shell 的作业表移除，不再发送 SIGHUP                                                         |
| `setsid cmd`      | 在新会话中运行，脱离终端                                                                              |
| `tmux` / `screen` | 终端复用器，会话可随时重新连接，见 [tmux](0051_Tools_Remote_tmux.md)、[screen](0237_Tools_Remote_screen.md) |
| systemd 服务        | 长期运行的服务用 unit 管理，见 [systemd](0187_Linux_systemd.md)                                       |

详细介绍见 [nohup 与 disown](0251_Tools_Process_nohup.md)。

## wait：等待后台作业

``` bash
cmd1 & cmd2 &
wait                   # 等所有后台作业结束
wait $!                # 等最近一个后台作业，并得到它的退出码
```

脚本中常用此模式并行处理再汇总。

## 与 `jobs` 命令的其他说明

  - 作业表是**每个 Shell 独立**的：新开的终端看不到别的终端的作业，需要 `ps` 或 `pgrep`。
  - 本站另有任务调度工具 [jobs](0047_Tools_TaskSchedule_jobs.md)，内容与调度命令
    `at`、`batch` 相关，请注意区分。

## 常见问题

1.  **`fg: no current job`**：当前 Shell 没有作业；作业可能在别的终端启动。
2.  **按 Ctrl+Z 后进程没继续**：Stopped 状态，需要 `bg` 或 `fg`。
3.  **后台任务需要读 stdin 会被停止**：后台作业读取终端会收到 SIGTTIN 而暂停，改用重定向输入。
4.  **退出终端提示 "There are stopped jobs"**：还有暂停作业，再执行一次 exit 会强制结束它们。

## 相关文章

  - [kill](0019_Tools_Process_kill.md)
  - [进程管理总览](0032_Tools_Process.md)
  - [信号详解](0249_Tools_Process_Signal.md)
