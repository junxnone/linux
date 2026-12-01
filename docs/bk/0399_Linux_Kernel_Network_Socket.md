-----

| Title     | Linux Kernel Network Socket                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:44Z`                               |
| Updated @ | `2026-12-01T08:17:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/399) |

-----

# socket 与 TCP

**套接字（socket）**是应用程序使用网络的接口；**TCP** 是其上最常用的可靠、面向连接的传输协议。本文从**内核视角**看一次
TCP 通信：套接字对象怎么组织、连接如何建立与排队、数据如何收发和缓冲、拥塞控制怎样工作。用户态观测见
[ss](0266_Tools_Networks_ss.md)、[ss
详解](0328_Tools_Networks_ss_Detail.md)，包结构见
[sk\_buff](0398_Linux_Kernel_Network_SKB.md)。

## 套接字 API 与对象

``` c
int fd = socket(AF_INET, SOCK_STREAM, 0);       // 创建 TCP 套接字
bind(fd, &addr, sizeof addr);                    // 绑定地址端口（服务端）
listen(fd, backlog);                              // 转为监听
int c = accept(fd, NULL, NULL);                  // 取一个已建立的连接
connect(fd, &srv, sizeof srv);                   // 主动连接（客户端）
send(c, buf, n, 0); recv(c, buf, n, 0);          // 收发
close(c);
```

内核对象层次：

| 对象                            | 作用                                                                       |
| ----------------------------- | ------------------------------------------------------------------------ |
| `struct file`（fd 指向）          | VFS 层面，套接字也是文件，见 [VFS](0391_Linux_Kernel_VFS.md)                         |
| `struct socket`               | BSD 层：类型（STREAM/DGRAM）、状态、指向 `sock`、`ops`（`proto_ops`）                   |
| `struct sock`                 | **协议无关**的核心：接收/发送队列（`sk_receive_queue`、`sk_write_queue`）、缓冲区上限、等待队列、内存记账 |
| `struct tcp_sock`             | `sock` 的 TCP 扩展：序号、窗口、拥塞窗口 `snd_cwnd`、RTT 估计、重传队列、定时器                    |
| `struct inet_connection_sock` | 连接相关：accept 队列、定时器、拥塞控制操作 `icsk_ca_ops`                                  |

## 三次握手与两个队列

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端 内核
    participant A as 服务端应用
    C->>S: SYN
    Note over S: 创建请求套接字 放入半连接队列 SYN queue
    S-->>C: SYN+ACK
    C->>S: ACK
    Note over S: 握手完成 创建完整 sock 移入全连接队列 accept queue
    A->>S: accept()
    S-->>A: 返回已建立连接的 fd
```

图中：

  - **半连接队列（SYN queue）**：收到 SYN、已回 SYN+ACK 但未收到最后 ACK 的连接，大小受
    `net.ipv4.tcp_max_syn_backlog` 影响；SYN Flood 攻击就是填满它，**SYN
    cookies**（`tcp_syncookies=1`）在队列满时不保存状态，改用编码在序号里验证，见
    [系统加固](0290_Security_Hardening.md)。
  - **全连接队列（accept queue）**：三次握手完成、等待应用 `accept()` 的连接，长度 = `min(listen
    的 backlog, net.core.somaxconn)`。应用 `accept`
    太慢会**队列溢出**，新连接被丢弃（`ListenOverflows`/`ListenDrops`
    计数增加），客户端表现为连接超时或重置。
  - `ss -ltn` 中监听套接字的 `Recv-Q`（当前 accept 队列长度）接近 `Send-Q`（最大长度）即预警，见 [ss
    详解](0328_Tools_Networks_ss_Detail.md)。

## 连接状态机

``` mermaid
stateDiagram-v2
    [*] --> LISTEN: listen
    [*] --> SYN_SENT: connect
    SYN_SENT --> ESTABLISHED: 收到 SYN+ACK 发 ACK
    LISTEN --> SYN_RECV: 收到 SYN
    SYN_RECV --> ESTABLISHED: 收到 ACK
    ESTABLISHED --> FIN_WAIT_1: close 发 FIN
    ESTABLISHED --> CLOSE_WAIT: 收到 FIN
    FIN_WAIT_1 --> FIN_WAIT_2: 收到 ACK
    FIN_WAIT_2 --> TIME_WAIT: 收到 FIN 发 ACK
    CLOSE_WAIT --> LAST_ACK: close 发 FIN
    LAST_ACK --> [*]: 收到 ACK
    TIME_WAIT --> [*]: 2MSL 超时
