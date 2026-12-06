-----

| Title     | Linux Kernel ptrace                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:01Z`                               |
| Updated @ | `2026-12-06T03:38:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/710) |

-----

# ptrace 原理

`ptrace` 是 Linux
的**进程跟踪系统调用**：一个进程（tracer）可以观察和控制另一个进程（tracee），读写其内存与寄存器、单步执行、拦截系统调用与信号。**gdb、strace、ltrace**
都建立在它之上；也被反调试与注入技术利用。

## 基本用法

``` c
#include <sys/ptrace.h>
pid_t pid = fork();
if (pid == 0) {
    ptrace(PTRACE_TRACEME, 0, NULL, NULL);     // 子进程请求被父进程跟踪
    execl("/bin/ls", "ls", NULL);
} else {
    int st; waitpid(pid, &st, 0);               // 子进程在 exec 后停止（SIGTRAP）
    while (1) {
        ptrace(PTRACE_SYSCALL, pid, 0, 0);      // 继续到下一次系统调用入口/出口
        waitpid(pid, &st, 0);
        if (WIFEXITED(st)) break;
        struct user_regs_struct regs;
        ptrace(PTRACE_GETREGS, pid, 0, &regs);
        printf("syscall %llu\n", regs.orig_rax);    // x86-64 系统调用号
    }
}
```

## 常用请求

| 请求                               | 作用                                  |
| -------------------------------- | ----------------------------------- |
| `PTRACE_TRACEME`                 | 被父进程跟踪                              |
| `PTRACE_ATTACH` / `PTRACE_SEIZE` | 附加到已有进程                             |
| `PTRACE_CONT`                    | 继续运行                                |
| `PTRACE_SYSCALL`                 | 运行到下次系统调用入口/出口停下                    |
| `PTRACE_SINGLESTEP`              | 单步一条指令                              |
| `PTRACE_PEEKDATA/POKEDATA`       | 读写 tracee 内存（或用 `process_vm_readv`） |
| `PTRACE_GETREGS/SETREGS`         | 读写寄存器                               |
| `PTRACE_O_TRACEFORK` 等选项         | 跟踪 fork/exec/clone                  |
| `PTRACE_DETACH`                  | 脱离                                  |

## 机制

``` mermaid
flowchart LR
    A["tracee 执行系统调用 或 收到信号"] --> B["内核 检查 PT_PTRACED"]
    B --> C["tracee 进入 TASK_TRACED 状态 停止"]
    C --> D["通知 tracer waitpid 返回"]
    D --> E["tracer 读写寄存器 内存 修改参数 返回值"]
    E --> F["tracer 调用 PTRACE_CONT 等恢复 tracee"]
```

图中：被跟踪进程每个事件都会**停下并通知 tracer**，tracer 在处理期间可以修改状态，再让它继续。这也是 `strace`
慢的原因（每次系统调用至少两次停止），对比 [perf trace](0685_Tools_Perf_trace.md)。

## 断点原理（gdb）

  - gdb 把断点地址处的指令字节替换为 `int3`（0xCC），执行时触发 SIGTRAP，内核通知 gdb。
  - 恢复时还原原指令、**单步**一次、再放回 `int3`。
  - 硬件断点/观察点用调试寄存器（DR0–DR3）。

## 权限与安全

``` bash
cat /proc/sys/kernel/yama/ptrace_scope
# 0 经典：同 uid 可跟踪   1 受限：只能跟踪自己的子孙   2 仅 CAP_SYS_PTRACE   3 禁用
sudo sysctl kernel.yama.ptrace_scope=1
```

| 限制                               | 说明                                                     |
| -------------------------------- | ------------------------------------------------------ |
| Yama LSM `ptrace_scope`          | 防止同用户进程互相读内存（窃取密钥/ssh agent）                           |
| `CAP_SYS_PTRACE`                 | 跟踪任意进程                                                 |
| 容器默认 seccomp                     | 禁用 `ptrace`（旧 Docker）；调试需 `--cap-add=SYS_PTRACE`       |
| 一个进程同时只能有一个 tracer               | **调试器占用后，另一个 `strace` 会失败**（`Operation not permitted`） |
| `/proc/PID/status` 的 `TracerPid` | 非 0 表示被跟踪（反调试常检查）                                      |

## 限制与替代

  - **性能差**：逐事件停止。生产观测请用 [perf trace](0685_Tools_Perf_trace.md)、eBPF，见
    [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)。
  - 现代内核提供 `seccomp` 的 **user notif**、`process_vm_readv`、`pidfd_getfd`
    等更窄的接口。
  - 相关：[strace](0343_Tools_Trace_strace.md)、[gdb](0243_Tools_gdb.md)、[seccomp](0366_Linux_Kernel_seccomp.md)、[系统调用路径](0364_Linux_Kernel_Syscall.md)。

## Reference

  - `man 2 ptrace`
  - [Playing with ptrace](https://www.linuxjournal.com/article/6100)
