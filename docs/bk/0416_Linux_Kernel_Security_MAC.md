-----

| Title     | Linux Kernel Security MAC                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:08Z`                               |
| Updated @ | `2026-11-30T02:49:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/416) |

-----

# SELinux 与 AppArmor 原理

[SELinux 与 AppArmor](0288_Security_SELinux.md)
介绍了命令与排错；本文讲它们**在内核里怎样做出"允许/拒绝"的判决**——两者基于同一个
[LSM](0415_Linux_Kernel_Security_LSM.md) 框架，但**模型不同**：SELinux
是**基于标签（label）的类型强制**，AppArmor 是**基于路径（path）的配置文件**。

## 两种模型

``` mermaid
flowchart TD
    subgraph SELinux 标签模型
      S1["进程有 域 type 如 httpd_t"] --> S2["访问对象有 类型 如 httpd_sys_content_t"]
      S2 --> S3["策略规则：allow httpd_t httpd_sys_content_t : file { read open getattr }"]
    end
    subgraph AppArmor 路径模型
      A1["进程绑定到 profile 如 /usr/sbin/nginx"] --> A2["访问对象用 路径 描述"]
      A2 --> A3["profile 规则：/var/www/** r,  deny /etc/shadow r,"]
    end
```

图中：

  - **SELinux**：给**每个进程**和**每个对象**（文件、端口、套接字…）打**标签**，策略规定"某类**域**能对某类**类型**做某些**操作**"。标签附着在对象上（文件扩展属性），**与路径无关**。
  - **AppArmor**：给**程序**写一份
    **profile**，直接用**路径名**描述它能访问的文件、能力、网络。对象没有标签，判决依据**访问的路径**。
  - 关键差异：**移动/硬链接/bind mount** 同一个文件时，SELinux 的标签随 inode 走（安全），AppArmor
    的路径判决会随路径变化（需要考虑多个路径）。

## SELinux 原理

### 安全上下文与类型强制

每个主体/客体有一个**安全上下文**：`user:role:type:level`，例如：

``` text
system_u:system_r:httpd_t:s0              进程（Apache，运行在 httpd_t 域）
system_u:object_r:httpd_sys_content_t:s0   文件（网页内容）
```

核心是 **类型强制（Type Enforcement, TE）**：策略由大量 `allow` 规则组成：

``` text
allow httpd_t httpd_sys_content_t:file { read getattr open };      # httpd_t 域的进程能读 httpd_sys_content_t 类型的文件
allow httpd_t http_port_t:tcp_socket name_bind;                     # 能绑定 http_port_t 标记的端口
type_transition init_t httpd_exec_t:process httpd_t;                # init 域执行 httpd_exec_t 文件时，转入 httpd_t 域（域转换）
```

  - **默认拒绝**：没有 `allow` 规则就拒绝。
  - **客体类（object class）**与**权限**：`file {read write
    execute…}`、`tcp_socket {bind connect…}`、`process {transition
    signal…}`……每个类有自己的权限集合。
  - **域转换**：进程执行某类型的程序时自动切换到另一个域（最小权限：Web 服务器进程只有 `httpd_t` 的权限，即使是 root
    启动）。

此外还有 **RBAC**（角色，限制用户能进入哪些域）与 **MLS/MCS**（多级/多类别安全，`s0:c1,c2`
类别标签）：**容器运行时用 MCS
给每个容器随机分配类别**（`container_t:s0:c123,c456`），使不同容器互相不能访问对方的文件，即使类型相同，见
[Docker 基础](0295_Linux_Container_Docker.md)。

### 判决流程与 AVC

