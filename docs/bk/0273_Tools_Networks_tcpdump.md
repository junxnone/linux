-----

| Title     | Tools Networks tcpdump                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:46:49Z`                               |
| Updated @ | `2026-12-01T12:17:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/273) |

-----

# tcpdump

tcpdump
是命令行抓包工具：监听网卡上经过的数据包，按条件过滤并显示或保存。排查"请求发出去了吗""对方回应了吗""被谁重置了"这类问题，抓包是**最终的事实依据**。需要图形化分析时再用
[Wireshark](0274_Tools_Networks_Wireshark.md)。

## 基本用法

``` bash
sudo tcpdump -i eth0                    # 在 eth0 上抓包
sudo tcpdump -i any                     # 所有网卡
sudo tcpdump -ni eth0                   # -n 不解析主机名/端口名（更快、更清晰）
sudo tcpdump -nn -i eth0                # 连端口名也不解析
sudo tcpdump -c 100 -i eth0             # 抓 100 个包后退出
sudo tcpdump -i eth0 -w cap.pcap        # 保存到文件（供 Wireshark 分析）
sudo tcpdump -r cap.pcap                # 读取文件
sudo tcpdump -A -i eth0 port 80         # 以 ASCII 显示内容
sudo tcpdump -XX -i eth0                # 同时显示十六进制与 ASCII
sudo tcpdump -s 0 -i eth0               # 抓完整包（snaplen 为 0 表示不截断，现代版本默认已是 262144）
```

需要 root 或 `CAP_NET_RAW`。网卡名用 `ip -br link` 查看，见
[ip](0190_Tools_Networks_ip.md)。

## 过滤表达式（BPF）

过滤在**内核**中执行，只拷贝匹配的包到用户态，开销小，应尽量写精确的过滤条件。

| 类别     | 示例                                  | 含义          |
| ------ | ----------------------------------- | ----------- |
| 主机     | `host 1.2.3.4`                      | 源或目的是该 IP   |
|        | `src host 1.2.3.4` / `dst host ...` | 仅源 / 仅目的    |
| 网段     | `net 192.168.1.0/24`                | 属于该网段       |
| 端口     | `port 443`                          | 源或目的端口 443  |
|        | `portrange 8000-9000`               | 端口范围        |
|        | `dst port 22`                       | 目的端口 22     |
| 协议     | `tcp`、`udp`、`icmp`、`arp`、`ip6`      | 协议类型        |
| TCP 标志 | `tcp[tcpflags] & tcp-syn != 0`      | 含 SYN 标志    |
| 包大小    | `greater 1000` / `less 100`         | 长度大于 / 小于   |
| 组合     | `and`、`or`、`not`，括号                 | 逻辑组合，括号需加引号 |

``` bash
sudo tcpdump -ni eth0 'host 10.0.0.5 and port 443'
sudo tcpdump -ni eth0 'tcp port 80 and (src net 192.168.1.0/24 or dst host 8.8.8.8)'
sudo tcpdump -ni any 'icmp'                                     # 观察 ping
sudo tcpdump -ni eth0 'udp port 53'                             # 观察 DNS 查询，见 DNS 文章
sudo tcpdump -ni eth0 'tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0'    # 只看连接建立/关闭/重置
sudo tcpdump -ni eth0 not port 22                               # 排除自己的 ssh 流量，避免刷屏
```

含括号和特殊字符的表达式必须用引号包起来，见 [通配符与引号](0210_Tools_Shell_Glob.md)。

## 读懂输出

``` text
12:00:00.123456 IP 192.168.1.10.51234 > 93.184.216.34.443: Flags [S], seq 100, win 64240, length 0
12:00:00.135000 IP 93.184.216.34.443 > 192.168.1.10.51234: Flags [S.], seq 500, ack 101, win 65535, length 0
12:00:00.135100 IP 192.168.1.10.51234 > 93.184.216.34.443: Flags [.], ack 501, length 0
```

| 部分                   | 含义                                                              |
| -------------------- | --------------------------------------------------------------- |
| 时间戳                  | 抓到包的时间，微秒级                                                      |
| `IP A.port > B.port` | 源 \> 目的，地址.端口                                                   |
| `Flags [S]`          | TCP 标志：`S` SYN、`.` ACK、`P` PSH、`F` FIN、`R` RST，`[S.]` 即 SYN+ACK |
| `seq` / `ack`        | 序号 / 确认号                                                        |
| `win`                | 接收窗口                                                            |
| `length`             | 负载长度                                                            |

上面三行就是 **TCP 三次握手**：客户端 SYN → 服务端 SYN+ACK → 客户端 ACK。

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: SYN [S]
    S-->>C: SYN+ACK [S.]
    C->>S: ACK [.]
    Note over C,S: 连接建立，开始传输数据 [P.]
    C->>S: FIN [F.]
    S-->>C: FIN+ACK [F.]
    C->>S: ACK [.]
