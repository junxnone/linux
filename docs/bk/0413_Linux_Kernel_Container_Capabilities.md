-----

| Title     | Linux Kernel Container Capabilities                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:48:53Z`                               |
| Updated @ | `2026-11-30T02:48:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/413) |

-----

# capabilities

传统 Unix 权限只有两档：**root（UID 0，几乎无所不能）**和**普通用户**。这太粗了：一个只需要"绑定 80
端口"的程序，不得不以 root 运行，一旦被攻破整个系统沦陷。**capabilities（能力）**把
root
的特权**拆成几十个独立的单元**（如"绑定特权端口""修改系统时间""加载内核模块"），可以**只授予进程需要的那几个**，贯彻**最小权限原则**。

## 基本概念

  - 特权操作不再检查"UID 是否为 0"，而是检查进程是否拥有**对应的 capability**（如
    `CAP_NET_BIND_SERVICE`）。
  - **root 进程**默认拥有全部 capabilities（兼容传统行为）；**非 root
    进程**默认没有，但可以通过文件或授权获得特定几个。
  - capability 是**线程**的属性（每个线程有自己的集合）。

## 常用 capabilities

| capability                              | 允许的操作                                                                                             |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `CAP_NET_BIND_SERVICE`                  | 绑定 1024 以下的特权端口                                                                                   |
| `CAP_NET_RAW`                           | 使用 RAW/PACKET 套接字（`ping` 的 ICMP、抓包）                                                               |
| `CAP_NET_ADMIN`                         | 配置网络：接口、路由、iptables、`tc`，见 [ip](0190_Tools_Networks_ip.md)、[防火墙](0271_Tools_Networks_Firewall.md) |
| `CAP_SYS_ADMIN`                         | **"新 root"**：挂载、命名空间、大量杂项特权；**过于宽泛，应尽量避免授予**                                                      |
| `CAP_SYS_PTRACE`                        | 跟踪任意进程（`strace -p`、`gdb -p`），见 [strace](0343_Tools_Trace_strace.md)                               |
| `CAP_SYS_NICE`                          | 修改优先级、实时调度、亲和性，见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)                     |
| `CAP_SYS_TIME`                          | 修改系统时钟                                                                                            |
| `CAP_SYS_MODULE`                        | 加载/卸载内核模块，见 [insmod rmmod modprobe](0425_Driver_Module_Tools.md)                                  |
| `CAP_SYS_RESOURCE`                      | 突破资源限制（`ulimit`、磁盘配额保留等）                                                                          |
| `CAP_SYS_CHROOT`                        | `chroot`，见 [chroot 与 pivot\_root](0414_Linux_Kernel_Container_chroot.md)                          |
| `CAP_DAC_OVERRIDE`                      | **绕过文件读/写/执行权限检查**                                                                                |
| `CAP_DAC_READ_SEARCH`                   | 绕过读与目录搜索权限                                                                                        |
| `CAP_CHOWN` / `CAP_FOWNER`              | 任意修改文件属主 / 无视属主检查                                                                                 |
| `CAP_SETUID` / `CAP_SETGID`             | 任意设置进程 UID/GID                                                                                    |
| `CAP_KILL`                              | 向任意进程发信号，见 [信号机制](0370_Linux_Kernel_Signal.md)                                                    |
| `CAP_IPC_LOCK`                          | 锁定内存（`mlock`），见 [mmap 与 brk](0389_Linux_Kernel_Memory_mmap.md)                                    |
| `CAP_MKNOD`                             | 创建设备文件                                                                                            |
| `CAP_AUDIT_WRITE` / `CAP_AUDIT_CONTROL` | 写/配置审计，见 [审计 auditd](0291_Security_auditd.md)                                                     |
| `CAP_BPF` / `CAP_PERFMON`               | eBPF 与 perf 监控（5.8+ 从 `CAP_SYS_ADMIN` 拆出），见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)       |

完整列表：`man 7 capabilities`、`capsh
--print`、`/usr/include/linux/capability.h`。

## 五个集合

每个线程有五组 capability 集合：