``` mermaid
flowchart TD
    A["LSM 钩子：security_file_open 等"] --> B["取主体 SID 与 客体 SID 安全标识符 加上 类与权限"]
    B --> C{"AVC 访问向量缓存 命中?"}
    C -->|"是"| D["直接用缓存结果 快"]
    C -->|"否"| E["向安全服务器 查询策略 security_compute_av"]
    E --> F["策略数据库 allow 规则 booleans 约束"]
    F --> G["结果存入 AVC"]
    G --> H{"允许?"}
    D --> H
    H -->|"否"| I["拒绝并记录 avc: denied 到审计日志"]
    H -->|"是"| J["放行"]
```

图中：

  - 标签在内核里用整数 **SID** 表示；每次访问用（源 SID，目标 SID，类）去查 **AVC**（Access Vector
    Cache，访问向量缓存），**命中则几乎无开销**。
  - 未命中才进入**安全服务器**按策略计算，并把结果缓存。策略加载后**常驻内核内存**，运行时通过
    **selinuxfs**（`/sys/fs/selinux`）管理：`load`（加载策略）、`enforce`、`booleans/`、`avc/hash_stats`。
  - \*\*布尔值（boolean）\*\*是策略中预置的开关（`httpd_can_network_connect`），修改立即生效，无需重编策略。
  - **Permissive** 模式：不阻止，只记录；**Enforcing**：阻止并记录，见 [SELinux 与
    AppArmor](0288_Security_SELinux.md)。

<!-- end list -->

``` bash
ls /sys/fs/selinux/                          # selinuxfs：enforce policy booleans avc ...
cat /sys/fs/selinux/enforce                  # 1 enforcing 0 permissive
cat /sys/fs/selinux/avc/cache_stats          # AVC 命中统计：lookups hits misses allocations
sesearch -A -s httpd_t -t httpd_sys_content_t -c file       # 查询策略规则（setools）
seinfo -t | head                             # 策略中的类型总数
ls -Z /var/www; ps -eZ | head                # 标签，见 文件权限 文章
sudo ausearch -m avc -ts recent | audit2why  # 解释拒绝原因，见 审计 auditd
```

### 标签的存放与重打标

文件标签存在文件系统的 **xattr** `security.selinux` 中（需要文件系统支持）；新文件的标签由**父目录标签 +
创建进程域 + `type_transition` 规则**决定。`restorecon` 按
`file_contexts`（正则路径规则）重打标签；系统更新策略后用 `fixfiles relabel` 或 `touch
/.autorelabel`（重启时全盘重打）。

## AppArmor 原理

### Profile 与附着

AppArmor 的策略单位是 **profile**，通常对应一个可执行文件路径，规则用路径与权限描述：

``` text
#include <tunables/global>
/usr/sbin/nginx {
  #include <abstractions/base>
  capability net_bind_service,
  network inet stream,
  /etc/nginx/** r,
  /var/log/nginx/*.log w,
  /var/www/** r,
  deny /etc/shadow rwklx,
  /usr/lib/** mr,                     # m：允许 mmap 可执行映射
  /bin/dash ix,                       # ix：执行并继承当前 profile；px：切换到目标自己的 profile；ux：不受限执行
}
```

  - 进程在 **`exec` 时按可执行文件路径匹配 profile 并"附着"**（attachment）；子程序按规则
    `ix/px/cx/ux` 继承或切换。
  - 规则分为：**文件**（路径 + 权限 `r w a x m k
    l`）、**能力**（`capability`）、**网络**（`network`）、**挂载、信号、ptrace、dbus**
    等。
  - 没有任何 profile 的进程是 **unconfined**（不受限）；这是 AppArmor 与 SELinux
    的一个差别：SELinux 对**所有**进程都有标签与策略（默认全部受限），AppArmor 只限制**写了
    profile 的程序**。

