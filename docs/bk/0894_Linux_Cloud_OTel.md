-----

| Title     | Linux Cloud OTel                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:12Z`                               |
| Updated @ | `2026-12-07T03:41:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/894) |

-----

# OpenTelemetry

**OpenTelemetry（OTel）** 是 CNCF 的**可观测性统一标准**：统一的 **API、SDK、数据模型（OTLP）和
Collector**，采集
**Traces（链路）、Metrics（指标）、Logs（日志）**，与后端（Prometheus、Jaeger、Tempo、Loki、Elastic、商业
APM）解耦。

## 架构

``` mermaid
flowchart LR
    A["应用 OTel SDK 自动插桩 或 手动埋点"] -->|OTLP gRPC 4317 HTTP 4318| B["OTel Collector receivers processors exporters"]
    C["主机 容器 基础设施 hostmetrics filelog"] --> B
    B --> D["Jaeger Tempo 链路"]
    B --> E["Prometheus Mimir 指标"]
    B --> F["Loki Elasticsearch 日志"]
```

图中：应用把遥测数据通过 **OTLP** 发给 **Collector**，Collector
做**批处理、采样、过滤、加标签**后分发到不同后端，更换后端无需改应用。

## 三类信号

| 信号                | 说明                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Trace**         | 一次请求跨服务的调用树：**Span**（操作、耗时、属性、状态）+ **Trace ID/Span ID**，见 [Jaeger 链路追踪](0895_Linux_Cloud_Jaeger.md) |
| **Metric**        | 数值时间序列：Counter、Gauge、Histogram，见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md)               |
| **Log**           | 结构化日志，带 `trace_id` 关联，见 [集中日志 Loki 与 ELK](0588_Tools_OS_LogCentral.md)                              |
| Baggage / Context | 跨服务传播（W3C `traceparent` 头）                                                                          |

## 零代码自动插桩

``` bash
# Python
pip install opentelemetry-distro opentelemetry-exporter-otlp ; opentelemetry-bootstrap -a install
OTEL_SERVICE_NAME=orders OTEL_EXPORTER_OTLP_ENDPOINT=http://collector:4317 OTEL_TRACES_SAMPLER=parentbased_traceidratio OTEL_TRACES_SAMPLER_ARG=0.1 opentelemetry-instrument python app.py
# Java：java -javaagent:opentelemetry-javaagent.jar -Dotel.service.name=orders -jar app.jar
# Node：node --require @opentelemetry/auto-instrumentations-node/register app.js
# Go/ C++/ Rust：库 + 手动；Go 可用 eBPF 自动插桩（Beyla / otel-go-instrumentation），见 [eBPF 可观测 Cilium 与 Pixie](0896_Linux_Cloud_eBPFObs.md)
```

手动 Span（Python）：

``` python
from opentelemetry import trace
tracer = trace.get_tracer(__name__)
with tracer.start_as_current_span("charge") as span:
    span.set_attribute("order.id", oid); span.add_event("card.validated")
```

## Collector 配置

``` yaml
receivers: { otlp: { protocols: { grpc: {}, http: {} } }, hostmetrics: { scrapers: { cpu: {}, memory: {}, disk: {}, network: {} } } }
processors: { batch: {}, memory_limiter: { limit_mib: 512, check_interval: 1s }, tail_sampling: { policies: [{ name: errors, type: status_code, status_code: { status_codes: [ERROR] } }] } }
exporters: { otlp/tempo: { endpoint: tempo:4317, tls: { insecure: true } }, prometheusremotewrite: { endpoint: http://mimir/api/v1/push }, loki: { endpoint: http://loki:3100/loki/api/v1/push } }
service: { pipelines: { traces: { receivers: [otlp], processors: [memory_limiter, tail_sampling, batch], exporters: [otlp/tempo] },
                        metrics: { receivers: [otlp, hostmetrics], processors: [batch], exporters: [prometheusremotewrite] } } }
```

部署形态：**Agent（DaemonSet/Sidecar）** 就近收集 + **Gateway（集中集群）** 做重处理；K8s 用
**OpenTelemetry Operator** 自动注入。

## 采样

| 策略             | 说明                                              |
| -------------- | ----------------------------------------------- |
| Head（头部）采样     | 入口随机按比例（`traceidratio`），便宜但会丢掉罕见错误              |
| **Tail（尾部）采样** | Collector 等整条 trace 完成后按**错误/延迟**决定保留，需要缓存与会话亲和 |
| 全量             | 开发环境                                            |

## 实践要点

1.  统一 **`service.name`、环境、版本**等资源属性。
2.  日志里输出 `trace_id`，实现三类信号跳转。
3.  控制**属性基数**与 span 数量，避免成本爆炸。
4.  敏感信息脱敏（Collector `attributes`/`redaction` 处理器）。
5.  先上自动插桩，再对关键路径补手动 span。
6.  与告警结合，见 [告警与通知](0633_Linux_Ops_Alerting.md)。

## Reference

  - [OpenTelemetry](https://opentelemetry.io/docs/)
