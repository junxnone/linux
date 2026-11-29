-----

| Title     | Linux Debug gdb                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:31Z`                               |
| Updated @ | `2026-11-29T17:35:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/350) |

-----

# gdb 调试

[gdb](0243_Tools_gdb.md) 一文介绍了基本命令。本文聚焦**崩溃与卡死分析的实战**：用 gdb 分析 [core
dump](0349_Linux_Debug_CoreDump.md)、附加到运行中的进程查看线程状态、定位段错误与死锁、处理多线程与没有源码的程序，以及常用的高级技巧（条件断点、watchpoint、Python
脚本）。

## 分析崩溃：core 文件

``` bash
gdb ./myprog core                   # 可执行文件 + core
gdb -q -batch -ex 'bt full' -ex 'thread apply all bt' ./myprog core > crash.txt     # 批处理：一次性输出结果，便于记录/分享
coredumpctl gdb                     # systemd-coredump 环境，见 core dump 文章
```

典型流程：

``` mermaid
flowchart TD
    A["gdb 加载 core"] --> B["看终止信号与崩溃位置"]
    B --> C["bt 调用栈：崩溃点与调用链"]
    C --> D["切换栈帧 frame N 查看局部变量 info locals 打印变量"]
    D --> E{"变量异常？"}
    E -->|"空指针 野指针 越界下标"| F["定位直接原因 回到代码找来源"]
    E -->|"看起来都正常"| G["怀疑内存被更早破坏：检查相邻对象 用 valgrind ASan 复现"]
    F --> H["thread apply all bt 检查其他线程是否与之相关"]
    G --> H
```

图中：

  - 先找到**直接原因**（空指针、越界），再往回追溯**根源**（谁把指针置空、谁写越界）。
  - 堆内存被破坏的崩溃常出现在不相关的位置（如 `malloc` 内部），栈本身指向的不是真凶，需要借助
    [valgrind](0319_Tools_valgrind.md) 或 AddressSanitizer 复现。
  - 多线程程序要同时看所有线程的栈。

### 常用命令（崩溃分析）

| 命令                                              | 作用                        |
| ----------------------------------------------- | ------------------------- |
| `bt` / `bt full`                                | 调用栈 / 附带局部变量              |
| `bt -N`                                         | 只显示最内 N 层                 |
| `frame N`、`up`、`down`                           | 切换栈帧                      |
| `info locals`、`info args`                       | 当前帧的局部变量/参数               |
| `p expr`、`p *ptr`、`p arr[0]@10`、`p/x val`       | 打印表达式、解引用、数组前 10 个、十六进制   |
| `ptype var`、`whatis var`                        | 类型信息                      |
| `x/16xb addr`、`x/4gx $sp`、`x/s str`、`x/10i $pc` | 检查内存（字节/8 字节十六进制/字符串/反汇编） |
| `info registers`、`p $pc`、`p $sp`                | 寄存器                       |
| `info sharedlibrary`                            | 加载的共享库（检查是否找到符号）          |
| `info threads`、`thread N`、`thread apply all bt` | 线程列表/切换/所有线程栈             |
| `list`、`info source`、`info line`                | 源码相关                      |
| `disassemble /s`                                | 反汇编并混合源码                  |
| `info proc mappings`                            | 进程内存映射（core 中保留）          |

## 分析卡死/无响应进程

不让进程终止，直接 attach：

``` bash
sudo gdb -p 1234 -batch -ex 'thread apply all bt' -ex detach 2>/dev/null      # 一次性输出所有线程栈后脱离
sudo gdb -p 1234                                                              # 交互
(gdb) thread apply all bt                  # 看每个线程卡在哪里
(gdb) info threads
(gdb) detach                               # 让进程继续运行
(gdb) quit
```

读取栈判断卡死原因：

| 栈顶出现                                                  | 含义        | 下一步                                                                                                         |
| ----------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------- |
| `futex_wait`、`pthread_mutex_lock`、`pthread_cond_wait` | 等待锁/条件变量  | 找持有该锁的线程；多个线程互相等待则是**死锁**，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)                                         |
| `read`、`recvfrom`、`poll`、`epoll_wait`、`connect`       | 等待 I/O/对端 | 看 fd 对应什么（`ls -l /proc/PID/fd`），对端是否响应，见 [lsof](0252_Tools_Process_lsof.md)、[ss](0266_Tools_Networks_ss.md) |
| `nanosleep`、`sleep`                                   | 在睡眠       | 是否预期                                                                                                        |
| 死循环在某函数                                               | CPU 100%  | 多次采样栈，看是否总在同一位置，见 [perf top](0339_Tools_Perf_perftop.md)                                                    |
| `__lll_lock_wait` 等                                   | 同样是锁等待    |                                                                                                             |

死锁时的经典证据：**线程 A 持有锁 1 等待锁 2，线程 B 持有锁 2 等待锁 1**；gdb 中用 `thread N`
切换，`frame` 看 `mutex` 的 `__owner` 字段确定持有者：

