-----

| Title     | Security rkhunter                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:15:01Z`                               |
| Updated @ | `2026-12-07T04:03:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/605) |

-----

# rkhunter 与 chkrootkit

**rkhunter**（Rootkit Hunter）和 **chkrootkit** 检测系统中是否存在
**rootkit、后门与可疑文件**：对比已知特征、检查关键文件哈希、隐藏进程、异常端口与权限。它们是**事后检测**工具，存在误报，也无法发现新型
rootkit。

## 工具

``` bash
sudo apt install rkhunter chkrootkit
# rkhunter
sudo rkhunter --update                 # 更新特征库
sudo rkhunter --propupd                # 保存当前文件属性为基线（系统干净时执行）
sudo rkhunter --check --sk             # 检查，--sk 不等待回车
sudo rkhunter --check --sk --rwo       # 只显示警告
cat /var/log/rkhunter.log
# chkrootkit
sudo chkrootkit
sudo chkrootkit -q                     # 仅显示有问题的项
```

## rkhunter 检查内容

| 类别            | 说明                       |
| ------------- | ------------------------ |
| 文件哈希          | 比较 `/bin/ls` 等关键二进制与基线   |
| 已知 rootkit 特征 | 特定文件、目录                  |
| 异常文件权限        | 如 `/dev` 下的普通文件          |
| 可疑端口与模块       | 后门常用端口、内核模块              |
| 隐藏进程/文件       | 对比 `ps` 与 `/proc`        |
| 配置检查          | `sshd_config` 的 root 登录等 |

## 处理警告

升级软件包后，rkhunter 会因为文件哈希变化报警：

``` bash
sudo rkhunter --propupd                 # 确认是合法升级后更新基线
```

配置 `/etc/rkhunter.conf` 的 `PKGMGR=DPKG`
让它校验包管理器数据库，减少误报；`ALLOWHIDDENDIR`、`SCRIPTWHITELIST`
添加白名单。

## 定时与通知

``` text
# /etc/default/rkhunter
CRON_DAILY_RUN="true"
REPORT_EMAIL="root"
APT_AUTOGEN="true"          # apt 升级后自动更新基线
```

## 检测思路

``` mermaid
flowchart TD
    A["可疑系统"] --> B["rkhunter chkrootkit 初筛"]
    B --> C{"有警告"}
    C -->|是| D["用 debsums 或 rpm -V 校验包文件"]
    D --> E["检查 异常进程 网络连接 定时任务 ssh 密钥"]
    E --> F{"确认入侵"}
    F -->|是| G["隔离 取证 重装 更换所有凭据"]
    C -->|否| H["结合入侵检测 与 日志审计"]
```

图中：这些工具只是**初筛**；警告需要结合包校验和人工分析确认；确认入侵后应**重装系统**而不是"清理"。

``` bash
sudo debsums -c                          # 列出被修改的包文件
rpm -Va                                  # RHEL 系
ss -tulpn ; ps auxf ; crontab -l ; ls -la /etc/cron.* ; cat ~/.ssh/authorized_keys
sudo lsof -nP -i
```

## 局限与更好的方案

  - 基于签名与基线，**无法发现内核级新型 rootkit**。
  - 更强的方案：**AIDE/Tripwire** 文件完整性监控、**auditd**、**OSSEC/Wazuh** HIDS，见
    [审计 auditd](0291_Security_auditd.md)、[OSSEC 与
    Wazuh](0914_Security_Wazuh.md)。
  - 预防优先：补丁、最小权限、强认证，见 [SSH
    安全加固](0599_Security_SSH_Hardening.md)、[系统加固](0290_Security_Hardening.md)。

## Reference

  - [rkhunter](https://rkhunter.sourceforge.net/)
  - [chkrootkit](http://www.chkrootkit.org/)
