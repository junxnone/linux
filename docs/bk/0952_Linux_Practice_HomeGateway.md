-----

| Title     | Linux Practice HomeGateway                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:36:00Z`                               |
| Updated @ | `2026-12-07T03:36:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/952) |

-----

# 家庭网关与旁路由

用一台 Linux 小主机（x86 迷你机、树莓派、软路由盒子）充当**家庭网关**（主路由）或**旁路由**（只处理部分流量），实现
DHCP/DNS、防火墙、广告过滤、VPN、透明代理等。若使用路由器固件，见
[OpenWrt](0871_Linux_Embedded_OpenWrt.md)。

## 两种拓扑

| 模式  | 结构                                  | 特点        |
| --- | ----------------------------------- | --------- |
| 主路由 | 光猫（桥接）→ Linux（PPPoE 拨号、NAT）→ 交换机/AP | 完全控制，单点故障 |
| 旁路由 | 主路由不变，Linux 作为网关的指定设备，局域网内一个 IP     | 风险小，可随时切换 |

## 主路由要点

``` bash
# 开启转发与 NAT（nftables）
sudo sysctl -w net.ipv4.ip_forward=1
sudo nft add table ip nat
sudo nft 'add chain ip nat postrouting { type nat hook postrouting priority 100; }'
sudo nft add rule ip nat postrouting oifname "eth0" masquerade
```

  - DHCP 与 DNS 使用 dnsmasq，见
    [dnsmasq](0583_Tools_Networks_DHCPdnsmasq.md)；
  - WAN/LAN 多网口用桥接，见 [桥接与 bond](0576_Tools_Networks_BridgeBond.md)；
  - 防火墙默认拒绝入站，仅放行转发的已建立连接；
  - VPN 见 [WireGuard](0582_Tools_Networks_WireGuard.md)。

## 旁路由要点

1.  给旁路由设置静态 IP，如 192.168.1.2，开启转发；
2.  在主路由的 DHCP 中把网关/DNS 指向旁路由（或只对指定设备手动设置）；
3.  旁路由出口做 `masquerade`，避免回包不经过自己（非对称路由）；
4.  容器化部署：AdGuard Home、mosdns 等服务用 Docker 运行。

<!-- end list -->

``` bash
sudo nft add rule ip nat postrouting ip saddr 192.168.1.0/24 oifname "eth0" masquerade
```

## 排错

| 现象               | 检查                                    |
| ---------------- | ------------------------------------- |
| 能 ping IP 不能打开网站 | DNS 配置、`resolvectl`、MTU（PPPoE 为 1492） |
| 部分设备无网           | 网关设置、DHCP 租约、旁路由转发开关                  |
| 速度慢              | CPU 软中断（`mpstat`）、网卡多队列、硬件 offload    |

## Reference

  - nftables wiki、OpenWrt 文档
