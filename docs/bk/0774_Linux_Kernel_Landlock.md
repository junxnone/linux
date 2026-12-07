-----

| Title     | Linux Kernel Landlock                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:26Z`                               |
| Updated @ | `2026-12-07T03:52:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/774) |

-----

# Landlock

**Landlock** 是 Linux 的**非特权沙箱 LSM**（5.13+）：任何进程**无需
root**，可以自愿**限制自己（及子进程）**能访问的文件系统路径、TCP
端口等，限制**不可撤销、只能更严**。适合 Web 服务器、解析不可信数据的工具、容器运行时在进程内收缩权限。LSM
框架见 [LSM](0415_Linux_Kernel_Security_LSM.md)。

## 与其他沙箱对比

| 机制               | 需要特权        | 粒度                      | 配置方式                                                             |
| ---------------- | ----------- | ----------------------- | ---------------------------------------------------------------- |
| **Landlock**     | **否**       | 文件路径层级、TCP 端口、IPC（新版）   | 进程**自己**调用 3 个系统调用                                               |
| seccomp-bpf      | 否           | 系统调用号与寄存器参数（**无法检查路径**） | 进程自己，见 [seccomp](0366_Linux_Kernel_seccomp.md)                   |
| SELinux/AppArmor | 管理员（root）   | 全局策略，标签/路径              | 系统级，见 [SELinux 与 AppArmor 原理](0416_Linux_Kernel_Security_MAC.md) |
| namespace + 挂载   | 通常需 user ns | 视图隔离                    | 复杂                                                               |

Landlock 填补了"**非特权进程要按路径限制自己**"这个空白，可与 seccomp 叠加：seccomp 管系统调用，Landlock
管路径与端口。

## 使用流程

``` mermaid
flowchart LR
    A["landlock_create_ruleset 声明 要处理的访问权限类型"] --> B["landlock_add_rule 为 目录 或 端口 添加 允许的访问"]
    B --> C["prctl PR_SET_NO_NEW_PRIVS 1"]
    C --> D["landlock_restrict_self 加入当前线程 从此生效"]
    D --> E["此后访问 规则之外的路径 返回 EACCES"]
```

图中：先声明"我关心哪些类型的访问"（读、写、执行、创建…），再把**允许名单**加入规则集，最后对自己**上锁**；之后即使被攻破，攻击者也无法访问名单外路径。

## C 示例

``` c
#include <linux/landlock.h>
#include <sys/syscall.h>
#include <sys/prctl.h>
struct landlock_ruleset_attr attr = {
    .handled_access_fs = LANDLOCK_ACCESS_FS_READ_FILE | LANDLOCK_ACCESS_FS_READ_DIR |
                         LANDLOCK_ACCESS_FS_WRITE_FILE | LANDLOCK_ACCESS_FS_EXECUTE |
                         LANDLOCK_ACCESS_FS_MAKE_REG | LANDLOCK_ACCESS_FS_REMOVE_FILE,
    .handled_access_net = LANDLOCK_ACCESS_NET_BIND_TCP | LANDLOCK_ACCESS_NET_CONNECT_TCP,   // ABI v4+
};
int rs = syscall(SYS_landlock_create_ruleset, &attr, sizeof attr, 0);

struct landlock_path_beneath_attr pb = { .allowed_access = LANDLOCK_ACCESS_FS_READ_FILE | LANDLOCK_ACCESS_FS_READ_DIR };
pb.parent_fd = open("/usr", O_PATH | O_CLOEXEC);
syscall(SYS_landlock_add_rule, rs, LANDLOCK_RULE_PATH_BENEATH, &pb, 0);   // 允许读 /usr 下

struct landlock_net_port_attr np = { .allowed_access = LANDLOCK_ACCESS_NET_CONNECT_TCP, .port = 443 };
syscall(SYS_landlock_add_rule, rs, LANDLOCK_RULE_NET_PORT, &np, 0);       // 只允许连 443

prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
syscall(SYS_landlock_restrict_self, rs, 0);
close(rs);
```

高层封装：Rust `landlock` crate、Go
`go-landlock`、`landlock-restrict`/`landrun` 命令行包装、systemd 的
`LandlockRules`（提案）。

## 启用与检查

``` bash
cat /sys/kernel/security/lsm                             # 应包含 landlock
grep CONFIG_SECURITY_LANDLOCK /boot/config-$(uname -r)
# 启动参数：lsm=landlock,lockdown,yama,integrity,apparmor
# 运行时探测 ABI 版本：landlock_create_ruleset(NULL, 0, LANDLOCK_CREATE_RULESET_VERSION)
```

| ABI      | 能力                       |
| -------- | ------------------------ |
| v1（5.13） | 文件系统访问                   |
| v2（5.19） | 跨目录 `rename/link`（REFER） |
| v3（6.2）  | `truncate`               |
| v4（6.7）  | **TCP bind/connect 端口**  |
| v5（6.10） | `ioctl` 设备               |
| v6（6.12） | 抽象 Unix socket、信号范围      |

## 要点与限制

  - **只能更严**：规则集叠加是交集，且无法撤销；对线程生效、`fork`/`clone` 继承。
  - 访问检查基于**目录层级**（"路径之下"），不是路径字符串匹配，抗符号链接/mount 绕过。
  - 不控制系统调用本身（用 seccomp 补充），不控制**已打开的 fd**（先打开再限制可保留访问权）。
  - 与容器：运行时可以为容器内进程默认加 Landlock；应用也可自我加固，见 [seccomp
    profile](0922_Security_seccompProfile.md)。
  - 与 [系统调用过滤与 audit](0712_Linux_Kernel_SyscallFilter.md) 的路径限制短板互补。

## Reference

  - [内核文档 Landlock](https://docs.kernel.org/userspace-api/landlock.html)
  - [landlock.io](https://landlock.io/)
