-----

| Title     | Linux Kernel KprobeImpl                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:00:01Z`                               |
| Updated @ | `2026-12-06T04:00:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/779) |

-----

# kprobe 实现原理

**kprobe** 允许在**几乎任意内核指令地址**动态插入探针，运行处理函数并无破坏地继续。是 `perf probe`、ftrace
kprobe 事件、eBPF kprobe、SystemTap 的基础。用法见 [uprobe 与
kprobe](0346_Tools_Trace_Probe.md)，本文看原理。

## 探针类型

| 类型                     | 作用                                                  |
| ---------------------- | --------------------------------------------------- |
| **kprobe**             | 在指定地址的指令**执行前**调用 `pre_handler`，执行后调 `post_handler` |
| **kretprobe**          | 在**函数返回时**触发（通过劫持返回地址）                              |
| **fprobe / fentry**（新） | 基于 **ftrace** 的函数入口/出口探针，开销更低                       |
| **jprobe**（已移除）        | 旧的参数探针                                              |
| **optprobe**           | 把 `int3` 优化为直接 `jmp`，避免陷入异常的开销                      |

## 触发流程（x86-64）

``` mermaid
flowchart TD
    A["注册 kprobe 在地址 A 保存原指令 并替换为 int3 0xCC"] --> B["CPU 执行到 A 触发 int3 异常"]
    B --> C["kprobe 异常处理 调用 pre_handler"]
    C --> D["单步执行 被替换的原指令 副本 在 slot 缓冲区"]
    D --> E["post_handler 修正 IP 等 返回原指令流"]
```

图中：探针插入点的第一个字节被换成 **`int3`**；命中后进入异常处理，运行用户 handler，然后在**副本（out-of-line
缓冲）**中单步执行**被覆盖的原指令**，修正寄存器后继续，原代码不受影响。

## kretprobe

``` mermaid
flowchart LR
    A["在函数入口放 kprobe 记录并替换返回地址 为 trampoline"] --> B["函数返回时 跳到 kretprobe_trampoline"]
    B --> C["调用 handler 可读返回值 rax"]
    C --> D["恢复真实返回地址 继续"]
```

图中：入口 kprobe 把返回地址换成**蹦床（trampoline）**；返回时先运行 handler
再跳回，所以能读到**返回值**；每个并发调用需要一个
`kretprobe_instance`（`maxactive` 限制）。

## 内核模块示例

``` c
#include <linux/kprobes.h>
static int handler_pre(struct kprobe *p, struct pt_regs *regs) {
    pr_info("do_sys_openat2 called, fd=%ld\n", regs->di);       // x86-64 第 1 参数 rdi
    return 0;
}
static struct kprobe kp = { .symbol_name = "do_sys_openat2", .pre_handler = handler_pre };
static int __init kp_init(void) { return register_kprobe(&kp); }
static void __exit kp_exit(void) { unregister_kprobe(&kp); }
module_init(kp_init); module_exit(kp_exit); MODULE_LICENSE("GPL");
```

## 限制与黑名单

  - **不能探测**：kprobe 自身与 `NOKPROBE_SYMBOL` 标记的函数（异常入口、`int3` 处理、NMI
    路径、`entry_SYSCALL_64`
    等），避免递归；`/sys/kernel/debug/kprobes/blacklist` 列出。
  - handler 运行在\*\*禁止抢占、禁中断（视情况）\*\*的上下文，**不能睡眠**，要快。
  - 同一地址多个 kprobe 通过聚合处理。
  - 探测点必须在**指令边界**，否则破坏指令（kprobe 会检查）。
  - 开销：`int3` 路径约 **0.5–2 µs**；optprobe/fentry 可降至几十 ns。

<!-- end list -->

``` bash
sudo cat /sys/kernel/debug/kprobes/list           # 已注册探针与类型（k/r/OPTIMIZED/FTRACE）
sudo cat /sys/kernel/debug/kprobes/blacklist | head
sudo cat /sys/kernel/debug/tracing/kprobe_events
echo 'p:myopen do_sys_openat2 filename=+0(%si):string' | sudo tee /sys/kernel/debug/tracing/kprobe_events
echo 1 | sudo tee /sys/kernel/debug/tracing/events/kprobes/myopen/enable
```

## 与其他探针对比

| 类型                               | 稳定性                | 开销    | 说明                                                              |
| -------------------------------- | ------------------ | ----- | --------------------------------------------------------------- |
| **tracepoint**                   | 稳定 ABI             | 低     | 内核预置，优先使用，见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) |
| **kprobe**                       | **不稳定**（函数可能改名/内联） | 中     | 任意位置                                                            |
| **fentry/fexit（BPF trampoline）** | 同 kprobe           | **低** | 需 BTF，见 [BTF 与 CO-RE](0778_Linux_Kernel_BTFCORE.md)             |
| **uprobe**                       | 用户函数               | 中偏高   | 见 uprobe 实现原理                                                   |

## 安全

注册 kprobe 需要 root/`CAP_SYS_ADMIN`；[lockdown
模式](0776_Linux_Kernel_Lockdown.md) confidentiality
下受限；`CONFIG_KPROBES_ON_FTRACE`、`CONFIG_OPTPROBES` 为优化选项。

## Reference

  - [内核文档 kprobes](https://docs.kernel.org/trace/kprobes.html)
