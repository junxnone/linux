-----

| Title     | Tools valgrind                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:21Z`                               |
| Updated @ | `2026-11-29T17:13:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/319) |

-----

# valgrind

Valgrind
是一套**动态二进制分析**工具集，能在**不重新编译**程序的情况下检测内存错误、内存泄漏、线程竞争，并做性能剖析。它让程序运行在一个虚拟的
CPU 上，插桩每一条指令，所以**非常慢（10–50 倍）**，但能发现许多用普通测试很难发现的 bug。适用于 C/C++
等手动管理内存的语言。

## 工具集

| 工具           | 命令                                | 用途                                 |
| ------------ | --------------------------------- | ---------------------------------- |
| Memcheck（默认） | `valgrind ./app`                  | 检测内存错误与泄漏                          |
| Callgrind    | `valgrind --tool=callgrind ./app` | 函数调用计数与指令级剖析（配合 `kcachegrind` 可视化） |
| Cachegrind   | `--tool=cachegrind`               | 模拟缓存，统计缓存未命中                       |
| Massif       | `--tool=massif`                   | **堆内存使用随时间的剖析**，找出谁占内存最多           |
| Helgrind     | `--tool=helgrind`                 | 检测线程数据竞争和锁顺序问题                     |
| DRD          | `--tool=drd`                      | 另一种线程错误检测器                         |
| DHAT         | `--tool=dhat`                     | 堆分配的详细分析                           |

## 安装与准备

``` bash
sudo apt install valgrind
gcc -g -O0 app.c -o app              # 带调试信息（-g），关闭优化便于定位行号；见 gcc 文章
valgrind --version
```

编译时带 `-g` 才能在报告里看到源码行号；`-O0`/`-O1` 报告更准确。

## Memcheck：内存错误检测

``` bash
valgrind ./app arg1
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes --log-file=vg.log ./app
```

Memcheck 能发现：

| 错误          | 示例                                   |
| ----------- | ------------------------------------ |
| 非法读写        | 越界访问数组、访问已释放的内存（use-after-free）      |
| 使用未初始化的值    | 条件跳转依赖未初始化变量                         |
| 内存泄漏        | `malloc` 后未 `free`                   |
| 重复释放 / 错配释放 | `double free`、`malloc` 与 `delete` 混用 |
| 栈上读写问题      | 部分栈越界                                |
| 重叠的内存拷贝     | `memcpy` 的源和目的重叠                     |

示例代码与输出：

``` c
int main(void) {
    int *p = malloc(10 * sizeof(int));
    p[10] = 1;            // 越界写
    return 0;             // 未 free
}
```

``` text
==1234== Invalid write of size 4
==1234==    at 0x1091A5: main (test.c:4)
==1234==  Address 0x4a47068 is 0 bytes after a block of size 40 alloc'd
==1234==    at 0x483B7F3: malloc (vg_replace_malloc.c:431)
==1234==    by 0x10919E: main (test.c:3)

==1234== 40 bytes in 1 blocks are definitely lost in loss record 1 of 1
==1234==    at 0x483B7F3: malloc
==1234==    by 0x10919E: main (test.c:3)
==1234== LEAK SUMMARY:
==1234==    definitely lost: 40 bytes in 1 blocks
```

| 部分                                                      | 含义                                                      |
| ------------------------------------------------------- | ------------------------------------------------------- |
| `==1234==`                                              | 前缀是被检测进程的 PID                                           |
| `Invalid write of size 4`                               | 错误类型与大小，并给出出错位置的**调用栈**（`at … by …`）                    |
| `0 bytes after a block of size 40 alloc'd`              | 说明访问的是某个 40 字节块之后的地址，并给出**该块分配处的调用栈**                   |
| `definitely lost`                                       | **确定泄漏**，必须修复                                           |
| `indirectly lost` / `possibly lost` / `still reachable` | 间接/可能丢失、仍可达，含义见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md) |

阅读顺序：**从第一个错误开始修复**，后续错误很多是第一个错误的连锁反应。

## 常用选项

| 选项                         | 含义                                          |
| -------------------------- | ------------------------------------------- |
| `--leak-check=full`        | 完整的泄漏报告（含调用栈）                               |
| `--show-leak-kinds=all`    | 显示所有类型的泄漏                                   |
| `--track-origins=yes`      | 追踪未初始化值的来源（更慢，但很有用）                         |
| `--log-file=vg.%p.log`     | 输出到文件，`%p` 为 PID（多进程时分开）                    |
| `--error-exitcode=1`       | 有错误时让 valgrind 返回非零，便于 CI                   |
| `--suppressions=file.supp` | 忽略已知的、无法修复的误报（如第三方库）                        |
| `--gen-suppressions=all`   | 为每个错误生成抑制规则                                 |
| `--trace-children=yes`     | 同时检测子进程（如 Shell 脚本启动的程序）                    |
| `--num-callers=30`         | 调用栈深度                                       |
| `--vgdb=yes`               | 允许 gdb 连接，在出错时调试，见 [gdb](0243_Tools_gdb.md) |

