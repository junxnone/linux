-----

| Title     | Linux Kernel Network netfilter                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:50Z`                               |
| Updated @ | `2026-12-01T08:17:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/400) |

-----

# netfilter 与 iptables

**netfilter** 是 Linux 内核网络协议栈中的**包过滤与处理框架**：在包经过协议栈的**关键位置（钩子
hook）**插入回调，让内核模块可以**检查、修改、丢弃、重定向**数据包。防火墙、NAT、连接跟踪、负载均衡（IPVS）、容器网络都建立在它之上。**iptables/nftables**
是用户态配置工具。用户视角的规则编写见 [防火墙](0271_Tools_Networks_Firewall.md)、[路由与
NAT](0272_Tools_Networks_NAT.md)，本文介绍内核机制。

## 五个钩子

``` mermaid
flowchart LR
    IN["网卡收包"] --> PRE["NF_INET_PRE_ROUTING"]
    PRE --> R{"路由判断"}
    R -->|"目的是本机"| INP["NF_INET_LOCAL_IN"] --> LP["本机进程"]
    R -->|"需要转发"| FWD["NF_INET_FORWARD"] --> POST["NF_INET_POST_ROUTING"]
    LP --> OUT["NF_INET_LOCAL_OUT"] --> POST
    POST --> OUTIF["网卡发出"]
```

图中：

  - 五个钩子对应协议栈的五个位置：**PREROUTING**（刚收到、路由前）、**INPUT**（送往本机）、**FORWARD**（转发）、**OUTPUT**（本机产生）、**POSTROUTING**（即将发出）。
  - 每个钩子上可以注册多个回调，按**优先级**顺序执行；回调返回
    `NF_ACCEPT`（继续）、`NF_DROP`（丢弃）、`NF_STOLEN`（接管）、`NF_QUEUE`（交给用户态）、`NF_REPEAT`
    等判决。
  - 例：目的 NAT（DNAT）必须在**路由之前**（PREROUTING）改目的地址，源
    NAT（SNAT）在**路由之后**（POSTROUTING）改源地址，这决定了 iptables
    中各表挂在哪些链上。
  - 此外还有桥接（`ebtables`/`br_netfilter`）、ARP（`arptables`）、IPv6、netdev（入口
    ingress）等家族的钩子。

## iptables：表、链、规则

| 表（table）     | 作用                                  | 挂载的链（钩子）                               |
| ------------ | ----------------------------------- | -------------------------------------- |
| `raw`        | 在连接跟踪**之前**处理，主要用于 `NOTRACK`（不跟踪）   | PREROUTING, OUTPUT                     |
| `mangle`     | 修改包头字段（TOS、TTL、MARK）                | 全部五个                                   |
| `nat`        | 地址转换（DNAT/SNAT/MASQUERADE/REDIRECT） | PREROUTING, OUTPUT, POSTROUTING, INPUT |
| `filter`（默认） | **过滤**（允许/拒绝）                       | INPUT, FORWARD, OUTPUT                 |
| `security`   | SELinux 相关标记                        | INPUT, FORWARD, OUTPUT                 |

每个钩子上，**表按固定优先级顺序**被依次访问（raw → mangle → nat → filter →
security）；**同一条链内规则从上到下匹配，命中即执行目标**（`ACCEPT/DROP/REJECT/LOG/DNAT/SNAT/MARK/RETURN/跳转到自定义链`），没有命中则执行链的**默认策略**。

``` bash
sudo iptables -t filter -L INPUT -n -v --line-numbers     # 规则与命中计数
sudo iptables -t nat -L -n -v
sudo iptables-save | head -30                              # 导出（也是持久化格式）
sudo iptables -L -n -v -x | awk '$1>0'                     # 命中过的规则，见 awk 文章
```

规则由\*\*匹配条件（match）**与**目标（target）\*\*组成：匹配可以是内置（协议、地址、端口、接口）或扩展模块（`-m
conntrack --ctstate`、`-m multiport`、`-m limit`、`-m recent`、`-m
string`、`-m set`（ipset））；目标决定处理。

## 连接跟踪（conntrack）

netfilter 的 **conntrack**
模块为每个"流"（五元组）维护一个**连接条目**，记录状态，让规则可以基于**连接状态**而不是单个包：

| 状态            | 含义                        |
| ------------- | ------------------------- |
| `NEW`         | 新连接的第一个包                  |
| `ESTABLISHED` | 已看到双向流量                   |
| `RELATED`     | 与已有连接相关（FTP 数据连接、ICMP 错误） |
| `INVALID`     | 无法归类的包（常应丢弃）              |
| `UNTRACKED`   | 被 `raw` 表标记为不跟踪           |

``` bash
sudo conntrack -L | head                          # 连接表（conntrack-tools）
sudo conntrack -S                                 # 统计：insert_failed drop early_drop
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max      # 当前数 / 上限
cat /proc/net/nf_conntrack | head -3
sudo sysctl net.netfilter.nf_conntrack_tcp_timeout_established     # 超时（默认 5 天）
```

典型规则 `-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`
放行回包，使"默认拒绝入站"的主机仍可正常访问外部。NAT 同样依赖 conntrack
记录地址转换映射，回包据此还原，见 [路由与 NAT](0272_Tools_Networks_NAT.md)。

**连接表满**（`nf_conntrack: table full, dropping packet`）会丢包：调大
`nf_conntrack_max`、`hashsize`，缩短超时，或对大流量/无状态流量 `NOTRACK`。

## nftables：新一代框架

