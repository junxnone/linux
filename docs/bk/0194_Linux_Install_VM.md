-----

| Title     | Linux Install VM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:15Z`                               |
| Updated @ | `2026-11-29T16:04:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/194) |

-----

# 虚拟机安装

在已有系统（Windows、macOS、Linux）上通过虚拟化软件运行 Linux，是最安全的入门方式：不动分区，随时可删除或快照回滚。

## 常见方案

| 方案                          | 平台                  | 特点                                                             |
| --------------------------- | ------------------- | -------------------------------------------------------------- |
| VirtualBox                  | Win / macOS / Linux | 免费开源，图形界面简单                                                    |
| VMware Workstation / Player | Win / Linux         | 性能和 3D 支持好，个人使用有免费版                                            |
| Hyper-V                     | Windows Pro         | 系统自带，与 WSL2 共用虚拟化层                                             |
| KVM + QEMU / libvirt        | Linux               | 内核原生虚拟化，服务器常用，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md) |
| Multipass / Vagrant         | 跨平台                 | 命令行快速创建开发用虚拟机                                                  |

## 准备工作

1.  在 BIOS/UEFI 中开启 CPU 虚拟化（Intel VT-x / AMD-V）。Windows 可在任务管理器 → 性能 →
    CPU 中查看"虚拟化：已启用"。
2.  下载发行版 ISO（如 [Ubuntu](0120_Ubuntu.md) Desktop 或 Server），并校验 SHA256。
3.  预留磁盘空间：桌面版建议 ≥ 25 GB，服务器版 ≥ 10 GB。

## 以 VirtualBox 为例

1.  新建虚拟机：名称、类型 Linux、版本选对应发行版（64 位）。
2.  内存：桌面版建议 ≥ 4 GB，不超过宿主机一半。
3.  CPU：2 核以上。
4.  虚拟硬盘：VDI、动态分配。
5.  存储 → 光驱挂载 ISO，启动后按安装向导操作。
6.  安装完成后移除 ISO，安装增强功能（Guest Additions）：

<!-- end list -->

``` bash
sudo apt install build-essential dkms linux-headers-$(uname -r)
# 然后在 VirtualBox 菜单：设备 → 安装增强功能，在虚拟机内运行 VBoxLinuxAdditions.run
```

增强功能提供：剪贴板共享、分辨率自适应、共享文件夹、鼠标集成。

## 网络模式

下图对比三种最常用的网络模式。

``` mermaid
flowchart LR
    subgraph 宿主机
      V[虚拟机]
      NAT[NAT 引擎]
      BR[桥接适配器]
      HO[仅主机网络]
    end
    V -- NAT --> NAT --> Net[外网]
    V -- 桥接 --> BR --> LAN[局域网 与宿主机同网段]
    V -- 仅主机 --> HO --> Host[仅宿主机可访问]
```

图中：

  - NAT（默认）：虚拟机可以上外网，外部无法主动访问虚拟机；需要时用端口转发（例如把宿主 2222 转到虚拟机 22 端口以便 ssh）。
  - 桥接：虚拟机像局域网中的一台独立主机，有自己的 IP，方便被其他机器访问，但依赖物理网络提供 DHCP。
  - 仅主机：虚拟机与宿主机互通，不能上外网，适合隔离的实验网络。
  - 常见组合：一块 NAT 网卡上网，加一块仅主机网卡做 ssh。

## 实用技巧

  - **快照**：装完系统、配好环境后拍快照，出问题一键回滚。
  - **克隆**：用链接克隆快速复制多台实验机。
  - **磁盘扩容**：先扩虚拟磁盘，再在系统内扩分区和文件系统，见 [LVM](0131_Linux_LVM.md)。
  - **ssh 登录**：用端口转发或桥接后直接 `ssh user@ip`，终端体验远好于窗口内操作，见
    [ssh](0011_Tools_Remote_ssh.md)。
  - **剪贴板、拖放失效**：基本是未安装增强功能。

## 常见问题

1.  **只能启动 32 位系统**：BIOS 未开启虚拟化，或 Hyper-V 占用了 VT-x。
2.  **屏幕很小**：安装 Guest Additions 或 open-vm-tools。
3.  **运行卡顿**：核数、内存给太少，或磁盘选了固定大小以外的慢速存储；关闭宿主机上的多余负载。
4.  **Windows 上与 WSL2 冲突**：同时开启 Hyper-V 平台后 VirtualBox 会走较慢的兼容模式，可考虑改用
    [WSL](0195_Linux_Install_WSL.md)。

## 相关文章

  - [安装桌面](0094_Ubuntu_InstallDesktop.md)
  - [升级系统](0089_Ubuntu_Upgrade.md)
  - [双系统](0196_Linux_Install_DualBoot.md)、[启动盘制作](0197_Linux_Install_BootUSB.md)
  - [WSL](0195_Linux_Install_WSL.md)
