-----

| Title     | Driver Debug kprobe                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:31:24Z`                               |
| Updated @ | `2026-11-30T03:31:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/461) |

-----

# kprobe 与 ftrace

调试内核时最常见的需求是：**不改源码、不重启，看某个内核函数有没有被调用、参数是什么、返回了什么**。内核为此提供了一套**动态插桩**机制：**kprobe**（任意指令地址）、**ftrace**（函数入口）、**tracepoint**（静态埋点）。`perf`、`bpftrace`、`trace-cmd`
都基于它们。用户态使用见 [ftrace](0345_Tools_Trace_ftrace.md)、[kprobe 与
uprobe](0346_Tools_Trace_Probe.md)、[bpftrace](0347_Tools_Trace_bpftrace.md)；本文侧重**写内核模块直接使用
kprobe** 与**调试内核时的选择**。

## 机制概览

``` mermaid
flowchart TD
    A["要观察的内核函数"] --> B{"插桩方式"}
    B -->|"函数入口 编译期预留 nop"| C["ftrace function tracer 低开销 修改 nop 为 call"]
    B -->|"任意指令 函数内部"| D["kprobe 把指令替换为 int3 断点 命中后单步执行原指令"]
    B -->|"函数返回"| E["kretprobe 替换返回地址 或 fprobe"]
    B -->|"源码预置 tracepoint"| F["tracepoint 稳定 ABI 最小开销"]
    C --> G["处理函数 记录或回调"]
    D --> G
    E --> G
    F --> G
    G --> H["trace buffer 供 perf bpftrace trace-cmd 读取"]
```

图中：

  - **ftrace** 依赖编译时每个函数入口留的 `nop`（`-pg`/`-mfentry`），启用时把它改成 `call
    ftrace_caller`，**开销很低**，只能插在函数入口。
  - **kprobe** 可以插在**几乎任意指令**：把目标指令替换成断点（x86
    `int3`），命中后执行处理函数，再单步执行被替换的原指令，开销略大，但灵活。
  - **kretprobe** 在函数**返回**时触发（可读取返回值与入口时保存的数据）。
  - **tracepoint** 是源码中预置的稳定埋点（如 `sched_switch`），**ABI 相对稳定**，首选；没有合适的
    tracepoint 时才用 kprobe，见
    [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)。

## 用 tracefs 直接使用 kprobe（无需写代码）

``` bash
cd /sys/kernel/tracing                                     # 或 /sys/kernel/debug/tracing（需 root）
# 1. 在函数入口创建 kprobe 事件，取参数
echo 'p:myopen do_sys_openat2 dfd=%di filename=+0(%si):string flags=%dx' | sudo tee kprobe_events
#   p: 入口探针；%di %si %dx：x86-64 前三个参数寄存器（System V ABI）
#   +0(%si):string ：把 %si 指向的内存作为字符串读出
# 2. 返回探针取返回值
echo 'r:myopen_ret do_sys_openat2 ret=$retval' | sudo tee -a kprobe_events
# 3. 启用并读取
echo 1 | sudo tee events/kprobes/myopen/enable
sudo cat trace_pipe                                         # 实时输出：bash-1234 [001] ... myopen: (do_sys_openat2+0x0/0x...) dfd=... filename="/etc/passwd"
# 4. 清理
echo 0 | sudo tee events/kprobes/myopen/enable
echo '-:myopen' | sudo tee -a kprobe_events                 # 或 echo > kprobe_events 清空全部
```

较新的内核/`perf` 可使用函数的**BTF 参数名**（`fprobe`/`$arg1`），无需记寄存器：

``` bash
sudo perf probe --add 'do_sys_openat2 filename:string'       # 用调试信息按名字取参数（需要 vmlinux 调试信息）
sudo perf record -e probe:do_sys_openat2 -a sleep 5 && sudo perf script
sudo bpftrace -e 'kprobe:do_sys_openat2 { printf("%s %s\n", comm, str(arg1)); }'     # 一行搞定，见 bpftrace
sudo bpftrace -e 'kretprobe:vfs_read /retval < 0/ { @err[comm] = count(); }'
```

## 写内核模块使用 kprobe

``` c
#include <linux/kprobes.h>

static int handler_pre(struct kprobe *p, struct pt_regs *regs)
{
    pr_info("probe hit: %s, rdi=0x%lx, rsi=0x%lx\n", p->symbol_name, regs->di, regs->si);
    return 0;                          // 返回 0：继续执行原指令
}

static struct kprobe kp = {
    .symbol_name = "do_sys_openat2",
    .pre_handler = handler_pre,
};

static int __init kp_init(void)
{
    int ret = register_kprobe(&kp);
    if (ret < 0) { pr_err("register_kprobe failed: %d\n", ret); return ret; }
    pr_info("kprobe at %p\n", kp.addr);
    return 0;
}
static void __exit kp_exit(void) { unregister_kprobe(&kp); }
module_init(kp_init); module_exit(kp_exit);
MODULE_LICENSE("GPL");
```

