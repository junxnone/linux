-----

| Title     | Linux Perf PacketLoss                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:26:48Z`                               |
| Updated @ | `2026-11-29T17:26:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/332) |

-----

# 丢包与重传分析

网络丢包会让 TCP 重传、吞吐骤降、延迟变大，让 UDP
业务（语音、视频、DNS）直接出现卡顿。丢包可能发生在**链路上**，也可能发生在**本机内部**（网卡队列、软中断、套接字缓冲区、防火墙）。分析的关键是**找出包在哪一层、哪个位置被丢掉的**。

## 丢包可能发生的位置

``` mermaid
flowchart LR
    A["应用 发送缓冲"] --> B["TCP/UDP 套接字队列"]
    B --> C["qdisc 发送队列 tc"]
    C --> D["网卡 TX 环形队列"]
    D --> E["线缆 交换机 路由器 链路"]
    E --> F["对端网卡 RX 环形队列"]
    F --> G["软中断 协议栈 netfilter"]
    G --> H["套接字接收缓冲"]
    H --> I["对端应用"]
```

图中：

  - 数据包要经过多个队列和设备，**每一个有限长度的队列都可能溢出丢包**：发送端的
    qdisc/网卡队列，链路上的交换机/路由器缓冲，接收端的网卡环形缓冲、协议栈、套接字缓冲区。
  - 链路上丢包（线缆、拥塞、无线干扰）与主机内部丢包（队列满、CPU 来不及处理）处理方式完全不同。
  - 关键结论：**先判断丢包发生在本机内部还是链路/对端**，用统计计数器逐层核对。

## 1\. 先量化：丢包率与重传率

``` bash
ping -c 100 -i 0.2 host | tail -3                  # ICMP 丢包率，见 ping 文章
mtr -rwn -c 200 host                               # 逐跳丢包，真丢包要持续到终点，见 ping 文章
nstat -az | grep -E 'TcpRetransSegs|TcpOutSegs|TcpExt.TCPLostRetransmit|TCPTimeouts|TCPFastRetrans'
sar -n ETCP 1 5                                    # retrans/s，见 sar 网络指标
ss -ti dst 10.0.0.5 | grep -E 'retrans|rtt|cwnd'   # 单连接重传，见 ss 详解
```

TCP 重传率：

$$ r = \\frac{\\text{TcpRetransSegs}}{\\text{TcpOutSegs}} \\times 100%
$$

其中：

  - $\\text{TcpRetransSegs}$：累计重传的 TCP 段数。
  - $\\text{TcpOutSegs}$：累计发送的 TCP 段数（取两次采样的**差值**再相除，才是当前的重传率）。
  - 经验阈值：**\< 1% 正常**；持续超过 2–3% 说明网络有明显问题；长距离、无线链路基线可能略高，应与
    [基线与对比](0303_Linux_Perf_Baseline.md) 对照。

## 2\. 本机内部是否丢包

按协议栈**由下至上**检查各层的丢弃计数：

``` bash
ip -s link show eth0                    # 网卡层：RX/TX errors、dropped、overrun
ethtool -S eth0 | grep -iE 'drop|miss|err|fifo|discard|no_buf'   # 驱动/硬件统计
cat /proc/net/softnet_stat              # 每个 CPU 的软中断：第 2 列 dropped，第 3 列 time_squeeze
tc -s qdisc show dev eth0               # 发送队列 qdisc 的 dropped、overlimits
nstat -az | grep -iE 'IpInDiscards|IpOutDiscards|UdpInErrors|UdpRcvbufErrors|TcpExtListenDrops|TcpExtTCPBacklogDrop|TcpExtTCPRcvQDrop'
ss -tm                                  # 套接字 skmem 的 d（drops），见 ss 详解
iptables -L -n -v | head                # 防火墙规则命中计数，见 防火墙 文章
```

