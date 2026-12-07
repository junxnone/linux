-----

| Title     | Linux Kernel TCPCongestion                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:19Z`                               |
| Updated @ | `2026-12-07T03:54:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/752) |

-----

# TCP 拥塞控制

拥塞控制决定发送方**应该发多快**：既要填满链路，又不能压垮网络。核心是**拥塞窗口 cwnd**与**慢启动阈值
ssthresh**。Linux 通过**可插拔算法**（Reno、CUBIC、BBR 等）实现。调优见 [TCP 调优与
BBR](0662_Linux_Perf_TCPBBR.md)。

## 发送窗口

$$W = \\min(cwnd, rwnd)$$

其中：

  - $cwnd$ 为拥塞窗口，由发送方根据网络状况估计；
  - $rwnd$ 为接收方通告窗口（流量控制）；
  - $W$ 为实际允许的在途未确认数据量。

## 经典阶段

``` mermaid
flowchart LR
    A["慢启动 cwnd 每 RTT 翻倍 指数增长"] -->|cwnd 达 ssthresh| B["拥塞避免 每 RTT 增加 1 MSS 线性"]
    B -->|3 个重复 ACK 快速重传| C["快速恢复 ssthresh 与 cwnd 减半"]
    B -->|超时 RTO| D["cwnd 重置 为 1 回到慢启动"]
    C --> B
    D --> A
```

图中：慢启动快速探测带宽，之后线性增长，丢包时**乘性减**（AIMD）；超时是最严重的信号，窗口重置为初始值。

## 算法对比

| 算法               | 拥塞信号               | 增长方式                        | 特点                                                   |
| ---------------- | ------------------ | --------------------------- | ---------------------------------------------------- |
| **Reno/NewReno** | 丢包                 | 线性增、减半                      | 经典，简单                                                |
| **CUBIC**（默认）    | 丢包                 | 三次函数，**与 RTT 无关**，上次丢包点附近平缓 | 长肥管道友好                                               |
| **BBR**          | **带宽 + 最小 RTT 测量** | 估计 BDP，按 pacing 速率发送        | 丢包不敏感、低延迟，见 [TCP 调优与 BBR](0662_Linux_Perf_TCPBBR.md) |
| Vegas            | RTT 增大             | 基于延迟                        | 与基于丢包的算法竞争吃亏                                         |
| DCTCP            | **ECN 标记比例**       | 按比例减窗                       | 数据中心，需要交换机 ECN                                       |
| Westwood         | 带宽估计               |                             | 无线                                                   |

``` bash
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_allowed_congestion_control
sudo modprobe tcp_bbr tcp_dctcp
ss -ti dst 10.0.0.5          # cwnd:10 ssthresh:7 rtt:0.5/0.2 retrans:0/3 bbr:(bw:..., mrtt:...)
# 为单个连接/目标指定算法
ip route change default via 10.0.0.1 congctl dctcp
```

`ss -ti` 字段：`cwnd`（拥塞窗口，单位
MSS）、`rtt`（平滑值/方差）、`pacing_rate`、`delivery_rate`、`retrans`、`bytes_retrans`。

## 关键机制

| 机制             | 说明                                                                               |
| -------------- | -------------------------------------------------------------------------------- |
| **初始窗口 IW10**  | 起始 cwnd = 10 MSS，加速短连接                                                           |
| 快速重传           | 3 个重复 ACK 即重发，不等超时                                                               |
| **SACK**       | 选择性确认，精确重传丢失段                                                                    |
| **RACK/TLP**   | 基于时间的丢包检测与尾丢失探测，减少 RTO                                                           |
| **ECN**        | 路由器标记拥塞而非丢包：`net.ipv4.tcp_ecn=1`                                                 |
| **pacing**（fq） | 按速率均匀发包，避免突发，BBR 必需，`tc qdisc ... fq`，见 [qdisc 队列规则](0754_Linux_Kernel_Qdisc.md) |
| 慢启动重启          | 空闲后重新慢启动，`tcp_slow_start_after_idle=0` 关闭                                        |
| 接收窗口自动调节       | `tcp_moderate_rcvbuf`                                                            |

## 内核插件接口

``` c
static struct tcp_congestion_ops my_cc = {
    .name       = "mycc",
    .owner      = THIS_MODULE,
    .ssthresh   = my_ssthresh,       // 丢包时返回新阈值
    .cong_avoid = my_cong_avoid,     // 收到 ACK 时调整 cwnd
    .undo_cwnd  = my_undo_cwnd,
    .cong_control = my_cong_control, // BBR 用这个直接控制速率与窗口
};
tcp_register_congestion_control(&my_cc);
```

也可用 **eBPF（struct\_ops）** 在线实现拥塞算法（`bpf_tcp_ca`）。源码
`net/ipv4/tcp_cong.c`、`tcp_cubic.c`、`tcp_bbr.c`、`tcp_input.c`。

## 排查

``` bash
nstat -az | grep -E 'TcpRetransSegs|TCPLossProbes|TCPFastRetrans|TCPTimeouts|TCPSlowStartRetrans'
ss -ti | grep -E 'retrans|cwnd'
sudo tcpdump -ni eth0 -w a.pcap host X                  # 用 Wireshark 的 tcptrace/Stevens 图看 cwnd
tc -s qdisc show dev eth0                               # 队列丢包 / 排队
```

| 现象      | 方向                                   |
| ------- | ------------------------------------ |
| 吞吐很低    | cwnd 小：丢包多/RTT 大/缓冲区不足；BDP 计算        |
| 周期性锯齿   | 典型 CUBIC/Reno，bufferbloat 时 RTT 同步上升 |
| 公平性问题   | 不同算法共享瓶颈（BBR vs CUBIC）               |
| 数据中心尾延迟 | DCTCP + ECN + 浅缓冲                    |

## Reference

  - RFC 5681 (TCP Congestion Control)、RFC 8312 (CUBIC)
  - [BBR](https://github.com/google/bbr)
