-----

| Title     | Linux Embedded OpenWrt                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:05Z`                               |
| Updated @ | `2026-12-07T03:48:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/871) |

-----

# OpenWrt

**OpenWrt** 是面向**路由器、网关、IoT 设备**的嵌入式 Linux 发行版：**可写的只读基底（SquashFS +
overlayfs）、包管理（opkg/apk）、UCI 统一配置、LuCI Web 界面、netifd
网络管理**。是开源固件的代表，也是学习嵌入式网络设备的好平台。构建系统类似
[Buildroot](0471_Linux_Embedded_Buildroot.md)。

## 架构特点

``` mermaid
flowchart TD
    A["Flash 分区 Bootloader U-Boot kernel rootfs squashfs 只读 rootfs_data jffs2 或 ubifs 可写"] --> B["overlayfs 合并 只读基底 与 可写层"]
    B --> C["procd init 与 进程管理"]
    C --> D["netifd 网络 UCI 配置 /etc/config"]
    C --> E["uhttpd LuCI dnsmasq odhcpd firewall4 nftables"]
```

图中：根文件系统是**只读压缩的 SquashFS + 可写
overlay**，修改保存在可写分区，**恢复出厂**（`firstboot`）就是清空
overlay；详见 [squashfs
与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md)、[OverlayFS](0569_FileSystem_OverlayFS.md)。

| 组件                      | 说明                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| **procd**               | PID 1（init 与进程监督），替代 systemd/sysvinit                                                      |
| **UCI**                 | `/etc/config/*` 统一配置格式与命令（`uci`）                                                           |
| **netifd**              | 网络接口守护进程，读取 `/etc/config/network`                                                          |
| **LuCI**                | Web 管理界面（Lua → ucode）                                                                      |
| **opkg / apk**          | 包管理（新版本迁移到 apk）                                                                            |
| **musl libc + BusyBox** | 轻量，见 [Alpine Linux](0480_Linux_Distro_Alpine.md)、[BusyBox](0877_Linux_Embedded_BusyBox.md) |
| **firewall4（nftables）** | 防火墙（旧版 iptables），见 [防火墙](0271_Tools_Networks_Firewall.md)                                  |
| **ubus**                | 进程间总线（类似 D-Bus，见 [D-Bus](0759_Linux_IPC_DBus.md)）                                          |

## UCI 配置

``` bash
cat /etc/config/network
# config interface 'lan'
#     option device 'br-lan'
#     option proto 'static'
#     option ipaddr '192.168.1.1'
#     option netmask '255.255.255.0'
uci show network ; uci get network.lan.ipaddr
uci set network.lan.ipaddr='192.168.10.1' ; uci commit network ; /etc/init.d/network restart
uci add_list dhcp.@dnsmasq[0].server='1.1.1.1' ; uci commit dhcp ; service dnsmasq restart
logread -f ; ubus call system board ; ubus list
opkg update ; opkg install luci-app-statistics ; opkg list-installed        # apk add / apk update（新版本）
sysupgrade -n openwrt-sysupgrade.bin                                         # 刷固件（-n 不保留配置）
firstboot && reboot                                                          # 恢复出厂
```

对比 NetworkManager（见 [nmcli](0579_Tools_Networks_nmcli.md)）和
systemd-networkd（见 [systemd-networkd 与
resolved](0566_Linux_systemd_Networkd.md)）：OpenWrt 用自己的 UCI +
netifd，配置文本极简，适合固定功能设备。

## 构建自己的固件

``` bash
git clone https://git.openwrt.org/openwrt/openwrt.git ; cd openwrt ; git checkout v23.05.5
./scripts/feeds update -a ; ./scripts/feeds install -a                       # 软件源（packages、luci 等）
make menuconfig                                                              # Target System / Subtarget / Profile / 软件包
make download ; make -j$(nproc) V=s                                          # 输出 bin/targets/<arch>/<subtarget>/
# 或使用官方 Image Builder / Firmware Selector（无需完整编译）：https://firmware-selector.openwrt.org/
make image PROFILE=tplink_archer-c7-v2 PACKAGES="luci wireguard-tools -ppp -ppp-mod-pppoe"
```

结构：`target/linux`（内核补丁与 target）、`package/`（软件包
Makefile）、`feeds/`、`toolchain/`、`.config`；交叉工具链见
[交叉编译工具链](0872_Linux_Embedded_Toolchain.md)；设备树与内核见
[设备树](0439_Driver_Model_DeviceTree.md)。

## 常见使用与场景

| 场景          | 要点                                                                                                                                             |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **家用路由器**   | 刷机（TFTP/U-Boot 恢复、`sysupgrade`），Wi-Fi 驱动 `mac80211`，见 [无线 mac80211](0757_Linux_Kernel_mac80211.md)                                             |
| **旁路由/软路由** | x86/ARM 开发板运行 OpenWrt，见 [家庭网关与旁路由](0952_Linux_Practice_HomeGateway.md)                                                                         |
| VPN/代理      | `wireguard-tools`、`openvpn`、`sing-box`/`passwall`，见 [WireGuard 配置](0582_Tools_Networks_WireGuard.md)、[OpenVPN](0581_Tools_Networks_OpenVPN.md) |
| QoS/SQM     | `sqm-scripts`：`cake`/`fq_codel`，见 [qdisc 队列规则](0754_Linux_Kernel_Qdisc.md)                                                                     |
| 加速          | 硬件流表卸载（flow offloading）、`nftables flowtable`                                                                                                   |
| 工业网关        | 精简定制，LuCI 可选，MQTT/Modbus                                                                                                                       |
| 虚拟机/容器      | OpenWrt 作为网络 VM；容器镜像                                                                                                                           |

## 注意

  - **Flash 空间/内存小**（8–16MB Flash，64–128MB RAM 的旧路由）要裁剪包，见 [MTD 与
    Flash](0832_Linux_Driver_MTD.md)。
  - 固件升级需匹配**设备型号**与 **flash layout**，刷错会变砖；先看设备页"Installation"。
  - 频繁写入会磨损 Flash：日志放内存（`log_file` 配 tmpfs 或远程 syslog），见
    [rsyslog](0275_Tools_OS_rsyslog.md)。
  - 安全更新：关注 `ubus`/`uhttpd`/LuCI/内核 CVE；开放 WAN 管理口要加固，见 [SSH
    安全加固](0599_Security_SSH_Hardening.md)。
  - OTA/A-B 分区：`sysupgrade` 单分区；商业产品常结合 [OTA 升级 RAUC 与
    SWUpdate](0874_Linux_Embedded_OTA.md)。

## Reference

  - [OpenWrt 文档](https://openwrt.org/docs/start)
  - [OpenWrt 开发指南](https://openwrt.org/docs/guide-developer/start)
