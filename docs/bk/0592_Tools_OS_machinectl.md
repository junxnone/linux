-----

| Title     | Tools OS machinectl                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:12:40Z`                               |
| Updated @ | `2026-12-06T03:12:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/592) |

-----

# 主机名与 machinectl

Linux 主机名有三种形式，用 `hostnamectl` 统一管理；`machinectl` 则管理 systemd
的**虚拟机与容器**（`systemd-nspawn`、libvirt/LXC 注册的机器）。基础命令见
[hostname](0072_Tools_OS_hostname.md)。

## 三种主机名

| 类型        | 说明                          | 持久化                 |
| --------- | --------------------------- | ------------------- |
| static    | 系统启动时设置的传统主机名               | `/etc/hostname`     |
| transient | 内核当前使用的名字，可由 DHCP/mDNS 动态改变 | 否                   |
| pretty    | 自由格式的展示名（可含空格、UTF-8）        | `/etc/machine-info` |

## hostnamectl

``` bash
hostnamectl                                    # 显示主机名、操作系统、内核、架构、虚拟化类型
sudo hostnamectl set-hostname web01            # 同时设置 static 与 transient
sudo hostnamectl set-hostname "Web Server 01" --pretty
sudo hostnamectl set-hostname web01.example.com --static
sudo hostnamectl set-icon-name computer-vm
sudo hostnamectl set-chassis server            # desktop laptop server vm container
```

`hostnamectl` 输出中的 **Machine ID**（`/etc/machine-id`）是 128
位唯一标识，克隆虚拟机后应重新生成：

``` bash
sudo rm /etc/machine-id && sudo systemd-machine-id-setup
```

主机名命名建议：仅用小写字母、数字、连字符，长度 ≤ 63；FQDN 在 `/etc/hosts` 与 DNS 中配置，见 [hosts 与
resolv.conf](0270_Tools_Networks_hosts.md)。

## machinectl

``` bash
machinectl list                        # 正在运行的机器（容器与虚拟机）
machinectl status web01
machinectl login web01                 # 登录到容器的 getty
machinectl shell web01                 # 获取 root Shell（不需密码）
machinectl shell alice@web01 /bin/bash
machinectl start/stop/reboot/poweroff web01
machinectl terminate web01             # 强制
machinectl list-images
machinectl clone base web02            # 克隆镜像（Btrfs 下为快照）
machinectl pull-tar https://.../rootfs.tar.xz demo     # 下载镜像
machinectl copy-to web01 ./file /tmp/
machinectl copy-from web01 /var/log/x ./
machinectl show web01 -p Leader        # 容器 init 的宿主 PID
```

## systemd-nspawn 快速实验

``` bash
sudo apt install systemd-container debootstrap
sudo debootstrap stable /var/lib/machines/deb http://deb.debian.org/debian
sudo systemd-nspawn -D /var/lib/machines/deb passwd root      # 设置 root 密码
sudo systemd-nspawn -b -D /var/lib/machines/deb               # 启动（-b 启动 init）
sudo machinectl start deb
sudo machinectl login deb
```

``` mermaid
flowchart LR
    A["systemd-nspawn 或 libvirt LXC"] --> B["向 systemd-machined 注册"]
    B --> C["machinectl 统一查看 登录 复制 控制"]
    B --> D["journalctl -M 机器名 读取其日志"]
    B --> E["独立 cgroup 与 namespace"]
```

图中：`systemd-machined` 是注册中心，容器/虚拟机运行时向它登记，之后可以用同一套命令管理；`journalctl -M
web01`、`systemctl -M web01` 可在宿主上直接管理容器内的服务。

## 对比 Docker

| 项目 | systemd-nspawn      | Docker        |
| -- | ------------------- | ------------- |
| 模型 | 轻量**系统容器**（完整 init） | **应用容器**（单进程） |
| 镜像 | 根文件系统目录/tar         | 分层镜像，Registry |
| 适用 | 测试发行版、构建环境、轻量虚拟机替代  | 应用打包与分发       |

容器基础原理见 [namespace](0411_Linux_Kernel_Container_Namespace.md)、[Docker
基础](0295_Linux_Container_Docker.md)；`mkosi`、`podman` 是类似的现代替代。

## Reference

  - `man hostnamectl`、`man machinectl`、`man systemd-nspawn`
