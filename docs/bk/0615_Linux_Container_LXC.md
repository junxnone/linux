-----

| Title     | Linux Container LXC                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:10Z`                               |
| Updated @ | `2026-12-06T03:18:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/615) |

-----

# LXC 与 LXD

**LXC** 是 Linux 原生的**系统容器**：一个容器运行完整的发行版（有
init、多进程），像一台轻量虚拟机，但共享宿主内核。**LXD**（现
Incus 为其社区分支）是 LXC 之上的管理器，提供镜像、API、集群、网络与存储管理。与 Docker 的"应用容器"定位不同，见
[Docker 基础](0295_Linux_Container_Docker.md)。

## 对比

| 项目   | Docker | LXC/LXD           | KVM 虚拟机                                                    |
| ---- | ------ | ----------------- | ---------------------------------------------------------- |
| 类型   | 应用容器   | 系统容器              | 完整虚拟化                                                      |
| 内核   | 共享     | 共享                | 独立                                                         |
| 启动   | 毫秒     | 秒                 | 十秒级                                                        |
| 隔离强度 | 中      | 中（可 unprivileged） | 高                                                          |
| 典型用途 | 微服务    | 轻量 VM 替代、测试环境     | 不同 OS、强隔离，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md) |

底层同样用 namespace + cgroup，见
[namespace](0411_Linux_Kernel_Container_Namespace.md)。

## LXD / Incus 使用

``` bash
sudo snap install lxd && sudo lxd init --minimal
lxc launch ubuntu:24.04 c1              # 启动容器
lxc list
lxc exec c1 -- bash
lxc file push ./a.txt c1/root/ ; lxc file pull c1/etc/hosts .
lxc snapshot c1 snap0 ; lxc restore c1 snap0
lxc config set c1 limits.cpu 2 limits.memory 2GiB
lxc launch images:alpine/3.20 c2 --vm   # 也可以启动 KVM 虚拟机
lxc network list ; lxc storage list
lxc stop c1 && lxc delete c1
lxc profile edit default                # 配置模板
lxc publish c1 --alias my-image         # 把容器制作成镜像
```

## 传统 LXC

``` bash
sudo apt install lxc
sudo lxc-create -n web -t download -- -d ubuntu -r jammy -a amd64
sudo lxc-start -n web ; sudo lxc-ls -f ; sudo lxc-attach -n web
sudo lxc-stop -n web ; sudo lxc-destroy -n web
cat /var/lib/lxc/web/config
```

## 架构

``` mermaid
flowchart LR
    A["lxc CLI 或 REST API"] --> B["LXD 守护进程"]
    B --> C["liblxc"]
    C --> D["namespace cgroup seccomp AppArmor"]
    B --> E["镜像服务器 存储池 btrfs zfs lvm dir"]
    B --> F["网络 lxdbr0 桥接"]
```

图中：LXD 负责管理，实际创建容器靠 liblxc 调用内核特性；存储池可用 Btrfs/ZFS 实现秒级快照与克隆，见 [Btrfs
子卷与快照](0567_FileSystem_Btrfs_Snapshot.md)。

## 无特权容器

默认使用 user namespace：容器内 root 映射为宿主上的高位 UID，容器逃逸风险较低。设备直通（GPU、USB）：`lxc
config device add c1 gpu gpu`。

## 注意

  - 共享内核，不能运行不同内核的系统。
  - Docker 与 LXD 同机时防火墙规则可能冲突（`iptables FORWARD` 策略）。
  - Ubuntu 的 LXD 需要 snap，另可选 Incus（社区版，`apt install incus`）。

## Reference

  - [Linux Containers](https://linuxcontainers.org/)