``` text
(gdb) frame 3
(gdb) p *mutex           # 查看 __owner（持有者线程 ID）和 __lock
(gdb) p mutex->__data.__owner
```

低成本替代：`pstack PID`（`apt install gdb`/`pstack`）、`eu-stack -p
PID`（elfutils，更轻量不中断进程太久）。

## 断点、观察点与条件

``` text
(gdb) break app.c:42 if i == 1000          # 条件断点
(gdb) tbreak main                          # 临时断点
(gdb) watch total                          # 变量被修改时停下（硬件观察点），定位"谁改了这个值"
(gdb) rwatch x / awatch x                  # 读 / 读写时停下
(gdb) watch *(int *)0x7fffffffe000         # 监视内存地址
(gdb) catch syscall write                  # 系统调用断点
(gdb) catch signal SIGSEGV
(gdb) handle SIGUSR1 nostop noprint pass
(gdb) commands 1                           # 断点命中时执行命令
> bt 3
> continue
> end
(gdb) display/i $pc                        # 每次停下显示当前指令
(gdb) set var x = 5                        # 修改变量
(gdb) call func(3)                         # 调用函数
(gdb) return                               # 立即从当前函数返回
```

`watch` 是找"**内存被谁破坏**"的利器：给被破坏的变量/地址设观察点，一旦被写入，gdb
立即停在写入的代码处。硬件观察点数量有限（通常 4
个）。

## 多线程与多进程

``` text
(gdb) set scheduler-locking on             # 单步时只运行当前线程，避免干扰（用 step/next）
(gdb) set follow-fork-mode child           # fork 后跟踪子进程（默认 parent）
(gdb) set detach-on-fork off               # 同时调试父子进程
(gdb) info inferiors / inferior 2
(gdb) set print thread-events off
```

## 没有源码或符号时

``` text
(gdb) info sharedlibrary                   # 哪些库缺符号
(gdb) disassemble                          # 看汇编
(gdb) x/20i $pc
(gdb) info symbol 0x7f1234abcd             # 地址属于哪个库的哪个符号
(gdb) set debuginfod enabled on            # 自动从 debuginfod 服务器下载调试符号（现代发行版支持）
```

``` bash
export DEBUGINFOD_URLS="https://debuginfod.ubuntu.com"       # Ubuntu 提供 debuginfod 服务，gdb 自动获取符号
gdb -batch -ex 'bt' ./app core
```

环境变量见 [环境变量与
PATH](0202_Tools_Shell_Env.md)。仍无符号时，栈可能只是地址，需要对照构建产物的符号文件（`addr2line
-e app 0x401156 -f -C -i`）。

## 脚本化与 Python

``` bash
gdb -batch -x cmds.gdb ./app core                      # 命令文件
gdb -batch -ex 'run' -ex 'bt' --args ./app arg1        # 运行并在崩溃时输出栈
```

`cmds.gdb`：

``` text
set pagination off
thread apply all bt full
info sharedlibrary
quit
```

Python 扩展可编写自定义命令/美化打印：

``` text
(gdb) python print(gdb.selected_inferior().pid)
```

## 实用技巧

| 技巧                        | 说明                                               |
| ------------------------- | ------------------------------------------------ |
| 编译加 `-g -O0`              | 变量不被优化掉，行号准确；发布版用 `-g -O2` 加独立符号文件               |
| 保留符号文件                    | 每个发布版本保存未 strip 的版本或 `.debug` 文件，便于分析线上 core     |
| `set print pretty on`     | 结构体美化打印                                          |
| `set logging on`          | 把会话记录到 gdb.txt                                   |
| `gdb -tui` / `layout src` | 文本界面同时显示源码                                       |
| `rr`（record and replay）   | 录制执行，**反向调试**（reverse-step/continue），复杂并发 bug 利器 |
| `pwndbg`/`gef`            | 增强的 gdb 插件，显示更友好                                 |

## 常见问题

1.  **`warning: core file may not match specified executable
    file`**：可执行文件与 core 不是同一构建，栈不可信。
2.  **`No symbol table info available`**：缺调试符号，见 [gcc 与
    make](0242_Tools_gcc.md) 的 `-g`，或 debuginfod。
3.  **`Cannot access memory at address`**：指针非法（崩溃本身的原因），或 core
    缺少该内存段（被过滤）。
4.  **attach 失败 `ptrace: Operation not permitted`**：权限/`ptrace_scope`，见
    [sysctl 参数](0357_Linux_Kernel_sysctl.md)。
5.  **attach 后进程暂停影响服务**：用批处理 `-batch -ex ... -ex detach` 缩短暂停；或用
    `gcore`/`eu-stack`，见 [core dump](0349_Linux_Debug_CoreDump.md)。
6.  **优化后的代码单步跳来跳去**：`-O2` 的指令重排，改用 `-O0`/`-Og` 调试。

## 相关文章

  - [gdb](0243_Tools_gdb.md)
  - [core dump](0349_Linux_Debug_CoreDump.md)
  - [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)
  - [strace](0343_Tools_Trace_strace.md)
