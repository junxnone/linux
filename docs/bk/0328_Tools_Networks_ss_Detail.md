-----

| Title     | Tools Networks ss Detail                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:27Z`                               |
| Updated @ | `2026-12-01T08:16:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/328) |

-----

# ss 详解

[ss](0266_Tools_Networks_ss.md) 的基础用法是"列出监听端口和连接"。本文聚焦**用 ss
做网络性能与故障诊断**：读懂 `Recv-Q/Send-Q`，用 `-i` 查看每条 TCP
连接的内部指标（RTT、重传、拥塞窗口、速率），以及用 `-s`、`-o`、`-m` 观察整体与计时器、内存。

## Recv-Q 与 Send-Q 的真实含义

在**不同状态**下含义不同，这是理解 ss 的关键：

| 套接字状态        | Recv-Q                                      | Send-Q                                                   |
| ------------ | ------------------------------------------- | -------------------------------------------------------- |
| `LISTEN`（监听） | 当前 **accept 队列**中等待应用 `accept()` 的已完成握手的连接数 | accept 队列**最大长度**（`backlog` 与 `net.core.somaxconn` 的较小者） |
| `ESTAB`（已建立） | **已收到但应用尚未读取**的字节数（接收缓冲区积压）                 | **已发送但对端尚未确认**的字节数（发送窗口中在途数据）                            |

``` mermaid
flowchart LR
    N["网络收包"] --> RB["接收缓冲区 Recv-Q 积压"]
    RB -->|"应用 read"| APP[应用]
    APP -->|"应用 write"| SB["发送缓冲区 Send-Q 未确认"]
    SB -->|"发送 等待 ACK"| N2[网络]
```

图中：

  - **Recv-Q 持续很大**：应用读取太慢（CPU、锁、下游阻塞），数据堆在接收缓冲区，窗口缩小，对端被限速。
  - **Send-Q 持续很大**：对端没有及时确认（网络慢/丢包/对端处理慢）或对端接收窗口小，数据堆积在发送缓冲区。
  - 关键结论：**监听套接字的 Recv-Q 接近 Send-Q** 表示 accept
    队列快满，新连接将被丢弃（客户端表现为连接超时/重置）。

<!-- end list -->

``` bash
ss -ltn                                    # 看监听端口的 accept 队列
# State  Recv-Q  Send-Q  Local Address:Port
# LISTEN 120     128     0.0.0.0:8080       ← 队列几乎满，应用 accept 不过来
nstat -az | grep -i -E 'ListenOverflows|ListenDrops'      # accept 队列溢出计数，见 nstat
```

解决方向：加快应用 accept（多进程/线程、事件循环）、增大 backlog 与 `somaxconn`，见 [sysctl
参数](0357_Linux_Kernel_sysctl.md)、[socket 与
TCP](0399_Linux_Kernel_Network_Socket.md)。

## \-i：TCP 内部信息

``` bash
ss -ti                                    # 每条 TCP 连接的详细指标
ss -tin dst 10.0.0.5                      # 指定对端
ss -tinp state established '( dport = :443 )'
```

示例：

``` text
ESTAB 0 0 10.0.0.2:51234 93.184.216.34:443
     cubic wscale:7,7 rto:204 rtt:12.5/3.1 ato:40 mss:1448 pmtu:1500 rcvmss:1448
     advmss:1448 cwnd:10 ssthresh:20 bytes_sent:150000 bytes_acked:149999
     bytes_received:3000000 segs_out:110 segs_in:2100 data_segs_out:104
     send 9.27Mbps lastsnd:20 lastrcv:20 lastack:20 pacing_rate 18.5Mbps
     delivery_rate 8.9Mbps retrans:0/3 reordering:3 rcv_space:14480 minrtt:11.2
```

| 字段                           | 含义                                                                  |
| ---------------------------- | ------------------------------------------------------------------- |
| `cubic`                      | 使用的拥塞控制算法（还有 `bbr`、`reno`），见下文                                      |
| `rtt:12.5/3.1`               | **平滑往返时间 / 方差**（ms）；与 `ping` 对比                                     |
| `minrtt`                     | 观测到的最小 RTT，近似链路基础延迟                                                 |
| `rto:204`                    | 重传超时（ms）                                                            |
| `cwnd:10`                    | **拥塞窗口**（以 MSS 为单位）：发送方一次能在途的数据量，越大吞吐越高                             |
| `ssthresh`                   | 慢启动阈值                                                               |
| `mss` / `pmtu`               | 最大报文段 / 路径 MTU，见 [ping traceroute mtr](0267_Tools_Networks_ping.md) |
| `retrans:0/3`                | 当前未恢复的重传段 / **累计重传段数**                                              |
| `bytes_sent` / `bytes_acked` | 发送 / 已确认的字节                                                         |
| `send`                       | 按 cwnd 与 RTT 估算的发送速率                                                |
| `pacing_rate`                | 发送节奏（由拥塞控制设置）                                                       |
| `delivery_rate`              | 实际测得的交付速率（有效吞吐）                                                     |
| `lastsnd/lastrcv/lastack`    | 距上次发送/接收/确认的毫秒数                                                     |
| `reordering`                 | 观察到的乱序程度                                                            |
| `rcv_space`                  | 接收缓冲自动调节的窗口估计                                                       |

## 用这些指标判断问题

吞吐受限于窗口与往返时间：

$$ \\text{Throughput} \\le \\frac{\\text{cwnd} \\times
\\text{MSS}}{\\text{RTT}} $$

