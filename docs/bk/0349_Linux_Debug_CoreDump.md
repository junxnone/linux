-----

| Title     | Linux Debug CoreDump                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:26Z`                               |
| Updated @ | `2026-11-29T17:35:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/349) |

-----

# core dump

程序因**致命错误**（如段错误 SIGSEGV、断言失败
SIGABRT）崩溃时，内核可以把进程崩溃瞬间的**内存映像、寄存器、栈**保存成一个
**core 文件**（核心转储，core dump）。事后用 [gdb](0243_Tools_gdb.md)
加载这个文件，就能看到崩溃时的**调用栈、变量值、出错位置**，像"黑匣子"一样用于分析无法复现的崩溃。

## 产生 core dump 的条件

``` mermaid
flowchart TD
    A["进程收到致命信号 SIGSEGV SIGABRT SIGBUS SIGFPE SIGILL SIGQUIT"] --> B{"core 大小限制 ulimit -c 是否大于 0"}
    B -->|"为 0"| X["不生成 core"]
    B -->|"大于 0 或 unlimited"| C["内核按 core_pattern 决定输出位置或交给处理程序"]
    C --> D["写入 core 文件 或 发送给 systemd-coredump apport 等"]
```

图中：

  - 只有特定的**致命信号**才会产生 core（默认动作为 "terminate + core"），见
    [信号详解](0249_Tools_Process_Signal.md)；`SIGKILL`（如 OOM
    杀死）**不会**产生 core。
  - 要生成 core，资源限制 `ulimit -c`（core 文件大小上限）必须大于 0，**默认通常是 0**，见
    [ulimit](0041_Tools_OS_ulimit.md)。
  - 内核根据 `/proc/sys/kernel/core_pattern` 决定 core 存放位置或交给哪个处理程序。

## 开启 core dump

``` bash
ulimit -c                                  # 查看当前限制（0 = 不生成）
ulimit -c unlimited                        # 当前 Shell 及其子进程允许生成（临时）
# 永久：/etc/security/limits.conf 增加
#   *  soft  core  unlimited
# systemd 服务：在 unit 中设置 LimitCORE=infinity，见 unit 文件编写
cat /proc/sys/kernel/core_pattern          # core 输出位置/处理程序
```

### core\_pattern：core 存到哪里

``` bash
sudo sysctl -w kernel.core_pattern=/var/crash/core.%e.%p.%t       # 直接写文件，见 sysctl 文章
```

| 占位符         | 含义        |
| ----------- | --------- |
| `%e`        | 可执行文件名    |
| `%p`        | PID       |
| `%t`        | 时间戳       |
| `%s`        | 终止信号编号    |
| `%h`        | 主机名       |
| `%u` / `%g` | UID / GID |

如果 `core_pattern` 以 `|` 开头，表示把 core 通过管道交给一个**处理程序**：

| 值                                                          | 含义                                                  |
| ---------------------------------------------------------- | --------------------------------------------------- |
| `core`（默认旧值）                                               | 写到进程当前目录的 `core` 文件                                 |
| `\|/usr/lib/systemd/systemd-coredump %P %u %g %s %t %c %h` | 交给 **systemd-coredump**（现代发行版，Fedora/RHEL/Arch 等默认） |
| `\|/usr/share/apport/apport ...`                           | 交给 **apport**（Ubuntu 默认，用于崩溃报告）                     |

## systemd-coredump：集中管理

``` bash
coredumpctl list                           # 列出已捕获的崩溃
coredumpctl info                           # 最近一次崩溃的详细信息（信号、栈摘要）
coredumpctl info 1234                      # 指定 PID
coredumpctl gdb                            # 直接用 gdb 打开最近一次崩溃（自动找到可执行文件）
coredumpctl dump 1234 -o core.1234         # 导出 core 文件
journalctl -k -g segfault                  # 内核记录的段错误日志，见 journalctl 与 dmesg 文章
sudo vim /etc/systemd/coredump.conf        # Storage=external、MaxUse、ProcessSizeMax 等
```

core 保存在 `/var/lib/systemd/coredump/`（压缩），并有大小/保留限制。Ubuntu 默认使用
apport，如需 systemd-coredump：`sudo apt install systemd-coredump`（并停用
apport）。

## 用 gdb 分析

前提：有**产生 core 的那个可执行文件**（同一版本）以及**调试符号**（编译时 `-g`，或安装 `-dbgsym` 包），见
[gcc 与 make](0242_Tools_gcc.md)。

``` bash
gdb ./myprog core.myprog.1234.1700000000
```

