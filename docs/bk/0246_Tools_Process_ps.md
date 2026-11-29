-----

| Title     | Tools Process ps                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:38Z`                               |
| Updated @ | `2026-11-29T16:28:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/246) |

-----

# ps 与 pstree

`ps` 显示**某一时刻**的进程快照；`pstree` 以树形展示进程的父子关系。需要持续观察时用
[top](0009_Tools_Process_top.md) 或 [htop](0247_Tools_Process_htop.md)。

## ps 的两种风格

`ps` 兼容 BSD 与 UNIX 两种选项风格，**不带短横线是 BSD 风格**：

``` bash
ps                    # 当前终端下的进程
ps aux                # BSD：所有用户(a)、包含无终端进程(x)、面向用户的格式(u)
ps -ef                # UNIX：所有进程(-e)、完整格式(-f)
ps -eLf               # 同上并显示线程(-L)
ps -p 1234 -o pid,ppid,etime,cmd     # 指定进程与输出列
ps -u alice           # 某用户的进程
ps -C nginx           # 按命令名
ps --forest -e        # 带树形缩进
```

## 输出列说明（ps aux）

``` text
USER   PID %CPU %MEM    VSZ   RSS TTY   STAT START   TIME COMMAND
root     1  0.0  0.1 168516 11300 ?     Ss   Nov28   0:03 /sbin/init
```

| 列            | 含义                             |
| ------------ | ------------------------------ |
| USER         | 进程属主                           |
| PID          | 进程 ID                          |
| %CPU / %MEM  | CPU / 内存使用百分比（CPU 是进程生命周期内的平均） |
| VSZ          | 虚拟内存大小（KiB）                    |
| RSS          | 常驻内存，实际占用的物理内存（KiB）            |
| TTY          | 控制终端；`?` 表示无终端（守护进程）           |
| STAT         | 进程状态，见下表                       |
| START / TIME | 启动时刻 / 累计占用的 CPU 时间            |
| COMMAND      | 命令行                            |

## 进程状态（STAT）

| 代码  | 含义                                               |
| --- | ------------------------------------------------ |
| `R` | 运行或可运行（在运行队列中）                                   |
| `S` | 可中断睡眠，等待事件                                       |
| `D` | 不可中断睡眠，通常在等 I/O，无法被信号杀死                          |
| `T` | 被停止（Ctrl+Z 或调试）                                  |
| `Z` | 僵尸进程，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md) |
| `I` | 空闲的内核线程                                          |

附加字符：`s` 会话首进程、`l` 多线程、`+` 前台进程组、`<` 高优先级、`N` 低优先级（见 [nice
renice](0248_Tools_Process_nice.md)）。大量 `D` 状态的进程通常说明磁盘或网络存储有问题，见
[iostat](0045_Tools_OS_iostat.md)。

## 自定义输出与排序

``` bash
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%cpu | head -10     # CPU 占用最高
ps -eo pid,user,rss,cmd --sort=-rss | head                                  # 内存占用最高
ps -eo pid,etime,cmd -C sshd                                                # 运行时长
ps -o pid,nlwp -p 1234                                                      # 线程数
ps -eo stat,pid,cmd | awk '$1 ~ /^Z/'                                       # 僵尸进程
ps -o pid= -p 1234                                                          # 不带表头，便于脚本
```

`-o` 指定输出列，`--sort=-xxx` 降序排序；常用字段：`pid ppid uid user %cpu %mem rss vsz
stat etime time nice pri psr(所在 CPU) wchan(内核等待点) cmd`。

## 查找进程

``` bash
pgrep nginx                 # 按名称找 PID
pgrep -a -u alice python    # 同时显示命令行
pgrep -f 'train.py'         # 匹配完整命令行
pidof sshd
pkill -f 'train.py'         # 按名称/命令行发信号，见 kill 文章
ps aux | grep '[n]ginx'     # 方括号技巧：避免 grep 自己出现在结果中
```

发送信号见 [kill](0019_Tools_Process_kill.md)，信号含义见
[信号详解](0249_Tools_Process_Signal.md)。

## pstree

``` bash
pstree                      # 树形显示
pstree -p                   # 显示 PID
pstree -ap                  # 显示参数和 PID
pstree -u alice             # 某用户的进程
pstree -s 1234              # 显示该进程的祖先链
```

``` text
systemd─┬─sshd───sshd───sshd───bash───pstree
        ├─cron
        └─nginx───nginx
```

``` mermaid
flowchart TD
    A["systemd (PID 1)"] --> B[sshd]
    B --> C["sshd 会话"]
    C --> D[bash]
    D --> E["pstree 自身"]
    A --> F[cron]
    A --> G[nginx master]
    G --> H[nginx worker]
```

图中：

  - 每个进程都由父进程创建，最终追溯到 PID 1（systemd/init）。
  - 沿着树可以快速判断"这个进程是谁启动的"，例如某个异常进程来自哪个服务或登录会话。
  - 父进程退出后，子进程会被 PID 1（或最近的 subreaper）收养。

## /proc 里的进程信息

`ps` 的信息来自 `/proc/<pid>/`：

``` bash
cat /proc/1234/cmdline | tr '\0' ' '      # 命令行
ls -l /proc/1234/exe                       # 可执行文件
ls -l /proc/1234/cwd                       # 当前目录
cat /proc/1234/status                      # 状态、内存、线程等
ls /proc/1234/fd | wc -l                   # 打开的文件描述符数量
```

见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

## 常见问题

1.  **`ps aux | grep xxx` 总包含 grep 自己**：用 `pgrep` 或 `grep '[x]xx'`。
2.  **%CPU 与 top 不一致**：ps 是整个生命周期的平均值，top 是最近一个周期的瞬时值。
3.  **COMMAND 被截断**：加 `-ww` 不限宽度。
4.  **内存统计难以理解**：RSS 含共享库，多个进程相加会重复计算，精确统计用 `smem`，见 [slabtop 与
    smem](0317_Tools_OS_slabtop.md)。
5.  **进程名显示为 `[kworker/0:1]`**：方括号表示内核线程。

## 相关文章

  - [进程管理总览](0032_Tools_Process.md)
  - [top](0009_Tools_Process_top.md)、[kill](0019_Tools_Process_kill.md)
  - [taskset](0034_Tools_Process_taskset.md)
