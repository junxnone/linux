-----

| Title     | Security IncidentResponse                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:28:06Z`                               |
| Updated @ | `2026-12-07T04:02:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/923) |

-----

# 应急响应流程

发现入侵或严重安全事件（挖矿木马、勒索、数据泄露、webshell）时，需要**有序**地**遏制、取证、根除、恢复、复盘**。遵循
**NIST SP 800-61** 的生命周期：**准备 → 检测与分析 → 遏制/根除/恢复 → 事后总结**。

## 流程

``` mermaid
flowchart TD
    A["准备 预案 联系人 工具 日志 集中 备份"] --> B["检测与分析 告警 确认 范围 严重度"]
    B --> C["遏制 隔离 网络 断开 阻断 保留 证据"]
    C --> D["取证 内存 磁盘 日志 时间线"]
    D --> E["根除 删除后门 修复漏洞 重置凭据"]
    E --> F["恢复 从干净 备份 重建 加固 监控"]
    F --> G["复盘 根因 改进 项 报告"]
    G --> A
```

图中：先**止血与保全证据**，再**分析与根除**，最后**恢复并复盘**；**不要急着重装**，否则丢失关键线索。复盘模板见
[性能问题复盘模板](0639_Linux_Perf_Postmortem.md)。

## 1 确认与初判

``` bash
w ; last -F | head ; lastb | head ; who -a                       # 登录用户与历史，见 [last 与 lastb](0278_Tools_OS_last.md)
ps auxf ; ps -eo pid,ppid,user,lstart,cmd --sort=-%cpu | head    # 可疑进程（高 CPU、奇怪路径、/tmp、/dev/shm、隐藏）
ss -tulpn ; ss -tanp state established ; lsof -nPi              # 异常监听/外联
crontab -l ; ls -la /etc/cron.* /var/spool/cron ; systemctl list-unit-files --state=enabled ; systemctl list-timers
find / -xdev -mtime -2 -type f ! -path '/proc/*' 2>/dev/null | head -50     # 最近修改文件
find / -xdev -perm -4000 -type f 2>/dev/null                    # SUID 文件异常
cat ~/.ssh/authorized_keys /root/.ssh/authorized_keys ; grep -r 'ssh-' /etc/ssh 2>/dev/null
sudo journalctl --since '2 days ago' | grep -iE 'Accepted|Failed|sudo|session opened' | tail -50
```

**不要信任被入侵机器上的命令**：`ps`/`ls`
可能被替换（rootkit），用**静态编译的工具**或**从只读介质**运行；关键证据先拷贝出来，见
[rkhunter 与 chkrootkit](0605_Security_rkhunter.md)。

## 2 遏制（保全证据优先）

| 措施       | 说明                                                                                                                |
| -------- | ----------------------------------------------------------------------------------------------------------------- |
| **网络隔离** | 云安全组改为仅允许分析主机；**不要直接关机**（丢内存证据）；`iptables -I OUTPUT -j DROP`（保留 SSH 分析口），见 [防火墙](0271_Tools_Networks_Firewall.md) |
| 保存易失数据   | 先采**内存**（`LiME`/`AVML`）、网络连接、进程列表，见 [取证 Volatility](0924_Security_Volatility.md)                                  |
| 磁盘镜像     | `dd`/`dc3dd` 做位拷贝，或云盘快照，见 [磁盘克隆与镜像](0571_FileSystem_Clone.md)                                                     |
| 账户       | 禁用被盗账号、**撤销**密钥/令牌/API Key，见 [锁定与删除用户](0497_Linux_User_LockDelete.md)                                             |
| 防止扩散     | 隔离同网段主机、检查横向移动痕迹（ssh 登录、共享凭据）                                                                                     |
| 通知       | 内部安全负责人、必要时法务/监管/客户（数据泄露有法定时限）                                                                                    |

