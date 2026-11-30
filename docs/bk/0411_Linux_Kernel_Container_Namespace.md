-----

| Title     | Linux Kernel Container Namespace                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:41:31Z`                               |
| Updated @ | `2026-11-30T02:41:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/411) |

-----

# namespace

**命名空间（namespace）**是 Linux
内核提供的**资源隔离**机制：让一组进程看到**独立的**系统资源视图（进程树、网络栈、挂载点、主机名、用户
ID……），仿佛各自运行在不同的系统里。它是**容器**（Docker、Podman、LXC、Kubernetes）的基础之一——另一个是限制资源用量的
[cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)：**namespace
管"看到什么"，cgroup 管"能用多少"**。

## 八种命名空间

| 类型          | 标志                | 隔离的资源                   | 说明                                                                                                   |
| ----------- | ----------------- | ----------------------- | ---------------------------------------------------------------------------------------------------- |
| **PID**     | `CLONE_NEWPID`    | 进程 ID                   | 容器里的进程树从 PID 1 开始，看不到外部进程                                                                            |
| **Mount**   | `CLONE_NEWNS`     | 挂载点                     | 独立的文件系统视图，`chroot`/`pivot_root` 的现代形态，见 [mount 与 fstab](0260_Tools_OS_mount.md)                      |
| **Network** | `CLONE_NEWNET`    | 网络栈                     | 独立的网卡、IP、路由表、iptables、端口、`/proc/net`，见 [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md) |
| **UTS**     | `CLONE_NEWUTS`    | 主机名与域名                  | 每个容器有自己的 hostname，见 [hostname](0072_Tools_OS_hostname.md)                                            |
| **IPC**     | `CLONE_NEWIPC`    | System V IPC、POSIX 消息队列 | 隔离共享内存/信号量/队列，见 [IPC 总览](0086_Linux_IPC.md)                                                          |
| **User**    | `CLONE_NEWUSER`   | UID/GID 映射              | 容器内的 root（UID 0）可映射为宿主机上的普通用户（无特权），**无特权容器**的基础                                                      |
| **Cgroup**  | `CLONE_NEWCGROUP` | cgroup 根视图              | 容器看到自己是 cgroup 树的根                                                                                   |
| **Time**    | `CLONE_NEWTIME`   | 单调/启动时钟偏移               | 5.6+，用于容器迁移与时间测试                                                                                     |

``` bash
lsns                                    # 列出系统中的命名空间及进程数
ls -l /proc/self/ns/                    # 本进程所属的各命名空间：每项是一个 inode 号链接
# cgroup:[4026531835] ipc:[4026531839] mnt:[4026531840] net:[4026531992] pid:[4026531836] user:[4026531837] uts:[4026531838]
readlink /proc/1234/ns/net              # 两个进程该值相同 = 同一个命名空间
sudo lsns -t net
```

## 三个系统调用

``` mermaid
flowchart TD
    A["clone 带 CLONE_NEW* 标志：创建新进程并同时放入新命名空间"] --> X["命名空间"]
    B["unshare：让当前进程脱离某些命名空间 进入新建的"] --> X
    C["setns：加入已存在的命名空间（通过 /proc/PID/ns/xxx fd）"] --> X
```

图中：

  - **`clone(CLONE_NEWPID | CLONE_NEWNET ...)`**：创建子进程时同时为它建立新的命名空间，见
    [fork exec clone](0368_Linux_Kernel_ForkExecClone.md)。
  - **`unshare(flags)`**：当前进程**主动离开**原命名空间并进入新建的，命令行 `unshare` 就是它。
  - **`setns(fd, type)`**：加入**已有**命名空间，`nsenter`、`docker exec`、`ip netns
    exec` 的实现。
  - 一个命名空间在**最后一个成员进程退出**（且没有被 bind-mount 或打开的 fd 持有）时销毁。

## 命令行体验

