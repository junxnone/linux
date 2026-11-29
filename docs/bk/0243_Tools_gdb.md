-----

| Title     | Tools gdb                                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:23Z`                               |
| Updated @ | `2026-11-29T16:28:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/243) |

-----

# gdb

gdb（GNU Debugger）是 Linux
下最常用的程序调试器，可以让程序在断点处暂停，查看变量、调用栈和内存，逐行执行，还能分析崩溃产生的
core 文件。崩溃分析的专题见 [gdb 调试](0350_Linux_Debug_gdb.md) 与 [core
dump](0349_Linux_Debug_CoreDump.md)，本文介绍基础用法。

## 前提：编译时带调试信息

``` bash
gcc -g -O0 app.c -o app        # -g 生成调试信息；-O0 关闭优化，行号和变量才准确
```

没有 `-g` 的程序只能看到汇编和函数名；开启高优化（`-O2`）时变量可能被优化掉（`<optimized out>`）。编译选项见
[gcc 与 make](0242_Tools_gcc.md)。

## 启动方式

``` bash
gdb ./app                      # 加载程序
gdb --args ./app arg1 arg2     # 带参数
gdb -p 1234                    # 附加到正在运行的进程（可能需要 sudo 或 ptrace 权限）
gdb ./app core                 # 分析 core 文件
gdb -q ./app                   # 安静模式，不打印版权信息
```

## 常用命令

| 命令（缩写）                                | 作用                                  |
| ------------------------------------- | ----------------------------------- |
| `run [args]`（`r`）                     | 启动程序                                |
| `break main`（`b`）                     | 在函数设断点；`b file.c:42` 在行设断点          |
| `tbreak`                              | 临时断点（命中一次后删除）                       |
| `info breakpoints`（`i b`）             | 查看断点                                |
| `delete N` / `disable N` / `enable N` | 删除 / 禁用 / 启用断点                      |
| `continue`（`c`）                       | 继续运行                                |
| `next`（`n`）                           | 单步执行，**不进入**函数                      |
| `step`（`s`）                           | 单步执行，**进入**函数                       |
| `finish`                              | 运行到当前函数返回                           |
| `until` / `advance LINE`              | 运行到某行                               |
| `print expr`（`p`）                     | 打印表达式，如 `p x`、`p *ptr`、`p arr[1]@5` |
| `display expr`                        | 每次停下时自动显示                           |
| `backtrace`（`bt`）                     | 调用栈；`bt full` 同时显示局部变量              |
| `frame N`（`f`）                        | 切换到第 N 层栈帧；`up` / `down`            |
| `info locals` / `info args`           | 局部变量 / 参数                           |
| `list`（`l`）                           | 显示源码                                |
| `watch var`                           | 数据断点：变量被修改时暂停                       |
| `x/8xw addr`                          | 检查内存：8 个、十六进制、4 字节字                 |
| `set var x = 5`                       | 修改变量                                |
| `quit`（`q`）                           | 退出                                  |

## 一次典型调试

``` text
$ gdb -q ./app
(gdb) break process_data
Breakpoint 1 at 0x1189: file app.c, line 12.
(gdb) run input.txt
Breakpoint 1, process_data (buf=0x5555..., len=10) at app.c:12
(gdb) next
(gdb) print len
$1 = 10
(gdb) print *buf@len
(gdb) watch total
(gdb) continue
Hardware watchpoint 2: total
Old value = 0
New value = 5
(gdb) bt
(gdb) finish
```

``` mermaid
flowchart TD
    A["gdb ./app"] --> B["break 设置断点"]
    B --> C["run 启动"]
    C --> D{命中断点或信号}
    D --> E["检查：bt / print / info locals"]
    E --> F{继续方式}
    F -->|"next / step"| D
    F -->|continue| D
    F -->|"finish"| D
    F -->|quit| G[结束]
```

图中：

  - 流程是"设置断点 → 运行 → 暂停检查 → 单步或继续"的循环，直到定位到问题。
  - 程序因 SIGSEGV 等信号崩溃时，gdb 会自动停在出错位置，`bt` 立刻能看到调用栈。
  - 关键结论：先看 `bt` 找到崩溃位置，再检查该帧的变量。

## 条件断点与命令

``` text
(gdb) break app.c:30 if i == 100          # 条件断点
(gdb) commands 1                          # 断点命中时自动执行命令
> silent
> printf "i=%d\n", i
> continue
> end
(gdb) catch syscall write                 # 系统调用断点
(gdb) handle SIGUSR1 nostop noprint pass  # 信号处理策略
(gdb) set pagination off
(gdb) set print pretty on
(gdb) info threads                        # 多线程：线程列表
(gdb) thread 2                            # 切换线程
(gdb) thread apply all bt                 # 所有线程的栈
```

## TUI 与配置

``` text
(gdb) layout src                          # 分屏显示源码（Ctrl+x a 切换）
(gdb) tui enable
```

`~/.gdbinit` 示例：

``` text
set pagination off
set print pretty on
set history save on
set confirm off
```

更友好的前端：`gdb-dashboard`、`pwndbg`、`gef`；图形界面可用 VS Code 的 C/C++ 调试（底层调用
gdb），或 `cgdb`。

## 调试已运行的进程

``` bash
pgrep -a myservice
sudo gdb -p $(pgrep myservice)
(gdb) thread apply all bt                 # 查看卡在哪里
(gdb) detach                              # 脱离，进程继续运行
```

附加受 `ptrace_scope` 限制：`cat /proc/sys/kernel/yama/ptrace_scope` 为 1
时只能附加自己的子进程，用 `sudo` 或调整 sysctl，见 [sysctl
参数](0357_Linux_Kernel_sysctl.md)。

## 其他相关工具

| 工具         | 用途                                                 |
| ---------- | -------------------------------------------------- |
| `strace`   | 看系统调用，不需要源码，见 [strace](0343_Tools_Trace_strace.md) |
| `valgrind` | 内存错误检查，见 [valgrind](0319_Tools_valgrind.md)        |
| `rr`       | 录制并确定性重放                                           |
| `lldb`     | LLVM 的调试器，命令类似                                     |

## 常见问题

1.  **`No symbol table is loaded`**：没有 `-g`，重新编译。
2.  **断点位置不准或变量 `optimized out`**：使用 `-O0`。
3.  **`ptrace: Operation not permitted`**：权限不足，见上文 `ptrace_scope`，或容器中缺
    `SYS_PTRACE`。
4.  **程序读取 stdin 时无法交互**：用 `run < input.txt`，或附加到进程。
5.  **调试多进程程序**：`set follow-fork-mode child` 跟踪子进程。

## 相关文章

  - [gcc 与 make](0242_Tools_gcc.md)
  - [ulimit](0041_Tools_OS_ulimit.md)（core 文件大小限制）
  - [core dump](0349_Linux_Debug_CoreDump.md)
