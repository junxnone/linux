-----

| Title     | Tools OS PTP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:12:33Z`                               |
| Updated @ | `2026-12-07T04:05:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/591) |

-----

# PTP 精确时间

**PTP（Precision Time Protocol，IEEE 1588）** 在局域网内实现**亚微秒级**时间同步，比
NTP（毫秒级）高三个数量级，用于金融交易、电信 5G、工业控制、音视频同步、分布式测量。NTP 见 [NTP 与
chrony](0280_Tools_OS_chrony.md)。

## 精度对比

| 协议             | 典型精度      | 条件       |
| -------------- | --------- | -------- |
| NTP（互联网）       | 1–50 ms   | 软件时间戳    |
| NTP（局域网）       | 0.1–1 ms  |          |
| PTP（软件时间戳）     | 10–100 µs |          |
| PTP（**硬件时间戳**） | 10–100 ns | 网卡、交换机支持 |

关键在**硬件时间戳**：在网卡 PHY/MAC 层的数据包进出时刻打戳，避免协议栈处理的不确定延迟。

## 工作原理

``` mermaid
sequenceDiagram
    participant M as 主时钟 Master
    participant S as 从时钟 Slave
    M->>S: Sync 记录发送时刻 t1
    M->>S: Follow_Up 携带 t1
    S->>M: Delay_Req 记录发送时刻 t3
    M->>S: Delay_Resp 携带接收时刻 t4
```

图中：从时钟记录 Sync 到达时刻 t2、发出 Delay\_Req 时刻 t3，结合 t1、t4 计算时钟偏移和路径延迟。

$$offset = \\frac{(t\_2 - t\_1) - (t\_4 - t\_3)}{2},\\quad delay =
\\frac{(t\_2 - t\_1) + (t\_4 - t\_3)}{2}$$

其中：

  - $t\_1$ 为主时钟发送 Sync 的时刻；
  - $t\_2$ 为从时钟收到 Sync 的时刻；
  - $t\_3$ 为从时钟发送 Delay\_Req 的时刻；
  - $t\_4$ 为主时钟收到 Delay\_Req 的时刻；
  - $offset$ 为从相对主的时钟偏差，$delay$ 为单向网络延迟（假设链路对称）。

## linuxptp

``` bash
sudo apt install linuxptp ethtool
ethtool -T eth0                         # 查看时间戳能力
# Capabilities: hardware-transmit hardware-receive hardware-raw-clock
# PTP Hardware Clock: 0                 → /dev/ptp0
sudo ptp4l -i eth0 -m -H                # -H 硬件时间戳，-m 输出到终端
sudo ptp4l -i eth0 -m -S                # -S 软件时间戳
sudo phc2sys -s eth0 -c CLOCK_REALTIME -O 0 -m    # 把 PTP 硬件时钟同步到系统时钟
pmc -u -b 0 'GET CURRENT_DATA_SET'      # 管理查询
```

| 组件        | 作用                                      |
| --------- | --------------------------------------- |
| `ptp4l`   | PTP 协议实现，同步网卡上的 PHC（PTP Hardware Clock） |
| `phc2sys` | 在 PHC 与系统时钟之间同步                         |
| `ts2phc`  | 用外部脉冲/GPS 校准 PHC                        |
| `pmc`     | 管理客户端                                   |
| BMCA      | 最佳主时钟算法，自动选举 Grandmaster                |

## 部署要点

  - **链路**：网卡支持硬件时间戳；交换机最好是 **PTP 透明时钟/边界时钟**，以补偿交换机驻留时间。
  - **源**：Grandmaster 通常接 GPS/北斗/原子钟。
  - **协议配置**：Profile（默认、电信 G.8275.1、电力 C37.238），domain，传输（L2 或 UDP）。
  - **监控**：`ptp4l` 输出的 `rms`、`max`，目标 \< 100 ns。

## 常见问题

| 问题                   | 处理                                                                                  |
| -------------------- | ----------------------------------------------------------------------------------- |
| 无 `/dev/ptp0`        | 网卡/驱动不支持 PHC，只能软件时间戳                                                                |
| `master offset` 大幅抖动 | 非对称链路、交换机不支持、CPU 节能引起延迟，关闭 C-state，见 [CPU governor 调优](0646_Linux_Perf_Governor.md) |
| 系统时间跳变               | `phc2sys` 需正确配置，避免与 chrony 同时调整系统时钟                                                 |
| 同时使用 NTP             | 二选一调整系统时钟，或让 chrony 用 PHC 作为参考时钟（`refclock PHC /dev/ptp0`）                          |

## Reference

  - [linuxptp](https://linuxptp.sourceforge.net/)
  - IEEE 1588-2019
