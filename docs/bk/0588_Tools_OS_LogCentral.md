-----

| Title     | Tools OS LogCentral                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:12:10Z`                               |
| Updated @ | `2026-12-07T04:05:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/588) |

-----

# 集中日志 Loki 与 ELK

多台服务器上分别 `grep`
日志既慢又不安全：主机宕机日志也没了。**集中日志**把各机日志统一采集、存储、检索、告警。两大主流方案：**ELK/Elastic
Stack**（全文索引）与 **Grafana Loki**（只索引标签，成本低）。

## 通用架构

``` mermaid
flowchart LR
    A["应用 系统日志 journald 文件 容器 stdout"] --> B["采集代理 Filebeat Fluent Bit Promtail Alloy"]
    B --> C["缓冲 解析 Logstash Kafka 可选"]
    C --> D["存储与索引 Elasticsearch 或 Loki"]
    D --> E["查询与可视化 Kibana 或 Grafana"]
    D --> F["告警 ElastAlert Ruler"]
```

图中：各机器上只运行轻量采集代理，把日志推送到中心存储；Kibana/Grafana 提供检索与图表，规则引擎负责告警。

## 对比

| 项目 | ELK（Elasticsearch + Logstash + Kibana） | Loki（+ Promtail/Alloy + Grafana） |
| -- | -------------------------------------- | -------------------------------- |
| 索引 | **全文索引**日志内容                           | **只索引标签**（`job`、`host`），内容压缩存储   |
| 查询 | KQL / Lucene，强大                        | LogQL，先选标签流再过滤                   |
| 资源 | 内存与磁盘占用高                               | 低，对象存储（S3）即可                     |
| 适合 | 复杂检索、安全分析（SIEM）                        | 云原生、与 Prometheus/Grafana 一体、成本敏感 |
| 运维 | 集群调优复杂                                 | 简单                               |

## Loki 快速入门

Promtail 配置：

``` yaml
# promtail.yaml
server: { http_listen_port: 9080 }
positions: { filename: /tmp/positions.yaml }
clients:
  - url: http://loki:3100/loki/api/v1/push
scrape_configs:
  - job_name: varlogs
    static_configs:
      - targets: [localhost]
        labels: { job: varlogs, host: web01, __path__: /var/log/*.log }
  - job_name: journal
    journal:
      max_age: 12h
      labels: { job: systemd-journal }
    relabel_configs:
      - source_labels: ['__journal__systemd_unit']
        target_label: unit
```

LogQL 查询：

``` text
{job="varlogs", host="web01"} |= "error"
{unit="nginx.service"} | json | status >= 500
sum by (host) (rate({job="varlogs"} |= "error" [5m]))
```

## 传统 rsyslog 转发

``` text
# 客户端 /etc/rsyslog.d/50-remote.conf
*.* @@logserver.example.com:514          # @@ 表示 TCP，@ 表示 UDP
```

`rsyslog`/`journald` 转发见 [rsyslog](0275_Tools_OS_rsyslog.md) 与 [journald
配置与持久化](0587_Tools_OS_journald.md)。

## 设计要点

| 要点    | 说明                                                     |
| ----- | ------------------------------------------------------ |
| 结构化日志 | 应用输出 JSON，字段可直接过滤                                      |
| 标签基数  | Loki 标签不要用高基数值（如 user\_id），否则索引爆炸                      |
| 保留策略  | 热数据保留 7-30 天，冷数据归档到对象存储                                |
| 时间同步  | 各主机需要 [NTP 与 chrony](0280_Tools_OS_chrony.md)，否则日志顺序错乱 |
| 可靠投递  | 代理端带磁盘缓冲，网络断开后补发                                       |
| 权限与脱敏 | 避免日志里含密码、令牌；多租户隔离                                      |

## 选择建议

小团队与 K8s 场景优先 Loki；需要复杂全文检索或安全审计选 ELK/OpenSearch；日志量很小可以只用 rsyslog
集中到一台机器。留存与审计要求见
[日志审计与留存策略](0589_Tools_OS_LogAudit.md)，指标与监控见
[Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md)。

## Reference

  - [Grafana Loki](https://grafana.com/docs/loki/latest/)
  - [Elastic Stack](https://www.elastic.co/guide/index.html)