| 位置            | 证据                                                                                            | 原因与处理                                                                                                                   |
| ------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 网卡 RX 环形缓冲    | `ip -s link` 的 `RX dropped`、`ethtool -S` 的 `rx_missed_errors` / `rx_no_buffer_count` / `fifo` | 数据来得太快、CPU 处理不过来；增大环形缓冲 `ethtool -G eth0 rx 4096`，多队列/RSS，中断亲和                                                          |
| 软中断（backlog）  | `/proc/net/softnet_stat` 第 2 列增长；`mpstat` 的 `%soft` 集中在某核                                     | `net.core.netdev_max_backlog` 太小、单核处理瓶颈；调大并分散中断，见 [mpstat](0308_Tools_OS_mpstat.md)、[硬中断与软中断](0377_Linux_Kernel_IRQ.md) |
| 套接字接收缓冲       | `UdpRcvbufErrors`、`TcpExtTCPRcvQDrop`、`ss -m` 的 `d`                                           | 应用读得慢、缓冲区小；调大 `net.core.rmem_max`、`tcp_rmem`，或加快应用读取                                                                    |
| accept 队列     | `ListenOverflows`、`ListenDrops`                                                               | 应用 accept 慢，增大 backlog/`somaxconn`，见 [ss 详解](0328_Tools_Networks_ss_Detail.md)                                          |
| 发送端 qdisc     | `tc -s qdisc` 的 `dropped`、`overlimits`                                                        | 发送速率过高、队列过短                                                                                                             |
| 防火墙/conntrack | iptables 的 DROP 计数、`dmesg` 的 `nf_conntrack: table full, dropping packet`                      | 规则误拦、连接跟踪表满，见 [防火墙](0271_Tools_Networks_Firewall.md)、[netfilter 与 iptables](0400_Linux_Kernel_Network_netfilter.md)     |
| 网卡硬件错误        | `rx_crc_errors`、`rx_frame_errors`、`tx_errors`                                                 | 线缆、接口、光模块、双工不匹配，见 [sar 网络指标](0329_Tools_Networks_sar_Network.md)                                                        |

## 3\. 链路/对端丢包的判断

如果本机各层计数都**没有**丢弃，而 TCP 仍大量重传，问题多半在链路或对端：

``` mermaid
flowchart TD
    A["TCP 重传率高 本机无丢弃计数"] --> B["mtr 逐跳 看丢包从哪一跳开始持续到终点"]
    B --> C{"第一次出现持续丢包的位置"}
    C -->|"本地网关或第一跳"| D["本地链路：线缆 Wi-Fi 交换机端口 双工 速率协商"]
    C -->|"中间某跳起"| E["运营商或中间网络：拥塞 链路质量 联系网络提供方"]
    C -->|"最后一跳 或 对端"| F["对端主机：对端丢包 CPU 过载 防火墙限速 ICMP 限速"]
    B --> G["tcpdump 对比两端 发出了多少 收到了多少"]
```

图中：

  - 用 [ping traceroute mtr](0267_Tools_Networks_ping.md) 的 `mtr`
    找到**丢包开始并一直持续到终点**的那一跳；仅中间某跳显示丢包而终点正常，多是该设备限制了 ICMP
    回应，不是真丢包。
  - 在两端同时抓包（[tcpdump
    排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)）对比：发出的包数与收到的包数之差就是路径上丢失的包。

### 判断是丢包还是乱序

``` bash
sudo tcpdump -ni eth0 -w cap.pcap 'host 10.0.0.5 and tcp port 5001'
tshark -r cap.pcap -Y 'tcp.analysis.retransmission'              # 重传
tshark -r cap.pcap -Y 'tcp.analysis.fast_retransmission'         # 快速重传（3 个重复 ACK 触发）
tshark -r cap.pcap -Y 'tcp.analysis.out_of_order'                # 乱序
tshark -r cap.pcap -Y 'tcp.analysis.duplicate_ack'               # 重复 ACK
```

| 包分析结果                              | 含义                                |
| ---------------------------------- | --------------------------------- |
| 超时重传（`RTO`，间隔 200 ms → 400 ms → …） | 包丢失且没有后续包触发快速重传（尾部丢包、窗口小），对延迟伤害最大 |
| 快速重传（收到 3 个 dup ACK）               | 丢了某个包，后面的包到达，对端不断确认同一序号           |
| 乱序                                 | 包没丢但到达顺序变了（多路径、并行链路），也可能引发多余重传    |
| 重传的数据与原包完全相同                       | 确认是丢包重传而非乱序（TCP 分析器 SACK 信息可佐证）   |

