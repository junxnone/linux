-----

| Title     | Linux Kernel TCPState                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:12Z`                               |
| Updated @ | `2026-12-07T03:54:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/751) |

-----

# TCP 状态机

TCP 是面向连接的协议，每个连接在内核中有一个**状态**。理解状态机能解释 `ss`/`netstat`
里的各种状态、`TIME_WAIT` 堆积、半连接队列、连接被重置等问题。

## 状态转换

``` mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: 服务端 listen
    CLOSED --> SYN_SENT: 客户端 connect 发 SYN
    LISTEN --> SYN_RCVD: 收到 SYN 回 SYN+ACK
    SYN_SENT --> ESTABLISHED: 收到 SYN+ACK 发 ACK
    SYN_RCVD --> ESTABLISHED: 收到 ACK
    ESTABLISHED --> FIN_WAIT_1: 主动关闭 发 FIN
    ESTABLISHED --> CLOSE_WAIT: 收到 FIN 回 ACK
    FIN_WAIT_1 --> FIN_WAIT_2: 收到 ACK
    FIN_WAIT_2 --> TIME_WAIT: 收到 FIN 回 ACK
    CLOSE_WAIT --> LAST_ACK: 应用 close 发 FIN
    LAST_ACK --> CLOSED: 收到 ACK
    TIME_WAIT --> CLOSED: 2MSL 超时
```

图中：左侧是建立（三次握手），右侧是关闭（四次挥手）；**主动关闭的一方**最终进入 `TIME_WAIT`，被动关闭方经
`CLOSE_WAIT` → `LAST_ACK`。

## 各状态含义

| 状态              | 含义                           | 常见问题                                         |
| --------------- | ---------------------------- | -------------------------------------------- |
| LISTEN          | 服务端监听                        | 队列满时 `ListenOverflows`                       |
| SYN\_SENT       | 已发 SYN 等待响应                  | 大量 → 目标不可达、被防火墙丢弃                            |
| SYN\_RECV       | 已收 SYN 发 SYN+ACK             | **SYN flood** 攻击现象                           |
| ESTABLISHED     | 数据传输                         |                                              |
| FIN\_WAIT\_1/2  | 主动关闭，等对端 ACK/FIN             | FIN\_WAIT\_2 久留：对端没关闭，`tcp_fin_timeout`      |
| **CLOSE\_WAIT** | 收到对端 FIN，**等本机应用 `close()`** | **大量 CLOSE\_WAIT = 应用没有关闭连接（程序 bug / 连接泄漏）** |
| LAST\_ACK       | 等最后的 ACK                     |                                              |
| **TIME\_WAIT**  | 主动关闭方等待 2×MSL（Linux 固定 60s）  | 短连接大量产生，占用端口                                 |
| CLOSING         | 双方同时关闭                       | 罕见                                           |

``` bash
ss -tan | awk 'NR>1 {c[$1]++} END{for(s in c) print s, c[s]}'
ss -tan state time-wait | wc -l
ss -tanp state close-wait               # 哪个进程泄漏连接
ss -o state established '( dport = :443 )'    # 显示计时器
cat /proc/net/tcp | head
```

## TIME\_WAIT 为什么存在

1.  保证**最后一个 ACK 丢失**时能重发（对端会重传 FIN）。
2.  避免**旧连接的延迟报文**污染使用相同四元组的新连接（等 2MSL 让旧包消失）。

处理大量 TIME\_WAIT：

``` bash
sysctl net.ipv4.tcp_tw_reuse=1               # 出站连接可重用 TIME_WAIT（需时间戳，仅客户端）
sysctl net.ipv4.ip_local_port_range="10240 65000"
# 不要使用 tcp_tw_recycle（已移除，NAT 下会出问题）
# 更好：长连接/连接池/HTTP keepalive
```

## 握手与队列

``` mermaid
flowchart LR
    A["客户端 SYN"] --> B["内核 半连接队列 SYN queue tcp_max_syn_backlog"]
    B --> C["SYN+ACK 等 ACK"]
    C --> D["全连接队列 accept queue 大小 min somaxconn backlog"]
    D --> E["应用 accept 取走"]
```

图中：握手未完成放**半连接队列**，完成后放**全连接队列**等待 `accept()`；全连接队列满则丢弃
ACK/RST（`ListenOverflows`），见 [TCP 调优与
BBR](0662_Linux_Perf_TCPBBR.md)；SYN flood 用 `tcp_syncookies=1`。

``` bash
ss -lnt                                       # Recv-Q 是全连接队列当前长度，Send-Q 是上限
nstat -az | grep -E 'ListenOverflows|ListenDrops|TCPReqQFullDrop|SyncookiesSent'
```

## 复位与异常

| 现象                         | 原因                                           |
| -------------------------- | -------------------------------------------- |
| 收到 RST                     | 端口无监听、连接已不存在、应用异常退出（SO\_LINGER=0）、防火墙/中间设备注入 |
| `Connection reset by peer` | 对端发了 RST                                     |
| `Connection timed out`     | SYN 重传耗尽 `tcp_syn_retries`（默认 6，约 127s）      |
| 半关闭                        | 一方 `shutdown(SHUT_WR)` 后仍可读                  |
| keepalive                  | 空闲探测死连接 `tcp_keepalive_time`（默认 7200s）       |

抓包验证见 [tcpdump](0273_Tools_Networks_tcpdump.md)；拥塞与重传见 [TCP
拥塞控制](0752_Linux_Kernel_TCPCongestion.md)。

## Reference

  - RFC 9293 (TCP)
  - 《TCP/IP Illustrated, Vol.1》
