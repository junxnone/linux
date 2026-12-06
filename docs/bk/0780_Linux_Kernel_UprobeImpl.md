-----

| Title     | Linux Kernel UprobeImpl                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:00:08Z`                               |
| Updated @ | `2026-12-06T04:00:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/780) |

-----

# uprobe 实现原理

**uprobe** 是 kprobe
在**用户态**的对应物：在**用户程序/共享库的指定文件偏移**插入探针，无需修改或重启进程。`perf
probe -x`、`bpftrace uprobe:`、`bcc trace` 的 `u:`、USDT 探针（见 [USDT
探针](0682_Linux_Trace_USDT.md)）都基于它。内核 kprobe 原理见 [kprobe
实现原理](0779_Linux_Kernel_KprobeImpl.md)。

## 与 kprobe 的关键区别

用户态代码**位于文件映射中**（`mmap` 的 ELF），所以 uprobe 按 **(inode, 文件偏移)**
注册，而**不是虚拟地址**：同一个二进制/库被**所有映射它的进程**共享探针。

``` mermaid
flowchart TD
    A["注册 uprobe inode 偏移 比如 libc.so malloc"] --> B["内核记录并 监视该 inode 的所有 mmap"]
    B --> C["任一进程映射该文件页 时 在其页副本 COW 中写入 int3"]
    C --> D["进程执行到该处 触发 int3 陷入内核"]
    D --> E["uprobe 处理 运行 handler 如 eBPF 或 trace 事件"]
    E --> F["在 XOL 执行区 单步原指令 回到用户态继续"]
```

图中：探针写在页的 **COW 副本**里（不改磁盘文件，也不影响没有探针的进程）；命中后内核运行处理，再在专用的 **XOL（execute
out-of-line）** 内存区单步执行被替换的指令，然后继续。

## 使用

``` bash
# 查符号偏移
nm -D /lib/x86_64-linux-gnu/libc.so.6 | grep ' malloc$'
readelf -Ws /usr/bin/bash | grep readline
sudo perf probe -x /lib/x86_64-linux-gnu/libc.so.6 malloc 'size=%di'    # 创建 uprobe
sudo perf record -e probe_libc:malloc -aR sleep 5 ; sudo perf script
sudo perf probe -x /bin/bash 'readline%return +0($retval):string'       # uretprobe
sudo perf probe -d probe_libc:malloc
# ftrace 接口
echo 'p:myprobe /bin/bash:0x9e0f0' | sudo tee /sys/kernel/debug/tracing/uprobe_events
# bpftrace
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc { @[comm] = count(); }'
sudo bpftrace -e 'uretprobe:/bin/bash:readline { printf("%s\n", str(retval)); }'
sudo cat /sys/kernel/debug/tracing/uprobe_events ; sudo cat /sys/kernel/debug/tracing/uprobe_profile
```

## uretprobe

和 kretprobe 类似：入口 uprobe
把用户栈上的**返回地址**改为内核分配的**蹦床页**地址，函数返回时触发，读取返回值后再恢复真实返回地址继续。对
`longjmp`、协程、自修改栈的程序可能不稳定。

## 开销与性能

| 项目                    | 说明                                                                  |
| --------------------- | ------------------------------------------------------------------- |
| 每次命中                  | 一次异常 + 内核处理 + 单步，约 **1–3 µs**，比 kprobe 贵（涉及用户态与内核切换、XOL）            |
| 高频函数（`malloc`、`read`） | 会显著减慢程序，数万/秒还好，百万/秒应改用采样或 USDT/`LD_PRELOAD`                         |
| 优化                    | 4.x 有 uprobe 优化探针（使用 `nop` 的 USDT 探针开销更小）；`uprobe multi` 批量附加（6.6+） |
| 对比                    | `ptrace`（strace）更慢；`LD_PRELOAD` 更快但需重启、只能拦截动态链接符号                   |

## 限制

  - 对**剥离符号**的二进制要用**偏移**；PIE/ASLR 无影响（按文件偏移）。
  - 对**内联函数**、被编译器移除的函数无法探测；函数版本升级后偏移变化，探针失效（所以稳定的 **USDT** 更好）。
  - 对 `munmap`/`mremap` 的映射、JIT 代码（如 JVM、V8）无法按文件偏移（需 `perf-<pid>.map`
    或语言自带探针）。
  - 容器内程序：使用**容器内的文件路径**（或宿主上对应的 overlayfs 路径），inode 一致即生效。
  - 需要 root/`CAP_SYS_ADMIN`/`CAP_BPF`；安全模块、[lockdown
    模式](0776_Linux_Kernel_Lockdown.md) 可能限制。

## 与其他方式选择

| 需求        | 方式                                                                              |
| --------- | ------------------------------------------------------------------------------- |
| 观察语言运行时事件 | **USDT**（稳定），见 [USDT 探针](0682_Linux_Trace_USDT.md)                              |
| 临时探测库函数   | uprobe（`bpftrace`）                                                              |
| 持续、低开销采样  | 采样剖析，见 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md)                               |
| 修改函数行为    | `LD_PRELOAD`、`LD_AUDIT`，见 [动态库与 LD\_LIBRARY\_PATH](0551_Tools_Dev_SharedLib.md) |
| 调试        | [gdb](0243_Tools_gdb.md)、[ptrace 原理](0710_Linux_Kernel_ptrace.md)               |

## 内核数据结构（简）

`struct uprobe`（按 inode+offset 索引，红黑树 `uprobes_tree`）、`struct
uprobe_consumer`（handler）、`struct
xol_area`（每进程的单步执行区）、`arch_uprobe`（解码后的原指令与修复方式）。源码
`kernel/events/uprobes.c`、`arch/x86/kernel/uprobes.c`。事件通过
trace/perf/BPF 输出，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)。

## Reference

  - [内核文档 uprobetracer](https://docs.kernel.org/trace/uprobetracer.html)
