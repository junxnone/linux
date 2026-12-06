-----

| Title     | Linux systemd Networkd                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:02Z`                               |
| Updated @ | `2026-12-06T03:08:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/566) |

-----

# systemd-networkd 与 resolved

除了 [NetworkManager 与
netplan](0268_Tools_Networks_NetworkManager.md)，systemd
自带轻量的网络配置栈：**systemd-networkd**
负责网卡与路由配置，**systemd-resolved** 负责 DNS
解析。适合服务器、容器宿主、嵌入式（Yocto、Arch）。netplan 的
`renderer: networkd` 就是使用它。

## 组件

| 组件                 | 职责                                 |
| ------------------ | ---------------------------------- |
| `systemd-networkd` | 配置接口、地址、路由、桥接、bond、VLAN、隧道         |
| `systemd-resolved` | 本地 DNS 缓存/转发、DNSSEC、DoT、LLMNR、mDNS |
| `networkctl`       | 查看与管理网络状态                          |
| `resolvectl`       | 查看与管理 DNS                          |

## 启用

``` bash
sudo systemctl enable --now systemd-networkd systemd-resolved
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
networkctl status
resolvectl status
```

## 配置文件

位于 `/etc/systemd/network/`，按文件名字典序，匹配 `[Match]` 后生效：

``` ini
# /etc/systemd/network/20-wired.network   —— 静态 IP
[Match]
Name=enp3s0

[Network]
Address=192.168.1.10/24
Gateway=192.168.1.1
DNS=192.168.1.1
DNS=1.1.1.1
Domains=lan.example
```

``` ini
# /etc/systemd/network/10-dhcp.network   —— DHCP
[Match]
Name=en*

[Network]
DHCP=yes

[DHCPv4]
UseDNS=yes
RouteMetric=100
```

``` ini
# 网桥 br0
# 10-br0.netdev
[NetDev]
Name=br0
Kind=bridge
# 20-br0.network
[Match]
Name=br0
[Network]
DHCP=yes
# 30-eth-br.network
[Match]
Name=enp3s0
[Network]
Bridge=br0
```

| 文件类型       | 用途                                 |
| ---------- | ---------------------------------- |
| `.link`    | 底层链路属性（MAC、MTU、重命名）                |
| `.netdev`  | 创建虚拟设备（bridge、bond、vlan、wireguard） |
| `.network` | 地址、路由、DNS、DHCP                     |

``` bash
sudo networkctl reload && sudo networkctl reconfigure enp3s0
```

## 解析流程

``` mermaid
flowchart LR
    A["应用 getaddrinfo"] --> B["/etc/nsswitch.conf resolve"]
    B --> C["127.0.0.53 resolved stub"]
    C --> D["缓存命中返回"]
    C --> E["按接口 与 域 路由查询 到对应 DNS 服务器"]
    E --> F["上游 DNS 如 DoT"]
```

图中：应用访问的是本机 `127.0.0.53` 存根；resolved 能依据接口和域名把不同域名的查询送到不同 DNS（例如 VPN
的内部域名只发给 VPN DNS）。

## 常用命令

``` bash
networkctl list                        # 接口及状态
resolvectl query example.com           # 查询并显示来源
resolvectl dns eth0 8.8.8.8            # 临时设置
resolvectl flush-caches
resolvectl statistics                  # 缓存命中率
sudo journalctl -u systemd-networkd -u systemd-resolved
```

## 注意

  - 不要同时让 NetworkManager 和 networkd 管理同一网卡。
  - 与 DNS 相关内容见 [DNS 配置与 dig](0269_Tools_Networks_DNS.md)、[hosts 与
    resolv.conf](0270_Tools_Networks_hosts.md)。

## Reference

  - `man systemd.network`、`man systemd-resolved`
  - [ArchWiki
    systemd-networkd](https://wiki.archlinux.org/title/Systemd-networkd)
