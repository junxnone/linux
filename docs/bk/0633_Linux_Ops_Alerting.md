-----

| Title     | Linux Ops Alerting                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:20:17Z`                               |
| Updated @ | `2026-12-07T03:56:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/633) |

-----

# 告警与通知

监控的目的是**及时发现问题并让对的人处理**。好告警要**可操作、少噪音**；坏告警会造成"告警疲劳"，真问题被淹没。

## 告警设计原则

| 原则       | 说明                                              |
| -------- | ----------------------------------------------- |
| 告警症状而非原因 | "用户请求错误率 \> 5%"优于"某机器 CPU 80%"                  |
| 可操作      | 每条告警应有明确处理步骤（Runbook 链接）                        |
| 分级       | `critical` 立即响应（电话）、`warning` 工作时间处理、`info` 仅记录 |
| 持续时间     | `for: 5m` 避免瞬时抖动                                |
| 去重分组     | 同类告警合并为一条                                       |
| 抑制       | 上游故障时压制下游告警                                     |
| 静默       | 维护窗口不告警                                         |

对应 [USE 方法](0300_Linux_Perf_USE.md) 与 RED（Rate、Errors、Duration）方法指导选指标。

## Alertmanager

``` yaml
# alertmanager.yml
route:
  receiver: team-ops
  group_by: [alertname, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: [severity="critical"]
      receiver: oncall-phone
    - matchers: [team="db"]
      receiver: team-db
receivers:
  - name: team-ops
    email_configs: [{ to: ops@example.com, smarthost: smtp.example.com:587, auth_username: x, auth_password_file: /etc/am/pw }]
  - name: oncall-phone
    webhook_configs: [{ url: http://pager-bridge:8080/alert }]
inhibit_rules:
  - source_matchers: [alertname="NodeDown"]
    target_matchers: [severity="warning"]
    equal: [instance]
```

``` bash
amtool check-config alertmanager.yml
amtool silence add alertname=HighCPU -d 2h -c "maintenance"
amtool alert query
```

## 流程

``` mermaid
flowchart LR
    A["Prometheus 规则 触发 firing"] --> B["Alertmanager"]
    B --> C["分组 去重 抑制 静默"]
    C --> D{"路由 severity team"}
    D -->|critical| E["电话 短信 PagerDuty"]
    D -->|warning| F["Slack 钉钉 企业微信 邮件"]
    D -->|info| G["仅仪表盘"]
```

图中：Alertmanager 在发出通知前做**分组、抑制、静默**，再按标签路由到不同渠道，从而减少噪音。

## 通知渠道

| 渠道    | 方式                                                  |
| ----- | --------------------------------------------------- |
| 邮件    | SMTP，见 [Postfix 邮件服务](0623_Linux_Deploy_Postfix.md) |
| 即时消息  | Slack、钉钉、飞书、企业微信（Webhook）                           |
| 电话/值班 | PagerDuty、Opsgenie、Grafana OnCall                   |
| 工单    | Webhook 创建 Jira/GitLab Issue                        |

## 简易方案（无监控系统时）

``` bash
# cron 里检查磁盘并发邮件，chronic 见 [ts 与 moreutils](0557_Tools_Misc_moreutils.md)
df -h / | awk 'NR==2 && $5+0>85 {print "disk "$5}' | mail -s "disk alert $(hostname)" ops@example.com
curl -fsS -X POST -H 'Content-Type: application/json' -d '{"msgtype":"text","text":{"content":"alert"}}' "$WEBHOOK_URL"
```

## 值班实践

1.  每条 critical 告警对应一份 **Runbook**（现象、影响、排查命令、处置、升级路径）。
2.  定期复盘：删除从不处理的告警，调整阈值。
3.  区分"需要立刻起床"和"明天处理"。
4.  事后复盘（postmortem）记录根因与改进，见 [性能问题复盘模板](0639_Linux_Perf_Postmortem.md)。

## Reference

  - [Alertmanager
    文档](https://prometheus.io/docs/alerting/latest/alertmanager/)
  - [Google
    SRE：监控分布式系统](https://sre.google/sre-book/monitoring-distributed-systems/)
