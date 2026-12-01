-----

| Title     | Tools Networks NAT                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:46:44Z`                               |
| Updated @ | `2026-12-01T12:17:29Z`                               |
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

## conntrack 调优：表满与容量估算

NAT 与有状态防火墙依赖 conntrack 表，**表满会直接丢包**（内核日志里有 `nf_conntrack: table full,
dropping packet`）。常用参数：

``` bash
sysctl net.netfilter.nf_conntrack_max            # 表的最大条目数
sysctl net.netfilter.nf_conntrack_count          # 当前条目数（看利用率）
cat /sys/module/nf_conntrack/parameters/hashsize # 哈希桶数量
sysctl net.netfilter.nf_conntrack_tcp_timeout_established     # 已建立 TCP 连接的保留时间（默认 5 天 = 432000 秒）
sysctl net.netfilter.nf_conntrack_tcp_timeout_time_wait       # TIME_WAIT 的保留时间（默认 120 秒）
sysctl net.netfilter.nf_conntrack_udp_timeout                 # UDP 的保留时间
```

容量估算可以用并发连接数乘上平均保留时间：

$$ N\_{\\text{entries}} \\approx R\_{\\text{new}} \\times
T\_{\\text{hold}} $$

其中：

  - $N\_{\\text{entries}}$：表里同时存在的条目数，应小于 `nf_conntrack_max`（并留 30% 余量）；
  - $R\_{\\text{new}}$：每秒新建连接数；
  - $T\_{\\text{hold}}$：条目的平均保留时间（秒），由各协议状态的超时决定，如大量短连接主要被 TIME\_WAIT 的
    120 秒占用。

例：每秒新建 5000 个连接，主要处于 TIME\_WAIT（120 秒），需要约 $5000\\times120=60$
万条；每条在内核中约占 300 字节量级内存，所以 60 万条约占 180 MB，调整时同时要考虑内存。

``` bash
sudo sysctl -w net.netfilter.nf_conntrack_max=1048576
echo 262144 | sudo tee /sys/module/nf_conntrack/parameters/hashsize     # 哈希桶通常取 max 的 1/4 左右
sudo sysctl -w net.netfilter.nf_conntrack_tcp_timeout_established=86400  # 缩短到 1 天
```

超时设得过短会让长时间空闲但仍有效的连接被提前清除（如数据库长连接），需要结合应用的保活设置。

## 源端口耗尽

一台 NAT 网关用同一个公网 IP 访问同一个目标 `IP:端口` 时，区分连接的只剩**源端口**。可用的临时端口约 6 万个：

$$ C\_{\\max} \\approx P\_{\\text{ports}} \\times N\_{\\text{ips}} $$

其中：

  - $C\_{\\max}$：同一目标（相同目的 IP 和端口）上能同时存在的最大 NAT 连接数；
  - $P\_{\\text{ports}}$：每个公网 IP 可用的源端口数，约 $65535-1024$，实际受
    `ip_local_port_range` 限制（默认约 28000）；
  - $N\_{\\text{ips}}$：SNAT 使用的公网 IP 数量。

大量内网用户访问同一个热门服务时可能耗尽端口，表现为部分连接超时。对策：增加 SNAT 地址池（`-j SNAT
--to-source 203.0.113.5-203.0.113.8`）、缩短连接保留时间、使用连接复用（HTTP keep-alive）。

## 发夹 NAT（hairpin）

内网客户端用**公网地址**访问内网服务器（经 DNAT
映射）时，默认会失败：服务器收到的源地址是内网客户端本身，会直接回复给客户端，不经过网关，客户端发现回包的源地址和它请求的目的地址对不上而丢弃。解决：对"内网到内网"的
DNAT 流量再做一次 SNAT：

``` bash
sudo iptables -t nat -A PREROUTING  -d 203.0.113.5 -p tcp --dport 8080 -j DNAT --to-destination 192.168.10.20:80
sudo iptables -t nat -A POSTROUTING -s 192.168.10.0/24 -d 192.168.10.20 -p tcp --dport 80 -j MASQUERADE
```

更简单的做法是用**分离 DNS**：内网解析到内网地址，不绕公网。

## 完整的 nftables NAT 脚本

``` nft
table inet filter {
    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        iifname "eth1" oifname "eth0" accept
    }
}
table ip nat {
    chain prerouting {
        type nat hook prerouting priority -100;
        iifname "eth0" tcp dport 8080 dnat to 192.168.10.20:80
    }
    chain postrouting {
        type nat hook postrouting priority 100;
        oifname "eth0" ip saddr 192.168.10.0/24 masquerade
    }
}
```

保存为 `/etc/nftables.conf` 后 `sudo nft -f /etc/nftables.conf` 加载，并 `sudo
systemctl enable nftables` 使其开机生效；`nft list ruleset` 查看完整规则；`nft -c -f
文件` 先做语法检查。

## 观察 conntrack 事件

``` bash
sudo conntrack -E                              # 实时打印连接的新建、更新、销毁事件
sudo conntrack -L -p tcp --state ESTABLISHED | head
sudo conntrack -L | awk '{print $1}' | sort | uniq -c        # 按协议统计条目数
sudo conntrack -S                              # 统计：insert_failed、drop 等计数（非零要重点关注）
```

`conntrack -S` 里 `insert_failed` 持续增长常见于同一个 5 元组并发建立冲突（NAT 端口冲突）；`drop`
增长说明表满。

## NAT 类型与 NAT 穿透

按外部看到的映射行为，传统上把 NAT 分为：

| 类型                   | 行为                                     | 对 P2P 的影响         |
| -------------------- | -------------------------------------- | ----------------- |
| 全锥（Full Cone）        | 同一内部地址端口固定映射到同一外部地址端口，任何外部主机都可以通过该映射访问 | 最容易穿透             |
| 受限锥（Restricted Cone） | 只有内部主机曾发过包的外部**IP**才能回包                | 需要先发包打洞           |
| 端口受限锥                | 内部主机曾发过包的外部 **IP 和端口**才能回包             | 打洞难度更大            |
| 对称（Symmetric）        | 每个不同的目的地使用不同的外部端口                      | 无法简单打洞，需要 TURN 中继 |

表中三列：类型、行为、对 P2P 的影响。Linux 的 MASQUERADE 默认接近端口受限锥或对称（取决于是否改写源端口）。WebRTC
等应用用 **STUN / TURN / ICE** 探测 NAT 类型并选择直连或中继，具体见 [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 中规划的
NAT 穿透文章。

## IPv6 与 NAT

IPv6 地址充足，通常**不做 NAT**，而用防火墙控制访问：内网主机有全局地址，用有状态防火墙只放行已建立的连接。需要地址转换时有
NPTv6（前缀转换，一对一映射、不改端口），Linux 通过 nftables 的 `snat prefix to` / `dnat
prefix to` 支持。

## 相关文章

  - [ip](0190_Tools_Networks_ip.md)
  - [防火墙](0271_Tools_Networks_Firewall.md)
  - [网络工具总览](0060_Tools_Networks.md)
  - [netfilter 与 iptables](0400_Linux_Kernel_Network_netfilter.md)
