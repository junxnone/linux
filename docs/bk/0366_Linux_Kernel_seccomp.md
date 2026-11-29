-----

| Title     | Linux Kernel seccomp                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:03Z`                               |
| Updated @ | `2026-11-29T17:50:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/366) |

-----

# seccomp

seccomp（secure computing mode）是 Linux
内核的**系统调用过滤**机制：进程可以给自己（及其子进程）安装一份**允许/禁止系统调用的规则**，之后每次系统调用都会先经过检查，不允许的调用会被**拒绝、杀死进程或通知监控者**。它大大缩小了被攻破程序能对内核做的事情，是容器沙箱、浏览器沙箱、systemd
服务加固的基础。系统调用本身见 [系统调用路径](0364_Linux_Kernel_Syscall.md)。

## 工作位置

``` mermaid
flowchart LR
    A["应用 发起系统调用"] --> B["内核入口 entry_SYSCALL_64"]
    B --> C{"seccomp 过滤器 BPF 程序"}
    C -->|"ALLOW"| D["正常执行系统调用"]
    C -->|"ERRNO"| E["不执行 返回错误码"]
    C -->|"KILL"| F["杀死进程 或 线程"]
    C -->|"TRAP"| G["发送 SIGSYS"]
    C -->|"USER_NOTIF"| H["通知用户态监督进程 由它决定"]
```

图中：

  - 过滤发生在**系统调用入口、真正执行之前**，所以不受调用本身的实现影响，也难以绕过（除非本身允许了危险调用）。
  - 过滤规则是一段 **classic BPF 程序**：输入是 `struct
    seccomp_data`（系统调用号、架构、参数、指令指针），输出是一个动作。
  - 关键结论：seccomp
    是"**系统调用的白名单/黑名单防火墙**"。注意它**按调用号和参数值**判断，不能解引用用户指针指向的内容（如判断
    `open` 的路径），那需要 LSM（见 [LSM](0415_Linux_Kernel_Security_LSM.md)）或
    USER\_NOTIF。

## 两种模式

| 模式                                | 说明                                                               |
| --------------------------------- | ---------------------------------------------------------------- |
| **strict**（`SECCOMP_MODE_STRICT`） | 只允许 `read`、`write`、`exit`、`sigreturn` 四个调用，其他一律 SIGKILL；极严格，用途很窄 |
| **filter**（`SECCOMP_MODE_FILTER`） | 用 BPF 程序自定义规则，**实际常用**                                           |

## 过滤动作

| 动作                                         | 含义                                             |
| ------------------------------------------ | ---------------------------------------------- |
| `SECCOMP_RET_ALLOW`                        | 允许                                             |
| `SECCOMP_RET_ERRNO`                        | 不执行，返回指定 errno（如 `EPERM`），应用可能优雅处理             |
| `SECCOMP_RET_KILL_PROCESS` / `KILL_THREAD` | 杀死整个进程 / 线程（SIGSYS，退出码 159）                    |
| `SECCOMP_RET_TRAP`                         | 发送 SIGSYS，可由进程捕获                               |
| `SECCOMP_RET_TRACE`                        | 通知 ptrace 追踪者决定（`strace --seccomp-bpf` 利用它降开销） |
| `SECCOMP_RET_LOG`                          | 允许并记录到审计日志，用于**学习阶段**收集需要的调用                   |
| `SECCOMP_RET_USER_NOTIF`                   | 把调用交给用户态监督者处理（容器运行时用）                          |

多个过滤器叠加时，取**优先级最严格**的结果。

## 安装过滤器（C 示例）

``` c
#include <seccomp.h>        // libseccomp：高级封装，sudo apt install libseccomp-dev
#include <unistd.h>
#include <stdio.h>

int main(void) {
    scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_ERRNO(EPERM));     // 默认：全部拒绝，返回 EPERM
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
    seccomp_load(ctx);                                              // 加载（需要 no_new_privs 或 CAP_SYS_ADMIN）
    write(1, "ok\n", 3);                                            // 允许
    printf("x\n");                                                  // printf 可能用 fstat 等调用 → 被拒绝
    return 0;
}
```

``` bash
gcc t.c -o t -lseccomp && ./t          # 见 gcc 文章
strace ./t                              # 观察被拒绝的调用 EPERM
```

底层接口：

``` c
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);                       // 必需：禁止之后通过 exec 获得新特权（setuid）
prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &prog);            // 或 syscall(SYS_seccomp, SECCOMP_SET_MODE_FILTER, flags, &prog)
```

要点：

  - **`no_new_privs` 必须先设置**（除非有 `CAP_SYS_ADMIN`），否则普通进程不能安装过滤器——防止通过
    setuid 程序绕过过滤。
  - 过滤器**一旦安装不能移除，只能再叠加更严格的**，并会被**子进程继承**（`fork`、`exec`
    之后依然有效），所以沙箱可以在启动目标程序之前设置。
  - 编写规则时要特别注意**架构**（x86-64 与 32 位兼容调用的号码不同）：规则里应检查 `arch` 字段，否则可能被 32
    位调用绕过（libseccomp 已处理）。

## 容器与系统中的使用

### Docker / Podman

