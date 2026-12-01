-----

| Title     | Tools Networks ping                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:51Z`                               |
| Updated @ | `2026-12-01T08:16:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/267) |

-----

# ping traceroute mtr

这三个工具是网络**连通性与路径**排查的基础：`ping` 测试能否到达并测量延迟，`traceroute` 显示报文经过的每一跳，`mtr`
把两者合并并持续统计每一跳的丢包与延迟。

## ping

ping 向目标发送 ICMP Echo Request，等待 Echo Reply。

``` bash
ping example.com                 # 持续发送，Ctrl+C 停止并显示统计
ping -c 4 example.com            # 发送 4 个
ping -i 0.2 host                 # 间隔 0.2 秒（小于 0.2 需 root）
ping -s 1400 host                # 指定数据包大小（字节）
ping -W 2 host                   # 等待回复的超时（秒）
ping -I eth0 host                # 指定出口网卡
ping -4 / -6 host                # 强制 IPv4 / IPv6
ping -M do -s 1472 host          # 禁止分片，探测路径 MTU
```

输出示例：

``` text
64 bytes from 93.184.216.34: icmp_seq=1 ttl=56 time=12.3 ms
...
--- example.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 11.8/12.4/13.1/0.5 ms
```

| 字段                 | 含义                                   |
| ------------------ | ------------------------------------ |
| `icmp_seq`         | 序号，用于发现丢包或乱序                         |
| `ttl`              | 生存时间剩余值，可粗略推断经过的跳数（初始值常为 64/128/255） |
| `time`             | 往返时间（RTT）                            |
| `packet loss`      | 丢包率                                  |
| `min/avg/max/mdev` | RTT 最小/平均/最大/标准偏差（抖动）                |

### 用 ping 判断问题

``` mermaid
flowchart TD
    A[网络访问失败] --> B["ping 127.0.0.1 本机协议栈"]
    B -->|失败| X1[检查本机网络配置或协议栈]
    B -->|成功| C["ping 本机 IP 与 网关"]
    C -->|网关不通| X2[检查网线 Wi-Fi 网卡 交换机]
    C -->|成功| D["ping 8.8.8.8 外网 IP"]
    D -->|不通| X3[检查路由 NAT 运营商]
    D -->|成功| E["ping example.com 域名"]
    E -->|域名不通| X4[DNS 问题 见 DNS 配置与 dig]
    E -->|成功| F[网络层正常 检查应用或端口]
```

图中：

  - 由近及远逐层确认：本机 → 网关 → 外网 IP → 域名；哪一步第一次失败，问题就在那一层。
  - 能 ping 通 IP 而不能 ping 域名，基本是 DNS 问题，见 [DNS 配置与
    dig](0269_Tools_Networks_DNS.md)。
  - 关键结论：ping 通只说明 ICMP 可达，**不代表某个 TCP 端口可用**，端口用 `nc -zv host 443` 或
    [ss](0266_Tools_Networks_ss.md)/[nmap](0062_Tools_nmap.md) 检测。

注意：很多服务器和防火墙**禁止 ICMP**，ping 不通不一定是网络故障。

## traceroute

traceroute 利用 \*\*TTL（生存时间）\*\*逐步探测路径：发送 TTL=1、2、3… 的报文，每经过一个路由器 TTL 减
1，为 0 时该路由器返回 "Time Exceeded"，从而得知每一跳的地址。

``` bash
sudo apt install traceroute
traceroute example.com               # 默认 UDP
traceroute -I example.com            # 使用 ICMP（需 root）
traceroute -T -p 443 example.com     # 使用 TCP SYN 到 443（更容易穿过防火墙）
traceroute -n example.com            # 不做 DNS 反解，更快
traceroute -m 20 example.com         # 最大跳数
tracepath example.com                # 无需 root，同时探测 MTU
```

