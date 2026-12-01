-----

| Title     | Linux Kernel Network NAPI                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:40:39Z`                               |
| Updated @ | `2026-12-01T08:17:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/403) |

-----

# 网络设备与 NAPI

内核如何从**网卡**收发数据包？驱动与协议栈之间的接口是 **`struct net_device`**（网络设备），收包机制是
**NAPI**（New API）：**低负载用中断（低延迟），高负载切换为轮询（高吞吐）**。理解它，才能解释"网络收包 CPU
为什么高""为什么要多队列""`softirq` 里 `NET_RX` 是什么"。包的数据结构见
[sk\_buff](0398_Linux_Kernel_Network_SKB.md)，TCP 见 [socket 与
TCP](0399_Linux_Kernel_Network_Socket.md)。

## net\_device：网络设备抽象

每个网络接口（物理网卡 `eth0`/`enp3s0`、回环 `lo`、`veth`、网桥
`br0`、`wlan0`、`tun/tap`、`vxlan`）在内核里是一个 `struct net_device`：

| 要素               | 说明                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------------ |
| 名字、`ifindex`     | `ip link` 显示的接口名与索引，见 [ip](0190_Tools_Networks_ip.md)                                                        |
| `net_device_ops` | 驱动提供的操作表：`ndo_open`、`ndo_stop`、`ndo_start_xmit`（发送）、`ndo_set_mac_address`、`ndo_change_mtu`、`ndo_get_stats64` |
| 特性标志             | `NETIF_F_*`：校验和卸载、TSO/GSO/GRO、VLAN 卸载、SG（分散聚集）等，`ethtool -k` 查看                                              |
| 队列               | 多个 **RX/TX 队列**，每个对应一个 NAPI 实例/中断                                                                            |
| `qdisc`          | 发送排队规则（流量控制），默认 `fq_codel`/`pfifo_fast`，`tc qdisc show`                                                      |
| 统计               | `rx_packets`、`rx_dropped`、`tx_errors`…，`ip -s link`                                                          |

``` bash
ip -s link show eth0                      # RX/TX 包、字节、错误、丢弃
ethtool eth0                              # 速率、双工、链路状态
ethtool -i eth0                           # 驱动名、固件版本、总线地址，见 lspci lsusb
ethtool -S eth0 | head -40                # 驱动私有统计（每队列计数、DMA 错误…）
ethtool -g eth0                           # 收发环形缓冲大小（当前/最大）
ethtool -l eth0                           # 队列数（channels）
ls /sys/class/net/eth0/queues/            # rx-0 rx-1 ... tx-0 tx-1 ...
```

## 传统中断驱动收包的问题

最朴素的做法：**每收到一个包，网卡触发一次中断，驱动在中断里处理**。在高速网络（10/25/100 GbE，每秒数百万包）下：

  - 中断频率极高，CPU 大量时间花在**进出中断**（保存/恢复现场、缓存失效）上；
  - 极端时 CPU 被中断**淹没**（**receive livelock**），没有时间运行协议栈和应用，吞吐反而崩溃。

## NAPI：中断 + 轮询混合

``` mermaid
flowchart TD
    A["网卡收到包 DMA 写入接收环 触发硬中断"] --> B["硬中断处理：关闭该队列的 RX 中断 调度 NAPI napi_schedule 触发 NET_RX 软中断"]
    B --> C["软中断中调用驱动的 poll 函数：从接收环批量取包 最多 budget 个 默认 64"]
    C --> D{"取空了 或 未达 budget?"}
    D -->|"是 流量低"| E["napi_complete_done：重新开启 RX 中断 回到等待中断状态"]
    D -->|"否 流量高 仍有包"| F["保持轮询：继续在下一轮软中断中 poll 不再产生中断"]
    C --> G["把包构造成 sk_buff 交给协议栈 netif_receive_skb 或 GRO"]
```

