-----

| Title     | Tools Networks ss                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:47Z`                               |
| Updated @ | `2026-12-01T12:18:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/266) |

-----

# ss

`ss`（socket statistics）用来查看套接字（socket）和网络连接，是 `netstat`
的现代替代品：读取内核信息更直接，速度更快，在连接数很多时优势明显。排查"哪个端口在监听""有多少连接""连接处于什么状态"首选它。

## 常用选项

``` bash
ss -tulpn                  # 最常用：TCP + UDP 监听端口及对应进程
ss -t                      # TCP 连接（已建立）
ss -ta                     # TCP 所有（含监听）
ss -u                      # UDP
ss -l                      # 仅监听状态
ss -n                      # 不解析服务名和主机名（更快）
ss -p                      # 显示进程（需要 root 查看他人进程）
ss -4 / -6                 # 仅 IPv4 / IPv6
ss -s                      # 汇总统计
ss -o                      # 显示计时器信息
ss -i                      # 显示 TCP 内部信息（RTT、拥塞窗口等）
ss -x                      # Unix 域套接字
```

| 选项                        | 含义                     |
| ------------------------- | ---------------------- |
| `-t` / `-u` / `-x` / `-w` | TCP / UDP / Unix / RAW |
| `-l`                      | 只显示监听（Listening）       |
| `-a`                      | 显示全部（监听 + 非监听）         |
| `-n`                      | 数字形式，不做 DNS 与服务名解析     |
| `-p`                      | 显示使用该套接字的进程            |
| `-e`                      | 显示扩展信息（UID、inode）      |
| `-m`                      | 显示内存使用                 |
| `-H`                      | 不显示表头，便于脚本处理           |

## 输出示例

``` text
$ ss -tlnp
State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
LISTEN  0       511            0.0.0.0:80          0.0.0.0:*     users:(("nginx",pid=1234,fd=6))
LISTEN  0       128            0.0.0.0:22          0.0.0.0:*     users:(("sshd",pid=789,fd=3))
LISTEN  0       4096         127.0.0.1:5432        0.0.0.0:*     users:(("postgres",pid=456,fd=5))
```

| 列                         | 含义                                                        |
| ------------------------- | --------------------------------------------------------- |
| State                     | 连接状态                                                      |
| Recv-Q                    | **监听套接字**：当前已完成握手、等待 accept 的连接数；**已建立连接**：已收到但应用尚未读取的字节数 |
| Send-Q                    | **监听套接字**：accept 队列最大长度（backlog）；**已建立连接**：已发送但对端尚未确认的字节数 |
| Local / Peer Address:Port | 本端 / 对端地址                                                 |
| Process                   | 持有该套接字的进程                                                 |

读法要点：**监听地址** `0.0.0.0` 或 `[::]` 表示接受任意来源，`127.0.0.1` 只允许本机访问——5432
只绑定回环地址，外部无法连接，防火墙不放行也不影响。

## TCP 状态

| 状态                      | 含义                                |
| ----------------------- | --------------------------------- |
| `LISTEN`                | 等待连接                              |
| `SYN-SENT` / `SYN-RECV` | 握手中的客户端 / 服务端                     |
| `ESTAB`                 | 连接已建立                             |
| `FIN-WAIT-1/2`          | 主动关闭方等待对端确认/关闭                    |
| `CLOSE-WAIT`            | 被动关闭方：对端已关闭，应用尚未调用 close          |
| `TIME-WAIT`             | 主动关闭方等待足够时间，确保最后的 ACK 到达（默认 60 秒） |
| `LAST-ACK`              | 被动关闭方等待最后的确认                      |

``` mermaid
stateDiagram-v2
    [*] --> LISTEN: 服务端 listen
    [*] --> SYN_SENT: 客户端 connect
    SYN_SENT --> ESTAB: 收到 SYN+ACK
    LISTEN --> ESTAB: 三次握手完成
    ESTAB --> FIN_WAIT: 主动关闭
    ESTAB --> CLOSE_WAIT: 对端关闭
    CLOSE_WAIT --> LAST_ACK: 应用 close
    FIN_WAIT --> TIME_WAIT: 对端 FIN
    TIME_WAIT --> [*]: 2MSL 超时
    LAST_ACK --> [*]
```

图中：

  - 上半部分是建立连接（三次握手），下半部分是关闭连接（四次挥手）。
  - 大量 `TIME-WAIT` 通常是短连接频繁的正常现象；大量 `CLOSE-WAIT`
    则说明**应用没有关闭连接**（泄露），应排查程序。
  - 套接字生命周期的内核实现见 [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)。

