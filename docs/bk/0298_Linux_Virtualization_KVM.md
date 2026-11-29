-----

| Title     | Linux Virtualization KVM                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:00:15Z`                               |
| Updated @ | `2026-11-29T17:00:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/298) |

-----

# KVM 与 QEMU

**KVM**（Kernel-based Virtual Machine）是 Linux 内核内置的虚拟化模块，借助 CPU
的硬件虚拟化扩展（Intel VT-x、AMD-V）让虚拟机的指令近乎原生速度运行；**QEMU**
是用户态的机器模拟器，负责模拟磁盘、网卡、显卡等**设备**。两者合作：KVM 管 CPU 与内存，QEMU 管设备，合起来就是
Linux 上主流的虚拟化方案（云平台大量采用）。

## 架构

``` mermaid
flowchart TD
    G["客户机 OS（Windows / Linux）"] --> Q["QEMU 进程：模拟设备 磁盘 网卡 显卡 BIOS"]
    Q -->|"ioctl /dev/kvm"| K["KVM 内核模块：CPU 与内存虚拟化"]
    K --> H["硬件虚拟化 VT-x / AMD-V + EPT / NPT"]
    L["libvirt / virsh / virt-manager"] -->|"管理"| Q
```

图中：

  - 每台虚拟机在宿主机上就是**一个 QEMU 进程**；虚拟 CPU 是该进程里的线程，因此能用
    [htop](0247_Tools_Process_htop.md)、[ps](0246_Tools_Process_ps.md)、[taskset](0034_Tools_Process_taskset.md)
    观察和绑核。
  - QEMU 通过 `/dev/kvm` 让 KVM 在硬件虚拟化模式下执行客户机代码；遇到 I/O 访问时退出到 QEMU 进行设备模拟。
  - 上层的 [libvirt](0299_Linux_Virtualization_libvirt.md)
    提供统一的管理接口和图形化工具，本文先介绍底层的使用。
  - 关键结论：KVM = 内核加速，QEMU = 设备模拟，libvirt = 管理层；Docker 容器见 [Docker
    基础](0295_Linux_Container_Docker.md)，它们隔离方式不同。

## 检查与准备

``` bash
lscpu | grep -i virtualization             # 是否支持（VT-x / AMD-V），见 lscpu 文章
grep -Ec '(vmx|svm)' /proc/cpuinfo         # 大于 0 表示 CPU 支持
ls -l /dev/kvm                             # KVM 设备存在说明内核已启用
sudo apt install qemu-kvm cpu-checker
sudo kvm-ok                                # "KVM acceleration can be used"
lsmod | grep kvm                           # kvm_intel / kvm_amd
```

BIOS 中需要开启虚拟化（Intel VT-x / SVM）；若在虚拟机里再运行 KVM，需要宿主启用**嵌套虚拟化**。让用户使用
KVM：加入 `kvm` 组，见 [用户组与 id](0205_Linux_Group.md)。

## 创建虚拟机（命令行）

``` bash
# 1. 创建磁盘镜像
qemu-img create -f qcow2 /var/lib/vms/ubuntu.qcow2 40G

# 2. 启动安装（从 ISO）
qemu-system-x86_64 \
  -enable-kvm -machine q35 -cpu host \
  -smp 4 -m 8G \
  -drive file=/var/lib/vms/ubuntu.qcow2,if=virtio,format=qcow2 \
  -cdrom ubuntu-24.04.iso -boot d \
  -nic user,model=virtio-net-pci,hostfwd=tcp::2222-:22 \
  -display gtk
```

常用参数：

| 参数                      | 含义                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| `-enable-kvm`           | 使用 KVM 加速（没有它是纯软件模拟，极慢）                                                                     |
| `-cpu host`             | 把宿主 CPU 特性透传给客户机，性能最好                                                                       |
| `-smp N` / `-m SIZE`    | 虚拟 CPU 数 / 内存                                                                               |
| `-drive ...,if=virtio`  | 使用 virtio 半虚拟化磁盘，性能远高于模拟 IDE/SATA                                                           |
| `-nic user,hostfwd=...` | 用户态网络（NAT），并转发宿主 2222 到客户机 22，可直接 `ssh -p 2222 localhost`，见 [ssh](0011_Tools_Remote_ssh.md) |
| `-cdrom` / `-boot d`    | 安装光盘 / 从光盘启动                                                                                |
| `-display gtk/none`     | 图形窗口 / 无界面（配合 `-nographic` 或串口）                                                             |

`virtio` 是为虚拟化设计的 I/O 驱动，客户机需要内核驱动支持（Linux 自带，Windows 需安装 virtio-win
驱动）。

## 磁盘镜像：qemu-img

``` bash
qemu-img info disk.qcow2                       # 格式、虚拟大小、实际占用
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 overlay.qcow2    # 基于后端镜像的差分盘（快速克隆）
qemu-img convert -f vmdk -O qcow2 old.vmdk new.qcow2             # 格式转换
qemu-img resize disk.qcow2 +10G                                  # 扩容（还需在客户机内扩分区/文件系统）
qemu-img snapshot -c snap1 disk.qcow2                            # 内部快照
```

