-----

| Title     | Tools Trace Probe                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:10Z`                               |
| Updated @ | `2026-11-29T17:35:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/346) |

-----

# uprobe 与 kprobe

**kprobe** 和 **uprobe** 是 Linux
的**动态探针**机制：在**不修改、不重启**内核（kprobe）或用户程序（uprobe）的情况下，在**任意函数入口或指令地址**插入一个"钩子"，当代码执行到那里时触发，读取参数、返回值、寄存器、调用栈，供追踪工具（perf、ftrace、eBPF）使用。它们让你**临时观察任何函数**，而不需要提前埋点。

## 与静态 tracepoint 的区别

| 对比       | tracepoint（静态）     | kprobe / uprobe（动态）                      |
| -------- | ------------------ | ---------------------------------------- |
| 探针位置     | 内核/程序开发者**预先写好**的点 | **几乎任意位置**（函数入口、返回、偏移）                   |
| 稳定性（ABI） | 相对稳定，有文档           | **不稳定**：函数名、参数随版本变化，内联后可能消失              |
| 开销       | 很低                 | 低到中（kprobe 用断点/优化跳转；uprobe 用断点陷入内核，开销较大） |
| 适用       | 常规、长期使用的观测         | 临时排查、观测没有 tracepoint 的位置                 |

选用原则：**能用 tracepoint 就用 tracepoint**（稳定），没有对应的点再用 kprobe/uprobe，见
[tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)。

## 工作原理

``` mermaid
flowchart TD
    A["指定探测点：内核函数 或 用户程序的函数地址"] --> B["把该处原指令保存 并替换为断点指令 int3"]
    B --> C["代码执行到此：触发断点 陷入内核"]
    C --> D["调用探针处理程序：读寄存器 参数 栈"]
    D --> E["单步执行被替换的原指令 或 模拟执行"]
    E --> F["恢复原流程继续运行"]
```

图中：

  - 注册探针时，内核把目标位置的指令换成断点；执行到该处触发异常，内核调用你的处理程序，再执行原指令并继续。
  - **kretprobe/uretprobe**
    是"返回探针"：通过劫持返回地址，在函数**返回时**触发，可以读取**返回值**与函数**耗时**（入口记录时间，返回时相减）。
  - 对 kprobe 有优化：满足条件时用跳转（jump）代替断点，开销更低；uprobe
    每次都要陷入内核，所以对**极高频调用的函数**开销显著。

## kprobe：追踪内核函数

### 通过 ftrace/tracefs 使用

``` bash
cd /sys/kernel/tracing
# 在 vfs_read 入口插入 kprobe，取第 1、2 个参数（x86-64 寄存器 di、si）
echo 'p:myprobe vfs_read count=%dx' > kprobe_events       # p：入口；r：返回
echo 1 > events/kprobes/myprobe/enable
cat trace_pipe | head
# 返回探针，读取返回值
echo 'r:myret vfs_read ret=$retval' >> kprobe_events
echo 1 > events/kprobes/myret/enable
echo > kprobe_events                                      # 清除所有探针
```

格式：`p|r[:事件名] 符号[+偏移]
参数名=取值...`，取值可以是寄存器（`%di`）、栈（`$stack1`）、返回值（`$retval`）、内存解引用（`+0(%di):string`）等。

### 通过 perf probe（更友好）

``` bash
sudo perf probe --add 'do_sys_openat2 filename:string'     # 需要内核调试信息（vmlinux）才能按参数名取值
sudo perf probe --list
sudo perf record -e probe:do_sys_openat2 -a -- sleep 5
sudo perf script | head
sudo perf probe --del 'probe:*'                             # 清理
sudo perf probe -L vfs_read                                 # 查看可探测的源码行（需调试信息）
sudo perf probe -V vfs_read                                 # 查看该函数可用的变量/参数
```

### 通过 bpftrace / BCC（推荐，可聚合）

``` bash
sudo bpftrace -e 'kprobe:vfs_read { @bytes[comm] = count(); }'
sudo bpftrace -e 'kprobe:vfs_read { @start[tid] = nsecs; }
                  kretprobe:vfs_read /@start[tid]/ { @us = hist((nsecs - @start[tid]) / 1000); delete(@start[tid]); }'
sudo bpftrace -l 'kprobe:vfs_*'                       # 列出可用探针
```

