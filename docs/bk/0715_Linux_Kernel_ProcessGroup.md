-----

| Title     | Linux Kernel ProcessGroup                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:46Z`                               |
| Updated @ | `2026-12-06T03:38:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/715) |

-----

# 进程组与会话

Unix 用**进程组（process group）**与**会话（session）**管理**作业控制**与**终端**：Shell 里
Ctrl-C 只终止前台作业，退出终端时后台任务收到 SIGHUP。理解它们是写**守护进程**、理解 `nohup`、`setsid` 和
tmux 的基础。作业控制用法见 [作业控制与后台运行](0213_Tools_Shell_JobControl.md)。

## 层次

``` mermaid
flowchart TD
    A["会话 Session SID 一个控制终端 tty"] --> B["前台进程组 FG 收终端输入与 Ctrl-C"]
    A --> C["后台进程组 BG 1"]
    A --> D["后台进程组 BG 2"]
    B --> E["进程 PID 组内 一个 或 多个 管道 a b c"]
    C --> F["进程"]
```

图中：一个会话含多个进程组，其中**至多一个前台进程组**，其余为后台；会话可以关联一个**控制终端**。

| 概念         | 说明                                           |
| ---------- | -------------------------------------------- |
| PID / PPID | 进程 ID / 父进程 ID                               |
| **PGID**   | 进程组 ID，等于组长（leader）的 PID                     |
| **SID**    | 会话 ID，等于会话首进程的 PID                           |
| 控制终端       | 会话的 tty，由会话首进程打开并成为控制终端                      |
| 前台/后台      | 终端驱动把键盘信号（SIGINT、SIGTSTP、SIGQUIT）发给**前台进程组** |

## 查看

``` bash
ps -eo pid,ppid,pgid,sid,tty,stat,cmd --forest | head
ps -o pid,pgid,sid,tty,cmd -p $$              # 当前 Shell
cat /proc/$$/stat | awk '{print "pid="$1, "ppid="$4, "pgrp="$5, "session="$6, "tty="$7, "tpgid="$8}'
# tpgid：终端的前台进程组 ID
```

## Shell 如何使用

  - 交互式 Shell 为每个\*\*作业（管道）\*\*创建新进程组：`cat f | grep x | wc -l` 三个进程在同一个
    PGID。
  - 前台作业：Shell 调用 `tcsetpgrp()` 把终端交给该进程组；Ctrl-C → 内核向**前台进程组**所有进程发
    SIGINT。
  - 后台作业 `cmd &`：组不是前台；若读终端会收到 `SIGTTIN`（停止），写终端受 `tostop`
    控制（`SIGTTOU`）。
  - Ctrl-Z → SIGTSTP 停止前台组；`fg`/`bg` 通过 `SIGCONT` 与 `tcsetpgrp` 恢复。

<!-- end list -->

``` bash
sleep 100 | cat &     # 同一进程组
jobs -p ; ps -o pid,pgid,cmd
kill -- -<PGID>       # 负号表示向整个进程组发送信号
```

## 终端关闭与 SIGHUP

终端（会话首进程 Shell）退出或终端断开时，内核向**会话首进程**发 SIGHUP，Shell
再转发给所有作业，因此后台任务随终端消失。避免方法：

``` bash
nohup ./job.sh > out.log 2>&1 &         # 忽略 SIGHUP，见 [nohup 与 disown](0251_Tools_Process_nohup.md)
setsid ./job.sh                         # 创建新会话，脱离控制终端
disown -h %1
tmux / screen                           # 终端复用器，见 [tmux](0051_Tools_Remote_tmux.md)
systemd-run --user ./job.sh             # 见 [systemd-run 与 scope](0561_Linux_systemd_Run.md)
```

## 创建守护进程（经典流程）

``` c
if (fork() > 0) _exit(0);        // 1 父进程退出，子进程不是组长
setsid();                         // 2 创建新会话，成为会话首进程，无控制终端
if (fork() > 0) _exit(0);        // 3 再 fork，确保不会再获得控制终端
chdir("/"); umask(0);             // 4 脱离工作目录
close(0); close(1); close(2);     // 5 关闭 / 重定向标准 fd 到 /dev/null
```

`setsid()` 的前提是调用者**不是进程组组长**，所以先 `fork`。现代做法是直接交给
[systemd](0187_Linux_systemd.md) 管理（`Type=simple`，不用自己 daemonize）。

## 系统调用

| 调用                                  | 作用            |
| ----------------------------------- | ------------- |
| `setpgid(pid, pgid)`                | 设置进程组         |
| `getpgrp()` / `getpgid()`           | 获取            |
| `setsid()` / `getsid()`             | 创建会话 / 获取 SID |
| `tcsetpgrp(fd, pgid)` / `tcgetpgrp` | 设置/获取终端前台进程组  |
| `kill(-pgid, sig)`                  | 向进程组发信号       |

## Reference

  - `man 7 credentials`、`man 2 setsid`
  - [Job control (GNU
    libc)](https://www.gnu.org/software/libc/manual/html_node/Job-Control.html)
