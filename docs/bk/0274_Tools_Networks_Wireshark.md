-----

| Title     | Tools Networks Wireshark                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:46:54Z`                               |
| Updated @ | `2026-12-01T08:16:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/274) |

-----

# Wireshark

Wireshark 是图形化的网络协议分析器：能解析几千种协议，把原始数据包还原成易读的分层结构，支持强大的显示过滤、跟踪 TCP
流和统计分析。命令行抓包用 [tcpdump](0273_Tools_Networks_tcpdump.md)，再把
`.pcap` 文件拿到 Wireshark 里分析是最常见的组合。

## 安装

``` bash
sudo apt install wireshark tshark              # 安装时询问是否允许非 root 抓包，选"是"
sudo usermod -aG wireshark $USER               # 把当前用户加入 wireshark 组，重新登录生效
sudo dpkg-reconfigure wireshark-common         # 重新配置是否允许非 root 抓包
```

组管理见 [用户组与 id](0205_Linux_Group.md)；允许非 root 抓包是通过给 `dumpcap` 设置
capabilities 实现的，也可直接 `sudo wireshark`（不推荐，图形界面以 root 运行有风险）。

## 界面三个窗格

``` mermaid
flowchart TD
    A["顶部：显示过滤栏 + 抓包列表 No. Time Source Destination Protocol Length Info"] --> B["中部：所选数据包的协议分层 Frame / Ethernet / IP / TCP / 应用层"]
    B --> C["底部：数据包原始字节 十六进制 + ASCII"]
```

图中：

  - 顶部是时间序列的包列表，点击一行，中部展开它的协议层次，底部显示对应的原始字节。
  - 中部的树状结构从外到内：链路层（Ethernet）→ 网络层（IP）→ 传输层（TCP/UDP）→
    应用层（HTTP/DNS/TLS…），点击某个字段，底部对应字节高亮，帮助理解协议格式。
  - 关键结论：Wireshark 的价值是把"字节流"还原成"协议字段"。

## 抓包

1.  选择网卡（有流量的网卡会显示波形），双击开始抓包。
2.  可在抓包前设置**捕获过滤器**（BPF 语法，同 tcpdump，如 `port 443 and
    host 1.2.3.4`），只抓需要的包，减少数据量。
3.  点击红色方块停止，`File → Save` 保存为 `.pcapng`。
4.  也可以直接打开别人提供的 `.pcap` 文件分析。

## 显示过滤器

抓到后用**显示过滤器**筛选，语法与捕获过滤器**不同**，更强大：

| 过滤器                                        | 含义                        |
| ------------------------------------------ | ------------------------- |
| `ip.addr == 192.168.1.10`                  | 源或目的是该 IP                 |
| `ip.src == 10.0.0.5 && ip.dst == 8.8.8.8`  | 指定源和目的                    |
| `tcp.port == 443`                          | TCP 端口 443                |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | 只看 SYN                    |
| `tcp.flags.reset == 1`                     | RST 包                     |
| `http` / `dns` / `tls` / `icmp`            | 按协议                       |
| `http.request.method == "POST"`            | HTTP POST 请求              |
| `http.host contains "example"`             | HTTP Host 包含某字符串          |
| `dns.qry.name == "example.com"`            | DNS 查询某域名                 |
| `tls.handshake.type == 1`                  | TLS ClientHello（含 SNI）    |
| `tcp.analysis.retransmission`              | TCP 重传                    |
| `tcp.analysis.flags`                       | 所有 TCP 异常（重传、重复 ACK、零窗口等） |
| `frame.time_delta > 1`                     | 与上一包间隔超过 1 秒              |
| `!(arp or icmp)`                           | 排除某些协议                    |

输入框变绿表示语法正确，红色表示错误。点击协议树中的某个字段，右键 `Apply as Filter` 能自动生成过滤器，是学习语法的捷径。

## 常用分析功能