nftables 同样基于 netfilter 钩子，但用\*\*统一的内核虚拟机（规则字节码）\*\*替代 iptables 一堆分散的 xt
模块：

| 对比    | iptables（xtables）                                         | nftables                                                  |
| ----- | --------------------------------------------------------- | --------------------------------------------------------- |
| 规则表示  | 每种匹配/目标一个内核模块                                             | 通用的小型字节码，表达式组合                                            |
| 协议族   | iptables/ip6tables/arptables/ebtables 分开                  | `inet`（IPv4+IPv6）、`ip`、`ip6`、`bridge`、`arp`、`netdev` 一个工具 |
| 更新    | 整表替换，规则多时慢                                                | **增量/原子**事务更新                                             |
| 集合/映射 | 依赖外部 ipset                                                | 内置**集合、映射、拼接**，匹配 O(1)                                    |
| 性能    | 线性遍历规则                                                    | 集合/字典使大量规则不再线性                                            |
| 现状    | 多数发行版的 `iptables` 命令实际是 `iptables-nft`（翻译到 nftables 内核后端） | 推荐用于新项目                                                   |

``` bash
sudo nft list ruleset
sudo nft list table ip nat
iptables --version                    # (nf_tables) 表示 iptables-nft 兼容层
sudo update-alternatives --display iptables      # 见 update-alternatives 文章
```

## 内核实现要点

``` c
static unsigned int my_hook(void *priv, struct sk_buff *skb, const struct nf_hook_state *state)
{
    struct iphdr *iph = ip_hdr(skb);
    if (iph->protocol == IPPROTO_ICMP) return NF_DROP;     // 丢弃所有 ICMP
    return NF_ACCEPT;
}
static struct nf_hook_ops ops = {
    .hook = my_hook, .pf = NFPROTO_IPV4, .hooknum = NF_INET_PRE_ROUTING, .priority = NF_IP_PRI_FIRST,
};
nf_register_net_hook(&init_net, &ops);        // 在模块中注册；退出时 nf_unregister_net_hook
```

  - 回调拿到的是
    [sk\_buff](0398_Linux_Kernel_Network_SKB.md)，可读写包头/载荷；`ip_hdr(skb)`、`tcp_hdr(skb)`
    取各层头。
  - 回调运行在**软中断上下文**（见
    [硬中断与软中断](0377_Linux_Kernel_IRQ.md)），**不能睡眠**，需极快；每个包每个钩子都会执行，**回调很多/规则很多会拖慢网络性能**。
  - 钩子优先级常量：`NF_IP_PRI_CONNTRACK`、`NF_IP_PRI_MANGLE`、`NF_IP_PRI_NAT_DST`、`NF_IP_PRI_FILTER`、`NF_IP_PRI_NAT_SRC`
    等，决定 conntrack、mangle、nat、filter 的执行顺序。

## 与其他机制的配合

| 机制                  | 关系                                                                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 路由与 `ip rule`       | `MARK` 标记 + 策略路由实现分流，见 [路由与 NAT](0272_Tools_Networks_NAT.md)、[V2Ray Transparent](0170_Tools_Networks_Proxy_V2Ray_Transparent.md) |
| TPROXY              | 透明代理：在 PREROUTING `-j TPROXY` 把流量转给本地代理进程而不改地址                                                                                   |
| IPVS                | 内核 L4 负载均衡（Kubernetes kube-proxy ipvs 模式）                                                                                        |
| 容器网络                | Docker/Kubernetes 在 nat/filter 表写大量规则（`DOCKER`、`KUBE-SERVICES`），见 [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)  |
| eBPF/XDP/tc         | 更早、更快的包处理位置（XDP 在驱动层、tc 在 qdisc 入口），可绕过 netfilter；Cilium 用 eBPF 取代 iptables，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)    |
| ulogd/NFLOG/NFQUEUE | 把包交给用户态记录/裁决                                                                                                                     |

## 排错

``` bash
sudo iptables -t raw -A PREROUTING -p tcp --dport 8080 -j TRACE      # 追踪包经过的链与规则（日志在 dmesg / journalctl -k）
sudo nft monitor trace                                                # nftables 追踪
sudo iptables -L -n -v | head                                         # 看哪条规则计数增长
sudo tcpdump -ni any 'port 8080'                                       # 抓包看包到哪一层，见 tcpdump 排错
sudo conntrack -E                                                      # 连接事件流
sudo bpftrace -e 'kprobe:nf_hook_slow { @[comm] = count(); }'          # 谁的包在经过钩子
```

## 常见问题

1.  **规则加了不生效**：顺序靠后被前面规则命中、表/链不对、被其他前端（ufw/firewalld）覆盖；见
    [防火墙](0271_Tools_Networks_Firewall.md)。
2.  **`nf_conntrack: table full`**：调大 `nf_conntrack_max`，或 NOTRACK，监控
    `conntrack -S`。
3.  **规则很多导致转发变慢**：iptables 线性匹配，改 nftables 集合/ipset，或用 eBPF 方案。
4.  **容器端口映射绕过防火墙**：Docker 在 nat/FORWARD 写规则，用 `DOCKER-USER` 链。
5.  **IP 转发不通**：`net.ipv4.ip_forward=1`、FORWARD 策略、回程路由，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)。
6.  **想在丢包时知道哪条规则丢的**：`LOG` 目标（限速防刷屏）或 `TRACE`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [防火墙](0271_Tools_Networks_Firewall.md)
  - [路由与 NAT](0272_Tools_Networks_NAT.md)
  - [sk\_buff](0398_Linux_Kernel_Network_SKB.md)
  - [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)
