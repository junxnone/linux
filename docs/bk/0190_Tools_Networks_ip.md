-----

| Title     | Tools Networks ip                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:24Z`                               |
| Updated @ | `2026-12-01T12:17:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/190) |

-----

# ip

`ip` 是 iproute2 软件包提供的网络配置与查看工具，用来取代已弃用的 `ifconfig`、`route`、`arp` 等
net-tools 命令。

## 基本格式

``` bash
ip [OPTIONS] OBJECT COMMAND
# OBJECT：link / addr / route / neigh / rule / netns ...
# 常用 OPTIONS：-c 彩色，-br 简洁表格，-4 / -6 仅 IPv4/IPv6，-s 统计信息，-j JSON
```

对象名可缩写，如 `ip a` 等价于 `ip addr`，`ip r` 等价于 `ip route`。

## 对照 net-tools

| 目的     | 新命令（ip）      | 旧命令                        |
| ------ | ------------ | -------------------------- |
| 查看地址   | `ip addr`    | `ifconfig`                 |
| 查看接口状态 | `ip link`    | `ifconfig -a`              |
| 路由表    | `ip route`   | `route -n` / `netstat -rn` |
| ARP 邻居 | `ip neigh`   | `arp -a`                   |
| 统计     | `ip -s link` | `ifconfig` 的计数             |

## 接口与地址

``` bash
ip -br addr                               # 一行一个接口，快速浏览
ip addr show dev eth0
sudo ip addr add 192.168.1.10/24 dev eth0     # 添加地址
sudo ip addr del 192.168.1.10/24 dev eth0     # 删除地址
sudo ip link set eth0 up                      # 启用接口
sudo ip link set eth0 down
sudo ip link set eth0 mtu 9000
sudo ip link set eth0 address aa:bb:cc:dd:ee:ff   # 修改 MAC（需先 down）
ip -s link show eth0                          # 收发包、错误、丢包计数
```

`ip addr` 输出中的关键字段：

| 字段                       | 含义                         |
| ------------------------ | -------------------------- |
| `state UP`               | 链路层状态；`LOWER_UP` 表示物理链路有载波 |
| `inet 192.168.1.10/24`   | IPv4 地址和前缀长度               |
| `brd`                    | 广播地址                       |
| `scope global/link/host` | 地址作用范围                     |
| `dynamic` / `valid_lft`  | DHCP 动态地址及剩余租期             |

用 `ip addr add` 做的修改**重启后丢失**，永久配置见 NetworkManager 或 netplan。

## 路由

``` bash
ip route                                      # 路由表
ip route get 8.8.8.8                          # 访问某地址将走哪条路由、用哪个源地址
sudo ip route add 10.0.0.0/8 via 192.168.1.1 dev eth0
sudo ip route add default via 192.168.1.1     # 默认网关
sudo ip route del 10.0.0.0/8
sudo ip route replace default via 192.168.1.254
```

`ip route get`
是排查"为什么走了这个出口"最有用的命令。路由选择遵循**最长前缀匹配**：目的地址落在多条路由内时，掩码最长的那条优先。

## ARP / 邻居表

``` bash
ip neigh                       # 查看
sudo ip neigh flush dev eth0   # 清除缓存
```

状态 `REACHABLE`（可达）、`STALE`（过期待验证）、`FAILED`（无法解析，常说明对端不通）。

## 策略路由与 netns（进阶）

``` bash
ip rule                                         # 策略路由规则
sudo ip netns add ns1                           # 创建网络命名空间
sudo ip netns exec ns1 ip addr                  # 在命名空间内执行命令
ip -j addr | jq '.[].ifname'                    # JSON 输出便于脚本处理，jq 见 json 文章
```

## 常用组合

``` bash
ip -br a; ip r                  # 快速看地址与路由
ip -4 -o addr | awk '{print $2, $4}'
ip route get 1.1.1.1 | head -1  # 出口网卡和源 IP
```

结合 [json](0042_Tools_Text_json.md)、[awk](0052_Tools_Text_awk.md)
可将结果用于脚本。

## 常见坑

1.  **修改不持久**：`ip` 命令只改运行态，重启或 NetworkManager 重新应用后丢失。
2.  **远程操作网卡有风险**：通过 ssh 执行 `ip link set eth0 down` 会断开自己，先确认带外手段。
3.  **多个默认路由**：存在多条 default 时按 metric 小者优先，`ip route` 中看 `metric`。
4.  **IPv6 与 IPv4 分开查看**：用 `-4` / `-6` 区分。
5.  **容器/虚拟网卡较多**：用 `ip -br link` 或 `ip -br addr` 配合 grep 过滤。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 动手实验：用 netns + veth 搭一个迷你网络

网络命名空间（netns）让一台机器里拥有多套互相隔离的网络栈，配合
**veth**（成对的虚拟网线）可以在本机复现路由、NAT、防火墙问题，不需要真实设备。下面搭一个"客户端
— 路由器 — 服务器"三节点：