``` bash
sudo unshare --pid --fork --mount-proc bash        # 新 PID + 挂载命名空间，重新挂载 /proc
ps aux                                              # 只看到本命名空间的进程，bash 是 PID 1
echo $$                                             # 1
exit

sudo unshare --net bash                             # 新网络命名空间（只有 lo，且是 down）
ip addr; ping -c1 127.0.0.1                         # 无外网
exit

sudo unshare --uts bash -c 'hostname demo; hostname'   # 改主机名不影响宿主机
sudo unshare --user --map-root-user bash            # 新用户命名空间：当前用户映射为容器内 root
id                                                  # uid=0(root) 但在宿主机上只是普通用户

sudo nsenter -t <pid> -n ip addr                    # 进入某进程的网络命名空间执行命令（排查容器网络，见 ip 文章）
sudo nsenter -t <pid> -m -u -i -n -p bash           # 进入全部命名空间（相当于 docker exec）
```

## PID 命名空间

  - 新 PID 命名空间里第一个进程的 PID 是 **1**，起到该命名空间的 init
    作用：负责回收孤儿进程；**收到的没有处理函数的信号被忽略**（只有父命名空间能
    `SIGKILL`），见 [信号机制](0370_Linux_Kernel_Signal.md)、[init 与
    systemd](0362_Linux_Boot_Init.md)。
  - 命名空间**嵌套**：同一个进程在每一层命名空间里有不同的 PID（容器内 PID 1，宿主机上 PID
    12345）；`/proc/<pid>/status` 的 `NSpid` 列出各层 PID。
  - 容器 PID 1 退出，整个命名空间内所有进程被杀死。
  - 内核里一个进程有多个 `struct pid` 层级，见
    [task\_struct](0367_Linux_Kernel_TaskStruct.md)。

## Mount 命名空间

  - 每个进程组有自己的**挂载表**；在一个命名空间里挂载/卸载**不影响**其他命名空间（取决于传播属性：`private`、`shared`、`slave`，`findmnt
    -o TARGET,PROPAGATION`）。
  - 容器启动时：新建 mount 命名空间 → 把镜像根（overlayfs，见
    [镜像与容器](0296_Linux_Container_Docker_Image.md)）`pivot_root`
    为根 → 挂载 `/proc`、`/sys`、`/dev`（见 [chroot 与
    pivot\_root](0414_Linux_Kernel_Container_chroot.md)）。
  - `/proc/self/mountinfo` 给出本命名空间挂载详情，见 [proc 与 sys
    文件系统](0358_Linux_Kernel_ProcSys.md)。

## Network 命名空间

每个网络命名空间拥有**独立的完整网络栈**：网卡、IP/路由、ARP、iptables/nftables、连接表、`/proc/sys/net`、套接字。

``` bash
sudo ip netns add demo                              # 创建（持久化在 /run/netns/demo）
sudo ip netns list
sudo ip netns exec demo ip addr                     # 在其中执行命令
# 用 veth 对连接两个命名空间（容器网络的基本形态）
sudo ip link add veth0 type veth peer name veth1
sudo ip link set veth1 netns demo
sudo ip addr add 10.0.0.1/24 dev veth0 && sudo ip link set veth0 up
sudo ip netns exec demo ip addr add 10.0.0.2/24 dev veth1
sudo ip netns exec demo ip link set veth1 up
sudo ip netns exec demo ping -c1 10.0.0.1
sudo ip netns del demo
```

Docker 的 bridge 网络就是：每个容器一个网络命名空间 + 一对 veth（一端在容器，一端接宿主 `docker0` 网桥）+
iptables NAT，见 [Docker
网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)、[路由与
NAT](0272_Tools_Networks_NAT.md)。注意：**部分 sysctl
是网络命名空间级别的**（`net.*`），容器内可独立设置，见 [sysctl
参数](0357_Linux_Kernel_sysctl.md)。

## User 命名空间

把命名空间内的 UID/GID **映射**为外部的另一段 UID/GID：

``` bash
cat /proc/self/uid_map                       # 0  1000  1   表示命名空间内 UID 0 ↔ 外部 UID 1000，长度 1
cat /etc/subuid                              # rootless 容器用：alice:100000:65536 表示可使用 100000–165535
```

  - 命名空间内的"root"在宿主机上只是**普通用户**，对宿主机文件/设备没有特权；但在命名空间内**拥有该命名空间范围内的
    capabilities**（可以挂载、创建网络设备等），见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。
  - 这使得**无特权用户也能创建容器**（rootless Docker/Podman、Chrome 沙箱、Flatpak）。
  - 安全上，用户命名空间扩大了普通用户可触达的内核攻击面，部分发行版通过
    `kernel.unprivileged_userns_clone`/`user.max_user_namespaces`/AppArmor
    限制，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md)。