## 过滤

``` bash
ss -tn state established                       # 已建立的 TCP 连接
ss -tn state time-wait | wc -l                 # 统计 TIME-WAIT 数量
ss -tn dst 10.0.0.5                            # 对端是某 IP
ss -tn 'dport = :443'                          # 目的端口 443
ss -tn '( sport = :22 or dport = :22 )'        # 22 端口相关
ss -tn sport gt :1024                          # 源端口大于 1024
ss -tnp 'src 192.168.1.10 and dport != :22'
```

过滤表达式要加引号，防止 Shell 误解括号和比较符，见 [通配符与引号](0210_Tools_Shell_Glob.md)。

## 统计与排错

``` bash
ss -s                                          # 各类型套接字总数与状态汇总
ss -tan | awk 'NR>1{c[$1]++} END{for(s in c) print s, c[s]}'    # 各状态计数
ss -tn state established '( dport = :443 )' | wc -l             # 某端口并发数
ss -ti dst 1.2.3.4                                              # 查看该连接的 RTT、重传、拥塞窗口
ss -tlnp | grep ':8080'                                         # 端口被谁占用
```

计数与排序方式见 [uniq 与
wc](0229_Tools_Text_uniq.md)、[awk](0052_Tools_Text_awk.md)；`ss -ti`
中的重传、RTT 指标详见 [ss 详解](0328_Tools_Networks_ss_Detail.md)。

## 与 netstat、lsof 的对照

| 需求        | ss         | netstat（已过时）       | lsof                            |
| --------- | ---------- | ------------------ | ------------------------------- |
| 监听端口 + 进程 | `ss -tlnp` | `netstat -tlnp`    | `lsof -iTCP -sTCP:LISTEN -P -n` |
| 所有连接      | `ss -tan`  | `netstat -tan`     | `lsof -i`                       |
| 汇总统计      | `ss -s`    | `netstat -s`（协议统计） | —                               |
| 路由表       | `ip route` | `netstat -rn`      | —                               |
| 速度        | 快          | 大量连接时慢             | 较慢                              |

路由见 [ip](0190_Tools_Networks_ip.md)，更多端口相关工具见
[端口](0133_Tools_OS_Port.md)、[端口工具](0056_Tools_Networks_Port.md)、[lsof](0252_Tools_Process_lsof.md)。

## 常见问题

1.  **进程列为空**：需要 `sudo` 才能看到其他用户的进程。
2.  **`Recv-Q` 在监听端口上长期非 0**：应用 accept 过慢，连接堆积，可能丢连接。
3.  **大量 `CLOSE-WAIT`**：应用 bug，未关闭套接字。
4.  **大量 `TIME-WAIT`**：短连接的正常结果；用连接池、keep-alive，不要盲目调内核参数，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)。
5.  **端口显示为服务名**：加 `-n`。
6.  **`ss` 和防火墙的关系**：ss 只显示监听与连接，是否能被外部访问还要看
    [防火墙](0271_Tools_Networks_Firewall.md)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 读懂 `ss -ti` 的内部指标

`ss -ti`（`-i` = internal）会在每条 TCP 连接下面多打印一行内核维护的状态，是不抓包就能判断网络质量的利器：

``` bash
ss -ti dst 10.0.0.5
```

``` text
ESTAB 0 0 10.0.0.2:51000 10.0.0.5:443
     cubic wscale:7,7 rto:204 rtt:3.2/1.1 ato:40 mss:1448 pmtu:1500 cwnd:10 ssthresh:20 bytes_sent:123456 bytes_retrans:2896 bytes_acked:120560 segs_out:90 segs_in:60 send 36.2Mbps lastsnd:12 lastrcv:10 pacing_rate 72Mbps retrans:0/2 reordering:3 rcv_space:14480
```

