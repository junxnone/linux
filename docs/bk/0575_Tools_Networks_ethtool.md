-----

| Title     | Tools Networks ethtool                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:10:36Z`                               |
| Updated @ | `2026-12-06T03:10:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/575) |

-----

# ethtool

`ethtool`
查看和配置**以太网卡的物理与驱动层参数**：链路速率与双工、自协商、offload（TSO/GSO/GRO）、环形缓冲区、多队列、WOL、统计计数器。网络排错时判断"是不是网卡/网线/对端的问题"。IP
层配置见 [ip 命令](0190_Tools_Networks_ip.md)。

## 查看

``` bash
ethtool eth0                  # 速率、双工、自协商、链路是否 up
# Speed: 1000Mb/s  Duplex: Full  Auto-negotiation: on  Link detected: yes
ethtool -i eth0               # 驱动、固件版本、总线地址
ethtool -S eth0               # 详细统计（rx_errors、rx_missed、tx_timeout …）
ethtool -g eth0               # 环形缓冲区大小（当前 / 最大）
ethtool -k eth0               # offload 功能开关
ethtool -l eth0               # 队列（通道）数
ethtool -c eth0               # 中断合并参数
ethtool -m eth0               # 光模块 DOM 信息（光功率、温度）
ethtool -P eth0               # 永久 MAC 地址
```

## 配置

``` bash
sudo ethtool -s eth0 speed 1000 duplex full autoneg off     # 强制速率（两端需一致）
sudo ethtool -s eth0 wol g                                   # 开启魔术包唤醒
sudo ethtool -G eth0 rx 4096 tx 4096                         # 增大环形缓冲，减少丢包
sudo ethtool -K eth0 tso off gso off gro off                 # 关闭 offload（排错 / 抓包时）
sudo ethtool -L eth0 combined 8                              # 设置队列数
sudo ethtool -C eth0 adaptive-rx on                          # 自适应中断合并
sudo ethtool -p eth0 5                                       # 让网口灯闪 5 秒，找端口
```

这些设置**重启后丢失**，需要写入 NetworkManager/networkd/udev 规则或
`/etc/network/interfaces` 的 `post-up`。

## 排错指南

| 现象                            | 查看                                   | 可能原因                                                              |
| ----------------------------- | ------------------------------------ | ----------------------------------------------------------------- |
| 速率只有 100M                     | `ethtool eth0` 的 Speed               | 网线差、对端协商问题                                                        |
| 链路抖动                          | `dmesg \| grep -i link`、`ethtool -S` | 网线/光模块/交换机口                                                       |
| `rx_dropped` / `rx_missed` 增长 | `ethtool -S`                         | 环形缓冲太小、CPU 处理不过来，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)       |
| `rx_crc_errors`               | `ethtool -S`                         | 线缆或电气问题                                                           |
| 抓包看到超大包                       | `ethtool -k`                         | GRO/TSO 导致抓到的包比 MTU 大，见 [tcpdump](0273_Tools_Networks_tcpdump.md) |

## 包的路径

``` mermaid
flowchart LR
    A["网线 光纤"] --> B["PHY 协商速率"]
    B --> C["网卡 DMA 环形缓冲 RX ring"]
    C --> D["中断合并 NAPI"]
    D --> E["内核协议栈"]
    E --> F["应用"]
```

图中：ethtool 能调整的是 PHY 协商、环形缓冲、中断合并、offload 等前半段；其后路径见 [网络设备与
NAPI](0403_Linux_Kernel_Network_NAPI.md)。

## Reference

  - `man ethtool`
