-----

| Title     | Linux Virtualization libvirt                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:00:20Z`                               |
| Updated @ | `2026-11-29T17:00:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/299) |

-----

# libvirt

libvirt 是一套**虚拟化管理的统一接口**：用同一套 API、命令（`virsh`）和 XML 配置，管理
KVM/QEMU、Xen、LXC
等多种虚拟化后端。`virt-manager`（图形）、`virt-install`（安装）、OpenStack
等都建立在它之上。使用 libvirt 后，虚拟机的定义、网络、存储池、快照、迁移都有标准的管理方式，不必手写长长的 `qemu-system`
命令。底层原理见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)。

## 组成

``` mermaid
flowchart TD
    A["virsh 命令行 / virt-manager 图形 / virt-install / 云平台"] --> L["libvirtd 或 virtqemud 守护进程"]
    L --> Q["QEMU/KVM 虚拟机进程"]
    L --> N["虚拟网络 virbr0 dnsmasq"]
    L --> S["存储池 /var/lib/libvirt/images"]
    L --> X["XML 定义 /etc/libvirt/qemu/*.xml"]
```

图中：

  - 用户工具通过 libvirt API 与守护进程通信，守护进程负责启动 QEMU 进程、创建虚拟网络、管理存储池，并持久化每台虚拟机的
    XML 定义。
  - 虚拟机的"定义"（XML）与"运行实例"是分开的：可以**定义但未启动**，也可以让它开机自启。
  - 关键结论：XML 是 libvirt 的核心——想要了解或修改虚拟机，就查看或编辑它的 XML。

## 安装与权限

``` bash
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virtinst virt-manager bridge-utils
sudo systemctl enable --now libvirtd               # 服务管理见 systemctl 文章
sudo usermod -aG libvirt,kvm $USER                 # 加入用户组后重新登录，见用户组文章
virsh --connect qemu:///system list --all          # 系统级连接（需 libvirt 组）
virsh uri                                          # 当前连接的 URI
```

两种连接：

| URI               | 含义                                          |
| ----------------- | ------------------------------------------- |
| `qemu:///system`  | **系统级**：虚拟机由 root 的 libvirtd 管理，可使用桥接网络等，推荐 |
| `qemu:///session` | 用户级：不需 root，但功能受限（用户态网络）                    |

可设置 `export LIBVIRT_DEFAULT_URI=qemu:///system` 免去每次指定，见 [环境变量与
PATH](0202_Tools_Shell_Env.md)。

## 用 virt-install 创建虚拟机

``` bash
sudo virt-install \
  --name ubuntu24 \
  --memory 4096 --vcpus 4 \
  --disk path=/var/lib/libvirt/images/ubuntu24.qcow2,size=40,format=qcow2,bus=virtio \
  --cdrom /iso/ubuntu-24.04-live-server.iso \
  --os-variant ubuntu24.04 \
  --network network=default,model=virtio \
  --graphics none --console pty,target_type=serial \
  --extra-args 'console=ttyS0'      # 仅用于 --location 安装
```

  - `--os-variant`：优化针对客户机系统的默认设置；`osinfo-query os` 列出可选值。
  - `--graphics vnc`（有图形界面）或 `--graphics none`（串口控制台，适合服务器）。
  - 也可用 `virt-manager` 图形向导完成同样的事情。云镜像可用 `--import` 和 cloud-init。

## virsh 日常管理

``` bash
virsh list --all                       # 所有虚拟机及状态
virsh start vm1                        # 启动
virsh shutdown vm1                     # 正常关机（发送 ACPI 关机信号）
virsh destroy vm1                      # 强制断电（相当于拔电源，不是删除）
virsh reboot vm1
virsh suspend vm1 / resume vm1         # 暂停 / 恢复
virsh autostart vm1                    # 宿主机开机时自动启动
virsh console vm1                      # 串口控制台（Ctrl+] 退出）
virsh dominfo vm1                      # 基本信息
virsh domifaddr vm1                    # 查看 IP 地址（NAT 网络）
virsh edit vm1                         # 编辑 XML（保存时会语法检查）
virsh dumpxml vm1 > vm1.xml            # 导出定义
virsh define vm1.xml                   # 导入/定义
virsh undefine vm1 --remove-all-storage    # 删除定义和磁盘（谨慎）
```

注意：`destroy` 是强制关机，不删除虚拟机；删除是 `undefine`。

## XML 定义示例

