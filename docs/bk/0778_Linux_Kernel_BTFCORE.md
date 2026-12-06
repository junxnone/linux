-----

| Title     | Linux Kernel BTFCORE                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:54Z`                               |
| Updated @ | `2026-12-06T03:59:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/778) |

-----

# BTF 与 CO-RE

eBPF 程序经常要读取**内核数据结构字段**，而这些结构**随内核版本与配置变化**（字段偏移不同）。**BTF（BPF Type
Format）** 是内核暴露的紧凑**类型信息**，**CO-RE（Compile Once – Run Everywhere）** 利用它让
eBPF 程序**编译一次，在不同内核上自动重定位字段偏移**，无需在目标机编译。eBPF 基础见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 问题

``` c
// 在内核 5.4 和 6.1 中，struct task_struct 中 pid 字段的偏移可能不同
pid_t pid = task->pid;      // 直接按编译机内核头文件的偏移读 → 其他内核上读到错误数据
```

旧办法（BCC）：在**目标机上运行时编译**，需要内核头文件、LLVM，启动慢、依赖多。

## BTF

``` bash
ls -l /sys/kernel/btf/vmlinux                         # 内核内置 BTF（CONFIG_DEBUG_INFO_BTF=y）
bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h      # 生成 vmlinux.h：所有内核类型的 C 定义
bpftool btf dump file /sys/kernel/btf/vmlinux | grep -A5 "STRUCT 'task_struct'"
pahole --btf_encode_detached vmlinux.btf vmlinux      # 从 DWARF 生成 BTF
bpftool btf list ; bpftool prog list
```

| BTF 内容                            | 说明                               |
| --------------------------------- | -------------------------------- |
| 类型：struct、union、enum、typedef、函数原型 | 体积小（约几 MB，对比 DWARF 几百 MB）        |
| 字段名称、偏移、大小                        | 用于 CO-RE 重定位                     |
| 函数 BTF                            | 用于 `fentry/fexit`、`tp_btf`、kfunc |
| 模块 BTF                            | `/sys/kernel/btf/<module>`       |

## CO-RE 工作流

``` mermaid
flowchart LR
    A["编写 BPF C 使用 BPF_CORE_READ 宏 与 vmlinux.h"] --> B["clang -target bpf -g 编译 记录 重定位 记录 字段名 与 类型"]
    B --> C["生成 .bpf.o 内含 BTF 与 CO-RE 重定位信息"]
    C --> D["libbpf 在目标机加载 读取 目标内核 BTF"]
    D --> E["按字段名 重新计算偏移 修补指令 然后加载"]
```

图中：编译时记录"想读 `task_struct.pid`"这样的**符号化意图**，运行时 libbpf 用**目标内核的
BTF**求出真实偏移并**改写字节码**，所以同一个 `.o` 可以跨内核版本运行。

## 示例

``` c
// trace_exec.bpf.c
#include "vmlinux.h"
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_core_read.h>
#include <bpf/bpf_tracing.h>

SEC("tp_btf/sched_process_exec")
int BPF_PROG(handle_exec, struct task_struct *p, pid_t old_pid, struct linux_binprm *bprm) {
    pid_t ppid = BPF_CORE_READ(p, real_parent, tgid);          // CO-RE：链式读取，偏移运行时重定位
    char comm[16];
    bpf_probe_read_kernel_str(&comm, sizeof comm, BPF_CORE_READ(p, comm));
    bpf_printk("exec %s ppid=%d\n", comm, ppid);
    return 0;
}
char LICENSE[] SEC("license") = "GPL";
```

``` bash
clang -O2 -g -target bpf -D__TARGET_ARCH_x86 -c trace_exec.bpf.c -o trace_exec.bpf.o
bpftool gen skeleton trace_exec.bpf.o > trace_exec.skel.h        # 生成加载骨架
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

## 常用 CO-RE 宏

| 宏                                                                  | 作用                                     |
| ------------------------------------------------------------------ | -------------------------------------- |
| `BPF_CORE_READ(src, a, b)`                                         | 安全读取 `src->a->b`，自动 `probe_read` + 重定位 |
| `bpf_core_field_exists(s->f)`                                      | 编译期记录，运行时判断**字段是否存在**（不同内核）            |
| `bpf_core_type_exists`、`bpf_core_enum_value_exists`                | 类型/枚举存在性                               |
| `bpf_core_field_size`、`bpf_core_type_size`                         | 目标内核的实际大小                              |
| `__builtin_preserve_access_index`                                  | 底层机制                                   |
| `LINUX_KERNEL_VERSION`、`extern int LINUX_KERNEL_VERSION __kconfig` | 条件分支适配                                 |

## fentry / tp\_btf：直接访问

有 BTF 时，`fentry/fexit`、`tp_btf`、`btf_iter` 程序可**直接解引用内核指针**（verifier 用
BTF 校验访问合法），省去 `bpf_probe_read`，性能更好。

## 生态

  - **libbpf + BPF CO-RE**：官方推荐；`libbpf-bootstrap` 模板。
  - **bpftrace**：利用 BTF 解析结构体，无需头文件，见 [eBPF 与
    bpftrace](0347_Tools_Trace_bpftrace.md)。
  - **BCC libbpf-tools**：用 CO-RE 重写的 BCC 工具（`opensnoop`、`biolatency`
    等），见 [BCC 工具集](0348_Tools_Trace_BCC.md)。
  - Cilium、Falco、Tracee 都用 CO-RE，见 [Tracee 与
    Falco](0684_Security_Falco.md)。

## 要求与排错

| 问题                                | 处理                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------ |
| `/sys/kernel/btf/vmlinux` 不存在     | 内核未启用 `CONFIG_DEBUG_INFO_BTF`（5.2+）；老内核需 **BTFHub** 提供外部 BTF（`btfhub-archive`） |
| `libbpf: failed to find BTF info` | 同上                                                                             |
| 重定位失败                             | 字段在目标内核不存在，用 `bpf_core_field_exists` 分支处理                                      |
| verifier 拒绝                       | 见 eBPF verifier                                                                |

## Reference

  - [BPF CO-RE
    reference](https://nakryiko.com/posts/bpf-core-reference-guide/)
  - [内核文档 BTF](https://docs.kernel.org/bpf/btf.html)
