-----

| Title     | Tools Networks NAT                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:46:44Z`                               |
| Updated @ | `2026-12-01T08:16:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/272) |

-----

# 路由与 NAT

路由决定数据包**往哪走**，NAT（Network Address
Translation，网络地址转换）决定数据包经过时**地址怎么改**。把
Linux 当作路由器或网关、让内网机器共享上网、做端口映射，都离不开这两者。

## 路由

每台主机都有一张路由表：目的网络 → 下一跳/出口。

``` bash
ip route                              # 查看路由表
ip route get 8.8.8.8                  # 访问某地址将走哪条路由
ip -6 route                           # IPv6 路由
```

``` text
default via 192.168.1.1 dev eth0 proto dhcp metric 100
10.0.0.0/8 via 192.168.1.254 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

| 条目                        | 含义                                      |
| ------------------------- | --------------------------------------- |
| `default via 192.168.1.1` | 默认路由：其他所有目的地都交给网关 192.168.1.1           |
| `10.0.0.0/8 via ...`      | 访问 10.0.0.0/8 网段走网关 192.168.1.254（静态路由） |
| `192.168.1.0/24 dev eth0` | 直连网络：同网段直接在二层发送，无需网关                    |
| `metric`                  | 度量值，同目的多条路由时越小越优先                       |

选路规则是**最长前缀匹配**：目的地址落在多条路由内时，掩码最长（最具体）的那条优先；都不匹配才走 default。

``` bash
sudo ip route add 10.1.0.0/16 via 192.168.1.254        # 添加静态路由（临时）
sudo ip route del 10.1.0.0/16
sudo ip route add default via 192.168.1.1 metric 50
```

永久路由要写在网络配置里，见 [NetworkManager 与
netplan](0268_Tools_Networks_NetworkManager.md)；`ip` 命令用法见
[ip](0190_Tools_Networks_ip.md)。

## 把 Linux 变成路由器

``` mermaid
flowchart LR
    subgraph 内网 192.168.10.0/24
      C1[PC1 .11]
      C2[PC2 .12]
    end
    C1 --> GW["Linux 网关 eth1: 192.168.10.1 eth0: 203.0.113.5"]
    C2 --> GW
    GW -->|"MASQUERADE 源地址改为 203.0.113.5"| I[互联网]
```

图中：

  - 网关有两块网卡：eth1 连内网，eth0 连外网。内网机器把网关设为 192.168.10.1。
  - 默认情况下 Linux 不转发非本机的包；需要开启 **IP 转发**，并用 NAT 把内网的私有地址换成网关的公网地址。
  - 关键结论：路由器 = 开启转发 + 正确路由 + （需要时）NAT + 防火墙放行。

<!-- end list -->

``` bash
# 1. 开启 IPv4 转发
sudo sysctl -w net.ipv4.ip_forward=1
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-forward.conf      # 持久化

# 2. 源地址转换（共享上网）
sudo iptables -t nat -A POSTROUTING -s 192.168.10.0/24 -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o eth1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

`sysctl` 内核参数见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。

## NAT 的类型

| 类型         | 改变什么             | 方向 | 典型用途                                                                       |
| ---------- | ---------------- | -- | -------------------------------------------------------------------------- |
| SNAT       | 源地址              | 出站 | 内网共享一个固定公网 IP 上网                                                           |
| MASQUERADE | 源地址（自动取出口网卡当前地址） | 出站 | 公网 IP 动态（拨号/DHCP）时的 SNAT                                                   |
| DNAT       | 目的地址/端口          | 入站 | 端口映射：把公网某端口转到内网服务器                                                         |
| REDIRECT   | 目的端口（转到本机）       | 入站 | 透明代理，见 [V2Ray Transparent](0170_Tools_Networks_Proxy_V2Ray_Transparent.md) |

