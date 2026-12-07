-----

| Title     | Linux Perf NICQueues                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:41Z`                               |
| Updated @ | `2026-12-07T03:58:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/663) |

-----

# 网卡多队列 RSS RPS RFS

单核处理不了 10G/25G/100G 网卡的包率。**多队列 + 分散到多核**是网络高性能的基础：硬件层 **RSS**，软件层
**RPS/RFS/XPS**。包处理路径见 [网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md)。

## 概念

| 技术                                | 层         | 作用                                           |
| --------------------------------- | --------- | -------------------------------------------- |
| **RSS**（Receive Side Scaling）     | 硬件        | 网卡对包头（五元组）做**哈希**，分发到多个接收队列，每个队列对应不同 CPU 的中断 |
| **RPS**（Receive Packet Steering）  | 软件        | 无多队列网卡时，在软中断里按哈希把包投递给其他 CPU 处理               |
| **RFS**（Receive Flow Steering）    | 软件        | 让包被送到**应用线程所在的 CPU**，提高缓存命中                  |
| **aRFS**                          | 硬件加速的 RFS | 网卡支持时，驱动按应用 CPU 自动编程流表                       |
| **XPS**（Transmit Packet Steering） | 发送        | 按 CPU 选择发送队列，降低锁与乱序                          |

``` mermaid
flowchart LR
    A["网线收到包"] --> B["网卡 RSS 哈希 五元组"]
    B --> C["队列 0 中断 CPU0"]
    B --> D["队列 1 中断 CPU1"]
    B --> E["队列 N 中断 CPUN"]
    C --> F["RPS 可选 再分配到其他 CPU"]
    F --> G["RFS 送到 应用所在 CPU"]
    G --> H["协议栈 socket 应用"]
```

图中：硬件哈希保证**同一条流总落在同一队列**（避免乱序），各队列的中断绑定到不同 CPU；软件层可再细分，并尽量让包到应用所在核。

## 查看与设置队列

``` bash
ethtool -l eth0                          # 队列数：Pre-set maximums / Current hardware settings
sudo ethtool -L eth0 combined 8
ethtool -x eth0                          # RSS 哈希函数与间接表
sudo ethtool -X eth0 equal 8             # 均匀分配到前 8 个队列
sudo ethtool -N eth0 rx-flow-hash udp4 sdfn   # UDP 也按端口哈希
cat /proc/interrupts | grep eth0         # 每个队列的中断
ls /sys/class/net/eth0/queues/
```

## RPS / RFS / XPS 配置

``` bash
# RPS：rx-0 队列的软中断可在 CPU 0-7 上处理（十六进制掩码 ff）
echo ff | sudo tee /sys/class/net/eth0/queues/rx-0/rps_cpus
# RFS：全局流表与每队列流数
echo 32768 | sudo tee /proc/sys/net/core/rps_sock_flow_entries
echo 4096  | sudo tee /sys/class/net/eth0/queues/rx-0/rps_flow_cnt
# XPS：tx-0 队列由 CPU 0 使用
echo 1 | sudo tee /sys/class/net/eth0/queues/tx-0/xps_cpus
```

多队列网卡通常**优先用 RSS 并绑中断**；RPS/RFS 主要用于单队列网卡、虚拟网卡（virtio、veth）。

## 绑定中断

``` bash
sudo systemctl stop irqbalance           # 手动绑定时避免被自动调整
for i in $(grep eth0-TxRx /proc/interrupts | awk -F: '{print $1}' | tr -d ' '); do cat /proc/irq/$i/smp_affinity_list; done
echo 2 | sudo tee /proc/irq/123/smp_affinity_list
sudo set_irq_affinity.sh eth0            # 厂商脚本（Intel/Mellanox 提供）
```

详见 [网卡中断绑定](0668_Linux_Perf_NICIRQ.md)、[IRQ
亲和性](0728_Linux_Kernel_IRQAffinity.md)。

## 诊断

``` bash
mpstat -P ALL 1                          # 看是否只有一个核 %soft 很高（队列/哈希不均）
cat /proc/net/softnet_stat               # 每 CPU：第二列 dropped，第三列 time_squeeze
sar -n DEV 1 ; ethtool -S eth0 | grep -E 'rx_queue_.*packets|rx_missed|drop'
perf top -C 3                            # 软中断热点
```

| 现象                        | 处理                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------- |
| 单核 `%soft` 100%           | 增加队列数，改哈希，开 RPS                                                                     |
| 单条大流吞吐低                   | 哈希按流，单流只能用一个队列；用多流或 UDP/多连接                                                         |
| `softnet_stat` dropped 增长 | `net.core.netdev_max_backlog` 调大；增大环形缓冲，见 [ethtool](0575_Tools_Networks_ethtool.md) |
| 乱序/缓存抖动                   | 对齐 RFS，应用绑核                                                                         |

## Reference

  - [内核文档 scaling](https://docs.kernel.org/networking/scaling.html)
