-----

| Title     | Linux Kernel AddSyscall                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:08Z`                               |
| Updated @ | `2026-12-06T03:38:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/711) |

-----

# 新增一个系统调用

系统调用是用户态进入内核的稳定接口。**新增系统调用是内核中很重的决定**（ABI 永久承诺），社区通常建议优先用
`ioctl`、`/proc`/`sysfs`、`netlink` 或新的设备接口。本文以 x86-64 学习为目的演示流程。路径见
[系统调用路径](0364_Linux_Kernel_Syscall.md)。

## 步骤（以 x86-64 为例）

### 1 实现

``` c
// kernel/hello.c（新文件，并在 kernel/Makefile 中添加 obj-y += hello.o）
#include <linux/syscalls.h>
#include <linux/kernel.h>

SYSCALL_DEFINE2(hello, const char __user *, name, size_t, len)
{
    char buf[64];
    if (len >= sizeof(buf)) return -EINVAL;
    if (copy_from_user(buf, name, len)) return -EFAULT;     // 永远不要直接解引用用户指针
    buf[len] = 0;
    pr_info("hello syscall: %s\n", buf);
    return 0;
}
```

`SYSCALL_DEFINEn` 宏处理参数、符号与 tracing；n 为参数个数。

### 2 注册系统调用号

``` text
# arch/x86/entry/syscalls/syscall_64.tbl
548   common   hello    sys_hello
```

### 3 声明（头文件）

``` c
// include/linux/syscalls.h
asmlinkage long sys_hello(const char __user *name, size_t len);
```

### 4 编译内核并测试

``` bash
make -j$(nproc) && sudo make modules_install install && sudo reboot
```

``` c
// test.c
#define _GNU_SOURCE
#include <unistd.h>
#include <sys/syscall.h>
#include <string.h>
int main(void) { const char *n = "world"; return syscall(548, n, strlen(n)); }
```

``` bash
gcc test.c -o test && ./test && dmesg | tail -1
strace ./test              # 看到 syscall_0x224(...)，号码为 548
```

编译见 [编译与安装内核](0355_Linux_Kernel_Build.md)，用 QEMU 测试更快：[QEMU
调试内核](0464_Driver_Debug_QEMU.md)。

## 调用路径

``` mermaid
flowchart LR
    A["用户态 syscall 指令 rax=548"] --> B["entry_SYSCALL_64 保存寄存器"]
    B --> C["do_syscall_64 通过 sys_call_table 索引"]
    C --> D["__x64_sys_hello 参数提取"]
    D --> E["__do_sys_hello 你的实现"]
    E --> F["返回值 到 rax sysret 回用户态"]
```

图中：系统调用号是 `sys_call_table` 的下标；`SYSCALL_DEFINE` 宏生成包装函数，负责从寄存器取参数。

## 要点

| 要点       | 说明                                                                                                                            |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **用户指针** | 必须用 `copy_from_user`/`copy_to_user`/`get_user`/`put_user`，见 [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md) |
| 参数检查     | 长度、标志位、未知标志返回 `-EINVAL`（预留扩展）                                                                                                 |
| 返回值      | 成功 ≥ 0，失败 `-errno`                                                                                                            |
| 权限       | 检查 `capable(CAP_...)`                                                                                                         |
| 32 位兼容   | `compat_sys_*`，`syscall_32.tbl`                                                                                               |
| ABI 稳定   | 一旦发布永不改变：用 `flags` 参数和版本化的结构体（`struct clone_args` + `size` 字段）预留扩展                                                            |
| 多架构      | 需要在各架构的表中注册；新系统调用倾向使用**统一表** `include/uapi/asm-generic/unistd.h`                                                              |
| 文档       | man page、`Documentation/`、selftests（见 [kselftest](0469_Driver_Dev_kselftest.md)）                                              |

## 进入上游的流程

新增系统调用需要 **linux-api 邮件列表评审**，并附带 man 页与测试，详见
`Documentation/process/adding-syscalls.rst` 与 [邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。多数需求最终是用 `ioctl`、`io_uring`
操作码或文件描述符接口（`pidfd`、`memfd`）实现。

## 无需改内核的替代

  - 内核模块 + 字符设备 + `ioctl`，见 [ioctl](0431_Driver_Char_ioctl.md)。
  - eBPF 程序与 maps。
  - 用户态 `LD_PRELOAD` 拦截 libc 封装。

## Reference

  - [内核文档
    adding-syscalls](https://docs.kernel.org/process/adding-syscalls.html)