## Massif：谁占内存最多

``` bash
valgrind --tool=massif ./app
ms_print massif.out.1234 | less           # 文本图表：堆使用随时间的变化与峰值时刻的分配调用栈
massif-visualizer massif.out.1234         # 图形界面（可选安装）
```

`ms_print` 画出堆大小曲线，并在峰值附近列出占用最大的调用栈，适合回答"程序内存峰值为什么这么高"。

## Callgrind：函数级剖析

``` bash
valgrind --tool=callgrind ./app
callgrind_annotate callgrind.out.1234 | head -30     # 各函数消耗的指令数
kcachegrind callgrind.out.1234                       # 可视化调用图
```

特点：基于模拟统计**指令数**，结果**稳定、可重复**（不受系统噪声影响），适合做微优化对比；但不反映真实的缓存与流水线行为，真实采样用
[perf record 与 report](0338_Tools_Perf_perfrecord.md)。

## Helgrind：线程问题

``` bash
gcc -g -pthread app.c -o app
valgrind --tool=helgrind ./app
```

报告数据竞争（两个线程无同步地访问同一变量，且至少一个是写）、锁获取顺序不一致（潜在死锁），详见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[死锁与卡死排查](0352_Linux_Debug_Deadlock.md)。

## 与 Sanitizer 对比

| 对比       | Valgrind                | AddressSanitizer（`-fsanitize=address`） |
| -------- | ----------------------- | -------------------------------------- |
| 是否需要重新编译 | **不需要**（直接运行二进制）        | 需要重新编译                                 |
| 速度       | 慢 10–50 倍               | 约慢 2 倍                                 |
| 内存开销     | 较大                      | 约 2–3 倍                                |
| 检测能力     | 未初始化值（Memcheck）、泄漏、非法访问 | 越界、use-after-free、泄漏；未初始化用 MSan        |
| 适用       | 只有二进制、一次性排查、测试          | 开发/CI 日常运行                             |
| 平台       | Linux、macOS（部分）、Android | Linux、macOS、Windows 等，gcc/clang 支持     |

建议：日常开发和 CI 使用 **Sanitizer**（快、集成好）；遇到没法重编译的程序、或需要 Memcheck 独有的未初始化值检查时用
Valgrind。

## 使用注意

``` mermaid
flowchart TD
    A["怀疑内存问题"] --> B["带 -g 编译 减少优化"]
    B --> C["用能复现问题的输入运行 valgrind"]
    C --> D["从第一个错误开始看 调用栈与分配栈"]
    D --> E["修复 并重新运行直到干净"]
    E --> F["加入 CI：--error-exitcode"]
```

图中：

  - 流程是"编译 → 复现 → 看报告 → 修复 → 回归"，并让检查常态化。
  - Valgrind 只能发现**被执行到的代码路径**中的问题；测试覆盖率决定发现能力。

## 常见问题

1.  **运行太慢**：只对小数据集/最小复现用例运行；或改用 ASan；用 `--tool=none` 做对比。
2.  **大量来自 `libc`/第三方库的误报**：使用 `--gen-suppressions=all` 生成抑制文件；系统自带
    `/usr/lib/x86_64-linux-gnu/valgrind/*.supp`。
3.  **` vex: the  `impossible' happened\`**：遇到不支持的指令（如较新的 AVX-512），升级
    valgrind 或关闭相应指令编译。
4.  **多线程/多进程输出混杂**：用 `--log-file=vg.%p.log`。
5.  **没有行号**：未使用 `-g`，或 `-O2` 优化让行号对不上。
6.  **检测 Java/Python 的内存**：用语言自带的工具，valgrind 不适合托管运行时，见
    [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。
7.  **想看性能热点**：用 callgrind，或更贴近真实的 [perf record 与
    report](0338_Tools_Perf_perfrecord.md)。

## 相关文章

  - [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)
  - [gcc 与 make](0242_Tools_gcc.md)、[gdb](0243_Tools_gdb.md)
  - [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)
  - [free 与 available](0316_Tools_OS_free.md)
