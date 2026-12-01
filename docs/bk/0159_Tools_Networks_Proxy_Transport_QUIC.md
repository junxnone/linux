-----

| Title     | Tools Networks Proxy Transport QUIC                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-26T10:16:33Z`                               |
| Updated @ | `2026-12-01T08:03:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/159) |

-----

# QUIC

QUIC（Quick UDP Internet Connections）是 Google 提出的、**基于 UDP
的多路并发传输协议**，后来被 IETF 标准化（RFC 9000），也是 HTTP/3
的传输基础。V2Ray 4.7 起支持把 QUIC 作为传输方式。QUIC 把传输层和 TLS 1.3
合在一起，**强制加密**，并且解决了 TCP 上的几个老问题。整体介绍见
Transport 总览。

## QUIC 的主要优势

1.  **更低的握手延迟**：连接建立只需 1-RTT，复用旧会话时可以 0-RTT（TCP + TLS 通常要 2-3 个 RTT）。
2.  **多路复用且没有队头阻塞**：一条连接里的多个流相互独立，一个流丢包不会阻塞其他流（HTTP/2 over TCP 做不到）。
3.  **连接迁移**：用 **Connection ID** 标识连接，客户端从 WiFi 切换到 4G 等导致 IP
    变化时，连接不会断开。

## 工作方式

下图对比 TCP + TLS 与 QUIC 的握手往返：

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C,S: TCP + TLS 1.3 (约 2 RTT)
    C->>S: TCP SYN
    S-->>C: SYN-ACK
    C->>S: ACK + TLS ClientHello
    S-->>C: ServerHello + 证书 ...
    Note over C,S: QUIC (1 RTT)
    C->>S: Initial 包 (含 TLS ClientHello)
    S-->>C: Initial + Handshake (含 ServerHello 与证书)
    C->>S: 完成握手 + 应用数据
```

图中：

  - 上半部分是 TCP + TLS 1.3：先 TCP 三次握手，再做 TLS，首个应用数据要等 2 个往返；
  - 下半部分是 QUIC：握手数据直接放在 UDP 数据包里，并且传输握手与 TLS 握手合并，1 个往返就能开始传输应用数据；
  - 关键结论：QUIC 把"建立连接"和"协商加密"合并，所以更快，并且是内置加密的。

## 配置

``` json
{
  "streamSettings": {
    "network": "quic",
    "quicSettings": {
      "security": "none",
      "key": "",
      "header": { "type": "none" }
    }
  }
}
```

字段含义：

| 字段            | 含义                                                                             |
| ------------- | ------------------------------------------------------------------------------ |
| `security`    | 对 QUIC 数据包的额外加密：`none`（默认）、`aes-128-gcm`、`chacha20-poly1305`；加密后数据包无法被识别为 QUIC |
| `key`         | 加密用的密钥，可以是任意字符串，`security` 不为 `none` 时有效                                       |
| `header.type` | 数据包头部伪装：`none`、`srtp`、`utp`、`wechat-video`、`dtls`、`wireguard`                  |

表中第一列是字段，第二列是含义。几点注意：

  - **对接的两端配置必须完全一致**，否则连接失败；
  - QUIC **强制要求 TLS**；传输配置里没有启用 TLS 时，V2Ray 会自己签发一个证书进行通信；
  - 默认使用 12 字节的 Connection ID，**30 秒没有数据**自动断开连接，可能影响长时间空闲的长连接；
  - 加密和伪装都不启用时，数据包就是原始的 QUIC 包，可以与其他 QUIC 工具对接，为避免被识别，建议至少开启其中一项。

## 优缺点

| 优点                            | 缺点                                                    |
| ----------------------------- | ----------------------------------------------------- |
| 握手快（1-RTT / 0-RTT），内置 TLS 1.3 | 基于 UDP，部分网络会对 UDP 限速或丢弃                               |
| 多路复用无队头阻塞，对丢包更友好              | 不能被 Nginx、CDN 等传统 HTTP 网关转发                           |
| 连接迁移，网络切换不断线                  | 用户态实现 QUIC 的 CPU 占用比 TCP 高，缺少内核/硬件卸载                  |
| 没有 TCP 的"TLS in TCP"问题        | 新版本的 V2Fly/Xray 对 QUIC 传输的维护和推荐程度各不相同，使用前请确认所用版本是否仍支持 |

表中左边是优点，右边是缺点。需要基于 QUIC 的高速代理时，也可以考虑 Hysteria、TUIC 等专门的协议（见相应文章）。

## 部署要点

QUIC 基于 **UDP**，部署时和 TCP 类传输有几处不同：

  - **防火墙要放行 UDP 端口**：只放行 TCP 的 443 不够，需要 `udp dport 443`（`ufw
    allow 443/udp`）；云厂商安全组同样要开 UDP；
  - **MTU 与分片**：QUIC 报文要避免 IP 分片，常见做法是把 UDP 载荷控制在约 1200 字节以内；链路 MTU
    较小（如隧道、PPPoE）时要留意；
  - **NAT 与保活**：UDP 没有连接状态，NAT 表项空闲一段时间就会过期；长时间无流量的会话要靠心跳保活；
  - **部分网络对 UDP 做 QoS 或限速**：同样的链路 UDP 常被限速甚至丢弃，表现为"TCP 很快、QUIC 很慢"。

<!-- end list -->

``` bash
sudo ss -ulnp | grep 443                         # 服务端 UDP 是否在监听
sudo tcpdump -i eth0 'udp port 443' -c 20        # 客户端的 UDP 包有没有到达
iperf3 -u -c server -b 50M                       # 测试链路的 UDP 丢包率和抖动
```

## 为什么能抗丢包

``` mermaid
flowchart LR
    subgraph T["TCP + HTTP/2"]
        t1["流 1"] --> tc["一条 TCP 连接<br/>一个丢包 → 所有流等待重传"]
        t2["流 2"] --> tc
    end
    subgraph Q["QUIC"]
        q1["流 1"] --> qc["一条 QUIC 连接 (UDP)<br/>丢包只影响所在的流"]
        q2["流 2"] --> qc
    end
