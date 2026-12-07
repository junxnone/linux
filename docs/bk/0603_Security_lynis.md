-----

| Title     | Security lynis                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:46Z`                               |
| Updated @ | `2026-12-07T04:02:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/603) |

-----

# lynis 安全审计

**Lynis** 是开源的主机安全审计工具，本地扫描系统配置，给出**加固指数（hardening
index）、警告与建议**，覆盖认证、内核、网络、文件系统、软件包、日志等。无需
agent，适合基线检查与合规前自检。系统加固总览见 [系统加固](0290_Security_Hardening.md)。

## 使用

``` bash
sudo apt install lynis            # 或 git clone https://github.com/CISOfy/lynis
sudo lynis audit system           # 完整审计
sudo lynis audit system --quick   # 无需逐步按回车
sudo lynis show profiles
sudo lynis show details TEST-ID   # 某项的详细解释，如 SSH-7440
sudo lynis update info
```

结果文件：`/var/log/lynis.log`（详细）、`/var/log/lynis-report.dat`（机器可读）。

## 输出解读

``` text
  Hardening index : 68 [#############       ]
  Tests performed : 261
  Plugins enabled : 1
  Warnings (3):
    ! Found one or more vulnerable packages. [PKGS-7392]
  Suggestions (35):
    * Consider hardening SSH configuration [SSH-7408]
```

| 项目              | 含义                     |
| --------------- | ---------------------- |
| Hardening index | 0–100，越高越好（不等于"安全"）    |
| Warnings        | 需要优先处理的问题              |
| Suggestions     | 加固建议                   |
| 测试 ID           | 如 `SSH-7408`，可查详情与修复方法 |

## 流程

``` mermaid
flowchart LR
    A["lynis audit system"] --> B["收集系统信息 内核 服务 配置"]
    B --> C["按类别执行测试 认证 网络 日志 文件系统"]
    C --> D["生成评分 警告 建议"]
    D --> E["按建议加固 再次审计 对比"]
```

图中：反复"审计 → 修复 → 再审计"，用指数衡量进展。

## 常见建议与处理

| 建议                                       | 处理                                                                                |
| ---------------------------------------- | --------------------------------------------------------------------------------- |
| SSH 加固                                   | 见 [SSH 安全加固](0599_Security_SSH_Hardening.md)                                      |
| 单独分区 `/tmp` `/var`                       | 用 `nodev,nosuid,noexec` 挂载选项                                                      |
| 安装 `auditd`、`fail2ban`、`aide`、`rkhunter` | 见 [审计 auditd](0291_Security_auditd.md)、[防火墙与 fail2ban](0289_Security_fail2ban.md) |
| 密码策略                                     | `/etc/login.defs`，见 [密码策略与 chage](0496_Linux_User_chage.md)                       |
| 内核参数                                     | `sysctl` 加固，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md)                     |
| 禁用不用的协议/模块                               | `/etc/modprobe.d/` blacklist                                                      |

## 在 CI 与批量环境

``` bash
sudo lynis audit system --cronjob > /var/log/lynis-$(date +%F).txt
grep -E '^(hardening_index|warning)' /var/log/lynis-report.dat
```

可定期运行并把结果发送到集中系统，见 [集中日志 Loki 与 ELK](0588_Tools_OS_LogCentral.md)。

## 局限

  - 它是**基线检查工具，不是漏洞扫描器**（漏洞用 OpenVAS、Trivy 等）。
  - 建议需结合业务判断，不必追求满分。
  - 合规基线（CIS、PCI）的精确核查见 [OpenSCAP 合规扫描](0604_Security_OpenSCAP.md)。

## Reference

  - [Lynis](https://cisofy.com/lynis/)