| 集合                 | 含义                                                      |
| ------------------ | ------------------------------------------------------- |
| **Permitted（P）**   | 线程**可以拥有**的能力上限（可以把它们加入 Effective）                      |
| **Effective（E）**   | **当前实际生效**的能力，内核做权限检查时看这个                               |
| **Inheritable（I）** | 可以通过 `execve` **传递给新程序**的候选能力                           |
| **Bounding（B）**    | 能力上限（"天花板"），不在其中的能力永远无法获得（容器/系统加固常缩小它）                  |
| **Ambient（A）**     | 非特权程序 `execve` 时**自动保留**的能力（4.3+，让非 root 进程 exec 后仍有能力） |

``` bash
grep Cap /proc/self/status
# CapInh: 0000000000000000
# CapPrm: 0000000000000000
# CapEff: 0000000000000000
# CapBnd: 000001ffffffffff        ← 全部能力（root 常见）
# CapAmb: 0000000000000000
capsh --decode=000001ffffffffff             # 把十六进制位图解码成名称
getpcaps $$ ; getpcaps 1                     # 查看进程的能力
sudo capsh --print                           # 当前 Shell 的能力
```

位图的第 N 位对应第 N 号
capability（`CAP_CHOWN`=0、`CAP_DAC_OVERRIDE`=1、……、`CAP_NET_BIND_SERVICE`=10、`CAP_NET_RAW`=13、`CAP_SYS_ADMIN`=21），用
`capsh --decode` 解码最方便。

## 文件 capabilities

可执行文件可以携带 capability，执行时赋予进程（取代 setuid root）：

``` bash
getcap /usr/bin/ping /bin/ping 2>/dev/null           # cap_net_raw=ep
sudo setcap cap_net_bind_service=+ep /usr/local/bin/myserver     # 让普通用户运行的 myserver 能绑定 80 端口
getcap /usr/local/bin/myserver
sudo setcap -r /usr/local/bin/myserver                # 移除
getcap -r / 2>/dev/null                               # 全盘查找带 capability 的程序（安全审计），见 find 文章
```

标志含义：`e`（effective，执行时自动放入
Effective）、`p`（permitted）、`i`（inheritable）。`cap_net_raw=ep`
表示该程序执行时即拥有并启用 `CAP_NET_RAW`。**用文件 capability 取代 setuid-root**
是减小攻击面的标准做法（现代发行版的 `ping` 就是这样，不再 setuid）。对比 SUID 见
[特殊权限](0203_Linux_Permission_Special.md)。

文件 capability 存在文件的**扩展属性** `security.capability` 中；复制/打包文件时需保留
xattr（`cp --preserve=xattr`、`tar --xattrs`，见
[tar](0189_Tools_File_tar.md)）。

## execve 时的能力变换

执行新程序时，新的 P/E/I 由当前进程的集合与**文件的 capability** 共同决定（简化）：

$$ P' = (P\_{\\text{file}} \\cap B) \\cup (I\_{\\text{proc}} \\cap
I\_{\\text{file}}) \\cup A', \\qquad E' = P' \\ \\text{(若文件 E 位置位)} $$

其中：

  - $P'$、$E'$：新程序的 Permitted / Effective 集合。
  - $P\_{\\text{file}}$：文件声明的 permitted 能力；$B$：当前 Bounding 集合（天花板）。
  - $I\_{\\text{proc}} \\cap I\_{\\text{file}}$：进程可继承集与文件可继承集的交集。
  - $A'$：Ambient 集合（非特权程序 exec 时保留的部分）。
  - 对 **root** 进程（UID 0）仍有传统的兼容语义：exec 时视为文件拥有全部能力（受 B 限制），除非设置了
    `SECBIT_NOROOT`。

实践层面只需记住：**非 root 进程要拥有某能力，需要文件 capability（setcap）或 ambient 继承/系统授权；root
进程被能力裁剪后（降权）也无法再拿回已丢失的能力。**

## 降权：丢弃能力

服务启动时先以必要权限做初始化（绑定端口、读私钥），再**丢弃**不需要的能力，甚至切换到普通用户：

``` c
#include <sys/capability.h>
cap_t c = cap_init();                                        // 空集合
cap_value_t keep[] = { CAP_NET_BIND_SERVICE };
cap_set_flag(c, CAP_PERMITTED, 1, keep, CAP_SET);
cap_set_flag(c, CAP_EFFECTIVE, 1, keep, CAP_SET);
cap_set_proc(c);                                             // 只保留 bind 能力
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);                      // 之后 exec 不能获得新特权（与 seccomp 配合，见 seccomp 文章）
```