## 4\. UDP 与实时业务

UDP 没有重传，丢包直接影响业务：

``` bash
iperf3 -c server -u -b 50M -t 30           # 看 Lost/Total、Jitter，见 iperf 文章
nstat -az | grep -i udp
ss -uam                                    # UDP 套接字缓冲与 drop
cat /proc/net/udp | head                   # 最后一列 drops
```

UDP 服务（DNS、日志收集 syslog、StatsD、视频）常因**接收缓冲区太小**而丢包：

``` bash
sudo sysctl -w net.core.rmem_max=26214400 net.core.rmem_default=26214400
# 应用也需要 setsockopt(SO_RCVBUF) 或自带的配置项
```

## 5\. 常见原因与对策

| 原因                 | 现象                               | 对策                                                                        |
| ------------------ | -------------------------------- | ------------------------------------------------------------------------- |
| 线缆/光模块故障、接口脏污      | `rx_crc_errors` 增长、链路抖动          | 更换线缆/模块，检查 `ethtool` 链路状态                                                 |
| 双工/速率协商不一致         | 半双工、`collisions`、速率降低            | 两端设为自协商，见 [ip](0190_Tools_Networks_ip.md)                                 |
| 链路拥塞（缓冲溢出）         | 高峰期丢包、延迟变大                       | 限速/QoS、扩容、更好的拥塞控制（BBR），见 [ss 详解](0328_Tools_Networks_ss_Detail.md)        |
| 缓冲区膨胀（bufferbloat） | 丢包少但延迟极大                         | 启用 `fq_codel`/`cake` 队列规则                                                 |
| Wi-Fi 干扰/信号弱       | 丢包随位置时间变化                        | 换信道、靠近、5 GHz                                                              |
| MTU 不一致、PMTU 黑洞    | 大包丢、小包通                          | 调整 MTU/MSS，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md) |
| 主机 CPU/软中断瓶颈       | `softnet_stat` dropped、`%soft` 高 | RSS/RPS、中断均衡、增大 backlog                                                   |
| 防火墙/IPS 限速或误杀      | 特定流量丢失                           | 检查规则、`conntrack`，见 [防火墙](0271_Tools_Networks_Firewall.md)                 |
| 虚拟化网络              | 宿主机/虚拟交换机丢包                      | virtio、多队列、检查宿主机                                                          |

## 调优与验证示例

``` bash
# 增大网卡环形缓冲
ethtool -g eth0
sudo ethtool -G eth0 rx 4096 tx 4096
# 增大软中断 backlog 与预算
sudo sysctl -w net.core.netdev_max_backlog=50000 net.core.netdev_budget=600
# 启用现代队列规则（缓解 bufferbloat）
sudo tc qdisc replace dev eth0 root fq_codel
# 验证：再次对比丢包计数与重传率
nstat -z TcpRetransSegs; sleep 60; nstat TcpRetransSegs
```

参数见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。**每次只改一项，改前改后用相同方法测量**，见
[排错流程](0302_Linux_Perf_Troubleshooting.md)。

## 常见问题

1.  **ping 有丢包但业务正常**：中间设备对 ICMP 限速；以应用流量（TCP 重传）为准。
2.  **没有任何错误计数却有重传**：丢包发生在链路上，用 mtr 与两端抓包定位。
3.  **重传率不高但吞吐低**：可能是窗口/RTT 限制而非丢包，见
    [iperf](0330_Tools_Networks_iperf.md)。
4.  **云环境丢包**：可能被限速（PPS/带宽/连接数配额），查看云厂商监控与限额。
5.  **`softnet_stat` 的 time\_squeeze 增长**：软中断一次处理预算不够，调大
    `netdev_budget`。

## 相关文章

  - [ss 详解](0328_Tools_Networks_ss_Detail.md)
  - [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)
  - [ping traceroute mtr](0267_Tools_Networks_ping.md)
  - [网络性能工具](0106_Tools_Networks_PerformanceTools.md)