图中：

  - **低负载**：包到达 → 一次中断 → 触发 NAPI → 软中断里 poll 取走少量包 →
    取空后**重新开中断**。延迟低、CPU 空闲。
  - **高负载**：第一次中断后，驱动**关闭该队列中断**，在软中断里**持续轮询**，一次处理一批（`budget`
    个）包；包源源不断就一直轮询，**中断被摊销到零**，既避免中断风暴，又靠批量处理提高效率。
  - 关键结论：NAPI 在\*\*中断（及时）**与**轮询（高效）\*\*之间自适应切换，见
    [硬中断与软中断](0377_Linux_Kernel_IRQ.md)。

驱动的 NAPI 接口：

``` c
netif_napi_add(netdev, &q->napi, my_poll);          // 注册 poll 函数
napi_enable(&q->napi);

static irqreturn_t my_isr(int irq, void *data) {    // 硬中断
    disable_rx_irq(q);
    napi_schedule(&q->napi);                         // 触发 NET_RX_SOFTIRQ
    return IRQ_HANDLED;
}
static int my_poll(struct napi_struct *napi, int budget) {
    int done = process_rx_ring(q, budget);           // 最多处理 budget 个包，构造 skb，napi_gro_receive()
    if (done < budget) {                             // 没用完预算 → 没包了
        napi_complete_done(napi, done);              // 退出轮询
        enable_rx_irq(q);                            // 重新开中断
    }
    return done;                                     // 返回处理个数；== budget 表示还要继续被调用
}
```

## 接收路径全貌

``` mermaid
flowchart LR
    A["网线 → 网卡 PHY/MAC"] --> B["DMA 把包写到 RX 环形缓冲 描述符环 主机内存"]
    B --> C["中断 → NAPI → poll 取描述符 构造 sk_buff"]
    C --> D["GRO 合并同一流的小包"]
    D --> E["netif_receive_skb：协议分发 ip_rcv"]
    E --> F["netfilter → 路由 → TCP/UDP → 套接字队列"]
```

图中：

  - 网卡通过 **DMA** 直接把包写入主机预先准备好的**接收环缓冲**（`ethtool -g` 的 RX 大小，可调），不经过
    CPU 拷贝；驱动处理描述符、替换缓冲（常用页池 `page_pool`）。
  - **GRO（Generic Receive Offload）**：把同一 TCP 流中连续的小包**合并成一个大 skb**
    再交给上层，减少协议栈处理次数，大幅降低 CPU，见
    [sk\_buff](0398_Linux_Kernel_Network_SKB.md)。
  - 之后经 netfilter 钩子（见 [netfilter 与
    iptables](0400_Linux_Kernel_Network_netfilter.md)）、路由、传输层，最后放入套接字接收队列，见
    [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)。

## 多队列与扩展性：RSS / RPS / RFS / XPS

单个队列的 NAPI 只在一个 CPU 上运行，成为多核瓶颈。解决：**多队列**把包分散到多个 CPU：

| 机制                                | 在哪里实现                                                                           | 作用                                                                           |
| --------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **RSS**（Receive Side Scaling）     | 网卡**硬件**：按包头五元组**哈希**分到多个 RX 队列，每队列独立中断并绑到不同 CPU                                | 最佳方案，同一流总落同一队列保序；`ethtool -l`/`-L eth0 combined 8`、`ethtool -x eth0`（哈希与间接表） |
| **RPS**（Receive Packet Steering）  | **软件**：单队列网卡上，软中断里按哈希把包转发给其他 CPU 处理（`/sys/class/net/eth0/queues/rx-0/rps_cpus`） | 无多队列硬件时的补救，有 IPI 开销                                                          |
| **RFS**（Receive Flow Steering）    | 软件：让包尽量去**应用正在运行的 CPU**（缓存局部性），`/proc/sys/net/core/rps_sock_flow_entries`       | 提高缓存命中                                                                       |
| **XPS**（Transmit Packet Steering） | 发送：每个 CPU 绑定固定 TX 队列（`/sys/class/net/eth0/queues/tx-0/xps_cpus`）                | 减少发送锁竞争                                                                      |
| **aRFS**                          | 硬件加速 RFS：网卡把流直接导向应用所在 CPU 的队列                                                   | 需网卡支持                                                                        |