``` bash
docker run --rm alpine sh -c 'grep Seccomp /proc/self/status'
# Seccomp: 2          ← 2 表示 filter 模式已启用（0 未启用，1 strict）
docker run --security-opt seccomp=unconfined ...       # 关闭（调试，不推荐）
docker run --security-opt seccomp=/path/profile.json ...    # 自定义 profile
```

Docker 默认 profile 是一份**允许大多数常用调用、拒绝约 44 个危险调用**（如
`keyctl`、`mount`、`reboot`、`kexec_load`、`ptrace`（旧版）等）的名单，见 [Docker
基础](0295_Linux_Container_Docker.md)、[镜像与容器](0296_Linux_Container_Docker_Image.md)。profile（JSON）示例片段：

``` json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    { "names": ["read", "write", "openat", "close", "exit_group"], "action": "SCMP_ACT_ALLOW" }
  ]
}
```

### systemd 服务

``` ini
[Service]
SystemCallFilter=@system-service         # 只允许一组常见服务所需调用
SystemCallFilter=~@privileged @resources  # 在此基础上再禁止特权/资源类调用
SystemCallArchitectures=native
SystemCallErrorNumber=EPERM
NoNewPrivileges=yes
```

systemd
把系统调用分成**组**（`@file-system`、`@network-io`、`@process`、`@privileged`、`@mount`……），用
`systemd-analyze syscall-filter` 查看各组包含什么，用 `systemd-analyze security
服务名` 评估整体加固程度，见 [unit 文件编写](0254_Linux_systemd_Unit.md)。

### 其他使用者

Chrome/Firefox 渲染进程沙箱、OpenSSH 的预认证沙箱、Android
应用、Flatpak/Bubblewrap、Kubernetes（`securityContext.seccompProfile`）。

## 调试与制作 profile

``` bash
grep Seccomp /proc/<pid>/status                        # 0 无 / 1 strict / 2 filter
grep -i seccomp /proc/<pid>/status                     # 还有 Seccomp_filters: N（较新内核）
sudo dmesg | grep -i 'audit.*seccomp'                  # 被 KILL/LOG 的记录，见 dmesg 文章
sudo ausearch -m SECCOMP -ts recent                    # 审计记录，见 审计 auditd
strace -c -f ./app                                     # 收集程序实际用到的系统调用集合，作为白名单的基础
```

制作白名单的常见流程：

``` mermaid
flowchart TD
    A["用 strace 或 SECCOMP_RET_LOG 模式运行应用的完整功能 覆盖各场景"] --> B["汇总出现的系统调用 形成候选白名单"]
    B --> C["以 ERRNO 默认拒绝 + 白名单 测试 观察是否有功能失败"]
    C --> D["补充遗漏的调用 删除不必要的危险调用"]
    D --> E["最终用 KILL 或 ERRNO 部署 并保留日志监控"]
```

图中：

  - 先"学习"：在日志模式或用 [strace](0343_Tools_Trace_strace.md)
    找出程序**真正需要**的系统调用；再"收紧"：默认拒绝，只放行这些。
  - 覆盖要全面：错误处理路径、启动/退出、边缘功能触发的调用也需要，否则线上才出现 `EPERM`/被杀。
  - 白名单随程序版本、依赖库（glibc 版本）变化而变化，需要持续维护。

## 局限与注意

| 局限       | 说明                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------- |
| 不检查指针内容  | 不能按文件路径过滤 `open`；需要 LSM（AppArmor/SELinux，见 [SELinux 与 AppArmor](0288_Security_SELinux.md)）或 USER\_NOTIF 机制 |
| TOCTOU   | 参数在检查与使用之间被修改（针对用户指针），因此不可依赖指针内容过滤                                                                         |
| 误杀风险     | 库升级引入新的系统调用（如 glibc 用 `clone3`、`openat2`、`statx`）导致老 profile 拒绝而崩溃，容器常见                                    |
| 性能       | 过滤器是 BPF，开销很小（每次调用几十 ns，有 JIT）；规则很长时可用位图缓存优化（5.11+）                                                        |
| 与 ptrace | `PTRACE_O_SUSPEND_SECCOMP` 等需要权限，调试时 strace 仍可用                                                            |

## 常见问题

1.  **`Operation not permitted`（EPERM）在容器里**：某系统调用被默认 seccomp 拒绝，如在旧
    profile 中调用 `clone3`/`io_uring_setup`，更新 Docker/runc，或用
    `--security-opt seccomp=` 自定义。
2.  **进程被 `Bad system call`（SIGSYS，退出码 159）杀死**：触发了 KILL 动作，找到被禁调用，见
    `dmesg`/audit。
3.  **`seccomp_load` 报 `Operation not permitted`**：没有先设置 `no_new_privs`。
4.  **想临时关闭**：容器 `--security-opt seccomp=unconfined`，systemd 去掉
    `SystemCallFilter`；生产环境不要关闭。
5.  **和 AppArmor/SELinux 的关系**：互补：seccomp 限制**能调用什么系统调用**，LSM
    限制**能访问哪些对象**，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)、[系统加固](0290_Security_Hardening.md)。

## 相关文章

  - [系统调用路径](0364_Linux_Kernel_Syscall.md)
  - [LSM](0415_Linux_Kernel_Security_LSM.md)
  - [capabilities](0413_Linux_Kernel_Container_Capabilities.md)
  - [内核加固](0417_Linux_Kernel_Security_Hardening.md)
