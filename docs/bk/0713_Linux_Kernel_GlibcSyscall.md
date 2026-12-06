-----

| Title     | Linux Kernel GlibcSyscall                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:31Z`                               |
| Updated @ | `2026-12-06T03:38:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/713) |

-----

# glibc 封装与 syscall 函数

用户程序很少直接触发系统调用，而是调用 **glibc 提供的封装函数**（`open()`、`read()`、`fork()`）。理解"封装
≠ 系统调用"能解释版本差异、`errno`、`strace` 输出与何时用 `syscall()`。

## 封装做了什么

``` mermaid
flowchart LR
    A["应用 read fd buf n"] --> B["glibc read 封装"]
    B --> C["设置 rax 为 系统调用号 参数入寄存器 rdi rsi rdx"]
    C --> D["syscall 指令 陷入内核"]
    D --> E["内核返回 值 或 负 errno"]
    E --> F["glibc 若 返回负 errno 则 设置 errno 返回 -1"]
```

图中：封装把 C 调用约定转为系统调用 ABI；内核用负数表示 `-errno`，glibc 转换为 **`-1` + 线程局部
`errno`**，这是 C 层面的约定，裸系统调用没有 `errno`。

## 封装与系统调用并不总一一对应

| 情形           | 例子                                                                                                               |
| ------------ | ---------------------------------------------------------------------------------------------------------------- |
| 封装名与系统调用名不同  | `fork()` → `clone`；`open()` → `openat`；`stat()` → `newfstatat`/`statx`；`pthread_create()` → `clone3`/`clone`     |
| 一个封装调用多个系统调用 | `popen`、`system`（fork + exec + wait）；`opendir` + `readdir` 用 `getdents64`                                        |
| 封装完全在用户态     | `getpid()`（旧版缓存）、`strlen`、`malloc`（可能 `brk`/`mmap`）、`gettimeofday`（**vDSO**，见 [vDSO](0365_Linux_Kernel_vDSO.md)） |
| 封装增加功能       | `printf` 带缓冲，直到 `write`                                                                                          |
| 版本差异         | 新内核有新系统调用，旧 glibc 没有封装（如 `memfd_create`、`io_uring_setup`、`getrandom` 早期）                                         |

用 `strace` 验证真实系统调用，见 [strace](0343_Tools_Trace_strace.md)：

``` bash
strace -e trace=openat,fork,clone ./a.out
ltrace ./a.out                               # 库函数调用，见 [ltrace](0344_Tools_Trace_ltrace.md)
```

## 直接使用 syscall()

``` c
#define _GNU_SOURCE
#include <unistd.h>
#include <sys/syscall.h>
// 没有 glibc 封装的新系统调用
long tid = syscall(SYS_gettid);                   // 老 glibc 没有 gettid()
int fd = syscall(SYS_memfd_create, "x", 0);
long r = syscall(SYS_getrandom, buf, n, 0);
if (r == -1) perror("syscall");                    // syscall() 函数同样设置 errno
```

`syscall()` 是 glibc 提供的通用入口，参数为**系统调用号**（`SYS_xxx`，来自
`<sys/syscall.h>`）。号码因架构而异，不要硬编码：x86-64 的 `read` 是 0，ARM64 是 63。

## 内联汇编（理解原理）

``` c
long my_write(int fd, const void *buf, size_t n) {
    long ret;
    asm volatile("syscall" : "=a"(ret)
        : "a"(1 /* SYS_write x86-64 */), "D"(fd), "S"(buf), "d"(n)
        : "rcx", "r11", "memory");                  // syscall 指令会破坏 rcx r11
    return ret;                                      // 负数为 -errno，没有设置 errno
}
```

x86-64 约定：号码在 `rax`，参数依次 `rdi, rsi, rdx, r10, r8, r9`（注意第 4 个是 `r10` 而不是
C 的 `rcx`），返回值在 `rax`。

## 常见陷阱

  - **`errno` 是线程局部变量**，要在失败后立即读取（其它调用可能覆盖）。
  - 负返回值范围：`-4095..-1` 才是错误；`mmap` 之类返回地址可能是"负数"形态的合法值，所以 glibc 按此范围判断。
  - 信号中断：`EINTR`，用 `SA_RESTART` 或循环重试。
  - 静态链接/musl（[Alpine Linux](0480_Linux_Distro_Alpine.md)）封装行为略有差异。
  - 容器 seccomp 可能阻止某系统调用，导致 `EPERM`/`ENOSYS`，见 [系统调用过滤与
    audit](0712_Linux_Kernel_SyscallFilter.md)。

## 开发建议

1.  优先使用 glibc/libc 封装（可移植）。
2.  新特性在老 glibc 上缺封装时用 `syscall()`，并加特性检测与降级。
3.  内核实现见
    [系统调用路径](0364_Linux_Kernel_Syscall.md)、[新增一个系统调用](0711_Linux_Kernel_AddSyscall.md)。

## Reference

  - `man 2 syscall`、`man 2 syscalls`
  - [x86-64 syscall 表](https://filippo.io/linux-syscall-table/)
