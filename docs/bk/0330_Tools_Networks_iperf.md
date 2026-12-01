-----

| Title     | Tools Networks iperf                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:39Z`                               |
| Updated @ | `2026-12-01T08:16:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/330) |

-----

# iperf

iperf（常用
**iperf3**）是测量两台机器之间**网络吞吐量**的标准工具：一端运行服务端，另一端运行客户端，在两者之间打流量，报告带宽、重传、丢包和抖动。验证新链路是否达到标称速度（千兆/万兆）、排查某段网络慢、对比
TCP 与 UDP 表现、评估跨机房带宽，都用它。与 [ping](0267_Tools_Networks_ping.md)
测延迟、[curl](0240_Ubuntu_Download_curl.md) 测应用耗时互补。

## 基本用法

``` bash
sudo apt install iperf3
# 服务端（接收端）
iperf3 -s                          # 默认监听 TCP/UDP 5201
iperf3 -s -p 5300 -D               # 指定端口，后台运行
# 客户端（发送端）
iperf3 -c 10.0.0.5                 # TCP 测试，默认 10 秒
iperf3 -c 10.0.0.5 -t 30           # 测试 30 秒
iperf3 -c 10.0.0.5 -R              # 反向：服务端发送、客户端接收（测另一个方向）
iperf3 -c 10.0.0.5 --bidir         # 双向同时（新版本）
iperf3 -c 10.0.0.5 -P 8            # 8 个并行流
iperf3 -c 10.0.0.5 -u -b 500M      # UDP，目标速率 500 Mbit/s
iperf3 -c 10.0.0.5 -J              # JSON 输出，配合 jq
```

服务端需要先启动，且防火墙放行对应端口，见 [防火墙](0271_Tools_Networks_Firewall.md)。

## 输出解读

``` text
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   112 MBytes   941 Mbits/sec    0    420 KBytes
[  5]   1.00-2.00   sec   112 MBytes   940 Mbits/sec    2    380 KBytes
...
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  1.09 GBytes   938 Mbits/sec   12             sender
[  5]   0.00-10.00  sec  1.09 GBytes   937 Mbits/sec                  receiver
```

| 字段                    | 含义                                                       |
| --------------------- | -------------------------------------------------------- |
| `Transfer`            | 该区间传输的数据量                                                |
| `Bitrate`             | 带宽（Mbit/s）                                               |
| `Retr`                | 该区间的 **TCP 重传次数**（丢包的间接证据）                               |
| `Cwnd`                | 发送端 TCP 拥塞窗口，见 [ss 详解](0328_Tools_Networks_ss_Detail.md) |
| `sender` / `receiver` | 发送端与接收端各自的总结，以 `receiver` 的数字为准                          |

上例在千兆链路上达到 **938 Mbit/s**，已接近有效上限。千兆以太网的实际可用 TCP 吞吐约 **940
Mbit/s**（因为以太网帧头、IP/TCP 头部开销），所以"跑到 940 左右"就是满速。

## 带宽-延迟积与单流吞吐

单条 TCP 连接的吞吐上限由窗口与往返时间决定：

$$ \\text{Throughput} \\le \\frac{W}{RTT}, \\qquad W\_{\\text{needed}} =
B \\times RTT $$

其中：

  - $W$：TCP 窗口大小（字节），受接收缓冲、拥塞窗口限制。
  - $RTT$：往返时间。
  - $B$：链路带宽；$B \\times RTT$ 称**带宽延迟积（BDP）**：要跑满链路，窗口至少要大于 BDP。

例：10 Gbit/s、RTT 50 ms，BDP = $10^{10}/8 \\times 0.05 = 62.5$ MB。若 TCP
缓冲区只有 4 MB，则单流上限约 $4\\text{ MB}/0.05\\text{ s}=80$ MB/s ≈ 640
Mbit/s。因此**长距离高带宽链路必须调大 TCP 缓冲区**（`net.ipv4.tcp_rmem/wmem`）或使用并行流 `-P`，见
[sysctl 参数](0357_Linux_Kernel_sysctl.md)。

## 常见测试场景

``` mermaid
flowchart TD
    A[测试目的] --> B{"想知道什么"}
    B -->|"链路是否跑满"| C["iperf3 -c -P 4 -t 30 TCP 多流"]
    B -->|"两个方向是否对称"| D["iperf3 -c 与 iperf3 -c -R 各测一次"]
    B -->|"丢包与抖动 实时业务质量"| E["iperf3 -u -b 目标速率 看 Lost 与 Jitter"]
    B -->|"小包能力 PPS"| F["iperf3 -u -l 64 -b 0 或 -M 小 MSS"]
    B -->|"长距离窗口调优"| G["-w 窗口大小 与 -P 并行流 对比"]
```

图中：

  - 每个问题选择不同的测法：满速测试用 TCP + 多流，质量测试用 UDP 看丢包抖动，对称性用 `-R` 反向再测一次。
  - **一定测两个方向**：很多问题是单向的（如 ISP 限速、非对称路由、双工不匹配）。

### TCP 测试

