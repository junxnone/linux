-----

| Title     | Linux Perf Offload                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:48Z`                               |
| Updated @ | `2026-12-06T03:28:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/664) |

-----

# TSO GSO GRO 卸载

高速网络中，每个以太网帧（1500 字节）都经过协议栈，开销巨大。**卸载（offload）** 让网卡或内核合并/拆分数据包，**降低每字节的
CPU 开销**。

## 常见卸载

| 缩写                                | 全称                           | 方向 | 作用                                         |
| --------------------------------- | ---------------------------- | -- | ------------------------------------------ |
| **TSO**                           | TCP Segmentation Offload     | 发送 | 协议栈交给网卡一个**大包（最大 64KB）**，由网卡硬件切成 MTU 大小的分段 |
| **GSO**                           | Generic Segmentation Offload | 发送 | TSO 的**软件版**：在进入驱动前才分段，对不支持 TSO 的设备/协议也有效  |
| **GRO**                           | Generic Receive Offload      | 接收 | 内核把属于同一流的小包**合并**成大包再交协议栈                  |
| **LRO**                           | Large Receive Offload        | 接收 | 硬件合并，会破坏转发/桥接，通常关闭                         |
| **TX/RX checksum**                | 校验和卸载                        | 收发 | 网卡计算/校验                                    |
| **UFO/USO**                       | UDP 分段                       | 发送 | UDP 大包                                     |
| **VLAN offload / tunnel offload** | VLAN/VXLAN 封装                | 收发 |                                            |

``` mermaid
flowchart LR
    A["应用 write 64KB"] --> B["TCP 层生成大 skb"]
    B --> C{"网卡支持 TSO"}
    C -->|是| D["网卡硬件分成多个 1460B 帧"]
    C -->|否| E["GSO 在驱动前软件分段"]
    F["收到多个小帧"] --> G["GRO 合并成大包"] --> H["协议栈一次处理"]
```

图中：发送方向把"切分"推迟到离网卡最近处，接收方向把"合并"提前，使协议栈处理的包数大幅减少。

## 查看与设置

``` bash
ethtool -k eth0 | grep -E 'segmentation|offload|checksum|scatter|receive'
sudo ethtool -K eth0 tso off gso off gro off        # 关闭（排错/特定场景）
sudo ethtool -K eth0 gro on rx-gro-list on
sudo ethtool -K eth0 lro off
```

## 对抓包与排错的影响

`tcpdump` 在**协议栈之上（GRO 之后/GSO 之前）**抓包，所以会看到**远大于 MTU 的包**（如
64KB），或"校验和错误"（因为校验和尚未计算）：

``` bash
sudo tcpdump -i eth0 -nn 'tcp' -vv | head          # 看到 length 65226 是正常现象
sudo ethtool -K eth0 tso off gso off gro off       # 抓包前关闭，才能看到真实线上帧
```

在 [tcpdump](0273_Tools_Networks_tcpdump.md) 的校验和错误多是假象（`cksum incorrect`
因 TX checksum offload）。如果要看真实线上帧用交换机镜像或旁路 tap。

## 何时关闭

| 场景             | 建议                                                                             |
| -------------- | ------------------------------------------------------------------------------ |
| 路由器/网桥/转发/虚拟交换 | **关闭 LRO**；GRO 对转发要谨慎，内核已处理（`gro_fwd`）；见 [路由与 NAT](0272_Tools_Networks_NAT.md) |
| 低延迟            | 关闭 GRO 可降低合并等待，但 CPU 上升                                                        |
| 抓包分析           | 临时关闭                                                                           |
| 虚拟机、overlay    | 保持开启，且开启隧道卸载                                                                   |
| 排查"网卡驱动 bug"   | 逐个关闭 TSO/GSO 对比                                                                |

## 性能影响

高吞吐（10Gbps+）下关闭 TSO/GRO 通常使 **CPU 使用翻倍**，吞吐下降。可通过 `perf top`/`mpstat` 的
`%soft` 判断，见 [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md)。MTU 与
jumbo frame（9000）可进一步减少包率。

## 统计

``` bash
nstat -az | grep -Ei 'GRO|TSO|Segs'
ethtool -S eth0 | grep -Ei 'tso|gro|lro|csum'
cat /proc/net/softnet_stat
```

## Reference

  - [内核文档
    segmentation-offloads](https://docs.kernel.org/networking/segmentation-offloads.html)