``` bash
ethtool -l eth0                                       # Pre-set maximums / Current hardware settings: Combined: 8
sudo ethtool -L eth0 combined 8                       # 设置队列数
grep eth0 /proc/interrupts                            # 每个队列一个 MSI-X 中断，分布在各 CPU
cat /proc/irq/<N>/smp_affinity_list                   # 中断亲和，见 硬中断与软中断
cat /sys/class/net/eth0/queues/rx-0/rps_cpus          # RPS 掩码
sudo systemctl enable --now irqbalance                # 自动均衡，见 systemctl 文章
```

典型调优目标：**队列数 ≈ 核数（或网卡所在 NUMA 节点核数）、中断分散到各核、同一流的 RX 与应用在同一 NUMA 节点**，见
[CPU 亲和与 NUMA
调度](0375_Linux_Kernel_Sched_Affinity.md)、[mpstat](0308_Tools_OS_mpstat.md)（看
`%soft` 是否集中在单核）。

## 预算与丢包

NAPI 一次软中断有**预算**限制（防止长期霸占 CPU）：

``` bash
cat /proc/sys/net/core/netdev_budget              # 一轮软中断最多处理的包数（默认 300）
cat /proc/sys/net/core/netdev_budget_usecs        # 一轮最长时间（默认 2000 μs）
cat /proc/sys/net/core/dev_weight                 # 每个 NAPI 实例单次 poll 的 budget（默认 64）
cat /proc/sys/net/core/netdev_max_backlog         # RPS/回环等 per-CPU backlog 队列长度
cat /proc/net/softnet_stat                        # 每 CPU 一行十六进制：processed dropped time_squeeze ...
```

`/proc/net/softnet_stat` 各列：第 1 列 `processed`（处理包数）、第 2 列
`dropped`（backlog 满而丢弃）、第 3 列
`time_squeeze`（预算或时间用完而被迫中止，**还有包没处理完**）。`time_squeeze`
持续增长说明软中断**来不及处理**，应增大 `netdev_budget`/`netdev_budget_usecs`、分散到更多
CPU、或用更快的 CPU；`dropped` 增长则增大 `netdev_max_backlog`，见
[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。

此外：网卡**接收环太小**时（`ethtool
-g`），软中断处理不及会在**硬件层面丢包**（`rx_missed_errors`/`rx_no_buffer`），增大环（`ethtool
-G eth0 rx 4096`）。

## 中断合并

在 NAPI 之外，网卡还可以**合并中断**：攒够若干包或超过一段时间才触发一次中断，进一步减少中断次数（以少量延迟换吞吐）：

``` bash
ethtool -c eth0                                   # 查看：rx-usecs rx-frames adaptive-rx
sudo ethtool -C eth0 adaptive-rx on               # 自适应：低负载低延迟，高负载大合并
sudo ethtool -C eth0 rx-usecs 50 rx-frames 32
```

延迟敏感（金融、实时）场景设小或关闭合并，吞吐优先设大；多数现代网卡的 adaptive 模式已够用。

## 卸载功能

| 功能                        | 作用                                           | 查看/设置                                                                       |
| ------------------------- | -------------------------------------------- | --------------------------------------------------------------------------- |
| 校验和卸载（rx/tx-checksumming） | 网卡计算/验证 IP/TCP/UDP 校验和                       | `ethtool -k eth0`                                                           |
| **TSO/GSO**（发送分段）         | 协议栈生成大包（≤ 64 KiB），由网卡（TSO）或驱动前（GSO）切成 MTU 大小 | 抓包时看到超大"包"即此，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md) |
| **GRO/LRO**               | 接收聚合                                         | `generic-receive-offload`；LRO 破坏转发场景，路由器/桥接应关闭                              |
| VLAN 卸载                   | 网卡插入/剥离 VLAN 标签                              |                                                                             |
| scatter-gather            | 发送时网卡从多个不连续页收集数据（零拷贝基础）                      |                                                                             |
| 流量过滤/`ntuple`             | 网卡硬件按规则导流                                    | `ethtool -N`                                                                |

