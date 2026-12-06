-----

| Title     | Linux Perf CasePacketLoss                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:45Z`                               |
| Updated @ | `2026-12-06T03:33:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/695) |

-----

# 网络丢包案例

**现象**：服务间调用偶发超时，`ping` 有 2%
丢包。目标：定位**丢在哪一层**：对端、链路、网卡、内核队列、防火墙，还是应用。基础见
[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。

## 第 1 步：确认与量化

``` bash
ping -c 200 -i 0.2 10.0.0.5 | tail -3                  # 丢包率与抖动
mtr -rwc 100 10.0.0.5                                  # 逐跳丢包，见 [ping traceroute mtr](0267_Tools_Networks_ping.md)
ss -ti dst 10.0.0.5 | grep -E 'retrans|rtt'            # TCP 重传
nstat -az | grep -Ei 'TcpRetransSegs|TcpExtTCPLostRetransmit|TcpExtListenDrops|TcpExtTCPTimeouts'
sar -n ETCP,TCP 1 5
```

## 第 2 步：本机网卡与内核层

``` bash
ip -s link show eth0                                   # RX/TX errors dropped overrun
ethtool -S eth0 | grep -Ei 'drop|miss|err|fifo|crc'    # 网卡驱动统计，见 [ethtool](0575_Tools_Networks_ethtool.md)
cat /proc/net/softnet_stat                             # 第 2 列 dropped，第 3 列 time_squeeze（每 CPU）
netstat -s | grep -Ei 'pruned|collapsed|overflow|drop'
sudo tc -s qdisc show dev eth0                         # qdisc 丢包 overlimits
sudo iptables -L -v -n | grep -i drop ; sudo nft list ruleset | grep -i counter
sudo conntrack -S                                      # 见 [conntrack 排查](0666_Linux_Perf_Conntrack.md)
dmesg -T | grep -Ei 'nf_conntrack|link is down|tx timeout'
```

| 计数器                                  | 含义与方向                                                                                                      |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `rx_missed_errors` / `rx_dropped` 增长 | 网卡 RX ring 满，CPU 处理不过来：增大 ring（`ethtool -G`）、增加队列与中断绑定，见 [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md) |
| `rx_crc_errors`                      | 线缆/光模块问题                                                                                                   |
| `softnet_stat` dropped               | `netdev_max_backlog` 太小                                                                                    |
| `qdisc ... dropped`                  | 发送队列拥塞，检查 [tc 流量控制](0578_Tools_Networks_tc.md)                                                             |
| `ListenDrops/ListenOverflows`        | 应用 accept 太慢，`somaxconn`，见 [TCP 调优与 BBR](0662_Linux_Perf_TCPBBR.md)                                        |
| `nf_conntrack: table full`           | 连接跟踪表满                                                                                                     |
| iptables DROP 计数                     | 防火墙规则误杀，见 [防火墙](0271_Tools_Networks_Firewall.md)                                                           |

## 第 3 步：抓包确认

``` bash
sudo tcpdump -i eth0 -nn host 10.0.0.5 -w a.pcap          # 两端同时抓包
# 对比：发送端发出了但接收端没收到 → 丢在中间链路/设备
# 接收端收到但应用没处理 → 内核/应用
```

两端抓包对比是定位"丢在谁那边"的关键，分析见 [tcpdump
排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)、[Wireshark](0274_Tools_Networks_Wireshark.md)。丢包追踪：

``` bash
sudo dropwatch -l kas                                      # 显示内核丢包位置
sudo perf record -e skb:kfree_skb -a -g -- sleep 10 ; sudo perf script | head   # 哪个函数丢包
sudo bpftrace -e 'tracepoint:skb:kfree_skb { @[ksym(args->location)] = count(); }'
```

## 定位决策

``` mermaid
flowchart TD
    A["应用超时 ping 丢包"] --> B["mtr 看 逐跳丢包"]
    B -->|某一跳起丢包| C["网络设备 或 链路 联系网络团队"]
    B -->|只在最后一跳| D["对端主机 查对端 ethtool softnet conntrack"]
    B -->|本机出口就丢| E["本机 网卡 qdisc iptables conntrack"]
    E --> F["两端 tcpdump 对比 dropwatch 找内核丢包点"]
```

图中：mtr 的逐跳丢包能区分链路与主机；注意中间设备对 ICMP 限速会造成**假丢包**（后续跳不丢就是假的）。

## 案例结果

`ethtool -S` 显示 `rx_missed_errors` 持续增长，`mpstat` 发现单核 `%soft`
100%：网卡只启用了 1 个队列。执行 `ethtool -L eth0 combined 8`
并绑定中断后，丢包消失。

## 常见根因

  - 网卡队列/ring 太小、中断集中在单核。
  - 突发流量（microburst）超过交换机缓冲，端口出队列丢包（用交换机计数器确认）。
  - MTU 不一致导致大包被丢弃（`ping -M do -s 1472`）。
  - 防火墙/conntrack 限制，云安全组限速、实例带宽/PPS 上限。
  - 虚拟网卡（virtio/veth）宿主 CPU 争抢。
  - 应用 `accept` 队列溢出。

## Reference

  - [Monitoring and Tuning the Linux Networking
    Stack](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-receiving-data/)