``` bash
sudo avml /mnt/evidence/mem.lime ; sudo sha256sum /mnt/evidence/mem.lime       # 内存采集并记录哈希（证据链）
sudo tar czf /mnt/evidence/var-log.tgz /var/log ; sudo cp -a /etc /mnt/evidence/etc
```

## 3 分析与时间线

| 数据源                                                            | 作用                                                                                      |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| auth.log / secure、`journalctl`                                 | 登录/提权                                                                                   |
| auditd                                                         | 命令执行、文件访问，见 [审计 auditd](0291_Security_auditd.md)、[日志审计与留存策略](0589_Tools_OS_LogAudit.md) |
| Web/应用日志                                                       | 入口（SQL 注入、上传 webshell、RCE）                                                              |
| 网络流量/防火墙/NIDS                                                  | 外联、C2，见 [Suricata](0915_Security_Suricata.md)                                           |
| EDR/HIDS 告警                                                    | 见 [OSSEC 与 Wazuh](0914_Security_Wazuh.md)                                               |
| 文件时间（mtime/ctime）、包校验 `debsums -c`、`rpm -Va`                   | 被篡改的二进制                                                                                 |
| shell 历史、`~/.bash_history`、`/proc/<pid>/{exe,cmdline,environ}` | 攻击者操作                                                                                   |

建立**时间线**：初始入口 → 执行 → 持久化（cron/systemd/ssh key/`ld.so.preload`/PAM 后门）→
提权 → 横向 → 外泄。入口常是**未打补丁的服务/弱口令/泄露凭据**，见 [CVE
与补丁管理](0913_Security_CVEPatch.md)、[SSH
安全加固](0599_Security_SSH_Hardening.md)。

## 4 根除与恢复

1.  **重装/从可信镜像重建**（根权限被拿下时，**不能确信清理干净**）。
2.  修复入口漏洞，更新补丁，关闭不必要服务。
3.  **重置所有凭据**（含密钥、数据库密码、API Token、证书私钥），见 [openssl
    与证书](0600_Security_openssl.md)。
4.  从**事发前的干净备份**恢复数据，校验完整性，见 [3-2-1
    备份策略](0609_Linux_Backup_321Rule.md)。
5.  加固与监控：最小权限、MFA、日志集中、告警，见
    [双因子认证](0926_Security_2FA.md)、[系统加固](0290_Security_Hardening.md)。
6.  恢复后**重点监控**一段时间（相同 IOC：IP、域名、哈希）。

## 5 复盘与演练

| 内容            | 说明                                |
| ------------- | --------------------------------- |
| 根因与时间线        | 哪个控制失效                            |
| IOC 清单        | IP、域名、文件哈希，分享给威胁情报                |
| 改进项           | 补丁流程、监控缺口、权限收敛，有负责人与期限            |
| **桌面推演/红蓝对抗** | 定期演练，检验预案与联络                      |
| 预案文档          | 角色（指挥/技术/沟通）、升级路径、联系人、工具箱（离线 U 盘） |

## 常见场景速查

| 场景               | 要点                                                                             |
| ---------------- | ------------------------------------------------------------------------------ |
| **挖矿木马**         | 高 CPU 进程、`/tmp` 下二进制、cron/systemd 持久化、`kinsing` 等；清理后找入口（Docker/Redis 未授权、弱口令） |
| **勒索**           | 立即断网隔离，保留未被加密备份，**不要急于支付**，分析样本，见 [快照](0293_Linux_Backup_Snapshot.md)          |
| **webshell**     | 检查 Web 目录近期文件，访问日志定位入口                                                         |
| **SSH 被爆破成功**    | 密码改密钥，限制来源，fail2ban，见 [防火墙与 fail2ban](0289_Security_fail2ban.md)               |
| **容器逃逸/K8s 被入侵** | 保留 Pod/节点，审计 kubelet/API 日志，轮换集群凭据，见 [Tracee 与 Falco](0684_Security_Falco.md)  |

## Reference

  - [NIST SP 800-61](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
  - [SANS
    事件响应](https://www.sans.org/white-papers/incident-handlers-handbook/)