``` xml
<domain type='kvm'>
  <name>vm1</name>
  <memory unit='GiB'>4</memory>
  <vcpu placement='static'>4</vcpu>
  <os><type arch='x86_64' machine='q35'>hvm</type></os>
  <cpu mode='host-passthrough'/>
  <devices>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2' cache='none' io='native'/>
      <source file='/var/lib/libvirt/images/vm1.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <interface type='network'>
      <source network='default'/>
      <model type='virtio'/>
    </interface>
  </devices>
</domain>
```

| 元素                              | 含义                               |
| ------------------------------- | -------------------------------- |
| `<memory>` / `<vcpu>`           | 内存与虚拟 CPU 数                      |
| `<cpu mode='host-passthrough'>` | 透传宿主 CPU 特性，性能最好但不利于迁移           |
| `<disk>`                        | 磁盘设备：后端文件、驱动格式、`target` 在客户机里的名字 |
| `<interface>`                   | 网卡，连接到某个虚拟网络或桥                   |

## 虚拟网络与存储池

``` bash
virsh net-list --all                   # 虚拟网络，默认 default 为 NAT（virbr0，192.168.122.0/24）
virsh net-dumpxml default
virsh net-start default && virsh net-autostart default
virsh net-dhcp-leases default          # DHCP 租约（看客户机 IP）

virsh pool-list --all                  # 存储池
virsh vol-list default                 # 池中的卷
virsh vol-create-as default disk2.qcow2 20G --format qcow2
```

  - 默认 `default` 网络是
    **NAT**：客户机可访问外网，宿主机可访问客户机，外部不可直接访问；需要作为局域网中独立主机时，配置**桥接**，见
    [NetworkManager 与
    netplan](0268_Tools_Networks_NetworkManager.md)，NAT 机制见 [路由与
    NAT](0272_Tools_Networks_NAT.md)。
  - 存储池可以是目录、LVM 卷组、NFS 等，见
    [LVM](0131_Linux_LVM.md)、[NFS](0238_Tools_Remote_NFS.md)。

## 快照与克隆

``` bash
virsh snapshot-create-as vm1 before-upgrade --description "before upgrade"
virsh snapshot-list vm1
virsh snapshot-revert vm1 before-upgrade
virsh snapshot-delete vm1 before-upgrade
virt-clone --original vm1 --name vm2 --auto-clone     # 克隆虚拟机（先关机）
```

快照原理与备份区别见 [快照](0293_Linux_Backup_Snapshot.md)。

## 热插拔与迁移

``` bash
virsh attach-disk vm1 /dev/vg0/extra vdb --persistent
virsh setmem vm1 6G --live                            # 调整内存（需 balloon）
virsh setvcpus vm1 6 --live
virsh migrate --live vm1 qemu+ssh://host2/system      # 在线迁移（需共享存储或 --copy-storage-all）
```

迁移通过 ssh 通道，配置见 [ssh 密钥](0188_Tools_Remote_ssh_Key.md)、[ssh config
与跳板机](0235_Tools_Remote_ssh_Config.md)。

## 排查

``` bash
journalctl -u libvirtd -e                             # 守护进程日志，见 journalctl 文章
sudo tail -f /var/log/libvirt/qemu/vm1.log            # 该虚拟机的 QEMU 日志
virsh dominfo vm1; virsh domstate vm1 --reason
sudo virt-host-validate                               # 检查宿主机虚拟化环境
ps aux | grep qemu | grep vm1                         # 查看 QEMU 实际命令行
```

## 常见问题

1.  **`error: Failed to connect socket to
    '/var/run/libvirt/libvirt-sock'`**：libvirtd 没启动或用户不在 libvirt 组。
2.  **`virsh list` 空，但 virt-manager 里有虚拟机**：连接 URI 不同（session 与
    system），加 `--connect qemu:///system`。
3.  **客户机拿不到 IP**：default 网络未启动（`net-start default`），或 dnsmasq/防火墙冲突，检查
    [防火墙](0271_Tools_Networks_Firewall.md)。
4.  **磁盘权限错误 `Permission denied`**：镜像文件不在 libvirt 能访问的位置，或
    AppArmor/SELinux 拒绝，见 [SELinux 与
    AppArmor](0288_Security_SELinux.md)；镜像放在
    `/var/lib/libvirt/images/`。
5.  **删除虚拟机后磁盘还在**：`undefine` 默认不删磁盘，加 `--remove-all-storage`。
6.  **宿主机重启后虚拟机没启动**：`virsh autostart vm1`。
7.  **要与 Docker 一起使用**：两者都改动 iptables，注意规则冲突，见 [Docker
    网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)。

## 相关文章

  - [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)
  - [虚拟机安装](0194_Linux_Install_VM.md)
  - [LVM](0131_Linux_LVM.md)
  - [systemctl](0186_Tools_OS_systemctl.md)