| 字段                            | 含义与判断方法                                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| `cubic`                       | 当前拥塞控制算法（还可能是 `bbr`、`reno`）                                                                      |
| `rtt:3.2/1.1`                 | 平滑往返时延 / 偏差（毫秒）；偏差大说明抖动大                                                                         |
| `rto:204`                     | 重传超时（毫秒），随 RTT 估计动态变化；很大说明发生过多次超时                                                                |
| `cwnd:10`                     | 拥塞窗口（以 MSS 为单位）：发送方一次最多能"在途"多少段                                                                  |
| `ssthresh`                    | 慢启动阈值；出现丢包后被设为 cwnd 的一半左右                                                                        |
| `mss` / `pmtu`                | 最大段长度 / 路径 MTU                                                                                   |
| `bytes_retrans`、`retrans:a/b` | 重传字节数；`a` 为当前待重传段数，`b` 为累计重传段数。累计重传占比越高，丢包越严重                                                    |
| `send 36.2Mbps`               | 按 cwnd 和 RTT 估算的发送能力：$\\text{send}\\approx \\text{cwnd}\\times \\text{mss}\\times 8/\\text{rtt}$ |
| `delivery_rate`               | 内核估算的实际交付速率                                                                                      |
| `reordering`                  | 观察到的乱序程度                                                                                         |
| `lastsnd` / `lastrcv`         | 距离上次发送 / 接收的毫秒数；用于判断连接是否空闲                                                                       |
| `unacked`                     | 已发送未被确认的段数（若长期等于 cwnd，说明被拥塞窗口限制）                                                                 |
| `rcv_space`                   | 接收缓冲自动调节的当前基准                                                                                    |

表中两列：字段与含义。看吞吐问题的思路：`cwnd` 小而 `retrans` 高 → 丢包导致窗口缩小；`cwnd` 大但 `send` 仍低
→ 看 `rtt`（长肥管道，需要更大缓冲区）；`rwnd_limited` / `sndbuf_limited` 出现并占较大比例 →
受接收窗口或发送缓冲限制，需要调缓冲区，见 [sysctl 参数](/0357_Linux_Kernel_sysctl)。

``` bash
ss -tin -o state established '( dport = :443 )'    # -o 同时显示定时器：timer:(keepalive,6min,0)
ss -tm dst 10.0.0.5                                 # -m 显示套接字内存：skmem:(r0,rb131072,t0,tb87040,f0,w0,o0,bl0,d0)
```

`skmem` 里 `r` / `rb` 是接收队列已用 / 上限，`t` / `tb` 是发送队列已用 / 上限；`rb`、`tb`
接近满说明缓冲区是瓶颈。

## 套接字类型与更多过滤

``` bash
ss -xl                          # Unix 域套接字（监听中）；docker.sock 等就在这里
ss -ul                          # UDP；ss -uan 看所有 UDP
ss -wa                          # RAW 套接字（ping 等）
ss -f inet6 -tln                # 只看 IPv6
ss -tn 'state established and ( dst 10.0.0.0/8 )'     # 目的在某个网段
ss -tn 'sport = :443 and state established' | wc -l   # 某服务的在线连接数
ss -K dst 10.0.0.5 dport = :8080                      # 强制关闭匹配的连接（需要内核支持 SOCK_DESTROY 与 root）
ss -tlnp --cgroup                                     # 显示套接字所属 cgroup（容器 / 服务）
ss -e -tn                                             # 扩展信息：uid、inode 等
```

按进程查：`ss -tnp 'sport = :8080'` 看谁在监听；`ss -tnp | grep pid=1234`
看某进程的所有连接。

## 持续观察与脚本化

``` bash
watch -n1 'ss -s'                                     # 每秒刷新汇总
watch -n1 "ss -tan state established | wc -l"         # 在线连接数变化
ss -tan | awk 'NR>1{split($4,a,":"); c[a[length(a)]]++} END{for(p in c) print c[p], p}' | sort -rn | head    # 本地端口连接数 Top
ss -H -tan state syn-recv | wc -l                     # -H 不打印表头，便于脚本；syn-recv 堆积可能是 SYN Flood
ss -j 2>/dev/null | head                              # 较新版本支持 JSON 输出（-j）
```

`SYN-RECV` 持续很多：可能遭受半连接攻击，查看 `net.ipv4.tcp_syncookies`；`Recv-Q`
在监听套接字上表示**全连接队列**当前长度，`Send-Q`
是队列上限（`backlog`），两者接近时说明应用 `accept()`
太慢，连接会被丢弃，`nstat -az TcpExtListenOverflows` 可以看到溢出次数。

## 与 nstat、netstat -s 配合

`ss` 看"当前有哪些连接"，`nstat` / `netstat -s` 看"累计发生了什么"：

``` bash
nstat -az TcpRetransSegs TcpExtListenOverflows TcpExtTCPTimeouts      # 累计重传、监听溢出、超时次数
nstat -z | grep -i -E "retrans|drop|overflow"
```

同一时刻对比两次 `nstat` 的差值（或用 `nstat`
默认的增量模式，它只显示自上次调用以来的变化）就能算出每秒重传段数，用于判断网络质量是否在恶化。

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [nmap](0062_Tools_nmap.md)
  - [ip](0190_Tools_Networks_ip.md)
