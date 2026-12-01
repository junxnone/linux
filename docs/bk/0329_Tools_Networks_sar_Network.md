-----

| Title     | Tools Networks sar Network                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:34Z`                               |
| Updated @ | `2026-12-01T08:16:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/329) |

-----

# sar 网络指标

[sar](0048_Tools_Networks_sar.md)（System Activity Reporter，sysstat
包）既能实时采样，又能**回看历史数据**。它的网络相关报告（`-n`）给出各网卡的流量、错误、丢包以及
TCP/UDP/IP 的协议统计，是评估网络**带宽使用率、错误率、重传率**以及回溯"昨晚 3 点网络是不是出过问题"的好工具。

## 启用历史采集

``` bash
sudo apt install sysstat
sudo sed -i 's/ENABLED="false"/ENABLED="true"/' /etc/default/sysstat
sudo systemctl enable --now sysstat             # 默认每 10 分钟采集一次，保留 7 天
ls /var/log/sysstat/                            # sa01 sa02 ... 每天一个二进制文件
sar -n DEV -f /var/log/sysstat/sa$(date +%d)    # 读取当天历史
sar -n DEV -s 02:00:00 -e 04:00:00              # 指定时间段
```

采样周期可在 `/etc/cron.d/sysstat` 或 `systemd` timer 中调整（如改为每分钟），见 [systemd
timer](0253_Tools_TaskSchedule_SystemdTimer.md)、[crontab](0071_Tools_TaskSchedule_crontab.md)。**事前开启采集才有历史可查**，这是
[基线与对比](0303_Linux_Perf_Baseline.md) 的数据来源。

## 实时与常用选项

``` bash
sar -n DEV 1 5                 # 每秒一次共 5 次：各网卡吞吐
sar -n EDEV 1 5                # 网卡错误
sar -n TCP 1 5                 # TCP 连接统计
sar -n ETCP 1 5                # TCP 错误（重传等）
sar -n SOCK 1 5                # 套接字使用
sar -n IP,EIP 1 5              # IP 层及错误
sar -n UDP 1 5
sar -n ALL 1 3                 # 全部网络指标
sar -n DEV --iface=eth0 1      # 只看某网卡
sar -u 1 3                     # CPU（非网络），见 mpstat 文章
```

## DEV：网卡吞吐

``` text
IFACE   rxpck/s  txpck/s   rxkB/s   txkB/s  rxcmp/s txcmp/s rxmcst/s  %ifutil
eth0    18000.0  15000.0  22000.0   9000.0     0.0     0.0     2.0     17.6
lo       500.0    500.0     90.0     90.0     0.0     0.0     0.0      0.0
```

| 列                     | 含义                     |
| --------------------- | ---------------------- |
| `rxpck/s` / `txpck/s` | 每秒收/发**包数**（PPS，包速率）   |
| `rxkB/s` / `txkB/s`   | 每秒收/发**数据量**（KB/s，带宽）  |
| `rxcmp/s` `txcmp/s`   | 压缩包（很少用）               |
| `rxmcst/s`            | 每秒收到的多播包               |
| `%ifutil`             | **接口利用率**（百分比，按链路速率计算） |

带宽与利用率的换算：

$$ \\text{ifutil} = \\frac{(rxkB/s + txkB/s) \\times 8}{\\text{link
speed (kbit/s)}} \\times 100% $$

对全双工链路，更准确的是分别看 rx 与 tx 各自占链路速率的比例，取较大者。（注意：`%ifutil`
对半双工与全双工的计算方式不同，`ethtool eth0` 查看链路速度。）

| 现象                              | 解读                                                                                |
| ------------------------------- | --------------------------------------------------------------------------------- |
| `%ifutil` 接近 100%               | 带宽打满，成为瓶颈，吞吐无法再增长                                                                 |
| `rxkB/s` 不大但 `rxpck/s` 很高、平均包很小 | **小包风暴**：PPS 受限（CPU 软中断、网卡队列）而不是带宽，关注 `%soft`，见 [mpstat](0308_Tools_OS_mpstat.md) |
| 平均包大小 = `rxkB/s ÷ rxpck/s`      | 判断流量特征（大文件传输接近 1.4 KB，请求/应答类很小）                                                   |
| 某张网卡流量为 0                       | 链路断/未使用                                                                           |

## EDEV：网卡错误

``` text
IFACE   rxerr/s txerr/s  coll/s rxdrop/s txdrop/s txcarr/s rxfram/s rxfifo/s txfifo/s
eth0       0.00    0.00    0.00     0.50     0.00     0.00     0.00     0.00     0.00
```

| 列                       | 含义与可能原因                                   |
| ----------------------- | ----------------------------------------- |
| `rxerr/s` / `txerr/s`   | 收/发错误包（CRC 校验错误、帧错误），多为**线缆、接口、对端双工协商**问题 |
| `coll/s`                | 冲突（半双工遗留）                                 |
| `rxdrop/s` / `txdrop/s` | **丢弃的包**：接收缓冲区/环形队列满、系统来不及处理（CPU 软中断饱和）   |
| `rxfifo/s` / `txfifo/s` | 网卡 FIFO 溢出，通常是中断处理不及时                     |
| `rxfram/s`              | 帧对齐错误                                     |
| `txcarr/s`              | 载波错误（链路问题）                                |