### 内核实现

  - profile
    在用户态（`apparmor_parser`）**编译为有限自动机（DFA）**，加载进内核（`/sys/kernel/security/apparmor/`）；内核匹配路径时**用
    DFA 逐字符转移**，时间与路径长度成线性，与规则条数无关，效率很高。
  - 钩子触发时，内核通过 `d_path` 取得对象在**当前挂载命名空间下的路径**，再用 DFA
    判断；因此容器（不同挂载命名空间）里同一个文件可能有不同路径，需要策略适配（`attach_disconnected`、`chroot_relative`
    标志）。
  - 运行模式：**enforce**（强制）、**complain**（只记录，学习模式）、**unconfined**、**kill**。
  - 一个任务的当前 profile 在 `/proc/<pid>/attr/current`（如 `/usr/sbin/nginx
    (enforce)`）。

<!-- end list -->

``` bash
sudo aa-status                                # 已加载 profile 与受限进程
cat /sys/kernel/security/apparmor/profiles    # 内核中已加载的 profile 名称与模式
cat /proc/<pid>/attr/current                  # 进程的受限状态
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx       # 重新编译并替换
sudo aa-genprof /usr/bin/myapp; sudo aa-logprof              # 交互式生成/更新（学习日志）
journalctl -k -g 'apparmor="DENIED"'          # 拒绝日志，见 journalctl 文章
```

## 对比

| 对比         | SELinux                     | AppArmor                                    |
| ---------- | --------------------------- | ------------------------------------------- |
| 模型         | 标签（类型强制 + MLS/MCS + RBAC）   | 路径（profile）                                 |
| 默认策略范围     | **所有**进程与对象                 | 仅有 profile 的程序，其余 unconfined                |
| 对象标识       | 标签存于 inode xattr            | 路径（不存储）                                     |
| 文件移动/硬链接   | 标签跟随 inode，**安全**           | 路径变化，规则需覆盖所有路径；硬链接可能绕过（内核对硬链接创建有限制）         |
| 表达力        | 极强（网络、IPC、MLS、跨域交互、细粒度类与权限） | 较弱但够用，易读                                    |
| 策略复杂度与学习曲线 | **高**                       | **低**，上手快                                   |
| 性能         | AVC 缓存，开销小                  | DFA 匹配，开销小                                  |
| 默认发行版      | RHEL/Fedora/CentOS/Android  | Ubuntu/Debian（可选）/SUSE                      |
| 容器隔离       | MCS 类别隔离每个容器（强）             | 每容器 profile（`docker-default`），隔离靠路径/profile |
| 适合         | 高安全要求、多租户、合规                | 快速加固单个服务、桌面应用沙箱（Snap 使用 AppArmor）           |

## 相关机制的区别

  - **标签/路径 与 seccomp**：MAC 限制"能访问**什么对象**"，seccomp 限制"能调用**什么系统调用**"，见
    [seccomp](0366_Linux_Kernel_seccomp.md)。
  - **与 capabilities**：MAC 可以进一步限制 capability 的使用（SELinux 的 `capability`
    类，AppArmor 的 `capability` 规则），见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。
  - **与审计**：拒绝通过审计子系统记录，见 [审计 auditd](0291_Security_auditd.md)。

## 常见问题

1.  **为什么 root 也被拒绝**：MAC 对 root 同样适用；root 的 DAC 特权不等于 MAC 允许。
2.  **SELinux 与路径无关，为什么 `restorecon` 用路径**：`file_contexts`
    用路径正则**决定应打的标签**，标签打上之后判决只看标签。
3.  **AppArmor 在容器里路径对不上**：挂载命名空间不同，路径视图不同；用 `attach_disconnected`/调整
    profile。
4.  **性能开销大吗**：很小（AVC/DFA 缓存），典型 \< 1–2%。
5.  **学习模式**：SELinux 用 permissive + `audit2allow`，AppArmor 用 complain 模式
    + `aa-logprof`；产出需人工审查，不要盲目放行。

## 相关文章

  - [LSM](0415_Linux_Kernel_Security_LSM.md)
  - [SELinux 与 AppArmor](0288_Security_SELinux.md)
  - [内核加固](0417_Linux_Kernel_Security_Hardening.md)
  - [审计 auditd](0291_Security_auditd.md)