<!-- end list -->

``` bash
sysctl user.max_user_namespaces
sysctl kernel.unprivileged_userns_clone 2>/dev/null
```

## 容器 = namespace + cgroup + 其他

``` mermaid
flowchart TD
    A["容器"] --> B["命名空间：PID Mount Net UTS IPC User Cgroup 隔离视图"]
    A --> C["cgroup：限制 CPU 内存 IO PID 数量"]
    A --> D["文件系统：镜像层 overlayfs + pivot_root"]
    A --> E["安全：capabilities 裁剪 seccomp 过滤 AppArmor SELinux"]
    A --> F["进程：从镜像入口启动的普通 Linux 进程 共享宿主机内核"]
```

图中：

  - 容器**不是**一个内核对象，而是**用上述机制组合出来的一个普通进程（组）**；所有容器**共享同一个宿主机内核**，所以隔离强度**弱于虚拟机**（内核漏洞可能逃逸），见
    [Docker 基础](0295_Linux_Container_Docker.md)、[KVM 与
    QEMU](0298_Linux_Virtualization_KVM.md)。
  - 各安全机制相互叠加：capabilities
    限制特权操作（[capabilities](0413_Linux_Kernel_Container_Capabilities.md)）、seccomp
    过滤系统调用（[seccomp](0366_Linux_Kernel_seccomp.md)）、MAC 限制对象访问（[SELinux
    与 AppArmor](0288_Security_SELinux.md)）。

## 手动制造一个"迷你容器"

``` bash
mkdir -p /tmp/rootfs && sudo debootstrap --variant=minbase jammy /tmp/rootfs   # 准备根文件系统（或解压 alpine minirootfs）
sudo unshare --pid --fork --mount --uts --ipc --net --mount-proc=/tmp/rootfs/proc \
     chroot /tmp/rootfs /bin/bash
hostname minicontainer; ps aux; ip addr             # 看到隔离的世界
```

加上 cgroup 限制（见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)、[cgroup
CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)）和 capabilities 裁剪，就是
Docker/runc 做的事。

## 观察与排错

``` bash
lsns -o NS,TYPE,NPROCS,PID,COMMAND                   # 命名空间总览
sudo ls -l /proc/<pid>/ns/                           # 某进程的命名空间
cat /proc/<pid>/status | grep NSpid                  # 各层 PID
sudo nsenter -t <pid> -n ss -tlnp                    # 在容器网络命名空间里看监听端口，见 ss 文章
sudo nsenter -t <pid> -m cat /etc/os-release         # 看容器的文件系统
ps -eo pid,pidns,netns,mntns,comm | head             # 部分 ps 版本支持命名空间列
docker inspect -f '{{.State.Pid}}' web               # 取容器在宿主机上的 PID，然后 nsenter
```

## 常见问题

1.  **容器里 `ps` 看不到宿主机进程**：PID 命名空间隔离，设计如此；`--pid=host` 共享。
2.  **容器内 `free`/`/proc/meminfo` 显示宿主机内存**：`/proc` 部分文件不做命名空间化（cgroup
    资源限制不体现），见 [free 与 available](0316_Tools_OS_free.md)。
3.  **改 `sysctl` 在容器内失败**：只有命名空间化的参数可改；`kernel.*`、`vm.*` 全局，需在宿主机改。
4.  **`unshare --user` 失败**：发行版禁用了非特权用户命名空间。
5.  **网络命名空间里没网**：新建的只有 `lo` 且 down，需要 veth/NAT 配置。
6.  **想查某容器被限制了什么**：`/proc/<pid>/status` 的 `Cap*`、`Seccomp`、`cgroup` 与
    namespace 链接。

## 相关文章

  - [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)
  - [capabilities](0413_Linux_Kernel_Container_Capabilities.md)
  - [chroot 与 pivot\_root](0414_Linux_Kernel_Container_chroot.md)
  - [Docker 基础](0295_Linux_Container_Docker.md)