后者统计 `vfs_read` 的耗时直方图，是"入口记时间 + 返回算差值"的经典用法。见 [eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)、[BCC
工具集](0348_Tools_Trace_BCC.md)。

## uprobe：追踪用户程序函数

``` bash
# 找到函数符号
nm -D /lib/x86_64-linux-gnu/libc.so.6 | grep -w malloc          # 库函数
nm ./myprog | grep compute_hash                                  # 程序自身函数（未 strip）
objdump -d ./myprog | less                                       # 查看反汇编，见 gcc 文章

# perf：为库函数/程序函数添加探针
sudo perf probe -x /lib/x86_64-linux-gnu/libc.so.6 malloc size=%di
sudo perf probe -x ./myprog compute_hash
sudo perf record -e probe_libc:malloc -p 1234 -- sleep 5
sudo perf probe --del 'probe_libc:*'

# bpftrace
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc { @size = hist(arg0); }'
sudo bpftrace -e 'uretprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc /pid==1234/ { @ret[retval == 0] = count(); }'
sudo bpftrace -e 'uprobe:./myprog:compute_hash { printf("hash(%s)\n", str(arg0)); }'
```

典型用途：

| 用途      | 例子                                                             |
| ------- | -------------------------------------------------------------- |
| 统计库函数调用 | 谁在频繁 `malloc`、`SSL_write`                                      |
| 观察函数参数  | SQL 字符串（`mysql_query`）、HTTP 路径                                 |
| 测量函数耗时  | 入口/返回配对，得到延迟分布                                                 |
| 无源码排查   | 对闭包二进制观察其行为（比 [ltrace](0344_Tools_Trace_ltrace.md) 开销低、更稳定）    |
| 内存泄漏线索  | 统计 `malloc`/`free` 栈，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md) |

## 参数怎么取

探针处理程序按**调用约定**读取参数。x86-64 System V ABI 前 6 个整数参数顺序是：

| 参数序号 | 寄存器   |
| ---- | ----- |
| 1    | `rdi` |
| 2    | `rsi` |
| 3    | `rdx` |
| 4    | `rcx` |
| 5    | `r8`  |
| 6    | `r9`  |

返回值在 `rax`。bpftrace 的 `arg0..argN` 与 `retval`
已封装了这些。**不同架构（ARM64）寄存器不同**；有调试信息时可以按参数名取（`perf
probe` 的 `filename:string`），没有调试信息只能按位置。

## 限制与风险

| 问题     | 说明                                                         |
| ------ | ---------------------------------------------------------- |
| 不稳定的接口 | 函数名/参数随版本变化，脚本需要随内核升级维护                                    |
| 内联与被优化 | 函数被内联或编译器优化后没有独立的入口，无法 probe                               |
| 黑名单    | 内核中一些关键函数（如 kprobe 自身相关、`NOKPROBE_SYMBOL` 标注的）不能探测，否则可能死锁  |
| 开销     | 对极高频函数（如调度器热路径、`malloc`）开启探针会明显拖慢系统/程序，尤其 uprobe           |
| 安全     | 需要 root/`CAP_SYS_ADMIN`/`CAP_BPF`；Secure Boot lockdown 下受限 |
| 调试信息   | 想按名字取参数、按源码行探测，需要调试符号（`-dbgsym`、`vmlinux`）                 |
| 探针泄漏   | 用后要清理（`perf probe --del`、`echo > kprobe_events`）           |

先小范围、短时间试验，观察系统影响，再扩大，见 [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## 常见问题

1.  **`Failed to find symbol`**：函数名不存在或被内联，用 `grep name
    /proc/kallsyms`、`bpftrace -l`、`nm` 确认。
2.  **`Permission denied`**：需要 root；`perf_event_paranoid`、lockdown 限制，见
    [sysctl 参数](0357_Linux_Kernel_sysctl.md)。
3.  **uprobe 对 PIE/ASLR 程序**：工具会自动处理偏移；手工计算时要用相对偏移。
4.  **取字符串参数乱码**：指针指向用户空间，需要用 `str(arg0)`（bpftrace）或 `:string` 类型（perf）。
5.  **kprobe 没有触发**：该路径没有被执行，或函数被优化；换同一路径上的相邻函数。
6.  **想长期稳定观测**：优先用 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
    或 USDT（用户态静态探针）。

## 相关文章

  - [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
  - [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)
  - [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)
  - [kprobe 与 ftrace（驱动调试）](0461_Driver_Debug_kprobe.md)
