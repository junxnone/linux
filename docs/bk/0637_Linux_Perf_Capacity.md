-----

| Title     | Linux Perf Capacity                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:01Z`                               |
| Updated @ | `2026-12-07T03:57:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/637) |

-----

# 容量规划

容量规划回答：**需要多少资源才能在目标负载下满足 SLO，何时需要扩容**。目标是既不浪费，也不被突发流量击垮。

## 流程

``` mermaid
flowchart LR
    A["定义 SLO 延迟 可用性"] --> B["测量当前负载与资源使用"]
    B --> C["压测找出单机容量上限"]
    C --> D["预测业务增长"]
    D --> E["计算所需实例数 加冗余"]
    E --> F["设定告警阈值 与 扩容计划"]
    F --> B
```

图中：容量规划是闭环——测量、压测、预测、扩容、再测量；每次发布或业务变化都应回到压测。

## 关键步骤

| 步骤   | 做法                                                                                     |
| ---- | -------------------------------------------------------------------------------------- |
| 指标   | 业务指标（QPS、订单数）与资源指标（CPU、内存、IO、网络）关联，见 [USE 方法](0300_Linux_Perf_USE.md)                  |
| 基线   | 采集至少数周，识别日周期与高峰，见 [基线与对比](0303_Linux_Perf_Baseline.md)                                 |
| 压测   | 用 [wrk 与 HTTP 压测](0670_Linux_Perf_wrk.md)、`sysbench`、`stress-ng`，找出**拐点**（吞吐不再增长、延迟飙升） |
| 瓶颈   | 找出第一个饱和的资源（CPU/磁盘/网卡/连接数/锁）                                                            |
| 增长预测 | 线性回归或季节性模型（如 Prometheus `predict_linear`）                                              |
| 冗余   | N+1 或 N+2；单可用区故障后仍能承载                                                                  |

## 计算示例

单实例压测在 p99 \< 200ms 条件下最大 800 QPS；预期峰值 6000 QPS；留 30% 余量，并且要容忍 1 台故障：

$$N = \\left\\lceil \\frac{Q\_{peak}}{Q\_{max} \\times (1-h)}
\\right\\rceil + k$$

其中：

  - $Q\_{peak}$ 为预测峰值 QPS（6000）；
  - $Q\_{max}$ 为单实例在 SLO 下的最大 QPS（800）；
  - $h$ 为安全余量比例（0.3）；
  - $k$ 为冗余实例数（1）。

代入：$N = \\lceil 6000 / (800 \\times 0.7) \\rceil + 1 = \\lceil 10.7
\\rceil + 1 = 12$ 台。利用率与延迟关系参见 [Little
定律与排队论](0636_Linux_Perf_LittleLaw.md)。

## 预测趋势

``` text
# Prometheus：预测磁盘 7 天后是否耗尽
predict_linear(node_filesystem_avail_bytes[7d], 7*24*3600) < 0
```

监控见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md)。

## 常见资源的容量点

| 资源        | 注意                                                              |
| --------- | --------------------------------------------------------------- |
| CPU       | 持续 \> 60–70% 要扩容；注意 steal（虚拟机）                                  |
| 内存        | 以 `MemAvailable` 为准，见 [free 与 available](0316_Tools_OS_free.md) |
| 磁盘        | 容量与 IOPS/带宽两个维度；留 20% 空间                                        |
| 网络        | 带宽、PPS、连接数、conntrack 表                                          |
| 文件描述符/连接池 | `ulimit -n`，数据库 `max_connections`                               |
| 云配额       | API 限流、EIP、实例数配额                                                |

## 实践

1.  把容量指标做成仪表盘与**提前量告警**（预计 N 天后耗尽）。
2.  大促前做**全链路压测**与**预案演练**（限流、降级、弹性扩容）。
3.  自动伸缩（HPA、云 ASG）需配合合理的冷启动时间与指标。
4.  定期**复盘**：预测与实际偏差，调整模型，见 [性能问题复盘模板](0639_Linux_Perf_Postmortem.md)。

## Reference

  - 《Systems Performance》第 2 章
  - [Google
    SRE：容量规划](https://sre.google/sre-book/software-engineering-in-sre/)
