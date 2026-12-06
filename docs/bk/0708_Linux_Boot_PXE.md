-----

| Title     | Linux Boot PXE                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:47Z`                               |
| Updated @ | `2026-12-06T03:37:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/708) |

-----

# PXE 网络启动

**PXE（Preboot eXecution Environment）**
让没有本地系统的机器通过**网络**获取引导程序和系统：批量装机、无盘工作站、救援系统、云裸金属的基础。需要
DHCP + TFTP（或 HTTP）服务。

## 流程

``` mermaid
sequenceDiagram
    participant C as 客户端 网卡 PXE ROM
    participant D as DHCP 服务器
    participant T as TFTP 或 HTTP 服务器
    C->>D: DHCPDISCOVER 请求 IP 与引导信息
    D->>C: IP + next-server 与 filename 如 pxelinux.0 或 grubx64.efi
    C->>T: 下载引导程序
    T->>C: 引导程序 pxelinux 或 GRUB
    C->>T: 下载配置 内核 initrd
    T->>C: vmlinuz 与 initrd
    C->>C: 启动内核 挂载 NFS 或 运行安装器
```

图中：DHCP 除了分配 IP，还通过 `next-server`（TFTP 地址）与
`filename`（引导文件）告知引导程序位置；引导程序再下载内核与
initrd。

## 用 dnsmasq 搭建（BIOS + UEFI）

``` bash
sudo apt install dnsmasq pxelinux syslinux-common
```

``` text
# /etc/dnsmasq.d/pxe.conf
interface=eth1
bind-interfaces
dhcp-range=192.168.50.100,192.168.50.200,12h
enable-tftp
tftp-root=/srv/tftp
dhcp-match=set:efi64,option:client-arch,7
dhcp-boot=tag:efi64,grubnetx64.efi.signed        # UEFI
dhcp-boot=pxelinux.0                              # BIOS
```

``` bash
sudo mkdir -p /srv/tftp/pxelinux.cfg
sudo cp /usr/lib/PXELINUX/pxelinux.0 /usr/lib/syslinux/modules/bios/ldlinux.c32 /srv/tftp/
```

``` text
# /srv/tftp/pxelinux.cfg/default
DEFAULT install
LABEL install
  KERNEL ubuntu/vmlinuz
  INITRD ubuntu/initrd
  APPEND ip=dhcp url=http://192.168.50.1/ubuntu.iso autoinstall ds=nocloud-net;s=http://192.168.50.1/ks/
```

dnsmasq 细节见 [DHCP 与 dnsmasq](0583_Tools_Networks_DHCPdnsmasq.md)。

## 与无人值守安装

PXE 只负责"启动"，**自动安装**由应答文件完成：Kickstart、preseed、Ubuntu autoinstall，见
[Kickstart 与 preseed 自动安装](0487_Linux_Install_Kickstart.md)；云镜像初始化见
[cloud-init](0486_Linux_Install_CloudInit.md)。

## 引导程序选择

| 引导程序                   | 说明                                                        |
| ---------------------- | --------------------------------------------------------- |
| `pxelinux.0`（syslinux） | BIOS，经典                                                   |
| `grubnetx64.efi`       | UEFI，GRUB 网络版                                             |
| **iPXE**               | 功能强大：支持 **HTTP/HTTPS**、脚本、iSCSI、动态菜单；可链式加载（先 PXE 加载 iPXE） |
| `shim` + GRUB          | Secure Boot 环境                                            |

HTTP 比 TFTP 快很多（TFTP 小块、无窗口）：用 iPXE 或 UEFI HTTP
Boot（`http://.../boot.efi`）。

## 常见问题

| 现象                  | 原因与处理                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------- |
| 客户端无响应              | BIOS 未启用 PXE；与同网段其他 DHCP 冲突（用 proxyDHCP 或隔离网络）                                              |
| 下载 `pxelinux.0` 失败  | TFTP 文件路径/权限；防火墙 UDP 69 与随机高端口，见 [防火墙](0271_Tools_Networks_Firewall.md)                     |
| UEFI 机器用了 BIOS 引导文件 | 按 `client-arch` 区分                                                                          |
| 加载内核后卡住             | initrd 缺网卡驱动；`ip=dhcp` 参数；检查 `dmesg`                                                        |
| Secure Boot 拒绝      | 使用签名的 `shim` + `grubnetx64.efi.signed`，见 [Secure Boot 与 MOK](0707_Linux_Boot_SecureBoot.md) |

排查用 `tcpdump -ni eth1 port 67 or port 68 or port 69`。无盘启动（NFS
root）：`root=/dev/nfs nfsroot=192.168.50.1:/srv/nfsroot ip=dhcp`，见
[NFS](0238_Tools_Remote_NFS.md)。

## Reference

  - [iPXE](https://ipxe.org/)
  - [Ubuntu 网络启动安装](https://ubuntu.com/server/docs/install/netboot)