编译需 `-lcap`；`prctl(PR_CAPBSET_DROP, cap)` 从 Bounding 集合永久移除。

## 在 systemd 与容器中使用

``` ini
# /etc/systemd/system/myapp.service，见 unit 文件编写
[Service]
User=myapp
AmbientCapabilities=CAP_NET_BIND_SERVICE      # 让普通用户进程直接获得并保留该能力
CapabilityBoundingSet=CAP_NET_BIND_SERVICE    # 能力天花板
NoNewPrivileges=yes
```

Docker 默认只授予容器一小部分能力，且丢弃危险的：

``` bash
docker run --rm alpine sh -c 'grep Cap /proc/self/status; apk add -q libcap; capsh --decode=$(grep CapEff /proc/self/status | cut -f2)'
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE myimage        # 先丢弃全部，再按需添加（推荐）
docker run --cap-add SYS_PTRACE myimage                             # 允许容器内 strace/gdb
docker run --privileged myimage                                      # 授予全部 + 访问所有设备（极度危险，避免）
```

Docker 默认能力集包含
`CHOWN`、`DAC_OVERRIDE`、`FSETID`、`FOWNER`、`MKNOD`、`NET_RAW`、`SETGID`、`SETUID`、`SETFCAP`、`SETPCAP`、`NET_BIND_SERVICE`、`SYS_CHROOT`、`KILL`、`AUDIT_WRITE`，**不含**
`SYS_ADMIN`、`NET_ADMIN`、`SYS_MODULE`、`SYS_PTRACE` 等。见 [Docker
基础](0295_Linux_Container_Docker.md)、[seccomp](0366_Linux_Kernel_seccomp.md)。

## 与 user namespace 的关系

在**用户命名空间**内，进程可以在**该命名空间范围内**拥有完整
capabilities（比如容器里的"root"可挂载文件系统、创建网络设备），但这些能力**对宿主机资源无效**。因此
capability 总是**相对于某个用户命名空间**；要影响初始命名空间需要在初始命名空间里持有该能力，见
[namespace](0411_Linux_Kernel_Container_Namespace.md)。

## 审计与排查

``` bash
getcap -r /usr /bin /sbin /opt 2>/dev/null            # 哪些程序带 capability
ps -eo pid,comm,cap | head                            # 部分 ps 可显示 cap
for p in /proc/[0-9]*; do awk -v p=${p#/proc/} '/CapEff/{ if ($2!="0000000000000000") print p, $2 }' $p/status 2>/dev/null; done | head     # 拥有有效能力的进程
sudo capsh --print | grep Current
sudo dmesg | grep -i capability                       # 见 dmesg 文章
```

排查"Operation not permitted"：用 `strace` 看是哪个系统调用返回 `EPERM`，再对照所需能力（`man
capabilities`），见 [strace](0343_Tools_Trace_strace.md)。

## 常见问题

1.  **非 root 绑定 80 端口失败**：`setcap cap_net_bind_service=+ep`，或
    `AmbientCapabilities`，或 `sysctl
    net.ipv4.ip_unprivileged_port_start=80`。
2.  **`setcap` 对脚本无效**：能力只对**二进制可执行文件**生效；脚本（解释器）与 setuid 一样被内核忽略。
3.  **复制文件后 capability 丢失**：未保留 xattr。
4.  **`CAP_SYS_ADMIN` 能不能授予**：它几乎等于
    root，尽量拆分为更细的能力（`CAP_BPF`、`CAP_PERFMON`、`CAP_NET_ADMIN`…）。
5.  **`sudo` 与 capabilities 的关系**：sudo 以 root 身份运行（拥有全部能力）；capabilities
    提供**不借助 root** 的细粒度授权。
6.  **NoNewPrivileges 的影响**：设置后 `setuid`/`setcap` 文件不再提权，`sudo`
    在其中也无法工作。

## 相关文章

  - [特殊权限](0203_Linux_Permission_Special.md)
  - [seccomp](0366_Linux_Kernel_seccomp.md)
  - [namespace](0411_Linux_Kernel_Container_Namespace.md)
  - [系统加固](0290_Security_Hardening.md)
