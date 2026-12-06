-----

| Title     | Linux Perf TCPBBR                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:34Z`                               |
| Updated @ | `2026-12-06T03:28:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/662) |

-----

# TCP 调优与 BBR

TCP
吞吐受**带宽时延积（BDP）**、窗口、缓冲区和**拥塞控制算法**影响。长肥管道（高带宽×高延迟）与有丢包的链路最需要调优。基本网络指标见
[ss
详解](0328_Tools_Networks_ss_Detail.md)、[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。

## BDP 与缓冲区

$$BDP = B \\times RTT$$

其中：

  - $B$ 为链路带宽（字节/秒）；
  - $RTT$ 为往返时延（秒）；
  - $BDP$ 为需要"在途"的数据量，即**窗口至少应有的大小**，否则无法填满管道。

例：1 Gbps、RTT 100 ms → BDP = 125 MB/s × 0.1 s ≈ 12.5 MB，默认缓冲区远小于此，吞吐会受限。

## 关键 sysctl

``` bash
sudo sysctl -w net.core.rmem_max=134217728 net.core.wmem_max=134217728
sudo sysctl -w net.ipv4.tcp_rmem='4096 131072 134217728'
sudo sysctl -w net.ipv4.tcp_wmem='4096 65536 134217728'
sudo sysctl -w net.ipv4.tcp_window_scaling=1 net.ipv4.tcp_sack=1 net.ipv4.tcp_timestamps=1
sudo sysctl -w net.core.somaxconn=4096 net.ipv4.tcp_max_syn_backlog=8192      # 服务器监听队列
sudo sysctl -w net.ipv4.tcp_fastopen=3 net.ipv4.tcp_slow_start_after_idle=0
sudo sysctl -w net.ipv4.ip_local_port_range='10240 65535'                     # 客户端端口范围
sudo sysctl -w net.ipv4.tcp_tw_reuse=1                                        # 重用 TIME_WAIT（仅客户端出站）
sudo sysctl -w net.core.netdev_max_backlog=16384
```

写入 `/etc/sysctl.d/99-net.conf`，见 [sysctl
参数](0357_Linux_Kernel_sysctl.md)。内核有**自动调节**（`tcp_moderate_rcvbuf`），多数情况只需提高上限。

## 拥塞控制

``` bash
sysctl net.ipv4.tcp_available_congestion_control      # reno cubic bbr
sysctl net.ipv4.tcp_congestion_control                # 当前，默认 cubic
sudo modprobe tcp_bbr
sudo sysctl -w net.core.default_qdisc=fq net.ipv4.tcp_congestion_control=bbr
ss -ti dst 1.2.3.4                                    # 连接使用的算法、cwnd、rtt、retrans
```

| 算法        | 思路                    | 特点               |
| --------- | --------------------- | ---------------- |
| Reno      | 丢包为拥塞信号，加性增乘性减        | 经典，慢             |
| **CUBIC** | 丢包为信号，三次函数增长          | Linux 默认，适合数据中心  |
| **BBR**   | **测量带宽与最小 RTT**，不依赖丢包 | 高丢包/长距离链路吞吐高、延迟低 |

``` mermaid
flowchart LR
    A["CUBIC 填满队列直到丢包"] --> B["排队延迟 bufferbloat 高"]
    C["BBR 估计瓶颈带宽 与 RTprop"] --> D["发送速率 约等于 带宽 队列接近空"]
    D --> E["延迟低 丢包下吞吐稳"]
```

图中：基于丢包的算法会把瓶颈缓冲区**填满**才降速，延迟高；BBR 尽量把"在途数据"控制在 BDP 附近，保持队列短。

**BBR 使用注意**：需配合 `fq` qdisc 做 pacing；在同一瓶颈与 CUBIC 流竞争时可能不公平；BBRv2/v3
改善了丢包与公平性；对短连接帮助有限。建议先在部分流量上 A/B 测试。

## 诊断方法

``` bash
ss -ti | grep -E 'retrans|cwnd|rtt'
nstat -az | grep -Ei 'TcpRetransSegs|TCPLostRetransmit|TCPTimeouts|ListenOverflows|ListenDrops'
sar -n TCP,ETCP 1
iperf3 -c server -P 4 -t 30 ; iperf3 -c server -R         # 多流、反向
tc qdisc show dev eth0 ; ethtool -k eth0 | grep -E 'tso|gso|gro'
```

| 现象                | 方向                                                                         |
| ----------------- | -------------------------------------------------------------------------- |
| 长距离吞吐低            | 缓冲区 \< BDP，调 `tcp_rmem/wmem`；BBR                                           |
| `ListenOverflows` | `somaxconn`、应用 `listen(backlog)`                                           |
| 大量 TIME\_WAIT     | 短连接，连接复用/keepalive，见 [端口](0133_Tools_OS_Port.md)                           |
| 重传多               | 链路质量、丢包、MTU，见 [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md) |

## Reference

  - [BBR 介绍](https://github.com/google/bbr)
  - [Linux 网络调优 (ESnet)](https://fasterdata.es.net/host-tuning/linux/)
