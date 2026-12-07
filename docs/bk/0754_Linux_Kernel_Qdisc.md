-----

| Title     | Linux Kernel Qdisc                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:43Z`                               |
| Updated @ | `2026-12-07T03:53:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/754) |

-----

# qdisc 队列规则

**qdisc（queueing discipline）** 是网络设备发送路径上的**队列与调度算法**：协议栈把包交给
qdisc，由它决定**何时、按什么顺序**交给网卡驱动。流量控制命令见 [tc
流量控制](0578_Tools_Networks_tc.md)，本文看内核机制。

## 位置

``` mermaid
flowchart LR
    A["TCP UDP IP 层 dev_queue_xmit"] --> B["qdisc 入队 enqueue 分类 丢弃 整形"]
    B --> C["qdisc 出队 dequeue 调度 pacing"]
    C --> D["驱动 TX ring 网卡"]
    D --> E["TX 完成中断 BQL 反馈"]
```

图中：出站包先入 qdisc，再由 `qdisc_run` 出队送到驱动；**BQL**（Byte Queue Limits）限制驱动 TX
ring 里的字节数，把排队**留在 qdisc**（可管理）而不是硬件队列（不可控），减少延迟。

## 分类

| 类型                | 说明                    | 例子                                                      |
| ----------------- | --------------------- | ------------------------------------------------------- |
| **无类（classless）** | 一个队列，整体调度             | `pfifo_fast`、`fq_codel`、`fq`、`tbf`、`sfq`、`netem`、`cake` |
| **有类（classful）**  | 内部有多个类，可挂子 qdisc 与过滤器 | `htb`、`prio`、`hfsc`、`drr`、`mq`                          |
| 特殊                | 多队列                   | `mq`（每个硬件队列一个子 qdisc）、`mqprio`                          |
| ingress           | 入站处理（`clsact`）        | 用于 tc BPF、police                                        |

``` bash
tc qdisc show dev eth0
tc -s qdisc show dev eth0                  # 统计：sent、dropped、overlimits、requeues、backlog
sysctl net.core.default_qdisc              # 新设备默认：fq_codel（systemd 常设 fq 或 fq_codel）
sudo tc qdisc replace dev eth0 root fq_codel
tc -s class show dev eth0
```

## 主要算法

| qdisc          | 目标                   | 要点                                                                         |
| -------------- | -------------------- | -------------------------------------------------------------------------- |
| `pfifo_fast`   | 旧默认                  | 3 个优先级 FIFO，按 TOS 分带，**易 bufferbloat**                                     |
| **`fq_codel`** | **抗 bufferbloat**，公平 | **FQ**：每流独立队列，流间公平（避免大流压制小流）；**CoDel**：监测队列**驻留时间**，超目标（5ms）就丢包/ECN，让队列保持短 |
| **`fq`**       | 公平 + **pacing**      | 按 `sk_pacing_rate` 精确发包，**BBR 必需**                                         |
| `cake`         | 家用网关一体化              | 整形 + FQ + 主机公平 + ACK 过滤，一条命令                                               |
| `tbf`          | 限速                   | 令牌桶                                                                        |
| `htb`          | 分层带宽                 | 保证 rate、可借用 ceil                                                           |
| `netem`        | 模拟网络                 | 延迟、丢包、乱序                                                                   |
| `mq`           | 多队列                  | 多核网卡每队列独立，减少锁竞争                                                            |

## bufferbloat 与 CoDel

大缓冲 + 基于丢包的拥塞控制 → 队列被填满，延迟飙升到几百毫秒（即使带宽很高）。

$$T\_{queue} = \\frac{Q}{R}$$

其中：

  - $T\_{queue}$ 为队列引入的排队延迟；
  - $Q$ 为队列中积压的字节数；
  - $R$ 为链路速率（字节/秒）。

例：1MB 缓冲在 10Mbit/s 链路上就是 800 ms 延迟。CoDel 以**排队时间**而非队列长度为控制变量，自动适应不同速率。

## 测试与调优

``` bash
# 在瓶颈链路上限速并启用 fq_codel/cake，对比 ping 延迟
sudo tc qdisc replace dev eth0 root cake bandwidth 90mbit
ping 8.8.8.8 &  iperf3 -c server -t 30            # 对比 loaded latency；也可用 flent / waveform bufferbloat 测试
tc -s qdisc show dev eth0 | grep -E 'dropped|requeues|backlog'
sudo bpftrace -e 'tracepoint:qdisc:qdisc_dequeue { @[args->ifindex] = count(); }'
cat /sys/class/net/eth0/queues/tx-0/byte_queue_limits/{limit,inflight}
```

| 观察            | 含义                         |
| ------------- | -------------------------- |
| `dropped` 增加  | qdisc 主动丢包（拥塞管理，正常 AQM 行为） |
| `requeues`    | 驱动忙，重新入队，可能需要调 BQL/驱动      |
| `backlog` 持续高 | 出口拥塞                       |
| `overlimits`  | 超速率限制（tbf/htb）             |

## 注意

  - qdisc 只作用于**出站**；入站要 IFB 或 ingress police，见 [tc
    流量控制](0578_Tools_Networks_tc.md)。
  - 虚拟设备（veth、lo）默认 `noqueue`；容器网络整形要在宿主 veth 上设置，见 [veth
    与网桥](0756_Linux_Kernel_VethBridge.md)。
  - TSO/GSO 使包很大，影响整形精度，见 [TSO GSO GRO 卸载](0664_Linux_Perf_Offload.md)。

## Reference

  - [Bufferbloat](https://www.bufferbloat.net/)
  - `man tc`、`man tc-fq_codel`、`man tc-cake`
