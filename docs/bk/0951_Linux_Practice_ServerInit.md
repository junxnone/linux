-----

| Title     | Linux Practice ServerInit                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:53Z`                               |
| Updated @ | `2026-12-07T03:35:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/951) |

-----

# 服务器初始化清单

新装服务器上线前的标准动作，可作为脚本/Ansible 的基础，见 [Ansible](0627_Linux_Ops_Ansible.md)。

## 清单

| 类别   | 项目                          | 命令/做法                                                                      |
| ---- | --------------------------- | -------------------------------------------------------------------------- |
| 基础   | 主机名、时区、时间同步                 | `hostnamectl set-hostname`、`timedatectl set-timezone Asia/Shanghai`、chrony |
| 更新   | 系统更新、软件源                    | `apt update && apt upgrade`、配置镜像                                           |
| 账号   | 创建普通管理员，禁止 root 远程登录        | `useradd -m -G sudo`、`PermitRootLogin no`                                  |
| SSH  | 仅密钥登录、改端口可选、限制用户            | `PasswordAuthentication no`、`AllowUsers`                                   |
| 防火墙  | 默认拒绝，只放行必要端口                | `ufw`、`firewalld`、`nftables`                                               |
| 安全   | fail2ban、自动安全更新、审计          | `unattended-upgrades`、`auditd`                                             |
| 内核参数 | 文件句柄、网络、swappiness          | `/etc/sysctl.d/99-custom.conf`、`limits.conf`                               |
| 存储   | 分区、LVM、挂载选项、`noatime`       | `/etc/fstab`                                                               |
| 日志   | journald 持久化、logrotate、集中日志 | `Storage=persistent`                                                       |
| 监控   | node\_exporter、告警           | 见 [node\_exporter](0631_Linux_Ops_NodeExporter.md)                         |
| 备份   | 配置与数据备份策略                   | restic/borg                                                                |
| 文档   | 登记资产、记录变更                   | CMDB/Wiki                                                                  |

## 示例脚本片段

``` bash
#!/bin/bash
set -euo pipefail
timedatectl set-timezone Asia/Shanghai
apt-get update && apt-get -y full-upgrade
useradd -m -s /bin/bash -G sudo ops
install -d -m700 -o ops -g ops /home/ops/.ssh
install -m600 -o ops -g ops authorized_keys /home/ops/.ssh/
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/; s/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl reload ssh
ufw default deny incoming && ufw allow 22/tcp && ufw --force enable
cat >/etc/sysctl.d/99-custom.conf <<'EOF'
vm.swappiness = 10
net.core.somaxconn = 4096
fs.file-max = 1000000
EOF
sysctl --system
```

云环境可用 cloud-init 完成同样的初始化，见
[cloud-init](0486_Linux_Install_CloudInit.md)。

## 验收

  - 重新登录验证新账号与 sudo，再关闭 root/密码登录；
  - `ss -tlnp` 确认无多余监听；
  - 重启后服务与挂载正常。

## Reference

  - CIS Benchmarks、各发行版加固指南
