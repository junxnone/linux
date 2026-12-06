-----

| Title     | Linux Kernel IPRoute                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:05Z`                               |
| Updated @ | `2026-12-06T03:54:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/750) |

-----

# IP 层与路由查找

IP 层负责数据包的**路由决策、转发、分片**。内核对每个包做**路由查找**（FIB，Forwarding Information
Base）：决定是**本机接收**、**转发**还是**丢弃**，以及**从哪个接口、经哪个下一跳**发出。用户配置见 [ip
命令](0190_Tools_Networks_ip.md)、[路由与
NAT](0272_Tools_Networks_NAT.md)。

## 接收与转发路径

``` mermaid
flowchart TD
    A["ip_rcv 校验头 校验和"] --> B["netfilter PREROUTING 见 netfilter"]
    B --> C["路由查找 ip_route_input"]
    C -->|目的是本机| D["LOCAL_IN 交付传输层 TCP UDP"]
    C -->|需转发| E["ip_forward TTL-1 FORWARD 链"]
    E --> F["POSTROUTING 邻居子系统 ARP 发出"]
    C -->|无路由| G["ICMP 目的不可达"]
```

图中：入包先经 PREROUTING，再**查路由**判断去向；转发需要 `ip_forward=1`，TTL 减一；见 [netfilter
与 iptables](0400_Linux_Kernel_Network_netfilter.md)。

## FIB 与策略路由

``` bash
ip route show table main ; ip route show table all | head
ip rule show                                 # 策略路由规则：local(0) → main(32766) → default(32767)
ip route get 8.8.8.8                         # 内核实际选择：出接口、下一跳、源地址
ip route get 8.8.8.8 from 10.0.0.5 iif eth1  # 模拟转发
ip -s route show cache 2>/dev/null
cat /proc/net/fib_trie | head -30            # FIB 的 LC-trie 结构
```

| 概念                  | 说明                                                     |
| ------------------- | ------------------------------------------------------ |
| **LC-trie（最长前缀匹配）** | FIB 用压缩前缀树存路由，按**最长前缀**命中，O(位数) 查找                     |
| 路由表                 | `local`（本机地址）、`main`（普通）、`default`，及自定义表               |
| `ip rule`           | 先按规则（源地址、fwmark、接口）选择**哪张表**，实现多出口、策略路由                |
| nexthop 对象 / ECMP   | 多下一跳等价多路径，按流哈希（`fib_multipath_hash_policy`）            |
| 路由类型                | unicast、local、broadcast、blackhole、unreachable、prohibit |
| 邻居                  | 下一跳 L2 地址由 ARP/NDP 解析，`ip neigh`                       |

## 路由缓存

老内核有路由缓存，3.6 起已**移除**，每次包走 FIB 查找 + **per-flow 下一跳缓存**（`dst_entry` 缓存在
socket 上，`sk_dst_cache`），所以连接内后续包不用每次查表。

## 分片与 MTU

``` bash
ip link show eth0 | grep mtu
ping -M do -s 1472 host                      # 测试路径 MTU（DF 位）
cat /proc/sys/net/ipv4/ip_no_pmtu_disc
ip route get 10.1.1.1 | grep mtu
```

  - 发送时若包大于出口 MTU 且允许分片则**IP 分片**；设 DF 位则返回 ICMP `frag needed`，触发**路径
    MTU 发现（PMTUD）**。
  - TCP 通过 MSS 避免分片；隧道/VPN 常需 `MSS clamping`。
  - 分片重组占用内存（`ipfrag_high_thresh`），分片攻击见
    [防火墙](0271_Tools_Networks_Firewall.md)。

## 重要 sysctl

``` bash
sysctl net.ipv4.ip_forward
sysctl net.ipv4.conf.all.rp_filter           # 反向路径过滤：严格(1) 松散(2) 关闭(0)；不对称路由要设 2 或 0
sysctl net.ipv4.conf.all.accept_redirects net.ipv4.conf.all.send_redirects
sysctl net.ipv4.fib_multipath_hash_policy
sysctl net.ipv4.conf.all.arp_ignore net.ipv4.conf.all.arp_announce      # LVS/多网卡
```

`rp_filter` 丢包是"能 ping 到但收不到回包"的常见原因，排查：`nstat | grep
IPReversePathFilter`，`ip route get <源IP> from <目的>`。

## 观察

``` bash
nstat -az | grep -E 'IpInReceives|IpForwDatagrams|IpInNoRoutes|IpFragFails|IpReasm'
sudo bpftrace -e 'kprobe:ip_forward { @fwd = count(); } kprobe:ip_local_deliver { @local = count(); }'
sudo perf trace -e 'net:*' -a -- sleep 2
```

内核源码：`net/ipv4/route.c`、`fib_trie.c`、`ip_input.c`、`ip_forward.c`、`ip_output.c`；传输层见
[socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)。

## Reference

  - [内核文档 ip-sysctl](https://docs.kernel.org/networking/ip-sysctl.html)
  - `man ip-route`、`man ip-rule`
