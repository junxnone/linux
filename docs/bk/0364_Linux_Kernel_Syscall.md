-----

| Title     | Linux Kernel Syscall                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:49:52Z`                               |
| Updated @ | `2026-11-29T17:49:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/364) |

-----

# 系统调用路径

系统调用（system
call，syscall）是用户程序**请求内核服务**的唯一正规通道：打开文件、读写、创建进程、分配内存、网络通信……都是系统调用。本文以
**x86-64 Linux** 为例，沿着一次 `read()` 追踪它从用户程序到内核再返回的完整路径。用户态与内核态的区别见
[用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)。

## 调用链总览

``` mermaid
flowchart TD
    A["应用：read(fd, buf, n)"] --> B["glibc 封装函数 read()：把参数放入寄存器 rax=系统调用号"]
    B --> C["执行 syscall 指令：CPU 切换到 ring 0 保存返回地址 到 rcx 和 标志到 r11"]
    C --> D["内核入口 entry_SYSCALL_64：切换到内核栈 保存寄存器 构造 pt_regs"]
    D --> E["do_syscall_64：按系统调用号索引 sys_call_table"]
    E --> F["ksys_read → vfs_read → 具体文件系统或驱动的 read"]
    F --> G["返回值放入 rax"]
    G --> H["退出路径：处理待决信号 调度 等工作 然后 sysret 返回用户态"]
    H --> I["glibc：根据 rax 设置 errno 并返回给应用"]
```

图中：

  - 应用调用的是 **glibc 的封装函数**（如 `read`），它负责按 ABI
    把系统调用号与参数放入指定寄存器，再执行特殊指令进入内核。
  - 内核入口汇编代码保存用户态寄存器、切换到**内核栈**，然后用**系统调用号**在 `sys_call_table`
    中找到对应处理函数执行。
  - 返回时，若有待处理的信号、需要重新调度等，会在退出路径上先处理，再回到用户态，见
    [信号机制](0370_Linux_Kernel_Signal.md)。
  - 关键结论：一次系统调用 = "寄存器传参 + 特权指令陷入 + 表驱动分发 + 返回"。

## x86-64 的调用约定

用户态通过 `syscall` 指令进入内核：

| 寄存器                               | 作用                                                                                                        |
| --------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `rax`                             | **系统调用号**（`read`=0、`write`=1、`open`=2、`openat`=257、`exit`=60…，见 `arch/x86/entry/syscalls/syscall_64.tbl`） |
| `rdi`、`rsi`、`rdx`、`r10`、`r8`、`r9` | 第 1–6 个参数（注意第 4 个是 `r10`，因为 `rcx` 被 `syscall` 指令用来保存返回地址）                                                 |
| `rcx` / `r11`                     | 由 `syscall` 指令保存用户态 `rip` / `rflags`                                                                      |
| 返回值 `rax`                         | 成功为结果（如字节数）；失败为 **-errno**（-4095 到 -1 之间）                                                                 |

glibc 把返回值转换：若 `rax` 在 `[-4095, -1]`，设置 `errno = -rax` 并返回 -1，所以
`strace` 里看到 `= -1 ENOENT`，见 [strace](0343_Tools_Trace_strace.md)。

可以直接用汇编验证：

``` c
#include <unistd.h>
#include <sys/syscall.h>
int main(void) {
    const char msg[] = "hello\n";
    syscall(SYS_write, 1, msg, sizeof msg - 1);      // 不经过 write() 封装，直接按调用号
    return 0;
}
```

## 内核中的定义

内核用宏定义系统调用，自动生成参数获取与安全检查代码：

``` c
SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf, size_t, count)
{
    return ksys_read(fd, buf, count);
}
```

其中：

  - `SYSCALL_DEFINE3`：定义有 3 个参数的系统调用（`SYSCALL_DEFINE0..6`）。
  - `__user`：标注这是**用户空间指针**，内核不能直接解引用，要用
    `copy_from_user`/`copy_to_user`，见 [copy\_to\_user 与
    copy\_from\_user](0432_Driver_Char_CopyUser.md)。
  - 展开后生成 `__x64_sys_read`，登记在 `sys_call_table` 里。

<!-- end list -->

``` bash
grep -E '^(0|1|2|257|60)\s' /usr/include/x86_64-linux-gnu/asm/unistd_64.h 2>/dev/null | head -3
ausyscall --dump | head          # 列出系统调用号（auditd 提供），见 auditd 文章
man 2 syscalls                   # 系统调用列表，见 帮助系统 文章
```

