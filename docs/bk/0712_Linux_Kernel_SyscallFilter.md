-----

| Title     | Linux Kernel SyscallFilter                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:24Z`                               |
| Updated @ | `2026-12-07T03:54:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/712) |

-----

# 系统调用过滤与 audit

对进程的**系统调用**进行**限制与记录**是主机安全的重要手段：**seccomp** 限制进程能用哪些系统调用（预防），**audit**
记录发生了哪些系统调用（检测/合规）。二者互补。

## 对比

| 机制                   | 作用              | 位置                                    | 典型使用                                             |
| -------------------- | --------------- | ------------------------------------- | ------------------------------------------------ |
| **seccomp-bpf**      | 对调用**过滤/拒绝/杀死** | 进程自愿加载或容器运行时、systemd 设置               | 沙箱：Chrome、Docker 默认 profile                      |
| **Linux Audit**      | 对调用**记录日志**     | 内核审计子系统 + `auditd`                    | 合规审计、入侵检测，见 [审计 auditd](0291_Security_auditd.md) |
| ptrace               | 拦截并修改           | 调试器                                   | 不适合生产，见 [ptrace 原理](0710_Linux_Kernel_ptrace.md) |
| eBPF（LSM/tracepoint） | 观测或策略           | 见 [eBPF 安全](0920_Security_eBPFSec.md) | 运行时安全、Falco                                      |

## seccomp 过滤

``` c
#include <seccomp.h>
scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_ERRNO(EPERM));       // 默认拒绝并返回 EPERM
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
seccomp_load(ctx);                                               // 之后只允许 read write exit_group
```

| 动作                         | 含义            |
| -------------------------- | ------------- |
| `SECCOMP_RET_ALLOW`        | 允许            |
| `SECCOMP_RET_ERRNO`        | 失败并返回指定 errno |
| `SECCOMP_RET_KILL_PROCESS` | 杀进程           |
| `SECCOMP_RET_TRAP`         | 发 SIGSYS      |
| `SECCOMP_RET_LOG`          | 允许并记录日志       |
| `SECCOMP_RET_USER_NOTIF`   | 通知用户态监督进程决策   |

systemd：`SystemCallFilter=@system-service`，见 [systemd
服务沙箱加固](0563_Linux_systemd_Hardening.md)；Docker：`--security-opt
seccomp=profile.json`，详见 [seccomp
profile](0922_Security_seccompProfile.md)；内核机制见
[seccomp](0366_Linux_Kernel_seccomp.md)。

## audit 记录系统调用

``` bash
sudo auditctl -a always,exit -F arch=b64 -S execve -k exec_log             # 记录所有 execve
sudo auditctl -a always,exit -F arch=b64 -S openat -F exit=-EACCES -k denied_open
sudo auditctl -a always,exit -F arch=b64 -S unlink,unlinkat,rename -F auid>=1000 -F auid!=-1 -k delete
sudo auditctl -l                                                            # 当前规则
sudo ausearch -k exec_log -ts today | aureport -x --summary
sudo ausearch -sc execve -i | head
```

规则持久化放在 `/etc/audit/rules.d/*.rules` 并 `augenrules --load`。日志在
`/var/log/audit/audit.log`，字段含 `syscall=59`、`a0`–`a3`、`auid`（登录
UID）、`exe`、`success`。

## 流程

``` mermaid
flowchart LR
    A["进程发起系统调用"] --> B["内核入口 syscall_enter 钩子"]
    B --> C["seccomp 过滤器 BPF 判断 允许 拒绝 杀死"]
    C -->|允许| D["执行系统调用"]
    D --> E["audit 子系统 按规则记录 输出到 auditd"]
    C -->|拒绝| F["返回错误 或 SIGSYS 同样可记录"]
```

图中：seccomp 在系统调用**执行前**决策，audit 在系统调用**入口/出口**按规则记录；两者可叠加使用。

## 选型

| 需求           | 方案                                                                    |
| ------------ | --------------------------------------------------------------------- |
| 限制容器/服务能做什么  | seccomp（默认 profile 禁约 40+ 危险调用，如 `mount`、`reboot`）                    |
| 满足等保/PCI 审计  | auditd 规则 + 集中收集，见 [日志审计与留存策略](0589_Tools_OS_LogAudit.md)             |
| 发现异常行为       | [Tracee 与 Falco](0684_Security_Falco.md)（eBPF，规则更灵活）                  |
| 开发时找出需要的系统调用 | `strace -c`、`perf trace -s`、`oci-seccomp-bpf-hook`、`seccomp` 的 LOG 模式 |

## 注意

  - seccomp 的 `execve` 后不能撤销，**只能更严不能放宽**。
  - audit 规则太多会带来性能与日志量问题（`execve` 全量记录要评估）。
  - 参数检查（如限制 `open` 的 flags）受 BPF
    只能检查寄存器值的限制：**无法解引用用户指针**（路径字符串），路径限制应使用
    LSM/Landlock，见 [Landlock](0774_Linux_Kernel_Landlock.md)。

## Reference

  - [内核文档 seccomp
    filter](https://docs.kernel.org/userspace-api/seccomp_filter.html)
  - `man 8 auditctl`