```

图中：各状态含义与排查（`CLOSE_WAIT` 过多=应用没 close，`TIME_WAIT` 多=短连接）见
[ss](0266_Tools_Networks_ss.md)；`TIME_WAIT` 持续 60 秒（2×MSL）以保证最后 ACK
到达并避免旧包干扰新连接。

## 发送路径

``` mermaid
flowchart TD
    A["应用 send：数据 copy_from_user 进 skb 放入发送队列 sk_write_queue"] --> B["tcp_write_xmit：按拥塞窗口 cwnd 与对端接收窗口 rwnd 决定本次能发多少"]
    B --> C["构造 TCP 头 tcp_transmit_skb 克隆 skb 发送 原 skb 留在重传队列"]
    C --> D["ip_queue_xmit 添加 IP 头 路由 netfilter OUTPUT POSTROUTING"]
    D --> E["dev_queue_xmit：qdisc 排队 驱动 DMA 发送 网卡发出"]
    E --> F["收到 ACK：释放重传队列中已确认的 skb 更新 cwnd RTT 定时器"]
```

图中：

  - 发送受**两个窗口**限制：**接收窗口 rwnd**（对端通告，流量控制）与**拥塞窗口
    cwnd**（本端估计网络容量，拥塞控制）；实际在途数据量 ≤
    `min(cwnd, rwnd)`。
  - 已发送未确认的数据保留在**重传队列**，\*\*重传定时器（RTO）\*\*到期或收到 3 个重复 ACK（快速重传）时重发，见
    [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。
  - 发送缓冲区（`sk_sndbuf`，`net.ipv4.tcp_wmem`）满时，`send` 阻塞（或非阻塞返回 `EAGAIN`）。

## 接收路径

``` mermaid
flowchart TD
    A["网卡 NAPI 收包 skb 经 ip_rcv"] --> B["tcp_v4_rcv：按 四元组 找到 sock"]
    B --> C{"套接字被应用占用中?"}
    C -->|"是"| D["放入 backlog 队列 稍后处理"]
    C -->|"否"| E["tcp_rcv_established：校验序号 窗口 更新 ACK"]
    D --> E
    E --> F["按序数据放入 sk_receive_queue 乱序放入乱序队列 发送 ACK"]
    F --> G["应用 recv：copy_to_user 释放缓冲 增大接收窗口"]
