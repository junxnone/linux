-----

| Title     | Tools Process Zombie                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:59Z`                               |
| Updated @ | `2026-11-29T16:28:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/250) |

-----

# 僵尸进程与孤儿进程

进程退出后并不会立刻从系统中消失：内核要保留它的退出状态，等父进程来取。因此会出现两类容易被误解的进程——**僵尸进程**（已死但未被回收）和**孤儿进程**（父进程先死了）。

## 进程的生命周期

``` mermaid
stateDiagram-v2
    [*] --> Running: fork 创建
    Running --> Zombie: 退出 exit，父进程尚未 wait
    Zombie --> [*]: 父进程调用 wait 回收
    Running --> Orphan: 父进程先退出
    Orphan --> Running: 被 PID 1 或 subreaper 收养
    Running --> [*]: 退出后被收养者回收
```

图中：

  - 进程退出后进入 \*\*Zombie（僵尸）\*\*状态：几乎所有资源已释放，只留下进程表里的一条记录（PID、退出码、资源使用统计）。
  - 父进程调用 `wait()`/`waitpid()` 取走退出状态后，这条记录才消失。
  - 父进程先退出时，子进程成为 **Orphan（孤儿）**，由 PID 1（systemd）或最近的 subreaper
    收养，并最终被回收，所以孤儿进程通常无害。

## 对比

| 项目      | 僵尸进程               | 孤儿进程           |
| ------- | ------------------ | -------------- |
| 本质      | 子进程已终止，父进程未回收      | 子进程仍在运行，父进程已退出 |
| 状态码     | `Z`（`<defunct>`）   | 正常运行（`R`/`S`）  |
| 占用资源    | 几乎无，仅占一个 PID 和进程表项 | 正常占用           |
| 危害      | 大量积累会耗尽 PID        | 通常无害，被 init 收养 |
| 能否 kill | 不能（已经死了）           | 可以             |
| 解决      | 让父进程回收，或终止父进程      | 不需要处理          |

## 识别僵尸进程

``` bash
ps aux | awk '$8 ~ /^Z/ {print}'                    # STAT 列以 Z 开头
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'          # 同时显示父进程
top                                                  # 摘要行中 "zombie" 数
```

输出示例：

``` text
 5678  1234 Z    [worker] <defunct>
```

含义：PID 5678 是僵尸，它的父进程是 PID 1234。命令名带 `<defunct>`。

## 处理僵尸进程

僵尸进程**本身杀不掉**（`kill -9` 无效），因为它已经终止，要做的是让父进程回收它：

1.  **通知父进程回收**：向父进程发送 SIGCHLD，有的程序会因此调用 wait：
    
    ``` bash
    kill -SIGCHLD 1234      # 1234 是僵尸的父进程 PID
    ```

2.  **重启或终止父进程**：父进程退出后，僵尸成为孤儿，被 PID 1 收养并立即回收：
    
    ``` bash
    kill -TERM 1234
    ```

3.  **根本修复**：修改父进程代码，正确处理子进程退出（见下）。

少量短暂的僵尸进程属正常现象，不必处理；**数量持续增长**才说明父进程有缺陷。

## 如何避免产生僵尸进程

在程序中：

  - 父进程调用 `wait()` / `waitpid()` 回收子进程。
  - 或设置 `signal(SIGCHLD, SIG_IGN)`，让内核自动回收。
  - 或使用"双 fork"让孙进程被 init 收养（守护进程化的传统做法）。

在 Shell 脚本中：

``` bash
cmd1 & cmd2 &
wait                      # 等待所有后台子进程，回收状态
```

在容器中：**容器里的 PID 1 往往不是 init**，没有回收孤儿的能力，会积累僵尸。解决：使用 `docker run
--init`（即 tini），或在镜像中使用 `tini`/`dumb-init` 作为入口，见 [Docker
基础](0295_Linux_Container_Docker.md)。

## 孤儿进程与守护进程

守护进程（daemon）正是"有意变成孤儿"：脱离终端和父进程，由 init 管理。现代做法是交给 systemd，不再手工
daemonize，见 [systemd](0187_Linux_systemd.md)。

`nohup`、`setsid` 也是类似思路，见 [nohup 与 disown](0251_Tools_Process_nohup.md)。

## 查看进程树关系

``` bash
pstree -p -s 5678           # 查看僵尸的祖先链
ps -o pid,ppid,stat,cmd -p 5678,1234
```

见 [ps 与 pstree](0246_Tools_Process_ps.md)。

## 其他"杀不掉"的进程

| 状态         | 原因                     | 处理                                                   |
| ---------- | ---------------------- | ---------------------------------------------------- |
| `Z` 僵尸     | 已终止，等待回收               | 处理父进程                                                |
| `D` 不可中断睡眠 | 在内核中等待 I/O（磁盘、NFS 失联等） | 修复底层 I/O 问题；极端情况重启，见 [NFS](0238_Tools_Remote_NFS.md) |
| `T` 已停止    | 收到 SIGSTOP/SIGTSTP     | `kill -CONT`                                         |

## 常见问题

1.  **僵尸进程占用内存吗？**：几乎不占，只占 PID 号和少量内核结构；危害在于 PID
    耗尽（`/proc/sys/kernel/pid_max`，通常 4194304 或 32768）。
2.  **为什么 `kill -9` 不能杀僵尸？**：它已经死了，信号无人接收。
3.  **重启系统才能清除吗？**：不需要，处理父进程即可。
4.  **监控**：对僵尸数设置告警，如 `ps -eo stat | grep -c '^Z'`。

## 相关文章

  - [进程管理总览](0032_Tools_Process.md)
  - [信号详解](0249_Tools_Process_Signal.md)
  - [kill](0019_Tools_Process_kill.md)
  - [fork exec clone](0368_Linux_Kernel_ForkExecClone.md)
