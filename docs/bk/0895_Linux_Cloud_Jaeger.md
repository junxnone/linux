-----

| Title     | Linux Cloud Jaeger                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:19Z`                               |
| Updated @ | `2026-12-06T04:55:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/895) |

-----

# Jaeger 链路追踪

**Jaeger**（CNCF
毕业项目）是**分布式链路追踪系统**：记录一个请求**穿过多个微服务**的调用链（Trace/Span），展示**耗时分布、依赖拓扑、错误点**，用于定位延迟与故障根因。现版本原生接收
**OTLP**，常与 [OpenTelemetry](0894_Linux_Cloud_OTel.md) 搭配。

## 概念

``` mermaid
flowchart TD
    A["Trace 一次请求 Trace ID"] --> B["Span gateway 120ms"]
    B --> C["Span order-svc 90ms"]
    C --> D["Span db query 40ms"]
    C --> E["Span payment-svc 35ms 错误"]
```

图中：Trace 是 Span 的树；每个 Span 含**操作名、起止时间、标签（tags）、日志事件、父 Span**；通过上下文头（W3C
`traceparent`）跨服务传递 ID。

## 部署（all-in-one 体验）

``` bash
docker run -d --name jaeger -p 16686:16686 -p 4317:4317 -p 4318:4318 jaegertracing/all-in-one:1.57
# UI：http://localhost:16686 ；应用/Collector 发送 OTLP 到 4317(gRPC) 或 4318(HTTP)
```

生产架构：

``` mermaid
flowchart LR
    A["应用 OTel SDK"] -->|OTLP| B["OTel Collector 或 Jaeger Collector"]
    B --> C["存储 Elasticsearch OpenSearch Cassandra ClickHouse Badger"]
    D["Jaeger Query UI"] --> C
    B -.可选.-> K["Kafka 缓冲"]
    K --> I["Jaeger Ingester"] --> C
```

图中：Collector 接收并写入存储，Query 服务提供 UI/API；高流量用 Kafka 解耦。Kubernetes 用
**Jaeger Operator** 或 Helm。

## 使用 UI 排错

| 操作                                                                      | 作用                                |
| ----------------------------------------------------------------------- | --------------------------------- |
| 按服务/操作/标签/耗时过滤（`error=true`、`http.status_code=500`、`minDuration=500ms`） | 找出慢/错请求                           |
| 查看 Trace 时间线（甘特图）                                                       | 发现**串行/并行**、**长尾 Span**、**重试与扇出** |
| **Trace 对比（compare）**                                                   | 对比正常与慢请求差异                        |
| **依赖图（DAG）**                                                            | 服务拓扑与调用量                          |
| Span 日志与标签                                                              | SQL、URL、异常栈、用户 ID                 |
| 从指标跳转                                                                   | Grafana 指标异常 → exemplar → Trace   |

典型发现：**N+1 查询**（一堆重复 DB
span）、**串行调用本可并行**、**某下游超时重试放大**、**未使用缓存**、**跨区调用延迟**。对应系统层排查见
[排错流程](0302_Linux_Perf_Troubleshooting.md)。

## 与指标/日志

  - **指标告诉你"哪里异常"**（Prometheus 告警，见 [Prometheus 与
    Grafana](0630_Linux_Ops_Prometheus.md)），**链路告诉你"慢在哪一跳"**，**日志告诉你"为什么"**。
  - 日志含 `trace_id`，在 Loki/ELK 里按 ID 查，见 [集中日志 Loki 与
    ELK](0588_Tools_OS_LogCentral.md)。
  - **Tempo**（Grafana）是更便宜的 Trace 后端（对象存储 + Trace ID 查询），与 Jaeger 同类。

## 采样与成本

| 策略           | 说明                           |
| ------------ | ---------------------------- |
| 概率采样（1%–10%） | 简单；Jaeger 的**远程采样**可动态下发     |
| **自适应采样**    | 按操作限速                        |
| **尾部采样**     | 在 OTel Collector 做：错误/慢请求全保留 |
| 存储保留         | 3–7 天热数据，ES ILM 管理索引         |
| 降低基数         | 避免把高基数值（用户 ID）放在 Span 名；用标签  |

## 排错

| 现象               | 原因                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------- |
| UI 看不到 Trace     | 应用未发送（端点/协议 4317 vs 4318）、采样率为 0、Collector 防火墙，见 [防火墙](0271_Tools_Networks_Firewall.md) |
| Trace 断裂（只有部分服务） | 某服务**未传播上下文**（头被网关丢弃、异步消息队列没带 header）                                                   |
| 时间错乱             | 主机时钟不同步，见 [NTP 与 chrony](0280_Tools_OS_chrony.md)                                       |
| ES 写入慢           | 分片/索引策略、批量大小                                                                            |
| Span 太多太大        | 限制属性数量、日志大小                                                                             |

## Reference

  - [Jaeger](https://www.jaegertracing.io/docs/)
