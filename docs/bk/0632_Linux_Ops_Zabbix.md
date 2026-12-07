-----

| Title     | Linux Ops Zabbix                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:20:10Z`                               |
| Updated @ | `2026-12-07T03:56:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/632) |

-----

# Zabbix

**Zabbix** 是企业级开源监控平台：**agent 采集 + 服务器集中分析**，自带 Web
界面、自动发现、模板、触发器、告警、拓扑图、SNMP/IPMI/JMX
支持，适合传统 IT 基础设施。与 pull 模型的 [Prometheus 与
Grafana](0630_Linux_Ops_Prometheus.md) 定位不同。

## 架构

``` mermaid
flowchart LR
    A["被监控主机 Zabbix Agent2"] -->|主动 或 被动| B["Zabbix Server"]
    C["Proxy 分布式 代理"] --> B
    D["SNMP IPMI JMX 无 agent"] --> B
    B --> E["数据库 PostgreSQL MySQL"]
    B --> F["Web 前端 PHP Nginx"]
    B --> G["触发器 动作 告警 邮件 Webhook"]
```

图中：Agent 可被动（server 来取）或主动（agent 上报）；**Proxy**
用于跨机房或大规模采集；所有配置与历史数据在数据库，前端用于配置和展示。

## 核心概念

| 概念                | 说明                                 |
| ----------------- | ---------------------------------- |
| Host / Host group | 被监控对象 / 分组                         |
| Item              | 一个采集项（`system.cpu.load[all,avg1]`） |
| Trigger           | 触发器表达式，判断异常                        |
| Template          | 一组 item、trigger、图形，可套用到多台主机        |
| Action            | 触发后的动作（通知、执行脚本）                    |
| LLD               | 低级别自动发现（磁盘、网卡、挂载点）                 |
| Macro             | 变量，如 `{$CPU.UTIL.CRIT}`            |

## 部署概要

``` bash
# 以 Ubuntu 为例，使用官方仓库
sudo apt install zabbix-server-pgsql zabbix-frontend-php php-pgsql zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2
# 建库并导入 schema
sudo -u postgres createuser --pwprompt zabbix ; sudo -u postgres createdb -O zabbix zabbix
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
sudo systemctl enable --now zabbix-server zabbix-agent2 nginx php-fpm
```

主机端：

``` text
# /etc/zabbix/zabbix_agent2.conf
Server=10.0.0.5
ServerActive=10.0.0.5
Hostname=web01
```

随后在 Web 界面添加主机并链接 `Linux by Zabbix agent` 模板。

## 触发器示例

``` text
last(/web01/vfs.fs.dependent.size[/,pused])>90                       # 根分区 > 90%
avg(/web01/system.cpu.util,10m)>85
nodata(/web01/agent.ping,5m)=1                                        # 5 分钟无数据
```

## 命令行测试

``` bash
zabbix_get -s 10.0.0.11 -k system.uptime
zabbix_agent2 -t system.cpu.load[all,avg1]
```

## 与 Prometheus 对比

| 项目   | Zabbix                 | Prometheus   |
| ---- | ---------------------- | ------------ |
| 采集方式 | agent/主动被动 + SNMP/IPMI | 拉取 HTTP 指标   |
| 配置   | Web UI + 模板，自动发现       | 文件/服务发现      |
| 数据模型 | item + 历史/趋势           | 多维标签时序       |
| 擅长   | 传统服务器、网络设备、资产          | 云原生、K8s、微服务  |
| 告警   | 内置丰富                   | Alertmanager |

## 运维注意

  - 数据库增长：配置 housekeeping 与 TimescaleDB 分区。
  - 监控自身：`zabbix[queue]`、`zabbix[process,...]`。
  - 告警风暴：依赖关系（trigger dependency）与维护窗口。通知方式见
    [告警与通知](0633_Linux_Ops_Alerting.md)。

## Reference

  - [Zabbix 文档](https://www.zabbix.com/documentation/current/)