```

图中：

  - 握手阶段的 `[S]` `[S.]` `[.]` 对应上面的输出；结束阶段是四次挥手（有时合并为三次）。
  - `[R]` 或 `[R.]` 表示连接被重置，是排查"连接被拒绝/被对端强行关闭"的关键线索。
  - 关键结论：只有 SYN 出去而没有 SYN+ACK 回来，说明包被丢或对方不可达（防火墙、路由、服务未启动）；收到 `[R.]`
    说明端口没有服务在监听或被明确拒绝。

## 典型排查

``` bash
# 1. 服务没有收到请求？
sudo tcpdump -ni eth0 'dst port 8080'
# 2. 请求发出去，有没有回应？
sudo tcpdump -ni eth0 'host 10.0.0.5 and tcp port 3306'
# 3. 谁在不停重置连接？
sudo tcpdump -ni eth0 'tcp[tcpflags] & tcp-rst != 0'
# 4. DNS 是不是慢？
sudo tcpdump -ni any -tttt 'udp port 53'
# 5. 抓到内网/外网两侧对比 NAT 转换，见路由与 NAT
sudo tcpdump -ni eth1 host 192.168.10.11 &
sudo tcpdump -ni eth0 host 1.1.1.1
```

## 保存与长时间抓包

``` bash
sudo tcpdump -ni eth0 -w /tmp/cap-%H%M.pcap -G 3600 -C 100 -W 24 'port 443'
# 每小时一个文件（-G 3600），单文件最大 100MB（-C 100），最多保留 24 个（-W 24），环形覆盖
sudo tcpdump -ni eth0 -w - 'port 80' | ssh host 'wireshark -k -i -'     # 远程抓包本地分析
```

大流量下避免写入系统盘并注意磁盘空间，监控见 [du df](0226_Tools_File_DiskUsage.md)。

## 注意事项

| 问题     | 说明                                                                       |
| ------ | ------------------------------------------------------------------------ |
| 权限与隐私  | 抓到的包可能含密码、Cookie 等敏感信息，保存的 pcap 文件需妥善管理                                  |
| 加密流量   | HTTPS 只能看到握手信息，看不到内容；解密需要密钥日志（SSLKEYLOGFILE）配合 Wireshark                 |
| 性能影响   | 高流量时可能丢包（输出 `packets dropped by kernel`），缩小过滤范围、加 `-B` 增大缓冲              |
| 虚拟化/卸载 | 网卡的 TSO/GRO 等卸载功能会使抓到的包比线路上的更大，可用 `ethtool -K eth0 gro off tso off` 临时关闭 |
| 抓包位置   | 抓包点不同看到的内容不同（NAT 前后、VLAN 标签等）                                            |

## 常见问题

1.  **`tcpdump: eth0: No such device`**：网卡名错误，`-i any` 或 `ip -br link`。
2.  **看不到任何包**：过滤条件太严，或位置不对（流量走了别的网卡/网桥）。
3.  **输出刷屏**：缩小过滤；排除自己的 ssh 流量；`-c` 限制数量。
4.  **主机名解析导致输出很慢**：使用 `-n`。
5.  **`permission denied`**：需要 sudo。
6.  **包很多但分析困难**：保存为 pcap 用 Wireshark 过滤、统计、跟踪流，见
    [Wireshark](0274_Tools_Networks_Wireshark.md)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 从抓包里读出 TCP 的状态

除了握手，tcpdump 的输出还能看出**重传、窗口、拥塞**问题。加 `-S` 显示绝对序号，便于对照：

``` bash
sudo tcpdump -ni eth0 -S 'tcp port 8080 and host 10.0.0.5'
```

``` text
10:00:00.100 IP 10.0.0.2.51000 > 10.0.0.5.8080: Flags [P.], seq 1:1461, ack 1, win 502, length 1460
10:00:00.300 IP 10.0.0.2.51000 > 10.0.0.5.8080: Flags [P.], seq 1:1461, ack 1, win 502, length 1460     # 同一段数据再发一次 → 重传
10:00:00.301 IP 10.0.0.5.8080 > 10.0.0.2.51000: Flags [.], ack 1, win 0, length 0                        # win 0 → 接收方缓冲满，叫发送方停
```

| 现象                                             | 含义                                         |
| ---------------------------------------------- | ------------------------------------------ |
| **相同 seq 的数据包再次出现**                            | **重传**；间隔约等于 RTO（重传超时），初始通常 200 ms 以上并指数退避 |
| **连续收到多个相同的 ack**（`dup ack`）                   | 收到失序包，对端在提示丢包；3 个重复 ACK 触发**快速重传**         |
| `win 0`                                        | 接收方窗口为零（应用读得慢）；之后会有发送方的零窗口探测               |
| `options [mss 1460,sackOK,TS val ..,wscale 7]` | SYN 里协商的参数：MSS、是否支持 SACK、时间戳、窗口缩放          |
| `[S]` 重复发出但没有 `[S.]`                           | SYN 丢失，或对端不可达、防火墙丢包；重传间隔 1、2、4 秒…          |
| `[R.]`                                         | 对端重置连接：端口未监听、被防火墙以 reject 方式拒绝，或应用异常关闭     |

表中两列：现象和含义。重传的比例可以用抓包后在 Wireshark 里统计（见
[Wireshark](/0274_Tools_Networks_Wireshark)），也可以直接看系统计数 `nstat -az
TcpRetransSegs` 与 [ss 详解](/0328_Tools_Networks_ss_Detail)。

## 时间戳与精度

``` bash
sudo tcpdump -ni eth0 -tttt  ...                     # 日期 + 时间
sudo tcpdump -ni eth0 -ttt   ...                     # 与上一个包的时间差，直接看"间隔"
sudo tcpdump -ni eth0 -tt    ...                     # Unix 时间戳，便于脚本处理
sudo tcpdump -ni eth0 --time-stamp-precision=nano -w cap.pcap     # 纳秒精度（需要网卡与内核支持）
```

`-ttt` 对排查延迟最有用：一眼就能看到哪两个包之间等了很久（例如 SYN 到 SYN+ACK 的网络往返、请求到响应的服务端处理时间）。

## 链路层与 VLAN

``` bash
sudo tcpdump -nei eth0 arp                           # -e 显示链路层头：MAC 地址；排查 ARP
sudo tcpdump -nei eth0 vlan                          # 只抓带 VLAN 标签的帧
sudo tcpdump -nei eth0 'vlan 100 and host 10.0.0.5'  # 过滤指定 VLAN
sudo tcpdump -ni eth0 'ether host aa:bb:cc:dd:ee:ff' # 按 MAC 过滤
```

抓不到带 VLAN 标签的包时，往往是网卡把标签剥离了（硬件 VLAN 卸载）；`-e` 可以显示是否带标签，`ethtool -K eth0
rxvlan off` 可关闭卸载。

## 抓 TLS、DNS、HTTP 的常用写法

``` bash
# TLS ClientHello（看 SNI 访问了哪个域名）：TCP payload 第 0 字节为 0x16（握手），第 5 字节为 0x01（ClientHello）
sudo tcpdump -ni eth0 -A 'tcp port 443 and (tcp[((tcp[12:1] & 0xf0) >> 2)+5:1] = 0x01)' | grep -a -o -E '[a-z0-9.-]+\.[a-z]{2,}' | head
# DNS 查询
sudo tcpdump -ni any -l 'udp port 53' | awk '/A\?/ {print $NF, $0}'
# HTTP 明文请求行（仅限未加密的 HTTP）
sudo tcpdump -ni eth0 -A -s0 'tcp port 80 and (tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420)'      # "GET "
# 只看 ICMP 不可达 / 超时（MTU、TTL 问题的线索）
sudo tcpdump -ni eth0 'icmp[icmptype] = icmp-unreach or icmp[icmptype] = icmp-timxceed'
```

`tcp[12:1] & 0xf0` 取的是 TCP 头里的数据偏移字段，用来定位负载起点；写不出这类表达式时，更简单的做法是抓成 pcap
后在 Wireshark / `tshark` 里用显示过滤器（如
`tls.handshake.extensions_server_name`）。

## 配合 tshark 做命令行统计

``` bash
tshark -r cap.pcap -q -z io,stat,1                                  # 每秒流量统计
tshark -r cap.pcap -Y 'tcp.analysis.retransmission' | head          # 列出重传包
tshark -r cap.pcap -Y 'tls.handshake.type==1' -T fields -e ip.dst -e tls.handshake.extensions_server_name
tshark -r cap.pcap -q -z conv,tcp                                   # 每条 TCP 会话的收发字节与持续时间
```

## 容器、命名空间与远端抓包

``` bash
# 容器内的流量：进入容器的网络命名空间后抓
PID=$(docker inspect -f '{{.State.Pid}}' mycontainer)
sudo nsenter -t $PID -n tcpdump -ni eth0 port 8080
# 命名空间实验环境
sudo ip netns exec router tcpdump -ni r0
# 抓宿主机上某个 veth（容器对应的宿主侧接口）
ip -br link | grep veth
sudo tcpdump -ni vethabc123
```

## 降低抓包对系统的影响

  - 过滤条件写在 BPF 里（内核过滤），不要全抓再用 `grep` 过滤；
  - 只需要头部时限制抓包长度：`-s 96`，大幅减少拷贝量和磁盘占用；
  - 高流量下加大内核缓冲：`-B 4096`（KiB），观察结尾的 `packets dropped by kernel`；
  - 写文件时用 `-w` 并用 `-G` / `-C` / `-W` 轮转，避免磁盘写满；
  - 在生产环境尽量在**离问题最近的点**抓包，并限定时间（`timeout 30 tcpdump ...`）。

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [nmap](0062_Tools_nmap.md)
  - [ss](0266_Tools_Networks_ss.md)
  - [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)