``` text
Program terminated with signal SIGSEGV, Segmentation fault.
#0  0x0000000000401156 in process (p=0x0) at app.c:12
12          return p->value;
(gdb) bt                       # 调用栈（backtrace）
#0  process (p=0x0) at app.c:12
#1  handle_request (req=0x1e8a2a0) at app.c:30
#2  main () at app.c:55
(gdb) frame 1                  # 切换到第 1 层
(gdb) info locals              # 局部变量
(gdb) p *req                   # 打印变量
(gdb) p p                      # p = 0x0：空指针，找到原因
(gdb) thread apply all bt      # 所有线程的栈（多线程程序必看）
(gdb) info registers
```

分析要点：

1.  **看信号**：`SIGSEGV`（非法内存访问）、`SIGABRT`（`abort()`、`assert`、glibc
    检测到堆损坏）、`SIGFPE`（除零）。
2.  **看 `bt`**：崩溃点与调用链；崩溃位置不一定是 bug 位置（内存被更早破坏）。
3.  **检查崩溃行附近的变量**：空指针、野指针、越界下标。
4.  **多线程**：`thread apply all bt` 找出其他线程在做什么（可能是另一个线程释放了内存）。
5.  **堆损坏**：崩溃发生在 `malloc`/`free` 内部时，通常是之前的越界写，用
    [valgrind](0319_Tools_valgrind.md)/ASan 复现，见
    [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。

详细的 gdb 使用见 [gdb 调试](0350_Linux_Debug_gdb.md)。

## 符号与环境问题

| 问题         | 现象                                  | 处理                                                                                        |
| ---------- | ----------------------------------- | ----------------------------------------------------------------------------------------- |
| 缺少调试符号     | 栈中只有函数名/地址，无源码行                     | 安装 `-dbgsym` 包（Ubuntu `ddebs` 仓库）；保存带符号的构建                                                |
| 可执行文件版本不匹配 | 栈乱码                                 | 用崩溃时**同一个构建**；保留每个发布版本的符号文件                                                               |
| 库不匹配       | 库中的栈帧错                              | 在同一发行版/版本环境中分析，或 `set sysroot`                                                            |
| core 文件被截断 | gdb 提示 "core file may be truncated" | 提高 `ulimit -c`，磁盘空间足够（见下）                                                                 |
| 容器中崩溃      | core 在宿主机处理，路径不同                    | 在宿主机用 `coredumpctl`，或把 `core_pattern` 指向挂载卷，见 [Docker 基础](0295_Linux_Container_Docker.md) |

## core 文件的大小与安全

  - core 包含**进程的全部内存**，大小可达数 GB，磁盘需要预留，监控见 [du
    df](0226_Tools_File_DiskUsage.md)；用 `ProcessSizeMax`/压缩/过滤控制。
  - core 中可能含有**敏感信息**（密码、密钥、用户数据），应限制访问权限（`/var/crash` 权限）、不要随意上传分享。
  - 对 setuid 程序：`fs.suid_dumpable` 控制是否允许生成 core（默认 0，不允许）；调试时才临时开启。
  - `echo 0x33 > /proc/<pid>/coredump_filter` 可以选择 core
    包含哪些内存类型（如排除共享内存/文件映射，减小体积）。

## 手动生成 core

不让进程崩溃的情况下抓取快照（用于诊断卡死/内存问题，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)）：

``` bash
gcore -o /tmp/snap 1234                    # gdb 自带，生成 /tmp/snap.1234，进程继续运行（短暂暂停）
kill -ABRT 1234                            # 让进程 abort 并生成 core（进程会终止）
kill -SEGV 1234
sudo sh -c 'echo 1 > /proc/sys/kernel/sysrq'  # 内核崩溃转储见 kdump
```

## 常见问题

1.  **崩溃了但没有 core**：`ulimit -c` 为 0；`core_pattern` 指向的目录无写权限；被
    apport/systemd 接管，用 `coredumpctl`/`/var/crash` 查找；进程被 SIGKILL。
2.  **core 文件在哪里**：`cat /proc/sys/kernel/core_pattern`；默认当前工作目录。
3.  **容器内 `core_pattern` 不能改**：它是宿主机全局设置。
4.  **想要分析时没有源码**：至少要有符号才能看出函数名；否则只能看汇编和寄存器。
5.  **core 文件很大**：压缩、过滤内存类型、只保留最近几个。
6.  **分析 Java/Python 崩溃**：Java 用 `hs_err_pid*.log`；Python 用
    `faulthandler`；core 对原生扩展崩溃有用。

## 相关文章

  - [gdb](0243_Tools_gdb.md)、[gdb 调试](0350_Linux_Debug_gdb.md)
  - [信号详解](0249_Tools_Process_Signal.md)
  - [ulimit](0041_Tools_OS_ulimit.md)
  - [kdump 与 crash](0351_Linux_Debug_kdump.md)
