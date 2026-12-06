-----

| Title     | Linux Perf Conntrack                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:02Z`                               |
| Updated @ | `2026-12-06T03:29:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/666) |

-----

# conntrack 排查

**conntrack（连接跟踪）** 是 netfilter 为每个连接（含 UDP/ICMP
伪连接）维护状态的表，NAT、有状态防火墙、Docker/Kubernetes
Service 都依赖它。表满了会**丢新连接**，是高并发服务器和 K8s 节点最典型的网络故障之一。原理见 [netfilter 与
iptables](0400_Linux_Kernel_Network_netfilter.md)、[路由与
NAT](0272_Tools_Networks_NAT.md)。

## 症状

``` text
nf_conntrack: table full, dropping packet
```

  - 偶发超时、新连接建立失败，已有连接正常。
  - 内核日志（`dmesg`）出现 `table full`；`conntrack -S` 的 `insert_failed`、`drop`
    增长。

## 查看

``` bash
sudo conntrack -L | head                          # 连接表（apt install conntrack）
sudo conntrack -L -p tcp --state ESTABLISHED | wc -l
sudo conntrack -C                                 # 当前条目数
cat /proc/sys/net/netfilter/nf_conntrack_count    # 当前
cat /proc/sys/net/netfilter/nf_conntrack_max      # 上限
sudo conntrack -S                                 # 每 CPU 统计：found insert insert_failed drop early_drop
sudo conntrack -L -s 10.0.0.5 ; sudo conntrack -E     # 按源 IP / 实时事件
```

使用率 = `count / max`，持续 \> 80% 就要处理。

## 状态与超时

| TCP 状态                | 默认超时         | 说明                 |
| --------------------- | ------------ | ------------------ |
| ESTABLISHED           | 5 天（432000s） | **默认非常长**，空闲连接长期占表 |
| TIME\_WAIT            | 120 s        | 短连接密集时数量巨大         |
| SYN\_RECV             | 60 s         | SYN flood          |
| UDP（unreplied/stream） | 30 s / 120 s | DNS、QUIC           |

``` bash
sysctl -a | grep nf_conntrack_.*timeout
```

## 调优

``` bash
sudo sysctl -w net.netfilter.nf_conntrack_max=1048576
echo 262144 | sudo tee /sys/module/nf_conntrack/parameters/hashsize     # 哈希桶 ≈ max/4~8
sudo sysctl -w net.netfilter.nf_conntrack_tcp_timeout_established=86400
sudo sysctl -w net.netfilter.nf_conntrack_tcp_timeout_time_wait=30
sudo sysctl -w net.netfilter.nf_conntrack_buckets=262144
```

每个条目约 300 字节，100 万条 ≈ 300MB 内核内存，见
[slabtop](0317_Tools_OS_slabtop.md)（`nf_conntrack`）。

## 排查流程

``` mermaid
flowchart TD
    A["新连接失败 或 超时"] --> B["dmesg 是否有 table full"]
    B --> C["conntrack -C 与 nf_conntrack_max 对比"]
    C --> D{"接近上限"}
    D -->|是| E["按状态 源 IP 端口 统计占用大户"]
    E --> F["调高 max 缩短 timeout 或 绕过 conntrack"]
    D -->|否| G["检查 insert_failed 哈希冲突 端口耗尽 SNAT 冲突"]
```

图中：先确认表是否满，再看谁占用；`insert_failed` 非零但表未满，常是 NAT **源端口耗尽/冲突**。

``` bash
sudo conntrack -L 2>/dev/null | awk '{print $4}' | sort | uniq -c | sort -rn      # 按协议/状态
sudo conntrack -L 2>/dev/null | grep -o 'src=[0-9.]*' | sort | uniq -c | sort -rn | head
```

## 绕过 conntrack（NOTRACK）

对高流量、无需 NAT 与状态的服务（DNS 服务器、负载均衡数据面、本地 loopback），用 raw 表跳过跟踪，降低开销：

``` bash
sudo iptables -t raw -A PREROUTING -p udp --dport 53 -j NOTRACK
sudo iptables -t raw -A OUTPUT -p udp --sport 53 -j NOTRACK
# nftables: nft add rule inet raw prerouting udp dport 53 notrack
```

## 常见原因

  - 大量短连接（爬虫、监控、DNS）、未启用 keepalive。
  - SYN flood / UDP flood 攻击，防护见 [防火墙](0271_Tools_Networks_Firewall.md)。
  - Kubernetes `kube-proxy` iptables 模式的 Service，节点承载大量连接。
  - NAT 网关（SNAT）源端口范围不足。

## Reference

  - [Netfilter conntrack
    调优](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
