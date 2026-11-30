-----

| Title     | Linux Kernel Security LSM                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:03Z`                               |
| Updated @ | `2026-11-30T02:49:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/415) |

-----

# LSM

**LSM**（Linux Security Modules，Linux
安全模块）是内核的**安全框架**：在内核处理敏感操作（打开文件、创建进程、发送信号、网络通信、挂载……）的关键位置预置了**安全钩子（hook）**，由**安全模块**注册回调来决定是否**允许**该操作。SELinux、AppArmor、Smack、TOMOYO
等强制访问控制（MAC）都是 LSM。使用见 [SELinux 与
AppArmor](0288_Security_SELinux.md)，原理见 [SELinux 与 AppArmor
原理](0416_Linux_Kernel_Security_MAC.md)。

## 在访问检查中的位置

``` mermaid
flowchart TD
    A["进程发起操作：如 open /etc/shadow"] --> B["传统 DAC 检查：属主 权限位 ACL capabilities"]
    B -->|"拒绝"| X["返回 EACCES 或 EPERM"]
    B -->|"允许"| C["LSM 钩子：security_inode_permission security_file_open ..."]
    C --> D{"各安全模块依次判断"}
    D -->|"任一拒绝"| X
    D -->|"全部允许"| E["操作继续执行"]
```

图中：

  - 内核先做**传统 DAC 检查**（自主访问控制，见
    [权限](0184_Linux_Permission.md)、[ACL](0287_Security_ACL.md)、[capabilities](0413_Linux_Kernel_Container_Capabilities.md)）；通过后再调用
    **LSM 钩子**。
  - LSM 只能让访问**更严格**（"限制性"）：钩子返回错误则拒绝；**不能放宽** DAC 已拒绝的访问。
  - 多个 LSM 同时启用时（"堆叠"），**任何一个拒绝即拒绝**。

## 钩子与实现

内核代码中的检查点调用 `security_xxx()` 函数，例如：

``` c
int vfs_open(...) {
    ...
    error = security_file_open(f);          // LSM 钩子：file open
    if (error) return error;
}
int security_task_kill(struct task_struct *p, struct kernel_siginfo *info, int sig, const struct cred *cred);   // 发信号前
int security_socket_connect(struct socket *sock, struct sockaddr *addr, int addrlen);                           // 连接前
int security_inode_create(struct inode *dir, struct dentry *dentry, umode_t mode);                              // 创建文件
```

钩子覆盖面很广（约 200+ 个）：文件/inode、进程/任务、凭据、套接字/网络、IPC、挂载/超级块、密钥、BPF、模块加载、perf
事件等。安全模块通过 `security_add_hooks()` 注册自己的回调（`struct
security_hook_list`），并在内核对象中保存私有数据的**安全 blob**（如
`inode->i_security`、`task->security`、`cred->security`），用于存放标签/状态。

## 内置的 LSM

| 类别                  | 模块                  | 说明                                                                                                               |
| ------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **主要（major）MAC**    | **SELinux**         | 基于标签的类型强制，策略强大复杂，RHEL/Fedora/Android 默认                                                                          |
|                     | **AppArmor**        | 基于路径的配置文件，易用，Ubuntu/SUSE 默认                                                                                      |
|                     | **Smack**           | 简单的标签 MAC，嵌入式/车载（Tizen）                                                                                          |
|                     | **TOMOYO**          | 基于路径与进程调用历史的学习模式                                                                                                 |
| **次要（minor）/ 特定功能** | **capabilities**    | 能力机制本身就是 LSM（总是启用），见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md)                                 |
|                     | **Yama**            | 限制 `ptrace`（`kernel.yama.ptrace_scope`），见 [strace](0343_Tools_Trace_strace.md)、[gdb 调试](0350_Linux_Debug_gdb.md) |
|                     | **LoadPin**         | 只允许从某个（只读）文件系统加载内核模块/固件（ChromeOS）                                                                                |
|                     | **SafeSetID**       | 限制 `setuid` 切换范围                                                                                                 |
|                     | **Lockdown**        | 内核锁定：限制 root 修改运行中内核（`/dev/mem`、模块、kexec、debugfs…），Secure Boot 下启用                                               |
|                     | **Landlock**（5.13+） | **非特权进程自我沙箱**：进程可以限制自己对文件系统/网络的访问，无需 root                                                                        |
|                     | **BPF LSM**（5.7+）   | 用 eBPF 程序实现自定义安全策略（Cilium Tetragon、KRSI），见 [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)                            |
|                     | **IPE**（较新）         | 完整性策略：只允许执行来自受信来源的代码                                                                                             |

## 堆叠与选择

早期只能有**一个**主要 MAC LSM；自 **5.1** 起支持 LSM **堆叠**（多个同时启用），但主要 MAC
模块（SELinux/AppArmor/Smack）之间仍多为互斥（共享安全 blob 资源，逐步放开）。

``` bash
cat /sys/kernel/security/lsm                  # 当前启用的 LSM 列表，如 lockdown,capability,landlock,yama,apparmor,ima,evm
cat /proc/cmdline | grep -o 'lsm=[^ ]*'       # 启动参数指定顺序，见 内核启动参数
cat /proc/self/attr/current                   # 本进程在当前 MAC 下的上下文/标签
grep -E 'CONFIG_SECURITY|CONFIG_LSM' /boot/config-$(uname -r)
```