```

图中：

  - 数据放入接收队列后唤醒等待的进程；`recv` 取走后空间释放，**接收窗口**随之增大并通过 ACK 告知对端（**应用读得慢 →
    窗口缩小 → 对端发送变慢**，即流量控制）。
  - 接收缓冲区自动调节（`tcp_moderate_rcvbuf`，`net.ipv4.tcp_rmem`
    的最小/默认/最大）：连接带宽延迟积大时自动增大缓冲，见
    [iperf](0330_Tools_Networks_iperf.md)。
  - 乱序到达的段先放乱序队列，补齐后一并上交。

## 拥塞控制

发送速率不能超过网络承受能力，否则造成拥塞丢包。TCP 通过 **cwnd** 与算法探测：

| 阶段    | 行为                                               |
| ----- | ------------------------------------------------ |
| 慢启动   | cwnd 从小（默认初始 10 个 MSS）开始，每收到 ACK 指数增长            |
| 拥塞避免  | 超过阈值 `ssthresh` 后线性增长                            |
| 检测到丢包 | cubic/reno：cwnd 乘性减小；快速重传/快速恢复；RTO 超时则回到最低       |
| BBR   | 不以丢包为信号，而是估计**瓶颈带宽与最小 RTT**，按模型控速（长距离/有随机丢包链路更优） |

``` bash
sysctl net.ipv4.tcp_congestion_control net.ipv4.tcp_available_congestion_control
ss -ti dst 1.2.3.4 | head                    # cwnd ssthresh rtt retrans
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr net.core.default_qdisc=fq
```

拥塞算法可插拔（`struct tcp_congestion_ops`，内核模块 `tcp_bbr`、`tcp_cubic`），可按套接字用
`setsockopt(TCP_CONGESTION)` 选择。

## 常用套接字选项与参数

| 选项/参数                                                       | 作用                                     |
| ----------------------------------------------------------- | -------------------------------------- |
| `SO_REUSEADDR` / `SO_REUSEPORT`                             | 允许重用 TIME\_WAIT 地址 / 多进程监听同一端口（内核负载均衡） |
| `TCP_NODELAY`                                               | 禁用 Nagle 算法（小包立即发送，降低延迟）               |
| `TCP_CORK` / `MSG_MORE`                                     | 攒包合并发送                                 |
| `SO_KEEPALIVE`、`TCP_KEEPIDLE/INTVL/CNT`                     | 保活探测，检测死连接                             |
| `SO_RCVBUF`/`SO_SNDBUF`                                     | 缓冲区（设置后禁用自动调节）                         |
| `TCP_FASTOPEN`                                              | 在 SYN 中携带数据，省一个 RTT                    |
| `SO_LINGER`                                                 | close 时的等待/RST 行为                      |
| `net.ipv4.tcp_tw_reuse`                                     | 客户端重用 TIME\_WAIT                       |
| `net.ipv4.tcp_fin_timeout`、`tcp_retries2`、`tcp_syn_retries` | 各类超时与重试                                |
| `net.ipv4.ip_local_port_range`                              | 临时端口范围（大量出站连接时需要）                      |

参数见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。

## 观察与追踪

``` bash
ss -tin state established | head
nstat -az | grep -E 'TcpRetransSegs|ListenOverflows|TCPTimeouts|TCPLostRetransmit'     # 见 sar 网络指标
cat /proc/net/tcp | head -3                  # 原始连接表（十六进制地址、状态、队列）
sudo tcpdump -ni eth0 'tcp port 8080'        # 见 tcpdump
sudo tcplife-bpfcc; sudo tcpretrans-bpfcc    # 见 BCC 工具集
sudo bpftrace -e 'tracepoint:tcp:tcp_retransmit_skb { @[args->saddr, args->daddr] = count(); }'    # 见 eBPF 与 bpftrace
sudo bpftrace -e 'tracepoint:sock:inet_sock_set_state { printf("%s %d→%d\n", comm, args->oldstate, args->newstate); }'
```

## 常见问题

1.  **连接超时但服务在跑**：accept 队列满（`ListenDrops`）、防火墙、半连接队列满（SYN flood）。
2.  **大量 `CLOSE_WAIT`**：应用收到对端 FIN 后没 `close`，代码 bug。
3.  **大量 `TIME_WAIT`**：短连接；用连接池/keep-alive，`tcp_tw_reuse`；不要盲目调内核。
4.  **吞吐上不去**：窗口/RTT 受限（BDP）、丢包、拥塞算法，见
    [iperf](0330_Tools_Networks_iperf.md)、[ss
    详解](0328_Tools_Networks_ss_Detail.md)。
5.  **延迟高但带宽低**：Nagle + 延迟 ACK 交互，设 `TCP_NODELAY`；缓冲区膨胀（bufferbloat）用
    `fq_codel`。
6.  **端口耗尽**（`Cannot assign requested address`）：本地临时端口不足，扩大范围、复用连接。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [sk\_buff](0398_Linux_Kernel_Network_SKB.md)
  - [ss](0266_Tools_Networks_ss.md)、[ss
    详解](0328_Tools_Networks_ss_Detail.md)
  - [netfilter 与 iptables](0400_Linux_Kernel_Network_netfilter.md)
  - [epoll](0401_Linux_Kernel_Network_epoll.md)
