-----

| Title     | Tools Perf perfrecord                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:27:20Z`                               |
| Updated @ | `2026-11-29T17:27:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/338) |

-----

# perf record 与 report

[perf stat](0337_Tools_Perf_perfstat.md)
告诉你"程序用了多少周期、缓存未命中多少"，但不告诉你**是哪个函数**。`perf
record` 通过**采样**回答这个问题：按固定频率（或事件计数）中断 CPU，记录当时执行的**指令地址和调用栈**，之后用 `perf
report` 汇总成"哪些函数占用最多 CPU"。这是 Linux 上找 CPU 热点最常用的方法，也是生成
[火焰图](0340_Tools_Perf_FlameGraph.md) 的数据来源。

## 采样的基本流程

``` mermaid
flowchart LR
    A["perf record 按频率采样 记录 IP 与调用栈"] --> B["perf.data 采样文件"]
    B --> C["perf report 汇总到函数 或 perf annotate 汇总到指令"]
    B --> D["perf script 输出原始采样 生成火焰图"]
```

图中：

  - 采集（record）与分析（report/script/annotate）是**分离**的：先落盘到
    `perf.data`，可以反复分析。
  - 采样是统计性的：某函数出现在越多样本中，占用 CPU 越多，原理与误差见
    [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 基本使用

``` bash
sudo perf record -F 99 -g ./myprog                       # 运行命令并采样，99 Hz，记录调用栈
sudo perf record -F 99 -g -p 1234 -- sleep 30            # 采样已运行进程 30 秒
sudo perf record -F 99 -a -g -- sleep 30                 # 全系统（所有 CPU）
sudo perf record -F 99 -g --call-graph dwarf ./myprog    # 用 DWARF 展开栈（无帧指针时更准确，开销与数据量大）
sudo perf record -e cache-misses -c 10000 -g ./myprog    # 按事件计数采样：每 10000 次缓存未命中采一次
sudo perf record -e cpu-clock -F 999 -a -- sleep 10      # 虚拟机内无硬件计数器时用软件时钟
perf report                                              # 交互界面查看（TUI）
perf report --stdio | head -50                           # 文本输出
```

关键选项：

| 选项                          | 含义                                                                    |
| --------------------------- | --------------------------------------------------------------------- |
| `-F 99`                     | 采样频率（Hz）。**常选 99 或 49**（质数，避免与周期性任务的 100 Hz 同步造成偏差）；频率越高精度越高、开销越大     |
| `-g`                        | 记录调用栈（调用图），得到"谁调用了它"，用于火焰图                                            |
| `--call-graph fp/dwarf/lbr` | 栈展开方式：`fp`（帧指针，默认，快）、`dwarf`（DWARF 调试信息，数据量大）、`lbr`（Intel 硬件分支记录，开销低） |
| `-a`                        | 全系统；`-p PID` 某进程；`-t TID` 线程；`-C 0,1` 指定 CPU                          |
| `-e EVENT`                  | 采样事件（默认 `cycles`，即 CPU 时间）                                            |
| `-c N`                      | 每 N 个事件采样一次（与 `-F` 二选一）                                               |
| `-o file`                   | 输出文件名（默认 `perf.data`）                                                 |
| `--` `sleep 30`             | 采样持续时间（对 `-a`/`-p`，用 sleep 控制）                                        |

## perf report：读懂结果

``` text
# Overhead  Command  Shared Object       Symbol
  34.50%    myprog   myprog              [.] compute_hash
  21.20%    myprog   libc-2.35.so        [.] __memcpy_avx_unaligned
  12.10%    myprog   [kernel.kallsyms]   [k] copy_user_enhanced_fast_string
   5.30%    myprog   myprog              [.] parse_line
```

| 列               | 含义                                  |
| --------------- | ----------------------------------- |
| `Overhead`      | 该符号在样本中的占比（≈ 占用 CPU 时间的比例）          |
| `Command`       | 进程名                                 |
| `Shared Object` | 所在的可执行文件/库，`[kernel.kallsyms]` 表示内核 |
| `Symbol`        | 函数名；`[.]` 用户态、`[k]` 内核态             |

`--no-children` 与 `--children`：默认 `Overhead` 是**自身（self）**占用；加
`--children` 显示**包含其子函数**的累计占比，便于看出调用路径上谁占大头。

TUI 快捷键：回车进入某符号展开调用链；`a` 注解（汇编，见下）；`/` 搜索；`s` 过滤到某进程；`q` 退出。

``` bash
perf report --stdio --no-children --sort comm,dso,symbol | head -40    # 按进程/库/符号
perf report --stdio -g caller | head -60                                # 调用链：显示"谁调用了它"
perf report --stdio --sort dso                                          # 按库汇总：哪个库最耗时
perf report --stdio --percent-limit 1                                   # 只显示占比 ≥ 1% 的
perf report -i other.data                                               # 指定文件
```

## annotate：深入到指令

``` bash
perf annotate --stdio -s compute_hash          # 显示函数的汇编与每条指令的采样占比
perf annotate -l -s compute_hash               # 并关联源码行号（需 -g 调试信息）
```

热点指令往往集中在少数几条（如循环内的内存访问），能帮助判断是**计算**、**缓存未命中**还是**分支**问题。编译时带 `-g`
能关联到源代码行，见 [gcc 与 make](0242_Tools_gcc.md)。

## 符号与栈的常见问题

采样得到的是**地址**，需要符号表才能显示函数名；调用栈展开需要帧指针或调试信息：

| 问题                           | 现象                                            | 对策                                                                          |
| ---------------------------- | --------------------------------------------- | --------------------------------------------------------------------------- |
| 显示 `[unknown]` 或十六进制地址       | 缺少符号信息（stripped 二进制）                          | 安装 `-dbg`/`-dbgsym` 包，或带符号编译                                                |
| 调用栈很短或断裂                     | 用户库编译时省略了帧指针（`-fomit-frame-pointer`，默认 `-O2`） | 编译加 `-fno-omit-frame-pointer`；或 `--call-graph dwarf`；或 LBR                  |
| JIT 语言（Java/Node/Python）符号缺失 | 运行时生成的代码没有符号                                  | Java 用 `perf-map-agent`，Node 用 `--perf-basic-prof`，Python 3.12+ 的 `perf` 支持 |
| 内核符号显示不出                     | 无权限读 `/proc/kallsyms`                         | `kernel.kptr_restrict=0` 或 root                                             |

``` bash
sudo sysctl kernel.kptr_restrict kernel.perf_event_paranoid
sudo apt install linux-tools-$(uname -r) libc6-dbg
```

## 典型使用场景

``` mermaid
flowchart TD
    A["CPU 使用率高 或 程序慢"] --> B["perf record -F 99 -a -g -- sleep 30"]
    B --> C["perf report --no-children 看 Top 函数"]
    C --> D{"热点在哪里"}
    D -->|"应用函数"| E["优化算法 数据结构 perf annotate 看指令"]
    D -->|"libc 如 memcpy malloc"| F["看调用者：减少拷贝与分配"]
    D -->|"内核函数 [k]"| G["系统调用 网络 锁 通过调用栈找到触发它的用户代码"]
    D -->|"锁 自旋 spin_lock"| H["锁竞争：见同步与并发"]
    E --> I["改动后再次采样对比 验证收益"]
    F --> I
    G --> I
    H --> I
```

图中：

  - 热点出现在哪一层决定优化方向：应用代码、标准库、内核，还是锁。
  - 优化后**再次采样对比**（同样的参数与负载）才能确认收益，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。

## 开销与实践建议

| 方面   | 建议                                                                   |
| ---- | -------------------------------------------------------------------- |
| 开销   | 99 Hz 全系统采样开销通常 \< 1–3%，可在生产环境使用；`dwarf` 方式与高频采样开销显著增大               |
| 采样时长 | 10–60 秒；占比小的函数需要更多样本才可靠                                              |
| 文件大小 | `perf.data` 可能很大，写到空间充足的目录，见 [du df](0226_Tools_File_DiskUsage.md)   |
| 安全   | 采样数据包含进程名、调用栈，可能含敏感信息                                                |
| 复现   | 负载稳定、与问题发生时一致；间歇问题用 `perf record` 长时间运行后截取时间窗口（`perf script` + 时间过滤） |
| 容器   | 需要权限，宿主机上用 `-a` 并用 `--cgroup` 过滤                                     |

## 其他 perf 子命令

| 命令                                     | 用途                                                              |
| -------------------------------------- | --------------------------------------------------------------- |
| [perf top](0339_Tools_Perf_perftop.md) | 实时热点（类似 top）                                                    |
| `perf script`                          | 输出原始采样，用于生成火焰图与自定义分析，见 [火焰图](0340_Tools_Perf_FlameGraph.md)     |
| `perf sched`                           | 调度延迟分析，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)               |
| `perf trace`                           | 类似 `strace` 的系统调用追踪，开销更低，见 [strace](0343_Tools_Trace_strace.md) |
| `perf diff`                            | 对比两次采样结果                                                        |
| `perf c2c` / `perf mem`                | 缓存行争用/内存访问分析                                                    |
| `perf probe`                           | 动态探针，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)             |

## 常见问题

1.  **报告里大部分是 `[kernel]`**：程序大量进入内核；`-g` 展开调用栈看是谁触发，结合
    [strace](0343_Tools_Trace_strace.md)。
2.  **火焰图里没有我的函数**：符号缺失或栈断裂，见上文表格。
3.  **采样 `cycles` 在虚拟机里失败**：用 `-e cpu-clock`。
4.  **看不到等待阻塞的时间**：采样只记录 on-CPU，等待要用 [off-CPU
    分析](0341_Tools_Perf_OffCPU.md)。
5.  **想只看某个时间段**：`perf script --time start,stop`，或分段采样。
6.  **`perf record` 生成的文件无法在别的机器分析**：需要同样的二进制与符号，使用 `perf archive` 打包。

## 相关文章

  - [perf stat](0337_Tools_Perf_perfstat.md)
  - [火焰图](0340_Tools_Perf_FlameGraph.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
  - [perf top](0339_Tools_Perf_perftop.md)