启用与顺序：编译时 `CONFIG_LSM="landlock,lockdown,yama,integrity,apparmor"`
决定默认顺序；启动参数 `lsm=...` 覆盖；`security=selinux` 或
`security=apparmor` 选择主要模块。顺序影响钩子调用顺序（能力模块总是最先）。见 [内核配置
menuconfig](0354_Linux_Kernel_Config.md)、[内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## 安全 blob 与标签存放

| 对象            | 存放位置                                          | 例                                      |
| ------------- | --------------------------------------------- | -------------------------------------- |
| 文件            | inode 的**扩展属性**（磁盘持久）+ 内存 `inode->i_security` | SELinux 标签 `security.selinux`（`ls -Z`） |
| 进程            | `cred->security`                              | 进程的域/上下文                               |
| 套接字/端口/网络包    | `sock->sk_security`、`skb->secmark`            | 端口标签、包标记                               |
| 内核对象（IPC、密钥…） | 各自的 `security` 字段                             |                                        |

标签持久化依赖文件系统支持 **xattr**；不支持 xattr 的文件系统（如
vfat）需要挂载时指定统一上下文（`context=`），见 [mount
与 fstab](0260_Tools_OS_mount.md)。

## Landlock：无特权沙箱

任何进程都可以**自愿限制自己**（及之后的子进程），不可撤销：

``` c
// 概念：创建规则集 → 添加允许访问的路径 → 限制自身
int rs = landlock_create_ruleset(&attr, sizeof attr, 0);          // 声明要管控的访问类型（读/写/执行文件等）
landlock_add_rule(rs, LANDLOCK_RULE_PATH_BENEATH, &path_beneath, 0);   // 允许对 /usr、/tmp 某些访问
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);                            // 必需，见 seccomp 文章
landlock_restrict_self(rs, 0);                                     // 此后只能访问规则允许的路径
```

与 [seccomp](0366_Linux_Kernel_seccomp.md)（限制**系统调用**）互补：Landlock
限制**对哪些文件/端口可以操作**。适合浏览器、解析器、命令行工具自我加固；`landlock-sandboxer`
示例工具、`landlock`/`firejail` 集成。

## 与 seccomp、capabilities、命名空间的关系

| 机制                                                          | 限制什么                               |
| ----------------------------------------------------------- | ---------------------------------- |
| DAC（权限位/ACL）                                                | 谁（用户）能访问文件                         |
| [capabilities](0413_Linux_Kernel_Container_Capabilities.md) | 哪些**特权操作**能做                       |
| [seccomp](0366_Linux_Kernel_seccomp.md)                     | 哪些**系统调用**能用                       |
| **LSM（MAC）**                                                | 哪些**对象**能被哪类进程访问（策略强制，对 root 同样适用） |
| [namespace](0411_Linux_Kernel_Container_Namespace.md)       | 能**看到**哪些资源                        |
| [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)        | 能**用多少**资源                         |

容器安全是它们的叠加：任何一层单独都不够。

## 观察与排错

``` bash
sudo ausearch -m avc,user_avc,selinux_err -ts recent         # SELinux 拒绝，见 审计 auditd
sudo journalctl -k -g 'apparmor="DENIED"'                     # AppArmor 拒绝，见 journalctl 文章
sudo dmesg | grep -iE 'lsm|selinux|apparmor|landlock'         # 见 dmesg 文章
sudo bpftool prog list | grep -i lsm                          # BPF LSM 程序
```

排查"明明权限够却 Permission denied"时，先看是否有 MAC 拒绝日志；`strace` 看到 `EACCES`
而文件权限正确，多半是 LSM，见 [strace](0343_Tools_Trace_strace.md)。

## 开发：添加自己的钩子（概念）

``` c
static int my_file_open(struct file *file) { /* 检查并返回 0 或 -EACCES */ return 0; }
static struct security_hook_list my_hooks[] __ro_after_init = {
    LSM_HOOK_INIT(file_open, my_file_open),
};
static int __init my_lsm_init(void) { security_add_hooks(my_hooks, ARRAY_SIZE(my_hooks), "mylsm"); return 0; }
DEFINE_LSM(mylsm) = { .name = "mylsm", .init = my_lsm_init };
```

LSM 必须**编译进内核**（不是可加载模块，以防被卸载绕过）。更简单的方式是用 **BPF LSM** 在运行时加载策略，见 [eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)。

## 常见问题

1.  **LSM 与 DAC 的关系**：叠加，任一拒绝即拒绝，LSM 不能放宽 DAC。
2.  **能同时启用 SELinux 和 AppArmor 吗**：通常不行（主要 MAC 互斥）；可同时启用
    Yama、Lockdown、Landlock 等次要模块。
3.  **如何知道当前系统用的哪个**：`cat /sys/kernel/security/lsm`。
4.  **LSM 能防 root 吗**：能，MAC 策略对 root 也适用（除非策略允许）；这是它与 DAC 的核心区别。
5.  **关闭 LSM 的后果**：失去强制访问控制这一纵深防御层，见 [系统加固](0290_Security_Hardening.md)。

## 相关文章

  - [SELinux 与 AppArmor](0288_Security_SELinux.md)
  - [SELinux 与 AppArmor 原理](0416_Linux_Kernel_Security_MAC.md)
  - [内核加固](0417_Linux_Kernel_Security_Hardening.md)
  - [seccomp](0366_Linux_Kernel_seccomp.md)