``` bash
iperf3 -c server -t 60 -P 4                # 4 个并行流，持续 1 分钟
iperf3 -c server -w 4M                     # 设置套接字缓冲区（窗口）
iperf3 -c server -C bbr                    # 指定拥塞控制算法（Linux）
iperf3 -c server -M 1200                   # 设置 MSS
iperf3 -c server -O 5                      # 忽略前 5 秒（慢启动阶段）
iperf3 -c server --logfile result.txt -i 5 # 每 5 秒输出一次并记录
```

### UDP 测试

``` bash
iperf3 -c server -u -b 100M -t 30
```

``` text
[ ID] Interval          Transfer    Bitrate        Jitter    Lost/Total Datagrams
[  5] 0.00-30.00 sec   358 MBytes  100 Mbits/sec  0.045 ms  120/257000 (0.047%)
```

| 字段                     | 含义                           |
| ---------------------- | ---------------------------- |
| `Jitter`               | 包到达间隔的**抖动**（ms），VoIP/视频重点关注 |
| `Lost/Total Datagrams` | 丢包数/总数（丢包率），UDP 无重传，直接反映链路丢包 |

UDP 测试通过 `-b` 指定**发送速率**，从低到高逐步提高，**丢包开始出现的速率**就是链路可承载的上限。UDP
没有拥塞控制，发送过快会冲垮链路，注意测试环境。

## 同时观察系统指标

测试时另开终端观察：

``` bash
sar -n DEV 1                  # 网卡吞吐与 PPS，见 sar 网络指标
mpstat -P ALL 1               # CPU 软中断 %soft 是否集中在某个核，见 mpstat 文章
ss -ti dst 10.0.0.5           # TCP 内部状态：cwnd rtt retrans
ethtool eth0 | grep -E 'Speed|Duplex'     # 链路协商速度与双工
ip -s link show eth0          # 错误与丢弃统计，见 ip 文章
```

若 `iperf3` 达不到标称速度，通常按下面排查：

| 现象                | 可能原因与处理                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| 千兆链路只有 100 Mbit/s | 协商成百兆：线缆（Cat5 以下）、接口或交换机端口问题，`ethtool` 查看                                                               |
| 单流低、多流 `-P` 接近线速  | 窗口/缓冲限制（BDP），调大 TCP 缓冲，或拥塞算法                                                                            |
| CPU 某核 100%       | 单核成为瓶颈（iperf3 单线程、软中断集中），多流分散、`-A` 绑核、RSS/中断亲和，见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md) |
| `Retr` 很多         | 丢包：线缆/交换机/拥塞/MTU，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)                                             |
| 两个方向速度不同          | 单向限速、非对称路由、双工不匹配、防火墙/QoS                                                                                |
| 虚拟机速度不稳           | 宿主机共享、虚拟交换机、`%steal`，使用 virtio 网卡                                                                       |
| 万兆跑不满             | PCIe 带宽、网卡队列、中断、MTU、offload（TSO/GRO）、大页，见 [lspci lsusb](0282_Tools_OS_lspci.md) 检查 PCIe 链路              |

## 与 MTU / Jumbo Frame

MTU 越大，每个包的头部开销占比越小、PPS 越低，对高速链路很重要（万兆常用 9000 的 Jumbo
Frame），但**路径上所有设备都必须支持**：

``` bash
ip link show eth0 | grep mtu
sudo ip link set eth0 mtu 9000                     # 见 ip 文章
ping -M do -s 8972 10.0.0.5                        # 验证 9000 MTU 路径是否畅通（8972 + 28 = 9000）
```

## 其他选项与替代

| 工具                   | 用途                                                         |
| -------------------- | ---------------------------------------------------------- |
| `iperf2`（`iperf`）    | 老版本，支持多客户端同时连一个服务端、双向 `-d`；与 iperf3 **不互通**                |
| `nuttcp` / `netperf` | 另一类吞吐/请求响应测试，netperf 可测 TCP\_RR（延迟）                        |
| `wrk` / `ab` / `hey` | HTTP 压测，测应用层                                               |
| `mtr` / `ping`       | 延迟与丢包，见 [ping traceroute mtr](0267_Tools_Networks_ping.md) |
| `speedtest-cli`      | 到公网测速节点                                                    |
| `iftop` / `nethogs`  | 观察实时流量按连接/进程                                               |

## 常见问题

1.  **`iperf3: error - unable to connect to
    server`**：服务端未启动、端口被防火墙拦、地址错误，见
    [端口](0133_Tools_OS_Port.md)。
2.  **服务端同一时间只能处理一个测试**：iperf3 服务端是单连接模式（"server busy"）；用不同端口多个实例，或用
    iperf2。
3.  **结果波动大**：加 `-O` 忽略慢启动，延长时间，固定 CPU 频率，避开业务高峰。
4.  **与应用实际表现不一致**：iperf 测的是网络层，应用还受磁盘、协议、加密、单线程等限制。
5.  **UDP 测试丢包严重**：发送速率超过链路能力，降低 `-b`；或接收端处理不过来（CPU、缓冲）。
6.  **测试流量被 QoS/运营商识别**：测试要在许可的环境下进行，大流量测试需通知网络管理员。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [网络性能工具](0106_Tools_Networks_PerformanceTools.md)
  - [sar 网络指标](0329_Tools_Networks_sar_Network.md)
  - [ss 详解](0328_Tools_Networks_ss_Detail.md)
  - [ping traceroute mtr](0267_Tools_Networks_ping.md)