``` bash
ethtool -k eth0 | head -30
sudo ethtool -K eth0 gro off tso off gso off          # 调试时临时关闭（性能下降）
```

## XDP：更早的处理点

**XDP（eXpress Data Path）**让 eBPF 程序在**驱动收包的最早处**（甚至在分配 skb 之前）运行，直接判决
`XDP_DROP`（丢弃）、`XDP_PASS`（交给协议栈）、`XDP_TX`（原路发回）、`XDP_REDIRECT`（转发到其他设备/CPU/AF\_XDP
套接字）：

  - 适用于 DDoS 防护、L4 负载均衡、高速包过滤，**每核可达千万级 PPS**，因为避开了 skb 分配与完整协议栈。
  - 与 netfilter 相比位置更靠前、开销更低，见 [eBPF 与
    bpftrace](0347_Tools_Trace_bpftrace.md)；`AF_XDP` 套接字可把包零拷贝交给用户态（类似
    DPDK 但保留内核驱动）。

<!-- end list -->

``` bash
ip link show eth0 | grep xdp                        # 是否加载了 XDP 程序
sudo ip link set dev eth0 xdp obj prog.o sec xdp    # 加载（需要 clang 编译的 eBPF 对象）
```

## 发送路径简述

`dev_queue_xmit()` → **qdisc**（排队规则，如 `fq_codel`、`mq`，实现限速/公平/AQM）→ 驱动
`ndo_start_xmit` 把 skb 描述符写入 TX 环并敲门铃 → 网卡 DMA 取数据发出 → 发送完成中断（同样走 NAPI
回收 skb）。`tc -s qdisc show dev eth0` 可见
`dropped`/`overlimits`/`requeues`，TX 队列满会产生 `BQL`（Byte Queue Limits）限流，见
[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。

## 观察与排错

``` bash
mpstat -P ALL 1                                     # %soft（NET_RX）是否集中在个别核，见 mpstat 文章
watch -n1 "grep -E 'NET_RX|NET_TX' /proc/softirqs"  # 各 CPU 软中断计数，见 watch 文章
ps -eo pid,comm,pcpu | grep ksoftirqd               # ksoftirqd 占用高 = 软中断吃满
sudo perf top -e cycles --sort symbol 2>/dev/null | head      # 看 mlx5/ixgbe/i40e 驱动与 napi_poll 占比，见 perf top
sudo bpftrace -e 'tracepoint:napi:napi_poll { @[str(args->dev_name)] = hist(args->work); }'     # 每次 poll 处理多少包（budget 利用率）
sudo ethtool -S eth0 | grep -iE 'drop|miss|err|nobuf|fifo'     # 硬件层丢包
cat /proc/net/dev                                   # 接口计数，见 sar 网络指标
```

`napi_poll` 的 `work` 直方图靠近 `budget`（64）说明网络很繁忙（持续轮询）；多数很小说明负载低。

## 常见问题

1.  **一个核 `%soft` 100% 其他核空闲**：只有一个队列/RSS
    未启用/中断没分散；增加队列、`irqbalance`、RPS，见上文。
2.  **丢包但没有 `ip -s link` 的 dropped**：在更底层，看 `ethtool -S` 的
    `rx_missed`/`no_buffer`，增大 RX 环。
3.  **`time_squeeze` 增长**：软中断预算不足，调大 `netdev_budget`、扩大队列分散。
4.  **虚拟机/容器网络慢**：virtio-net 多队列、`vhost-net`、veth 的 XDP/GRO、宿主机桥接开销，见
    [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)、[Docker
    网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)。
5.  **抓包看到超大包**：GRO/TSO，见上；不是真实线上包大小。
6.  **想知道某接口用什么驱动**：`ethtool
    -i`、`/sys/class/net/eth0/device/driver`，驱动源码在
    `drivers/net/ethernet/`，见 [内核源码树与版本](0353_Linux_Kernel_Source.md)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [sk\_buff](0398_Linux_Kernel_Network_SKB.md)
  - [硬中断与软中断](0377_Linux_Kernel_IRQ.md)
  - [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)
  - [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)