``` bash
# 端口映射：公网 8080 → 内网 192.168.10.20:80
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 8080 -j DNAT --to-destination 192.168.10.20:80
sudo iptables -A FORWARD -p tcp -d 192.168.10.20 --dport 80 -j ACCEPT

# nftables 版本
sudo nft add table ip nat
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority 100; }'
sudo nft add rule ip nat postrouting ip saddr 192.168.10.0/24 oifname "eth0" masquerade
```

## NAT 如何工作：连接跟踪

NAT 依赖内核的 **conntrack（连接跟踪）**：记录每条连接转换前后的地址，回包到达时自动做反向转换。

``` bash
sudo conntrack -L                      # 查看连接跟踪表（需 conntrack 工具）
cat /proc/net/nf_conntrack | head
cat /proc/sys/net/netfilter/nf_conntrack_max
```

``` mermaid
sequenceDiagram
    participant PC as 内网 PC 192.168.10.11:51000
    participant GW as Linux 网关
    participant S as 服务器 1.2.3.4:443
    PC->>GW: 源 192.168.10.11:51000 → 目的 1.2.3.4:443
    Note over GW: SNAT：改为 203.0.113.5:40001<br/>conntrack 记录映射
    GW->>S: 源 203.0.113.5:40001 → 1.2.3.4:443
    S-->>GW: 1.2.3.4:443 → 203.0.113.5:40001
    Note over GW: 按 conntrack 反向转换
    GW-->>PC: 1.2.3.4:443 → 192.168.10.11:51000
```

图中：

  - 出站时网关把私有源地址和端口换成自己的公网地址与一个新端口，并记下映射。
  - 回包的目的是网关的公网地址端口，网关查表后改回内网地址再转发。
  - 因此外部不能主动连入内网，除非配置了 DNAT 端口映射。表满（`nf_conntrack: table
    full`）会导致丢包，需要调大上限或缩短超时。

## 策略路由（进阶）

按源地址、标记等选择不同路由表，例如多出口、分流：

``` bash
echo '100 vpn' | sudo tee -a /etc/iproute2/rt_tables
sudo ip route add default via 10.8.0.1 dev tun0 table vpn
sudo ip rule add from 192.168.10.50 table vpn          # 这台主机的流量走 VPN
ip rule                                                # 查看策略规则
```

分流在代理场景中的应用见 [V2Ray
Routing](0164_Tools_Networks_Proxy_V2Ray_Routing.md)。

## 排查

``` bash
ip route get 1.1.1.1 from 192.168.10.11 iif eth1     # 模拟：这个包会怎么走
sudo tcpdump -ni eth1 host 192.168.10.11              # 内网侧看到包吗，见 tcpdump
sudo tcpdump -ni eth0 host 1.1.1.1                    # 外网侧源地址是否已被替换
sudo iptables -t nat -L -n -v                         # NAT 规则命中计数
cat /proc/sys/net/ipv4/ip_forward                     # 转发是否开启
```

## 常见问题

1.  **内网机器 ping 不通外网**：网关未开启 `ip_forward`；缺少 MASQUERADE；FORWARD 默认
    DROP；内网机器网关配置错误。
2.  **能 ping 通 IP 但域名不通**：DNS 没配，见 [DNS 配置与
    dig](0269_Tools_Networks_DNS.md)。
3.  **重启后失效**：sysctl 与 iptables 规则都需要持久化，见
    [防火墙](0271_Tools_Networks_Firewall.md)。
4.  **DNAT 后无法访问**：回包没有经过网关（非对称路由）；或 FORWARD 没放行；内网服务器的默认网关不是这台网关。
5.  **从内网访问自己的公网映射失败**：发夹 NAT（hairpin）问题，需要额外 SNAT 规则。
6.  **MTU 问题**：隧道/PPPoE 环境中部分网站打不开，调整 MSS：`iptables -t mangle -A FORWARD
    -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层（NAT 与防火墙）」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [ip](0190_Tools_Networks_ip.md)
  - [防火墙](0271_Tools_Networks_Firewall.md)
  - [网络工具总览](0060_Tools_Networks.md)
  - [netfilter 与 iptables](0400_Linux_Kernel_Network_netfilter.md)