按 [USE 方法](0300_Linux_Perf_USE.md)：**错误（Errors）永远应该是 0**；`rxdrop`
非零说明有饱和。排查路径：`ip -s link`、`ethtool -S
eth0`（驱动统计）、检查线缆与交换机端口，见
[ip](0190_Tools_Networks_ip.md)；`rxdrop` 增长常需要调大环形缓冲区（`ethtool
-G`）、多队列/RSS、中断亲和。

## TCP / ETCP：协议层

``` text
sar -n TCP 1 3
active/s passive/s  iseg/s  oseg/s
   15.0     120.0   18000    16000

sar -n ETCP 1 3
atmptf/s estres/s retrans/s isegerr/s orsts/s
    0.10     1.50     45.0       0.0     2.0
```

| 列                   | 含义                                                   |
| ------------------- | ---------------------------------------------------- |
| `active/s`          | 每秒**主动**建立的连接数（本机作为客户端 connect）                      |
| `passive/s`         | 每秒**被动**接受的连接数（本机作为服务端 accept）——对 Web 服务器就是**新连接速率** |
| `iseg/s` / `oseg/s` | 每秒收/发的 TCP 段                                         |
| `atmptf/s`          | 连接建立失败次数                                             |
| `estres/s`          | 已建立连接被**重置**（RST）的次数                                 |
| `retrans/s`         | **每秒重传的段数**                                          |
| `isegerr/s`         | 收到的错误段                                               |
| `orsts/s`           | 发出的 RST 段                                            |

**重传率**：

$$ \\text{retrans ratio} = \\frac{\\text{retrans/s}}{\\text{oseg/s}}
\\times 100% $$

示例 45/16000 ≈ 0.28%。经验阈值：**\< 1% 正常，\> 2–3% 说明网络存在明显丢包/拥塞**，需要进一步分析，见
[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。`passive/s`
突增可能是流量高峰或遭受连接洪水（SYN Flood）。

## SOCK：套接字数量

``` text
sar -n SOCK 1 3
totsck  tcpsck  udpsck  rawsck  ip-frag  tcp-tw
  1250     980      20       0        0     295
```

`totsck` 总套接字数，`tcp-tw` 是 TIME-WAIT 数量。与 [ss](0266_Tools_Networks_ss.md)
的 `-s` 对应，趋势可回溯。

## 分析流程

``` mermaid
flowchart TD
    A["网络慢 或 报警"] --> B["sar -n DEV：带宽 %ifutil 与 PPS 是否打满"]
    B --> C["sar -n EDEV：有无错误 与 丢弃"]
    C --> D["sar -n ETCP：重传率 RST 失败"]
    D --> E{"问题类型"}
    E -->|"带宽满"| F["扩容 或 限流 找出大流量来源 iftop nethogs"]
    E -->|"错误 / 丢弃"| G["检查线缆 驱动 中断 缓冲区 ethtool -S"]
    E -->|"重传高"| H["链路质量 拥塞 MTU 中间设备 tcpdump ss -ti"]
    E -->|"全部正常"| I["网络层无异常 检查应用与 DNS 等"]
```

图中：

  - 按"带宽/PPS → 错误/丢弃 → 协议重传"由底向上逐层检查，每一层都有对应的 sar 报告，历史数据还能回溯。
  - 找到类型后用更细的工具深入：连接级用 [ss 详解](0328_Tools_Networks_ss_Detail.md)，包级用
    [tcpdump](0273_Tools_Networks_tcpdump.md)，延迟用 [ping traceroute
    mtr](0267_Tools_Networks_ping.md)。

## 导出与可视化

``` bash
sar -n DEV -f /var/log/sysstat/sa28 -o /dev/null | head          # 读历史
sadf -d /var/log/sysstat/sa28 -- -n DEV > dev.csv               # 导出 CSV（-d 分号分隔），见 awk 文章
sadf -j /var/log/sysstat/sa28 -- -n DEV | jq .                  # 导出 JSON，见 jq 文章
sadf -g /var/log/sysstat/sa28 -- -n DEV > dev.svg               # 生成 SVG 图
# 找出流量峰值时刻
sar -n DEV -f /var/log/sysstat/sa28 | awk '$2=="eth0"{print $1, $5}' | sort -k2 -nr | head
```

长期趋势用 [netdata](0108_Tools_OS_netdata.md)、Prometheus 等监控系统更直观；sar
的优势是**零额外部署、已在系统里**。

## 常见问题

1.  **`Cannot open /var/log/sysstat/saXX`**：没有开启历史采集，或日期文件不存在。
2.  **`%ifutil` 一直为 0**：虚拟网卡（无速率信息）、`ethtool` 读不到速度；改看 `rxkB/s`。
3.  **容器网卡**：每个 `veth` 都会列出，使用 `--iface` 过滤。
4.  **sar 与 ifconfig/`ip -s link` 数据不同**：采样间隔不同，sar 是**速率**，`ip -s`
    是累计值。
5.  **想查看更细的时间粒度**：缩短采集周期，或实时 `sar -n DEV 1`。
6.  **重传率偏高但应用正常**：可能是长距离/无线链路的正常现象，对比基线，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [sar](0048_Tools_Networks_sar.md)
  - [网络性能工具](0106_Tools_Networks_PerformanceTools.md)
  - [ss 详解](0328_Tools_Networks_ss_Detail.md)
  - [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)
