-----

| Title     | Linux Kernel VethBridge                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:58Z`                               |
| Updated @ | `2026-12-07T03:55:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/756) |

-----

# veth 与网桥

**veth（virtual ethernet pair）**
是成对出现的虚拟网卡：从一端发出的包会**直接出现在另一端接收**，像一根虚拟网线。**网桥（bridge）**
是内核内置的**软件二层交换机**。二者组合是**容器网络、虚拟机网络**的基础：Docker 的 `docker0` +
`vethXXXX`，Kubernetes 的 CNI bridge 插件。

## 结构

``` mermaid
flowchart LR
    subgraph NS1["容器 网络命名空间 A"]
        E1["eth0 veth 一端"]
    end
    subgraph NS2["容器 网络命名空间 B"]
        E2["eth0 veth 一端"]
    end
    subgraph HOST["宿主"]
        V1["vethA"] --- BR["docker0 网桥 MAC 学习 转发"]
        V2["vethB"] --- BR
        BR --- UP["eth0 物理网卡 或 NAT"]
    end
    E1 --- V1
    E2 --- V2
```

图中：每个容器通过一对 veth 连到宿主网桥；网桥根据 MAC 学习在各端口间转发；访问外网通过网桥 IP 作网关并做 NAT，见 [路由与
NAT](0272_Tools_Networks_NAT.md)。

## 实验

``` bash
sudo ip netns add c1
sudo ip link add vethc1 type veth peer name eth0 netns c1       # 创建一对，对端放进 c1
sudo ip link add br0 type bridge && sudo ip link set br0 up
sudo ip link set vethc1 master br0 up                            # 宿主端接入网桥
sudo ip addr add 10.9.0.1/24 dev br0
sudo ip -n c1 addr add 10.9.0.2/24 dev eth0 ; sudo ip -n c1 link set eth0 up ; sudo ip -n c1 link set lo up
sudo ip -n c1 route add default via 10.9.0.1
sudo ip netns exec c1 ping -c1 10.9.0.1
bridge link ; bridge fdb show br br0 ; ip -d link show br0
```

更多实验见 [网络命名空间实验](0586_Tools_Networks_Netns.md)，网桥用户态配置见 [bridge 与
bonding](0576_Tools_Networks_BridgeBond.md)。

## veth 内部

  - 创建：`rtnl_link_ops`（`drivers/net/veth.c`），一对设备互为 `peer`。
  - 发送：`veth_xmit` 把 `skb`
    **直接放到对端的接收路径**（`netif_rx`/NAPI），**不经过真实硬件**，开销是内存拷贝/指针传递。
  - 可通过 `ethtool -S vethX` 看统计，支持 **XDP**、NAPI、多队列（`veth` XDP 重定向，见 [XDP
    入门](0665_Linux_Perf_XDP.md)）。
  - 跨命名空间时，skb 会被**清理**（`skb_scrub_packet`）如 mark、conntrack 信息（视设置）。

<!-- end list -->

``` bash
ethtool -i vethc1 ; ethtool -S vethc1 | head
ip -d link show vethc1 | grep -i peer
cat /sys/class/net/vethc1/iflink ; ip link | grep -E '@if'      # 找到容器内 eth0 对应的宿主 veth
```

## 网桥内部

| 功能                 | 说明                                                                    |
| ------------------ | --------------------------------------------------------------------- |
| **FDB 转发表**        | 学习源 MAC → 端口；未知单播/广播洪泛，老化 300s（`ageing_time`）                         |
| STP                | 防环（`stp_state`），容器场景通常关闭                                              |
| VLAN 过滤            | `vlan_filtering 1`，见 [VLAN 配置](0577_Tools_Networks_VLAN.md)           |
| `br_netfilter`     | 让桥接流量经过 iptables（`bridge-nf-call-iptables`），**K8s/Docker 依赖**，也带来性能开销 |
| 混杂模式、MAC 地址选取      | 取端口最小 MAC，可固定 `ip link set br0 address`                               |
| 多播 snooping / IGMP | `multicast_snooping`                                                  |
| **hairpin**        | 允许包从收到的端口发回（容器经宿主 NAT 访问自身服务）：`bridge link set dev vethX hairpin on`  |

``` bash
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables
sudo modprobe br_netfilter
bridge -s link ; bridge mdb show
```

## 路径与性能

``` mermaid
flowchart LR
    A["容器内 socket 发送"] --> B["容器内 TCP IP 路由"]
    B --> C["veth 对端 同内存传递"]
    C --> D["宿主 网桥 转发 或 路由 NAT"]
    D --> E["宿主 netfilter conntrack 物理网卡"]
```

图中：容器流量要经过**两套协议栈**（容器内、宿主），加上 veth
传递、网桥、netfilter、conntrack，所以延迟/吞吐比宿主直接访问略低。\*\*macvlan/ipvlan、SR-IOV、host
网络、XDP（Cilium）\*\*能减少开销，见 [容器网络模型 CNI](0771_Linux_Cloud_CNI.md)。

## 常见问题

| 现象           | 原因                                                               |
| ------------ | ---------------------------------------------------------------- |
| 容器能出网不能被访问   | 缺 DNAT/端口映射、`ip_forward=0`、防火墙 FORWARD 规则                        |
| 同宿主容器互通失败    | `bridge-nf-call-iptables` + 规则、hairpin、网桥端口未加入                   |
| 网桥吞掉 DHCP/广播 | 混杂/过滤，物理口加入网桥后丢失宿主 IP（IP 要配在网桥上）                                 |
| 大量 ARP/广播    | 二层域太大，分段或使用三层方案（Calico）                                          |
| MTU 不一致      | 覆盖网络（VXLAN）要减小容器 MTU，见 [IP 层与路由查找](0750_Linux_Kernel_IPRoute.md) |

## Reference

  - `man ip-link`（veth）、`man bridge`
  - [内核文档 bridge](https://docs.kernel.org/networking/bridge.html)