``` mermaid
flowchart LR
    C["ns: client<br/>10.0.1.2/24"] ---|"veth c0 ↔ r0"| R["ns: router<br/>r0 10.0.1.1/24<br/>r1 10.0.2.1/24<br/>ip_forward=1"]
    R ---|"veth r1 ↔ s0"| S["ns: server<br/>10.0.2.2/24"]
```

图中：三个命名空间用两对 veth 串起来；router 开启转发，client 与 server 把默认网关指向 router，这样
client 访问 server 就要**经过路由器转发**。

``` bash
# 创建三个命名空间
for n in client router server; do sudo ip netns add $n; done
# 两对 veth：c0<->r0（client-router），s0<->r1（server-router）
sudo ip link add c0 type veth peer name r0
sudo ip link add s0 type veth peer name r1
sudo ip link set c0 netns client; sudo ip link set r0 netns router
sudo ip link set s0 netns server; sudo ip link set r1 netns router
# 配置地址并启用接口
sudo ip -n client addr add 10.0.1.2/24 dev c0; sudo ip -n client link set c0 up; sudo ip -n client link set lo up
sudo ip -n router addr add 10.0.1.1/24 dev r0; sudo ip -n router addr add 10.0.2.1/24 dev r1
sudo ip -n router link set r0 up; sudo ip -n router link set r1 up
sudo ip -n server addr add 10.0.2.2/24 dev s0; sudo ip -n server link set s0 up; sudo ip -n server link set lo up
# 默认网关 + 路由器转发
sudo ip -n client route add default via 10.0.1.1
sudo ip -n server route add default via 10.0.2.1
sudo ip netns exec router sysctl -w net.ipv4.ip_forward=1
# 验证
sudo ip netns exec client ping -c 2 10.0.2.2
sudo ip netns exec client traceroute -n 10.0.2.2      # 能看到经过 10.0.1.1
# 清理
for n in client router server; do sudo ip netns del $n; done
```

在这个实验环境里可以练习：在 router 上抓包（`ip netns exec router tcpdump -ni r0`）、加 NAT（见
[路由与 NAT](/0272_Tools_Networks_NAT)）、加防火墙规则（见
[防火墙](/0271_Tools_Networks_Firewall)）、用 `tc netem` 模拟延迟和丢包。`ip -n
<ns>` 是 `ip netns exec <ns> ip` 的简写。

## 虚拟设备：网桥、VLAN、bond、隧道

``` bash
# 网桥（二层交换机）
sudo ip link add br0 type bridge
sudo ip link set eth1 master br0; sudo ip link set br0 up
bridge link; bridge fdb show br br0            # 端口列表和 MAC 学习表
# VLAN 子接口（802.1Q）
sudo ip link add link eth0 name eth0.100 type vlan id 100
# 链路聚合 bond
sudo ip link add bond0 type bond mode 802.3ad
sudo ip link set eth1 master bond0
# 隧道：GRE、VXLAN、WireGuard
sudo ip tunnel add gre1 mode gre remote 203.0.113.2 local 203.0.113.1 ttl 255
sudo ip link add vxlan100 type vxlan id 100 dstport 4789 remote 203.0.113.2 dev eth0
```

这些设备的详细概念（VLAN、LACP、MTU）在 [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap)
的链路层章节中规划成文，容器和虚拟机网络也是在这些原语之上搭建的。

## 路由进阶

``` bash
# 等价多路径（ECMP）：两个出口按流量哈希负载均衡
sudo ip route add default scope global nexthop via 10.0.0.1 dev eth0 weight 1 nexthop via 10.0.1.1 dev eth1 weight 1
# 黑洞 / 不可达：丢弃发往某网段的包
sudo ip route add blackhole 192.0.2.0/24
sudo ip route add unreachable 198.51.100.0/24      # 丢弃并回 ICMP unreachable
# 为某条路由指定源地址
sudo ip route add 10.9.0.0/16 via 10.0.0.1 src 10.0.0.5
# 多路由表与策略路由
sudo ip route add default via 10.8.0.1 table 100
sudo ip rule add from 192.168.10.0/24 lookup 100 priority 1000
ip route show table all | head
```

要点：`blackhole` 在内核里直接丢包、速度快，适合封堵；策略路由的 `priority` 越小越先匹配；`ip route get
<目的> from <源> iif <入接口>` 可以模拟包的转发决策。

## 监控变化与排错

``` bash
ip monitor                         # 实时打印链路、地址、路由、邻居的变化（DHCP 续租、接口抖动一目了然）
ip -s -s link show eth0            # 重复 -s：显示详细错误分类（CRC、overrun 等）
ip -d link show br0                # -d 显示设备类型的详细参数
ip -j -p route                     # 美化后的 JSON
ethtool -S eth0 | grep -i -E "err|drop|miss"     # 网卡驱动级计数，和 ip -s 互补
```

接口频繁 up/down、地址被意外删除、路由被改写，都可以先开一个 `ip monitor` 观察是谁在改变配置（再结合
NetworkManager / systemd-networkd 日志）。

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [端口](0133_Tools_OS_Port.md)、[端口工具](0056_Tools_Networks_Port.md)
  - [nmap](0062_Tools_nmap.md)
  - [sar](0048_Tools_Networks_sar.md)
