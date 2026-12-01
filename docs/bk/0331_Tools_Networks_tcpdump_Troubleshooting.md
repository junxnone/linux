-----

| Title     | Tools Networks tcpdump Troubleshooting               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:44Z`                               |
| Updated @ | `2026-12-01T08:17:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/331) |

-----

# tcpdump 排错

[tcpdump](0273_Tools_Networks_tcpdump.md)
的基础用法是"抓包看包"。本文聚焦**用抓包解决典型网络故障**：连接不上、连接被重置、握手慢、请求超时、DNS
异常、MTU 黑洞、NAT/防火墙问题。核心方法是：**在正确的位置、用精确的过滤条件抓包，然后看包的"有没有、谁先发、对方怎么回"。**

## 抓包的基本思路

``` mermaid
flowchart TD
    A["故障现象"] --> B["在客户端抓包：请求发出去了吗"]
    B --> C{"看到出站包吗"}
    C -->|否| D["本机问题：应用未发送 路由 本地防火墙 DNS 解析失败"]
    C -->|是| E["在服务端抓包：请求到达了吗"]
    E --> F{"服务端看到入站包吗"}
    F -->|否| G["网络路径中丢弃：防火墙 路由 NAT 安全组 ACL"]
    F -->|是| H["服务端有回应吗"]
    H --> I{"有回应"}
    I -->|否| J["服务端问题：服务未监听 被本机防火墙拒绝 应用卡住"]
    I -->|是| K["回包在路上丢失 或 客户端未收到：回程路由 非对称 NAT"]
```

图中：

  - 排错依据是**包的存在与否**：两端抓包对比，就能把问题定位到"本机、路径、对端、回程"四个区域之一。
  - 在同一时刻两端同时抓包，用**相同的过滤条件**，比较"发出的"与"收到的"。
  - 关键结论：抓包回答的是"事实"而不是猜测，在争议时是最有说服力的证据。

## 场景 1：连接不上（timeout / refused）

``` bash
# 客户端：抓三次握手
sudo tcpdump -ni eth0 'host 10.0.0.5 and tcp port 8080'
# 然后另开终端：curl -v http://10.0.0.5:8080 或 nc -zv 10.0.0.5 8080
```

| 抓到的内容                       | 含义                                           | 方向                                                                                                       |
| --------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 只有客户端 `[S]` SYN，反复重传，没有回应   | **超时**：SYN 被丢弃                               | 路径防火墙/安全组静默丢弃，目标主机宕机或路由不通，见 [防火墙](0271_Tools_Networks_Firewall.md)、[路由与 NAT](0272_Tools_Networks_NAT.md) |
| `[S]` 后立刻收到 `[R.]`（RST+ACK） | **拒绝**：目标端口没有服务监听，或防火墙用 REJECT               | 服务没启动/端口错误，见 [ss](0266_Tools_Networks_ss.md)、[端口](0133_Tools_OS_Port.md)                                 |
| `[S]` → `[S.]` → `[.]` 完整握手 | 连接成功                                         | 问题在应用层                                                                                                   |
| 收到 ICMP `unreachable`       | 路径上路由器/主机报告不可达（`host/port/admin prohibited`） | 看 ICMP 类型                                                                                                |

``` bash
sudo tcpdump -ni eth0 'icmp or (tcp[tcpflags] & (tcp-rst|tcp-syn) != 0)'
```

## 场景 2：连接建立后被重置（RST）

``` bash
sudo tcpdump -ni eth0 'tcp[tcpflags] & tcp-rst != 0'
sudo tcpdump -ni eth0 -tttt 'host 10.0.0.5 and tcp port 443'          # 观察 RST 前后的包
```

分析谁发的 RST、在什么时刻：

| RST 出现的时机 | 常见原因                                          |
| --------- | --------------------------------------------- |
| 握手后立刻     | 服务端应用关闭/不接受；中间设备（IPS/防火墙）识别后重置                |
| 发送请求之后    | 服务端异常关闭、协议不符、TLS 版本/证书问题                      |
| 长时间空闲之后   | 中间设备（NAT、防火墙）会话超时被清理，之后的包被拒 → 需要保活（keepalive） |
| 大量请求后     | 服务端连接队列满、限流                                   |

**判断是谁发的**：看 RST 包的 **TTL/IP ID 或源 MAC**：若 RST 的 TTL
与真实服务端的正常包不同，则是中间设备伪造。

## 场景 3：连接慢（握手慢 / 响应慢）

``` bash
sudo tcpdump -ni eth0 -ttt 'host 10.0.0.5 and tcp port 443'      # -ttt：相邻包的时间差
sudo tcpdump -ni eth0 -tt  -w slow.pcap 'host 10.0.0.5'          # 保存，之后用 Wireshark 分析
```

| 观察                    | 解读                                          |
| --------------------- | ------------------------------------------- |
| `SYN` → `SYN+ACK` 间隔大 | 网络 RTT 大，或服务端 accept 队列满、负载高                |
| `SYN+ACK` 到 `ACK` 间隔大 | 客户端慢（CPU、虚拟机）                               |
| 请求发出到**第一个响应字节**间隔大   | **服务端处理慢**（应用/数据库），不是网络问题                   |
| 反复出现相同序号的包            | **TCP 重传**：丢包，间隔往往 200 ms、400 ms… 指数增长（RTO） |
| 收到大量重复 ACK（dup ACK）   | 丢包后的快速重传信号                                  |
| 窗口 `win 0`            | **零窗口**：接收方缓冲区满，处理不过来                       |