```

图中：

  - 左边的 TCP 把所有流放在同一个有序字节流里，丢一个包整个连接要等重传，这就是**队头阻塞**；
  - 右边的 QUIC 在传输层就区分流，每个流独立重传和排序，**一个流丢包不会拖慢其他流**；
  - 另外 QUIC 把传输层和 TLS 1.3 握手合并，首次连接约 **1 个 RTT**，之前连过的服务器支持
    **0-RTT**；连接用 **Connection ID** 标识，换网络（WiFi ↔
    4G）时连接可以**迁移**而不中断。

## 与相近传输的对比

| 传输                                                                                                  | 基于   | 拥塞控制                | 特点                            |
| --------------------------------------------------------------------------------------------------- | ---- | ------------------- | ----------------------------- |
| QUIC（V2Ray 内置）                                                                                      | UDP  | 标准算法                | 内置加密，抗丢包，需要放行 UDP             |
| [mKCP](/0158_Tools_Networks_Proxy_Transport_mKCP)                                                   | UDP  | 激进重传（牺牲带宽换延迟）       | 弱网下延迟低，但流量开销大、特征明显            |
| [Hysteria](/0178_Tools_Networks_Proxy_Hysteria) / [TUIC](/0179_Tools_Networks_Proxy_TUIC)           | QUIC | 可自定义（如 Brutal 固定速率） | 为代理场景优化的 QUIC 实现，高丢包高延迟链路上吞吐好 |
| [TCP](/0154_Tools_Networks_Proxy_Transport_TCP) / [gRPC](/0157_Tools_Networks_Proxy_Transport_gRPC) | TCP  | 内核提供                | 兼容性最好，丢包时队头阻塞                 |

表中四列：传输、基于什么协议、拥塞控制、特点。

## 常见问题

| 现象        | 常见原因                             |
| --------- | -------------------------------- |
| 完全连不上     | UDP 端口没放行（防火墙、安全组）；运营商屏蔽 UDP 443 |
| 很慢 / 经常卡顿 | 链路对 UDP 限速；MTU 过大导致分片丢包          |
| 时好时坏      | NAT 超时、UDP QoS；尝试更换端口，或开启保活      |
| 延迟高但带宽低   | 受丢包影响导致重传多，检查 `iperf3 -u` 的丢包率   |

表中第一列是现象，第二列是常见原因。网络协议层面的 UDP 与 QUIC 原理见 [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap)
的传输层章节。

## Reference

  - [RFC 9000 - QUIC: A UDP-Based Multiplexed and Secure
    Transport](https://www.rfc-editor.org/rfc/rfc9000)
  - [RFC 9001 - Using TLS to Secure
    QUIC](https://www.rfc-editor.org/rfc/rfc9001)
  - [QUIC - V2Fly
    配置文档](https://github.com/v2fly/v2fly-github-io/blob/master/docs/config/transport/quic.md)