| 要点                             | 说明                                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------------ |
| `symbol_name` + `offset`       | 指定函数与偏移；或直接给 `addr`                                                                        |
| `pre_handler` / `post_handler` | 指令执行前/后调用；运行在**中断关闭、原子上下文**，**不能睡眠**，不能 `kmalloc(GFP_KERNEL)`                              |
| 被禁止探测的函数                       | `NOKPROBE_SYMBOL`、kprobe 自身与异常处理路径（避免递归/死锁）；`cat /sys/kernel/tracing/../kprobes/blacklist` |
| `kretprobe`                    | 注册 `entry_handler` 与 `handler`（返回），用 `data_size` 在入口/返回间传递数据                               |
| 开销                             | 命中一次约几百 ns～μs；高频函数（如 `schedule`、`do_IRQ`）慎用                                                |
| 符号可见性                          | 需要 `kallsyms`；`CONFIG_KPROBES` 与 `CONFIG_KALLSYMS`；锁定模式/Secure Boot 下可能受限                  |

## ftrace：函数追踪与过滤

``` bash
cd /sys/kernel/tracing
cat available_tracers                          # function function_graph nop blk ...
cat available_filter_functions | wc -l         # 可追踪的函数数量
echo vfs_read > set_ftrace_filter              # 只追踪这个函数
echo function > current_tracer ; echo 1 > tracing_on
sudo cat trace | head -20                      # 调用者、时间戳、CPU
echo function_graph > current_tracer           # 显示调用图与耗时
echo do_sys_openat2 > set_graph_function
echo 'ext4_*' > set_ftrace_filter              # 通配
echo 1 > options/stacktrace                    # 每次命中打印调用栈
echo 0 > tracing_on ; echo nop > current_tracer ; echo > set_ftrace_filter    # 清理
sudo trace-cmd record -p function_graph -g do_sys_openat2 ls /tmp && trace-cmd report | head    # 更友好的封装
```

**function\_graph** 输出示例：`do_sys_openat2() { ... getname() {...} 1.234
us }`，每层缩进表示调用深度，行尾是耗时，是\*\*定位"内核时间花在哪"\*\*的利器。

## 选择指南

| 场景                    | 推荐                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| 知道函数名，想看参数/返回         | `bpftrace -e 'kprobe:xxx'` 或 `perf probe`，见 [eBPF 与 bpftrace](0421_Linux_Kernel_Trace_eBPF.md) |
| 想看函数调用链、耗时            | ftrace `function_graph`                                                                        |
| 有稳定 tracepoint        | 用 tracepoint（最稳定、开销最小）                                                                         |
| 需要在 probe 中改变行为（故障注入） | kprobe + `override_return`（需 `CONFIG_BPF_KPROBE_OVERRIDE`），或 `fail_function` 注入框架              |
| 持久放在驱动里作为诊断功能         | 用 tracepoint（驱动 `TRACE_EVENT`），不要长期使用 kprobe                                                   |
| 想在函数**中间**某行插探针       | kprobe + `offset`（`perf probe 'func:LINE'` 需调试信息）                                              |

## 常见问题

1.  **`Invalid argument` 创建 kprobe**：函数被内联（符号不存在）、在黑名单、参数语法错误；`grep func
    /proc/kallsyms`。
2.  **读不到参数值**：寄存器与调用约定对应错（x86-64 `di si dx cx r8 r9`；ARM64 `x0–x7`）；32
    位内核不同；使用 BTF/`perf probe`。
3.  **函数在不同内核版本签名变化**：使用 `bpftrace` 的 BTF 类型 `args->` /
    `fentry`；跨版本脚本要判断。
4.  **kprobe 导致系统卡顿/崩溃**：探测了高频或敏感路径；处理函数里做了耗时操作；使用 `kprobe.events` 提前验证。
5.  **Secure Boot 下无法使用**：内核 lockdown 限制 tracefs/BPF，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。
6.  **ftrace 与 `perf` 的关系**：同一套 tracepoint/事件基础设施；`perf trace`、`perf
    ftrace` 提供更友好的入口，见 [perf](0420_Linux_Kernel_Trace_PerfEvents.md)。

## 相关文章

  - [ftrace](0345_Tools_Trace_ftrace.md)
  - [kprobe 与 uprobe](0346_Tools_Trace_Probe.md)
  - [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
  - [printk 与 dmesg](0459_Driver_Debug_printk.md)