| 功能           | 位置                              | 用途                                    |
| ------------ | ------------------------------- | ------------------------------------- |
| 跟踪流          | 右键 → Follow → TCP Stream        | 把一个 TCP 连接的双向数据按顺序还原成文本（排查 HTTP、协议内容） |
| 统计 → 会话 / 端点 | Statistics → Conversations      | 谁和谁通信最多，流量排行                          |
| 协议分级         | Statistics → Protocol Hierarchy | 各协议占比                                 |
| IO 图         | Statistics → I/O Graphs         | 流量随时间变化，定位突发                          |
| 专家信息         | Analyze → Expert Information    | 自动汇总重传、乱序、重置等异常                       |
| TCP 流图       | Statistics → TCP Stream Graphs  | 时序图、吞吐量、RTT、窗口                        |
| 导出对象         | File → Export Objects → HTTP    | 提取传输的文件                               |
| 时间显示         | View → Time Display Format      | 绝对时间 / 与上一包间隔 / 相对于第一个包               |

## 命令行：tshark

没有图形界面的服务器上可以用 tshark，语法与 Wireshark 一致：

``` bash
tshark -i eth0 -f 'port 443'                              # 抓包，-f 是捕获过滤器
tshark -r cap.pcap -Y 'http.request'                      # 读文件并应用显示过滤器 -Y
tshark -r cap.pcap -T fields -e ip.src -e ip.dst -e tcp.port   # 导出指定字段
tshark -r cap.pcap -q -z conv,tcp                         # 统计：TCP 会话
tshark -r cap.pcap -q -z io,stat,1                        # 每秒的流量统计
```

输出可与 [awk](0052_Tools_Text_awk.md)、[uniq 与 wc](0229_Tools_Text_uniq.md)
配合做批量统计。

## 分析 HTTPS 流量

HTTPS 内容加密，只能看到握手信息（SNI、证书）。要解密：

``` bash
export SSLKEYLOGFILE=$HOME/sslkeys.log      # 让浏览器或 curl 把会话密钥写到文件，见环境变量文章
firefox &                                   # 之后在这个环境下启动程序
```

在 Wireshark 中：`Edit → Preferences → Protocols → TLS →
(Pre)-Master-Secret log filename`，指向该文件即可解密。这仅适用于**你自己控制的客户端**。环境变量见
[环境变量与 PATH](0202_Tools_Shell_Env.md)。

## 典型分析思路

``` mermaid
flowchart TD
    A[收到问题：慢 / 断 / 失败] --> B["Statistics → Conversations 找到相关连接"]
    B --> C["Follow TCP Stream 看内容"]
    C --> D{症状}
    D -->|"建立连接就失败"| E["看握手：SYN 是否有回应 RST 来自谁"]
    D -->|"传输慢"| F["tcp.analysis.* 看重传 零窗口 乱序，TCP 流图看吞吐"]
    D -->|"应用报错"| G["看应用层：HTTP 状态码 DNS 响应码"]
    E --> H[定位到网络 防火墙 或服务问题]
    F --> H
    G --> H
```

图中：

  - 先宏观（会话与统计）再微观（具体数据包），逐步缩小范围。
  - 三类常见症状对应三个检查层次：连接层、传输层性能、应用层响应。
  - 关键结论：重传和乱序多说明网络质量或拥塞问题，`RST` 多是服务端或防火墙行为，应用错误码则需要看业务。

## 常见问题

1.  **看不到网卡/没有权限**：用户不在 `wireshark` 组，或需重新登录。
2.  **抓到的包缺少内容**：网卡卸载功能导致，见 tcpdump 文章的注意事项；或抓包点位置不对（如交换机端口没有镜像）。
3.  **在交换机网络里抓不到别人的流量**：交换机只把属于该端口的帧转发，需要端口镜像（SPAN）。
4.  **Wi-Fi 抓不到其他设备**：需要监听模式（monitor mode），支持的网卡有限。
5.  **文件很大打开慢**：先用 tcpdump/tshark 按过滤条件裁剪：`tshark -r big.pcap -Y
    'ip.addr==1.2.3.4' -w small.pcap`。
6.  **合规与隐私**：只在有授权的网络和设备上抓包，抓到的数据按敏感信息处理。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [tcpdump](0273_Tools_Networks_tcpdump.md)
  - [网络工具总览](0060_Tools_Networks.md)
  - [nmap](0062_Tools_nmap.md)
  - [网络性能工具](0106_Tools_Networks_PerformanceTools.md)