其中：

  - $\\text{cwnd}$：拥塞窗口（段数）。
  - $\\text{MSS}$：最大报文段长度（字节）。
  - $\\text{RTT}$：往返时间（秒）。
  - 例：cwnd=10、MSS=1448 B、RTT=12.5 ms，则上限约 $10 \\times 1448 \\times 8 /
    0.0125 \\approx 9.3$ Mbps，与上面 `send 9.27Mbps` 吻合。**RTT 越大（长肥管道）、cwnd
    越小，吞吐越低**；这就是跨洲传输慢的原因之一。

<!-- end list -->

``` mermaid
flowchart TD
    A["连接慢"] --> B["ss -ti：看 rtt retrans cwnd delivery_rate"]
    B --> C{"retrans 高"}
    C -->|是| D["丢包或乱序：链路质量 拥塞 中间设备 见丢包与重传分析"]
    C -->|否| E{"rtt 高"}
    E -->|是| F["延迟大：路径远 排队 缓冲膨胀 bufferbloat"]
    E -->|否| G{"cwnd 小 或 Send-Q 持续大"}
    G -->|"cwnd 小"| H["拥塞控制保守：换 BBR 调整初始窗口"]
    G -->|"接收窗口小 rcv_space"| I["对端接收慢 或缓冲区限制：调 tcp_rmem wmem"]
    G -->|"都正常"| J["应用层瓶颈：读写慢 见 Recv-Q"]
```

图中：

  - 以 `ss -ti` 的几个字段分流：重传 → 丢包问题；RTT 高 → 路径/排队；cwnd/窗口小 →
    拥塞控制或缓冲区；都正常则转向应用。
  - 对应分析见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)；抓包验证见 [tcpdump
    排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)。

## 计时器与内存

``` bash
ss -to state established               # -o 显示计时器
# ESTAB ... timer:(keepalive,119min,0)   保活计时器还有 119 分钟
# 其他：timer:(on,200ms,1) 重传计时器正在运行（1 次重传）；timer:(persist,...) 零窗口探测
ss -tm                                 # -m 显示套接字内存
# skmem:(r0,rb131072,t0,tb87040,f0,w0,o0,bl0,d0)
```

`skmem` 字段：`r` 接收队列已用内存、`rb` 接收缓冲上限、`t` 发送队列已用、`tb` 发送缓冲上限、`w` 等待分配的、`d`
丢弃的包数（drops）。`d` 非零说明因缓冲区满而**丢包**。缓冲区大小由 `net.ipv4.tcp_rmem`/`tcp_wmem`
控制。

## 汇总统计

``` bash
ss -s
# Total: 1250
# TCP:   980 (estab 600, closed 300, orphaned 5, timewait 295)
# Transport Total IP IPv6
# TCP  680 600 80
```

关注：`timewait`
数量（短连接多）、`orphaned`（已被应用关闭但内核仍在处理的连接，过多会耗内存）、`estab`（并发连接数）。结合
`/proc/net/sockstat` 与 `nstat` 看协议统计：

``` bash
cat /proc/net/sockstat
nstat -az | grep -E 'TcpRetrans|TcpExt.TCPLostRetransmit|TcpExt.TCPTimeouts|ListenOverflows|TCPSynRetrans'
netstat -s | grep -i -E 'retrans|overflow|drop'
```

重传率可计算为：$\\text{重传率} = \\text{TcpRetransSegs} / \\text{TcpOutSegs}$，通常应
**\< 1%**，持续大于 2–3% 说明网络质量有问题。

## 过滤技巧

``` bash
ss -tn 'sport = :443 and state established' | wc -l          # 并发连接数，见 uniq 与 wc
ss -tn state established | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr | head   # 各对端 IP 的连接数
ss -tnp | grep -w 'users:(("nginx"'                           # 某进程的连接
ss -tan 'dst 10.0.0.0/8 and dport = :3306'
ss -tn -o state time-wait '( sport = :80 )' | head
ss -K dst 1.2.3.4 dport = 443          # 强制关闭匹配的连接（需要内核 CONFIG_INET_DIAG_DESTROY）
```

统计命令组合见 [uniq 与
wc](0229_Tools_Text_uniq.md)、[awk](0052_Tools_Text_awk.md)。

## 拥塞控制算法

``` bash
sysctl net.ipv4.tcp_congestion_control net.ipv4.tcp_available_congestion_control
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr
sudo sysctl -w net.core.default_qdisc=fq
```

| 算法          | 特点                                  |
| ----------- | ----------------------------------- |
| `cubic`（默认） | 基于丢包；高带宽网络表现好；在有较大缓冲区的链路上可能造成延迟膨胀   |
| `bbr`       | 基于带宽与延迟模型，在**有随机丢包的长距离链路**上吞吐往往明显更高 |
| `reno`      | 经典算法，保守                             |

调整前先用 `ss -ti` 与测试工具（[iperf](0330_Tools_Networks_iperf.md)）验证效果。

## 常见问题

1.  **Recv-Q 一直大于 0**：应用读取慢，用
    [pidstat](0309_Tools_OS_pidstat.md)/`strace` 看应用是否阻塞。
2.  **Send-Q 持续有数据**：对端确认慢/丢包，看 `retrans`、`rtt`、`cwnd`。
3.  **`ss -ti` 没有 bbr/cubic 字段**：连接尚未建立足够数据，或老版本 iproute2。
4.  **监听的 accept 队列溢出**：`nstat` 的 `ListenOverflows` 增长，调大 backlog
    与应用处理能力。
5.  **想看 UDP**：`ss -uan -m`，UDP 无连接状态，关注 `Recv-Q` 与 `skmem` 的 `d`（丢包）。
6.  **容器内看不到宿主机的连接**：网络命名空间隔离，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [ss](0266_Tools_Networks_ss.md)
  - [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)
  - [iperf](0330_Tools_Networks_iperf.md)
  - [网络性能工具](0106_Tools_Networks_PerformanceTools.md)
