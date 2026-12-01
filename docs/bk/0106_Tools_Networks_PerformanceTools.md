-----

| Title     | Tools Networks PerformanceTools                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2020-12-18T12:02:39Z`                               |
| Updated @ | `2026-12-01T07:55:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/106) |

-----

# 网络性能测试工具

测网络性能要分清**测什么**：**带宽（吞吐）、延迟、丢包、抖动**，以及**测的是哪一段**（两台主机之间、端到端的应用、整条链路）。下面的工具各有侧重。

  - [iperf](https://github.com/esnet/iperf)
  - [qperf](https://github.com/rbruenig/qperf)
  - [perfSONAR](https://github.com/perfsonar)

## 工具对比

| 工具                      | 主要测量                    | 特点                                                                                     |
| ----------------------- | ----------------------- | -------------------------------------------------------------------------------------- |
| iperf / iperf3          | TCP / UDP 吞吐，UDP 丢包与抖动  | 最常用，需要两端各运行一个，见《[iperf](/0330_Tools_Networks_iperf)》                                   |
| qperf                   | TCP / UDP / RDMA 的带宽与延迟 | 一条命令同时测带宽和延迟，支持 RDMA                                                                   |
| netperf                 | 吞吐、请求-响应（事务）速率          | 能模拟 TCP\_RR 这类小包往返，贴近 RPC 场景                                                           |
| nuttcp                  | 吞吐、丢包                   | 轻量，支持三方测试                                                                              |
| ping / mtr              | 延迟、丢包、逐跳路径              | 无需对端装软件，见《[ping](/0267_Tools_Networks_ping)》                                           |
| perfSONAR               | 多站点、长期、周期性测量            | 面向科研网/广域网的测量平台，带存储和可视化                                                                 |
| `sar -n DEV` / `ss -ti` | 本机网卡吞吐 / 单连接 TCP 状态     | 不主动发流量，只观察，见《[sar](/0048_Tools_Networks_sar)》《[ss 详解](/0328_Tools_Networks_ss_Detail)》 |

表中三列：「工具」，「主要测量」，「特点」。

## qperf

| Test Case               | Commands                        |
| ----------------------- | ------------------------------- |
| server                  | `qperf`                         |
| tcp latency & bandwidth | `qperf myserver tcp_bw tcp_lat` |
| udp latency & bandwidth | `qperf myserver udp_bw udp_lat` |

更多：

``` bash
qperf myserver rc_bw rc_lat        # RDMA（Reliable Connection）带宽与延迟
qperf myserver -t 30 tcp_bw        # 测 30 秒
qperf myserver -m 64K tcp_bw       # 指定消息大小
```

RDMA 的背景见 [RDMA 与
InfiniBand](https://junxnone.github.io/xwiki/#/0443_Hardware_Network_RDMA)。

## 测试时要注意的

1.  **多条并行流**：单条 TCP 流受窗口和 RTT 限制，往往跑不满高速链路；iperf 用 `-P 8` 开多流；
2.  **窗口大小**：高带宽、高延迟链路需要足够大的窗口。**带宽时延积**决定了需要多大的窗口才能填满管道：

$$ \\text{BDP} = B \\times \\text{RTT} $$

其中：

  - $B$：链路带宽（bit/s）；
  - $\\text{RTT}$：往返时间（s）；
  - $\\text{BDP}$：管道里同时"在途"的数据量（bit，除以 8 得字节）；TCP 窗口小于 BDP
    时跑不满带宽。例：$B=10$ Gbit/s、RTT=10 ms → BDP = 100 Mbit
    ≈ 12.5 MB；

<!-- end list -->

3.  **小包和大包分别测**：小包受 **pps** 限制，大包受带宽限制；
4.  **瓶颈可能在 CPU 或网卡**：测到的数字低时先看 CPU 是否打满（单核软中断）、网卡队列与中断亲和性；
5.  **TCP 与 UDP 结果不同**：TCP 受拥塞控制影响，UDP 打满链路需要自己控制发送速率；
6.  **重复测量、记录环境**：时间段、其他流量、MTU、内核参数，见 opt 库《[基线
    Baseline](https://junxnone.github.io/opt/#/0084_OPT_Method_Baseline)》；
7.  **只测应用层不等于链路性能**：HTTP 压测用 `wrk`/`ab` 等，属于应用性能。

## Reference

  - [iperf3](https://iperf.fr/)
  - [qperf](https://linux.die.net/man/1/qperf)
  - [perfSONAR](https://www.perfsonar.net/)
