-----

| Title     | Linux Ops Prometheus                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:55Z`                               |
| Updated @ | `2026-12-07T03:56:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/630) |

-----

# Prometheus 与 Grafana

**Prometheus** 是开源**指标监控**系统：按固定间隔\*\*拉取（pull）\*\*各目标的
`/metrics`，存入时序数据库，用 **PromQL** 查询与告警。**Grafana**
负责可视化。二者是云原生监控事实标准。

## 架构

``` mermaid
flowchart LR
    A["目标 node_exporter 应用 /metrics"] -->|HTTP 拉取| B["Prometheus Server TSDB"]
    B --> C["PromQL 查询"]
    C --> D["Grafana 仪表盘"]
    B --> E["告警规则"]
    E --> F["Alertmanager 去重 分组 路由"]
    F --> G["邮件 钉钉 Slack 电话"]
    H["服务发现 静态 文件 K8s Consul"] --> B
```

图中：Prometheus 主动抓取目标暴露的指标；规则触发后交给 **Alertmanager** 汇聚并通知；Grafana 以
Prometheus 作为数据源画图。

## 安装与配置

``` yaml
# prometheus.yml
global:
  scrape_interval: 15s
rule_files: ["rules/*.yml"]
alerting:
  alertmanagers: [{ static_configs: [{ targets: ["localhost:9093"] }] }]
scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["10.0.0.11:9100", "10.0.0.12:9100"]
  - job_name: app
    metrics_path: /metrics
    static_configs: [{ targets: ["10.0.0.21:8000"] }]
```

``` bash
docker run -d -p 9090:9090 -v $PWD/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
docker run -d -p 3000:3000 grafana/grafana
promtool check config prometheus.yml
```

## 指标类型

| 类型        | 说明     | 例                                      |
| --------- | ------ | -------------------------------------- |
| Counter   | 只增不减   | `http_requests_total`                  |
| Gauge     | 可升可降   | `node_memory_MemAvailable_bytes`       |
| Histogram | 分桶分布   | `http_request_duration_seconds_bucket` |
| Summary   | 客户端分位数 |                                        |

## PromQL 示例

``` text
up == 0                                                       # 掉线的目标
rate(node_cpu_seconds_total{mode!="idle"}[5m])                # 每核 CPU 使用率
1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes
rate(node_network_receive_bytes_total[5m]) * 8                # 入站 bit/s
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
sum by (instance) (rate(http_requests_total{code=~"5.."}[5m])) / sum by (instance) (rate(http_requests_total[5m]))
```

## 告警规则

``` yaml
groups:
- name: host
  rules:
  - alert: HighCPU
    expr: 100 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
    for: 10m
    labels: { severity: warning }
    annotations: { summary: "{{ $labels.instance }} CPU > 85% 持续 10 分钟" }
```

`for` 避免瞬时抖动误报；采集主机指标见
[node\_exporter](0631_Linux_Ops_NodeExporter.md)，告警通知见
[告警与通知](0633_Linux_Ops_Alerting.md)。

## 注意

  - Pull 模式要求 Prometheus 能访问目标；短生命周期任务用 **Pushgateway**。
  - 标签基数（label cardinality）过高会拖垮 TSDB，不要用用户 ID、URL 全路径作标签。
  - 本地存储适合短期；长期用 Thanos/Mimir/VictoriaMetrics。
  - 方法论对照 [USE 方法](0300_Linux_Perf_USE.md)。

## Reference

  - [Prometheus 文档](https://prometheus.io/docs/)
  - [Grafana 文档](https://grafana.com/docs/)
