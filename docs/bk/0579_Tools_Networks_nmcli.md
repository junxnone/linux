-----

| Title     | Tools Networks nmcli                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:05Z`                               |
| Updated @ | `2026-12-07T04:05:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/579) |

-----

# nmcli

`nmcli` 是 NetworkManager 的命令行客户端，用来查看和配置连接、网卡、Wi-Fi、VPN、热点。桌面发行版、RHEL
系默认使用。概念见 [NetworkManager 与
netplan](0268_Tools_Networks_NetworkManager.md)。

## 概念

| 概念                            | 说明                            |
| ----------------------------- | ----------------------------- |
| device                        | 物理/虚拟网卡（eth0、wlan0）           |
| connection                    | 一套配置档案（地址、DNS、认证），可绑定到 device |
| 一个设备可以有多个 connection，同时只有一个激活 |                               |

## 查看

``` bash
nmcli general status
nmcli device status
nmcli connection show               # 所有配置档
nmcli connection show --active
nmcli device show eth0              # 详细：IP、网关、DNS
nmcli -f NAME,UUID,DEVICE connection show
nmcli -t -f DEVICE,STATE device     # 脚本友好输出
```

## 配置有线

``` bash
# 静态 IP
nmcli connection add type ethernet ifname eth0 con-name lan \
  ipv4.method manual ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns "1.1.1.1 8.8.8.8"
# 改成 DHCP
nmcli connection modify lan ipv4.method auto ipv4.addresses "" ipv4.gateway ""
nmcli connection up lan
nmcli connection down lan
nmcli connection delete lan
nmcli connection modify lan +ipv4.routes "10.0.0.0/8 192.168.1.254"   # 添加静态路由
nmcli connection modify lan ipv4.never-default yes                      # 不作默认路由
nmcli connection reload
```

## Wi-Fi

``` bash
nmcli radio wifi on
nmcli device wifi list
nmcli device wifi connect "SSID" password "pass"
nmcli device wifi rescan
nmcli connection show "SSID" | grep -i psk
nmcli device wifi hotspot ifname wlan0 ssid MyAP password "12345678"    # 开热点
```

Wi-Fi 底层见 [Wi-Fi iw 与 wpa\_supplicant](0580_Tools_Networks_WiFi.md)。

## 其它

``` bash
nmcli connection add type bridge ifname br0
nmcli connection add type bridge-slave ifname eth0 master br0
nmcli connection add type bond ifname bond0 bond.options "mode=802.3ad,miimon=100"
nmcli connection add type vlan ifname eth0.100 dev eth0 id 100
nmcli connection import type wireguard file wg0.conf
nmcli monitor                       # 监视变化
nmcli networking off/on
```

对应 [bridge 与 bonding](0576_Tools_Networks_BridgeBond.md)、[VLAN
配置](0577_Tools_Networks_VLAN.md)。

## 属性路径

属性写成
`组.属性`：`ipv4.method`、`ipv4.addresses`、`ipv6.method`、`802-11-wireless.ssid`、`connection.autoconnect`。用
`nmcli connection show NAME` 能看到所有属性，Tab 补全可列出可选项。

## 与配置文件的关系

``` mermaid
flowchart LR
    A["nmcli 命令"] --> B["NetworkManager 守护进程 D-Bus"]
    B --> C["/etc/NetworkManager/system-connections/*.nmconnection"]
    B --> D["内核 netlink 配置 IP 路由"]
    B --> E["DNS 交给 resolved 或 resolv.conf"]
```

图中：nmcli 只是 D-Bus 客户端；配置持久化在 `.nmconnection` 文件（权限 600，含密码）；真正改动接口使用
netlink，与 [ip 命令](0190_Tools_Networks_ip.md) 作用相同。

## Reference

  - `man nmcli`、`man nmcli-examples`