用 `-ttt`
观察"请求—响应"的间隔，快速区分是**网络慢还是服务慢**：把"发出请求的时间"到"收到第一个数据的时间"作为服务端响应时间。

## 场景 4：DNS 问题

``` bash
sudo tcpdump -ni any -vvv 'udp port 53'
```

| 观察                             | 解读                                                                   |
| ------------------------------ | -------------------------------------------------------------------- |
| 只有查询没有应答                       | DNS 服务器不可达或丢包，见 [DNS 配置与 dig](0269_Tools_Networks_DNS.md)            |
| 应答中 `NXDomain` / `ServFail`    | 域名不存在 / 服务器出错                                                        |
| 先查 AAAA 再查 A，或多个 nameserver 超时 | 解析慢来自第一个服务器超时，调整 [hosts 与 resolv.conf](0270_Tools_Networks_hosts.md) |
| 大响应（\> 512 字节）被截断（TC 位）并转 TCP  | EDNS 或 MTU/分片问题                                                      |

## 场景 5：MTU / 分片黑洞

现象：**小请求正常，大请求（上传、HTTPS 握手大证书）卡住**。

``` bash
sudo tcpdump -ni eth0 'icmp[icmptype] == icmp-unreach and icmp[icmpcode] == 4'    # "需要分片但设置了 DF"
sudo tcpdump -ni eth0 'ip[6] & 0x20 != 0 or ip[6:2] & 0x1fff != 0'                # 分片包
ping -M do -s 1472 host                                                             # 探测 PMTU，见 ping 文章
```

若抓到 `ICMP fragmentation needed` 说明路径 MTU 更小；若**没有**收到该
ICMP（被防火墙过滤），就形成"PMTU 黑洞"：大包被丢而发送方不知道。解决：开启 MSS
clamping（`iptables ... TCPMSS --clamp-mss-to-pmtu`），或调小 MTU，见 [路由与
NAT](0272_Tools_Networks_NAT.md)。

## 场景 6：NAT / 防火墙是否生效

``` bash
# 在内外两侧同时抓，比较地址是否被转换
sudo tcpdump -ni eth1 host 192.168.10.11 &        # 内网侧：源是内网地址
sudo tcpdump -ni eth0 host 1.2.3.4 &              # 外网侧：源应已变为网关的公网地址
```

  - 外网侧看到的源地址仍是内网地址 → NAT 规则没生效或未命中。
  - 有出站没回包 → 回程路由、非对称路由、NAT 会话表问题，见 `conntrack -L`。
  - 在不同网卡/不同位置抓包，还能分辨**防火墙拦截发生在哪一跳**（规则在 `INPUT`、`FORWARD` 还是外部设备）。

## 场景 7：谁在大量占用带宽

``` bash
sudo tcpdump -ni eth0 -c 10000 -w sample.pcap
tcpdump -nr sample.pcap | awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | sort -nr | head     # 源 IP 排行
tshark -r sample.pcap -q -z conv,ip                                                             # 会话统计，见 Wireshark 文章
```

统计组合见 [uniq 与
wc](0229_Tools_Text_uniq.md)、[awk](0052_Tools_Text_awk.md)、[Wireshark](0274_Tools_Networks_Wireshark.md)。

## 抓包技巧

``` bash
sudo tcpdump -ni any -s 128 -w cap.pcap 'port 5432'        # -s 128 只抓前 128 字节（头部足够排错，减少数据量与隐私风险）
sudo timeout 60 tcpdump -ni eth0 -w cap.pcap 'host 1.2.3.4'   # 限时抓包，见 timeout
sudo tcpdump -ni eth0 -w cap-%F-%H%M.pcap -G 300 -z gzip 'port 443'    # 每 5 分钟切一个文件并压缩
sudo tcpdump -ni eth0 'host 10.0.0.5' -l | tee live.log    # -l 行缓冲，便于边看边存，见 tee 文章
sudo tcpdump -ni eth0 -e 'host 10.0.0.5'                   # -e 显示 MAC，判断是不是经过预期的网关
sudo tcpdump -ni eth0 -Q in 'tcp port 80'                  # 只看入方向（-Q in/out）
```

  - **先写清楚要验证的假设，再决定抓什么**，用最精确的过滤条件，避免海量数据。
  - **同时记录时间**（`-tttt`），并用 `ntp` 保证两端时钟同步，便于对照，见 [NTP 与
    chrony](0280_Tools_OS_chrony.md)。
  - 抓到的包可能含敏感信息，使用后妥善删除。

## 常见问题

1.  **看不到入站包**：确认接口（`-i any`）、过滤是否过严、是否在 NAT 转换之后、网卡 offload 导致包显示异常。
2.  **看到校验和错误（`bad cksum`）**：网卡校验和卸载，抓到的是未计算校验和的出站包，不是真错误。
3.  **数据包比 MTU 大（如 64 KB）**：GRO/TSO 合并，抓包点在网卡之上；`ethtool -K eth0 gro off
    tso off` 可临时关闭观察。
4.  **抓不到加密内容**：只能看到握手与大小，不能看明文，见
    [Wireshark](0274_Tools_Networks_Wireshark.md)。
5.  **在容器里抓**：进入容器网络命名空间 `nsenter -t <pid> -n tcpdump -ni eth0`，见
    [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)。
6.  **抓包导致丢包**：缩小过滤、`-B` 增大缓冲、写到 tmpfs。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [tcpdump](0273_Tools_Networks_tcpdump.md)
  - [Wireshark](0274_Tools_Networks_Wireshark.md)
  - [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)
  - [ss 详解](0328_Tools_Networks_ss_Detail.md)
