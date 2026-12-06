-----

| Title     | Tools OS LogAudit                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:12:18Z`                               |
| Updated @ | `2026-12-06T03:12:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/589) |

-----

# 日志审计与留存策略

日志不仅用于排错，也是**安全审计与合规**的证据。需要回答：**记录什么、保留多久、如何防篡改、谁能访问**。等保
2.0、PCI-DSS、ISO 27001 等通常要求日志保留 6–12 个月及以上。

## 该记录什么

| 类别     | 内容                             | 来源                                                                            |
| ------ | ------------------------------ | ----------------------------------------------------------------------------- |
| 认证     | 登录成功/失败、`sudo`、`su`、ssh 密钥使用   | `/var/log/auth.log`、`/var/log/secure`，见 [last 与 lastb](0278_Tools_OS_last.md) |
| 权限变更   | 用户/组增删、sudoers、文件权限变更          | [auditd](0291_Security_auditd.md)                                             |
| 系统事件   | 启停服务、内核错误、模块加载                 | journald、`dmesg`                                                              |
| 网络访问   | 防火墙拒绝、连接日志                     | iptables/nftables LOG                                                         |
| 应用访问   | Web 访问日志、数据库审计                 | 应用本身                                                                          |
| 敏感文件访问 | `/etc/shadow`、`/etc/passwd` 读写 | auditd 规则                                                                     |

auditd 规则示例：

``` bash
sudo auditctl -w /etc/passwd -p wa -k identity
sudo auditctl -w /etc/sudoers -p wa -k sudoers
sudo auditctl -a always,exit -F arch=b64 -S execve -F euid=0 -k root_exec
sudo ausearch -k identity -ts today
```

## 留存策略

``` mermaid
flowchart LR
    A["热存储 本机 7 到 30 天 快速查询"] --> B["温存储 集中日志系统 90 天"]
    B --> C["冷存储 对象存储 压缩 1 年以上"]
    C --> D["到期销毁 或 归档"]
```

图中：按访问频率分级存储，既满足合规的留存期，也控制成本；每一级都要有访问控制。

本机轮转见 [logrotate](0276_Tools_OS_logrotate.md)：

``` text
/var/log/audit/*.log {
    daily
    rotate 365
    compress
    delaycompress
    missingok
    notifempty
    create 0600 root root
}
```

## 防篡改

| 措施          | 说明                                                                      |
| ----------- | ----------------------------------------------------------------------- |
| 实时转发到远程     | 入侵者即使删本机日志，中心仍有副本，见 [集中日志 Loki 与 ELK](0588_Tools_OS_LogCentral.md)      |
| 追加属性        | `chattr +a /var/log/secure`，见 [chattr](0491_Linux_Permission_chattr.md) |
| journald 密封 | `Seal=yes`（FSS，Forward Secure Sealing）                                  |
| 日志完整性       | 哈希链、WORM 对象存储（S3 Object Lock）                                           |
| 最小权限        | 日志目录仅 root/审计员可读                                                        |
| 时间同步        | NTP，保证时间线可信，见 [NTP 与 chrony](0280_Tools_OS_chrony.md)                   |

## 审计与告警

  - 监控关键事件：多次登录失败、root 登录、新用户创建、`sudo` 异常、日志服务停止。
  - 配置定期审计报表：`aureport --auth --summary`、`aureport -x`、`lastlog`。
  - 与 [fail2ban](0289_Security_fail2ban.md) 联动封禁暴力破解。

## 合规检查清单

1.  记录范围覆盖：登录、特权操作、配置变更、数据访问。
2.  保留期满足法规（如等保要求至少 6 个月）。
3.  日志集中、只追加、不可被业务账号修改。
4.  时间同步，时区统一（建议 UTC）。
5.  定期演练：能否在 N 分钟内检索出某用户的全部操作。
6.  日志中不存放明文密码与敏感个人信息（脱敏）。

## Reference

  - [Linux
    Audit](https://github.com/linux-audit/audit-documentation/wiki)
  - 《GB/T 22239 网络安全等级保护基本要求》
