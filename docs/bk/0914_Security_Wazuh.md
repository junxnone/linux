-----

| Title     | Security Wazuh                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:02Z`                               |
| Updated @ | `2026-12-07T03:27:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/914) |

-----

# OSSEC 与 Wazuh

**OSSEC** 是开源**主机入侵检测系统（HIDS）**；**Wazuh** 是其活跃分支，扩展为
**XDR/SIEM**：**日志分析、文件完整性监控（FIM）、rootkit
检测、漏洞检测、配置合规（CIS）、主动响应**，带 Web 仪表盘。

## 架构

``` mermaid
flowchart LR
    A["被监控主机 Wazuh Agent 日志 FIM 进程 命令 SCA 清单"] -->|加密 1514 TCP| B["Wazuh Server 分析引擎 规则 解码器 威胁情报"]
    B --> C["Wazuh Indexer OpenSearch 存储"]
    C --> D["Wazuh Dashboard 告警 可视化 合规"]
    B -->|Active Response| A
```

图中：Agent 采集并转发，Server 用**解码器 + 规则**产生告警，写入 Indexer，Dashboard
展示；命中规则可触发**主动响应**（如封禁 IP）。

## 能力

| 能力                | 说明                                                              |
| ----------------- | --------------------------------------------------------------- |
| **日志分析**          | 解码 syslog、auth、nginx、audit，规则匹配（暴力破解、提权）                        |
| **FIM（syscheck）** | 监控目录哈希/权限变化，配合 [审计 auditd](0291_Security_auditd.md) 记录谁改的       |
| **Rootcheck**     | rootkit/异常，见 [rkhunter 与 chkrootkit](0605_Security_rkhunter.md) |
| **漏洞检测**          | 对软件清单匹配 CVE，见 [CVE 与补丁管理](0913_Security_CVEPatch.md)            |
| **SCA**           | CIS 基线配置评估，见 [OpenSCAP 合规扫描](0604_Security_OpenSCAP.md)         |
| **容器/云**          | Docker 事件、AWS/Azure 日志                                          |
| **主动响应**          | 触发脚本：`firewall-drop`、禁用账号                                       |

## 部署与配置

``` bash
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh ; sudo bash wazuh-install.sh -a            # 一体化（Server+Indexer+Dashboard）
# Agent
sudo WAZUH_MANAGER='10.0.0.5' apt install wazuh-agent ; sudo systemctl enable --now wazuh-agent
sudo /var/ossec/bin/agent_control -l ; sudo /var/ossec/bin/wazuh-logtest                           # 测试规则匹配
```

``` xml
<!-- /var/ossec/etc/ossec.conf 片段 -->
<syscheck>
  <frequency>43200</frequency>
  <directories check_all="yes" realtime="yes">/etc,/usr/bin,/usr/sbin</directories>
  <ignore>/etc/mtab</ignore>
</syscheck>
<localfile><log_format>syslog</log_format><location>/var/log/auth.log</location></localfile>
<active-response><command>firewall-drop</command><location>local</location><rules_id>5712</rules_id><timeout>600</timeout></active-response>
```

自定义规则（`/var/ossec/etc/rules/local_rules.xml`）：

``` xml
<rule id="100100" level="10"><if_sid>5716</if_sid><srcip>!10.0.0.0/8</srcip><description>外部 SSH 登录失败</description></rule>
```

## 运维

| 事项   | 建议                                                                                   |
| ---- | ------------------------------------------------------------------------------------ |
| 告警疲劳 | 调整规则级别、白名单，先观察                                                                       |
| 资源   | Indexer 吃磁盘/内存，设保留策略（ILM）                                                            |
| 集成   | 通知（Slack/邮件）、TheHive、与 [集中日志 Loki 与 ELK](0588_Tools_OS_LogCentral.md) 互补             |
| 对比   | Falco 偏**容器运行时**行为，见 [Tracee 与 Falco](0684_Security_Falco.md)；Wazuh 偏**主机日志/FIM/合规** |
| 安全   | Agent 注册密钥/证书；Server 管理口不暴露公网                                                        |

## Reference

  - [Wazuh 文档](https://documentation.wazuh.com/)
