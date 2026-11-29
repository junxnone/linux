-----

| Title     | Tools Process Signal                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:54Z`                               |
| Updated @ | `2026-11-29T16:28:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/249) |

-----

# 信号详解

信号（signal）是内核或进程向另一个进程发送的**异步通知**，用来通知"发生了某件事"：用户按了
Ctrl+C、子进程退出、非法内存访问、有人要求你终止……每个信号有编号和默认处理动作，进程可以选择忽略、捕获或使用默认行为。命令层面的使用见
[kill](0019_Tools_Process_kill.md)，内核实现见
[信号机制](0370_Linux_Kernel_Signal.md)。

## 查看信号

``` bash
kill -l                  # 列出所有信号
trap -l                  # bash 内建，同样列出
man 7 signal             # 完整文档，见帮助系统文章
```

## 常用信号

| 编号    | 名称                | 默认动作          | 典型来源与含义              | 可否捕获   |
| ----- | ----------------- | ------------- | -------------------- | ------ |
| 1     | SIGHUP            | 终止            | 终端断开；守护进程常用于"重新加载配置" | 可以     |
| 2     | SIGINT            | 终止            | `Ctrl+C`             | 可以     |
| 3     | SIGQUIT           | 终止并 core dump | `Ctrl+\`             | 可以     |
| 6     | SIGABRT           | 终止并 core dump | `abort()`，程序自检失败     | 可以     |
| 9     | SIGKILL           | 终止            | 强制杀死，**内核直接执行**      | **不可** |
| 11    | SIGSEGV           | 终止并 core dump | 非法内存访问（段错误）          | 可以     |
| 13    | SIGPIPE           | 终止            | 向已关闭的管道/套接字写入        | 可以     |
| 14    | SIGALRM           | 终止            | `alarm()` 定时器到期      | 可以     |
| 15    | SIGTERM           | 终止            | `kill` 默认信号，请求优雅退出   | 可以     |
| 17    | SIGCHLD           | 忽略            | 子进程退出或状态变化           | 可以     |
| 18    | SIGCONT           | 继续            | 恢复被停止的进程（`fg`、`bg`）  | 可以     |
| 19    | SIGSTOP           | 停止            | 强制暂停                 | **不可** |
| 20    | SIGTSTP           | 停止            | `Ctrl+Z`             | 可以     |
| 10/12 | SIGUSR1 / SIGUSR2 | 终止            | 用户自定义，应用自己约定含义       | 可以     |

表后说明：编号以 x86/ARM 的 Linux 为准，个别架构不同，应使用名称而不是编号。`SIGKILL` 与 `SIGSTOP`
不能被捕获、阻塞或忽略。

## 信号的处理方式

``` mermaid
flowchart TD
    A[信号送达进程] --> B{进程是否阻塞该信号}
    B -->|是| C[挂起 pending，解除阻塞后再处理]
    B -->|否| D{是否设置了处理方式}
    D -->|默认| E["内核默认动作：终止 / core / 忽略 / 停止 / 继续"]
    D -->|忽略| F[丢弃]
    D -->|自定义 handler| G[执行用户的信号处理函数]
```

图中：

  - 进程对每个信号有三种选择：默认动作、忽略、自定义处理函数；`SIGKILL`/`SIGSTOP` 只能走默认。
  - 信号可被临时**阻塞**（blocked）：此时不丢失，处于挂起状态，解除阻塞后递送；标准信号不排队（同一信号多次到达可能只处理一次）。
  - 关键结论：想让进程"清理后退出"，应发 `SIGTERM`（并在程序里捕获）；`SIGKILL` 不给程序任何清理机会。

## 发送信号

``` bash
kill 1234                # 默认 SIGTERM(15)
kill -15 1234
kill -SIGHUP 1234        # 常用于让 nginx、sshd 等重新读配置
kill -9 1234             # 强制杀死（最后手段）
kill -0 1234             # 不发送，仅检测进程是否存在且有权限
kill -STOP 1234; kill -CONT 1234     # 暂停与恢复
pkill -f 'train.py'      # 按名字
killall nginx            # 按进程名杀所有同名进程
kill -- -1234            # 负号：向整个进程组 1234 发送
```

快捷键（终端驱动产生信号）：

| 按键       | 信号              |
| -------- | --------------- |
| `Ctrl+C` | SIGINT          |
| `Ctrl+\` | SIGQUIT         |
| `Ctrl+Z` | SIGTSTP         |
| `Ctrl+D` | 不是信号，是输入结束符 EOF |

## 优雅终止的建议顺序

``` bash
kill -TERM <pid>         # 1. 请求退出
sleep 10                 # 2. 等待
kill -0 <pid> 2>/dev/null && kill -KILL <pid>    # 3. 仍存活才强制杀死
```

直接 `kill -9` 的缺点：进程无法关闭文件、释放锁和临时文件，可能留下脏数据。

## 在 Shell 脚本里处理信号

``` bash
cleanup() { rm -f "$tmp"; }
trap cleanup EXIT
trap 'echo "got SIGINT"; exit 130' INT
trap 'reload_config' HUP
trap '' PIPE                 # 忽略 SIGPIPE
```

见 [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)。退出码约定：被信号 N
终止的进程，退出码为 `128 + N`（SIGKILL 为 137，SIGTERM 为
143，SIGSEGV 为 139）。

## systemd 中的信号

`systemctl stop` 先发 `SIGTERM`，超过 `TimeoutStopSec`（默认 90 秒）后发
`SIGKILL`；`systemctl reload` 通常发送 `SIGHUP` 或执行 `ExecReload`，见
[systemctl](0186_Tools_OS_systemctl.md)、[unit
文件编写](0254_Linux_systemd_Unit.md)。

## 常见问题

1.  **`kill -9` 杀不掉进程**：进程处于 `D` 状态（不可中断睡眠，等待 I/O），或已是僵尸（`Z`），见
    [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)。
2.  **子进程成了孤儿**：杀父进程不会自动杀子进程，向进程组发送信号 `kill -- -PGID`。
3.  **进程忽略 SIGTERM**：程序没有处理或卡死，需要 SIGKILL，并排查根因。
4.  **SIGPIPE 使程序静默退出**：管道另一端提前关闭，见 [管道](0185_Tools_Shell_Pipe.md)。
5.  **SIGHUP 终止后台任务**：终端关闭导致，使用 [nohup 与
    disown](0251_Tools_Process_nohup.md) 或
    [tmux](0051_Tools_Remote_tmux.md)。
6.  **实时信号**（34–64）：可排队、携带数据，应用较少。

## 相关文章

  - [kill](0019_Tools_Process_kill.md)
  - [作业控制](0213_Tools_Shell_JobControl.md)
  - [进程管理总览](0032_Tools_Process.md)