## 内核入口代码（x86-64）

主要在 `arch/x86/entry/entry_64.S` 与 `common.c`：

1.  `entry_SYSCALL_64`：用 `swapgs` 切换到内核的 GS（获取 per-CPU
    数据），**切换到内核栈**，把用户寄存器压栈构成 `struct
    pt_regs`。
2.  若启用 **KPTI**，切换页表到包含完整内核映射的版本。
3.  调用 C 函数 `do_syscall_64(regs, nr)`：检查是否被
    [seccomp](0366_Linux_Kernel_seccomp.md)、audit、ptrace（strace）、tracepoint
    监视，然后调用 `sys_call_table[nr](regs)`。
4.  返回路径 `syscall_exit_to_user_mode()`：处理 `TIF_*`
    标志位：待处理信号、`need_resched`（需要调度）、`ptrace`
    通知、`uprobes` 等；然后用 `sysret`（或慢路径 `iret`）返回用户态。

## 系统调用慢在哪、怎么观察

典型的 `getppid()`（几乎什么都不做）一次系统调用约 **50–200 ns**（有 KPTI/缓解措施时更高）。额外开销来自：

| 来源            | 说明                                           |
| ------------- | -------------------------------------------- |
| 模式切换          | 保存/恢复寄存器、`swapgs`、栈切换                        |
| 安全缓解          | KPTI（页表切换 + TLB）、Spectre 缓解（IBRS/retpoline）等 |
| 审计/追踪/seccomp | 每次调用都要检查                                     |
| 缓存污染          | 内核代码与数据占用缓存，驱逐用户数据                           |

观察与统计：

``` bash
strace -c -f ./myprog                          # 各系统调用次数/耗时
perf trace -s ./myprog                          # 开销更低的汇总，见 perf record 与 report
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[args->id] = count(); }'   # 全系统按调用号统计，见 eBPF 与 bpftrace
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_read { @[comm] = count(); }'
```

## 不进入内核的"系统调用"：vDSO

某些高频、只读的调用（`gettimeofday`、`clock_gettime`、`time`、`getcpu`）通过 **vDSO**
在用户态直接完成，完全避免模式切换，见 [vDSO](0365_Linux_Kernel_vDSO.md)。

## 新式的系统调用入口

| 入口                   | 说明                                                                      |
| -------------------- | ----------------------------------------------------------------------- |
| `syscall` 指令（x86-64） | 现代 64 位标准                                                               |
| `int 0x80`           | 老式 32 位软件中断入口，较慢，仍用于 32 位兼容（`ia32` 仿真）                                  |
| `sysenter`/`sysexit` | 32 位的快速入口                                                               |
| ARM64 的 `svc #0`     | 调用号放在 `x8`，参数 `x0–x5`                                                   |
| `io_uring_enter`     | 一次进入内核批量处理多个 I/O 请求，见 [io\_uring](0402_Linux_Kernel_Network_iouring.md) |

## 添加一个系统调用（概念）

1.  在 `kernel/` 或相关子系统用 `SYSCALL_DEFINEn` 实现函数。
2.  在 `arch/x86/entry/syscalls/syscall_64.tbl` 添加调用号与名称。
3.  在 `include/linux/syscalls.h` 声明；更新各架构表。
4.  用户程序使用 `syscall(NR, ...)` 调用，或封装成库函数。

内核社区**很少新增系统调用**（ABI
必须永久维护）；新功能通常通过现有接口（`ioctl`、`/proc`、`/sys`、netlink、`io_uring`）实现，见
[ioctl](0431_Driver_Char_ioctl.md)。

## 常见问题

1.  **`ENOSYS`（Function not implemented）**：调用号在当前内核/架构不存在或被 seccomp
    过滤（Docker 默认 profile 会拦截部分调用）。
2.  **同一个调用在 32 位与 64 位的号码不同**：各架构有独立的调用表。
3.  **EINTR**：阻塞的系统调用被信号中断，应用应重试，或用 `SA_RESTART`，见
    [信号机制](0370_Linux_Kernel_Signal.md)。
4.  **想知道某程序用了哪些系统调用**：`strace -c`，或 `perf trace`。
5.  **如何减少系统调用开销**：批量、缓冲、`mmap`、`epoll`、`io_uring`，见
    [用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)。

## 相关文章

  - [用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)
  - [strace](0343_Tools_Trace_strace.md)
  - [vDSO](0365_Linux_Kernel_vDSO.md)
  - [seccomp](0366_Linux_Kernel_seccomp.md)
