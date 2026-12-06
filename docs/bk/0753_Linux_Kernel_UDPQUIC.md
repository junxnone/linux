-----

| Title     | Linux Kernel UDPQUIC                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:36Z`                               |
| Updated @ | `2026-12-06T03:54:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/753) |

-----

# UDP 与 QUIC

**UDP** 是无连接、不可靠、保留消息边界的传输协议，开销最小。**QUIC** 在 UDP
之上用**用户态**实现了可靠传输、拥塞控制、**TLS 1.3
加密**、**多路复用**、连接迁移，是 **HTTP/3** 的基础。

## UDP

| 项目    | UDP                        | TCP     |
| ----- | -------------------------- | ------- |
| 连接    | 无                          | 三次握手    |
| 可靠/有序 | 否                          | 是       |
| 消息边界  | **保留**（一个 `sendto` 一个数据报）  | 字节流     |
| 头部    | 8 字节                       | ≥ 20 字节 |
| 拥塞/流控 | 无（应用负责）                    | 有       |
| 用途    | DNS、DHCP、NTP、实时音视频、游戏、QUIC | 通用      |

``` bash
ss -uanp                                    # UDP socket
cat /proc/net/udp
nstat -az | grep -E 'UdpInDatagrams|UdpInErrors|UdpRcvbufErrors|UdpSndbufErrors|UdpNoPorts'
sudo sysctl -w net.core.rmem_max=26214400 net.core.rmem_default=26214400   # UDP 接收缓冲，防丢包
sudo sysctl net.ipv4.udp_mem net.ipv4.udp_rmem_min
```

`UdpRcvbufErrors` 增长表示**接收缓冲溢出丢包**：增大缓冲、应用读取要及时，或用 `SO_REUSEPORT` 多进程分担。

### 内核路径要点

  - 发送：`udp_sendmsg` → 分片（超 MTU 时 IP 分片，建议应用控制包大小 ≤ 1200–1472）→ 路由 →
    qdisc。
  - 接收：`udp_rcv` → 按 `(目的地址, 端口)` 哈希找 socket → 放入 socket 接收队列（超缓冲则丢）。
  - **GSO/GRO for UDP**（UDP\_SEGMENT、`UDP_GRO`）：批量发送/接收，大幅提高 QUIC/DNS
    吞吐，见 [TSO GSO GRO 卸载](0664_Linux_Perf_Offload.md)。
  - `sendmmsg`/`recvmmsg` 一次多包；`SO_REUSEPORT` 多 socket 分流。

## QUIC 特点

``` mermaid
flowchart TD
    A["HTTP 3"] --> B["QUIC 流多路复用 无队头阻塞 每流独立"]
    B --> C["QUIC 传输 可靠 拥塞控制 丢包恢复 在用户态"]
    C --> D["TLS 1.3 内置 加密 0-RTT 1-RTT 握手"]
    D --> E["UDP 数据报"]
```

图中：QUIC 把**传输与加密握手合并**（1 个 RTT 完成，恢复连接可
0-RTT），每个流独立，**一个流丢包不阻塞其他流**；全部在用户态实现，便于快速迭代。

| 特性               | 说明                                                                      |
| ---------------- | ----------------------------------------------------------------------- |
| 1-RTT / 0-RTT 握手 | TCP+TLS 需 2–3 RTT                                                       |
| 流多路复用无队头阻塞       | 解决 HTTP/2 over TCP 的队头阻塞                                                |
| **连接 ID**        | 连接迁移：IP/端口变化（Wi-Fi 切 4G）不断连                                             |
| 加密头部             | 中间设备难以干预                                                                |
| 用户态实现            | quiche、msquic、ngtcp2、quic-go、lsquic；内核 QUIC 实现在推进（5.x 出现 `net/quic` 提案） |
| 拥塞控制             | 默认 Cubic/BBR，与 [TCP 拥塞控制](0752_Linux_Kernel_TCPCongestion.md) 同理        |

## 在 Linux 上部署与排查

``` bash
# Nginx 1.25+ 启用 HTTP/3
#   listen 443 quic reuseport; listen 443 ssl; add_header Alt-Svc 'h3=":443"; ma=86400';
curl --http3 -I https://example.com
sudo ss -uanp | grep :443
sudo tcpdump -ni eth0 udp port 443 -w quic.pcap          # Wireshark 解密需 SSLKEYLOGFILE，见 [Wireshark](0274_Tools_Networks_Wireshark.md)
```

| 问题                  | 处理                                                                                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| QUIC 被防火墙/运营商限速或丢弃  | 放行 UDP 443；客户端自动回退 HTTP/2                                                                                                          |
| 高吞吐 CPU 高           | 启用 GSO/GRO、`SO_REUSEPORT`、绑核、增大 socket 缓冲，见 [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md)                                      |
| MTU/分片              | QUIC 初始包 ≥ 1200 字节；避免 IP 分片；路径 MTU 发现                                                                                              |
| conntrack 压力（UDP 流） | 超时短，见 [conntrack 排查](0666_Linux_Perf_Conntrack.md)                                                                                 |
| 代理协议                | QUIC 常被代理（Hysteria、TUIC）使用，见 [QUIC](0159_Tools_Networks_Proxy_Transport_QUIC.md)、[Hysteria](0178_Tools_Networks_Proxy_Hysteria.md) |

## 何时用 UDP

实时性优先、可容忍丢包（音视频、游戏）、请求-响应小报文（DNS）、需要自定义可靠性/拥塞控制（QUIC、KCP，见
[mKCP](0158_Tools_Networks_Proxy_Transport_mKCP.md)）。

## Reference

  - RFC 768 (UDP)、RFC 9000 (QUIC)、RFC 9114 (HTTP/3)
