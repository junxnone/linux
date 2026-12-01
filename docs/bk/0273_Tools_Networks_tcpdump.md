-----

| Title     | Tools Networks tcpdump                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:46:49Z`                               |
| Updated @ | `2026-12-01T08:16:42Z`                               |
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

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [nmap](0062_Tools_nmap.md)
  - [ss](0266_Tools_Networks_ss.md)
  - [tcpdump 排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)