``` text
 1  192.168.1.1     0.8 ms  0.7 ms  0.7 ms
 2  10.20.0.1       3.2 ms  3.1 ms  3.3 ms
 3  * * *
 4  203.0.113.5    12.4 ms 12.1 ms 12.8 ms
```

  - 每行是一跳，三个数字是三次探测的 RTT。
  - `* * *` 表示该跳没有回应（被防火墙丢弃或不返回 ICMP），**不一定是故障**，若之后的跳仍有回应就说明路径正常。
  - 延迟在某一跳突然大幅增加，并且之后各跳都保持高位，说明问题出在那一跳之后的链路。

## mtr

mtr 结合 ping 与 traceroute，持续探测并统计每一跳的丢包与延迟，是定位链路问题的最佳工具。

``` bash
sudo apt install mtr-tiny
mtr example.com                      # 交互式持续显示
mtr -n -r -c 100 example.com         # 非交互报告：不解析名称 -r 报告模式 -c 100 次探测
mtr -T -P 443 example.com            # TCP 模式
mtr -b example.com                   # 同时显示主机名和 IP
```

报告示例：

``` text
Host              Loss%  Snt  Last  Avg  Best  Wrst StDev
1. 192.168.1.1     0.0%  100   0.8  0.8   0.6   1.5   0.1
2. 10.20.0.1       0.0%  100   3.2  3.3   2.9   5.1   0.4
3. 203.0.113.5     2.0%  100  12.4 12.6  11.9  28.0   2.1
4. 93.184.216.34   0.0%  100  13.0 13.1  12.5  15.2   0.5
```

| 列                        | 含义                        |
| ------------------------ | ------------------------- |
| Loss%                    | 到该跳的丢包率                   |
| Snt                      | 已发送的探测数                   |
| Last / Avg / Best / Wrst | 最后一次 / 平均 / 最好 / 最差延迟（ms） |
| StDev                    | 标准差，反映抖动                  |

**解读丢包的关键**：只有丢包**持续到最终目的地**才是真丢包。若第 3 跳显示 2% 丢包而第 4 跳是 0%，说明第 3
跳的路由器只是限制了对 ICMP 的回应速率，并不影响转发。

## 路径 MTU 探测

``` bash
ping -M do -s 1472 example.com       # 1472 + 28 = 1500
# 报 "Frag needed and DF set" 则减小 -s，直到成功，得到路径 MTU = 成功的 -s 值 + 28
tracepath example.com                # 自动探测并显示 pmtu
```

其中：

  - 1472：ICMP 数据大小；加上 8 字节 ICMP 头和 20 字节 IP 头，等于 1500 字节的以太网常见 MTU。
  - 隧道、VPN、PPPoE 会减小 MTU，造成"小包通、大包不通"的怪现象，参见
    [ip](0190_Tools_Networks_ip.md) 修改 `mtu`。

## 常用组合

``` bash
ping -c 100 -i 0.2 host | tail -3           # 快速测丢包和抖动
mtr -rwn -c 200 host > mtr.txt              # 保存一份报告，便于对比和提交工单
for h in a b c; do ping -c 1 -W 1 "$h" >/dev/null && echo "$h up" || echo "$h down"; done
```

脚本中的写法见 [循环](0216_Tools_Shell_Script_Loop.md)。

## 常见问题

1.  **ping 不通但网站能打开**：目标禁用了 ICMP。
2.  **ping 域名失败，ping IP 成功**：DNS 解析异常，检查 [hosts 与
    resolv.conf](0270_Tools_Networks_hosts.md)。
3.  **`ping: socket: Operation not permitted`**：容器/受限环境缺少 CAP\_NET\_RAW
    权限，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。
4.  **traceroute 大量 `* * *`**：中间设备屏蔽，改用 `-T`/`-I` 模式或 mtr。
5.  **RTT 很大且抖动**：无线网络、拥塞链路或跨洋路径。
6.  **测量带宽**：用 [iperf](0330_Tools_Networks_iperf.md)，ping 只反映延迟。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [ip](0190_Tools_Networks_ip.md)
  - [nmap](0062_Tools_nmap.md)
  - [网络性能工具](0106_Tools_Networks_PerformanceTools.md)