| 格式                      | 特点                                   |
| ----------------------- | ------------------------------------ |
| `raw`                   | 无额外开销，性能最好，占满空间（可稀疏）                 |
| `qcow2`                 | 精简配置（按需增长）、快照、压缩、加密、差分盘，最常用          |
| `vmdk` / `vdi` / `vhdx` | VMware / VirtualBox / Hyper-V 格式，可转换 |

快照思想见 [快照](0293_Linux_Backup_Snapshot.md)；扩分区见 [fdisk
parted](0259_Tools_OS_fdisk.md)。

## 网络模式

| 模式                     | 说明                                  |
| ---------------------- | ----------------------------------- |
| user（SLIRP）            | 用户态 NAT，无需 root，性能一般，只能单向访问外网/端口转发  |
| tap + bridge           | 客户机接入宿主的网桥，获得局域网 IP，性能好（需要 root 配置） |
| libvirt NAT 网络（virbr0） | libvirt 默认，客户机经 NAT 上网，宿主可访问客户机     |
| macvtap / SR-IOV / 直通  | 高性能场景                               |

桥接配置见 [NetworkManager 与
netplan](0268_Tools_Networks_NetworkManager.md)，NAT 机制见 [路由与
NAT](0272_Tools_Networks_NAT.md)，虚拟机软件对比与桌面方案见
[虚拟机安装](0194_Linux_Install_VM.md)。

## 性能优化要点

  - 使用 **virtio** 磁盘和网卡、`-cpu host`、`qcow2` 配合 `cache=none,io=native`，或
    `raw` + LVM 卷。
  - 内存大页（hugepages）、CPU 绑核（pinning）、NUMA 亲和，见
    [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)、[CPU
    亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md)。
  - 设备直通（VFIO/PCI passthrough）：把物理显卡/网卡/NVMe 直接给客户机，需要
    IOMMU（`intel_iommu=on`），见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)、[PCIe](0446_Driver_Hardware_PCIe.md)。
  - 过量分配（overcommit）内存/CPU 需谨慎；内存气球（balloon）、KSM 可提高密度。

## 调试与观察

``` bash
ps -ef | grep qemu                             # 虚拟机进程及完整命令行
top -H -p $(pgrep -f qemu-system | head -1)    # 查看各 vCPU 线程，见 top 文章
virsh list --all                               # 若使用 libvirt
qemu-system-x86_64 -monitor stdio ...          # QEMU 监控台：info status、savevm、migrate
journalctl -u libvirtd -e                      # 见 journalctl 文章
dmesg | grep -i kvm                            # 见 dmesg 文章
```

## 与其他虚拟化技术对比

| 技术                              | 类型           | 说明                                                    |
| ------------------------------- | ------------ | ----------------------------------------------------- |
| KVM/QEMU                        | Type 1（嵌入内核） | Linux 原生，性能好，云平台基础（OpenStack 等）                       |
| Xen                             | Type 1       | 独立 hypervisor，AWS 早期使用                                |
| VMware ESXi                     | Type 1（商业）   | 企业虚拟化                                                 |
| VirtualBox / VMware Workstation | Type 2       | 桌面使用，易上手，见 [虚拟机安装](0194_Linux_Install_VM.md)          |
| Hyper-V                         | Type 1       | Windows 内置，也运行 Linux 客户机和 WSL2                        |
| 容器（Docker/LXC）                  | 操作系统级        | 共享内核，轻量，见 [Docker 基础](0295_Linux_Container_Docker.md) |
| Firecracker / Kata              | 轻量 microVM   | 兼顾隔离与启动速度（无服务器场景）                                     |

## 常见问题

1.  **`KVM: disabled by BIOS`**：BIOS 未开启虚拟化；同时有其他
    hypervisor（Hyper-V/VirtualBox）独占时也可能冲突。
2.  **`Could not access KVM kernel module: Permission denied`**：用户不在
    `kvm` 组。
3.  **虚拟机很慢**：没有 `-enable-kvm`、磁盘不是 virtio、内存被换出（见 [free 与
    available](0316_Tools_OS_free.md)）。
4.  **Windows 客户机找不到磁盘/网卡**：需要在安装时加载 virtio-win 驱动，或先使用 SATA/e1000 模拟设备。
5.  **QEMU 进程被 OOM 杀掉**：宿主内存不足，见 [OOM 分析](0320_Linux_Perf_OOM.md)。
6.  **无图形界面服务器上安装虚拟机**：使用 `-nographic`、串口控制台、VNC（`-vnc :1`）。

## 相关文章

  - [libvirt](0299_Linux_Virtualization_libvirt.md)
  - [虚拟机安装](0194_Linux_Install_VM.md)
  - [Docker 基础](0295_Linux_Container_Docker.md)
  - [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)
