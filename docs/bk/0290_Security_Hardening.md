-----

| Title     | Security Hardening                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:46Z`                               |
| Updated @ | `2026-11-29T16:53:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/290) |

-----

# 系统加固

系统加固（hardening）是**缩小攻击面、减少被入侵后的损害**的一系列配置工作：只开放必要的服务、使用最小权限、及时更新、记录并监控异常。没有"一键安全"，核心思路是**纵深防御**：每一层都不完美，但叠加起来能显著提高攻击成本。

## 加固的总体思路

``` mermaid
flowchart TD
    A["减少暴露：只安装/运行必要的软件与服务"] --> B["限制访问：防火墙 最小权限 认证加固"]
    B --> C["及时更新：补丁与安全更新"]
    C --> D["隔离与约束：MAC 沙箱 容器 权限分离"]
    D --> E["监控与审计：日志 入侵检测 完整性校验"]
    E --> F["备份与恢复：假设终会失守，保证能恢复"]
```

图中：

  - 从外到内六个层次：暴露面 → 访问控制 → 补丁 → 隔离 → 监控 → 恢复，每一步都对应下文的具体措施。
  - 关键结论：**先做收益最大、成本最低的**（更新、关闭多余服务、密钥登录、防火墙），再做精细化的（MAC、审计）。

## 1\. 保持更新

``` bash
sudo apt update && sudo apt upgrade                  # 手动
sudo apt install unattended-upgrades                 # 自动安装安全更新（Debian/Ubuntu）
sudo dpkg-reconfigure -plow unattended-upgrades
sudo dnf install dnf-automatic && sudo systemctl enable --now dnf-automatic.timer   # RedHat 系
apt list --upgradable
```

内核更新后需要重启才生效，见 [内核升级](0073_Tools_OS_KernelUpgrade.md)、[APT
包管理](0015_Ubuntu_APT.md)。

## 2\. 减少暴露的服务和端口

``` bash
sudo ss -tlnp                         # 谁在监听，见 ss 文章
systemctl list-unit-files --state=enabled      # 已启用的服务，见 systemctl 文章
sudo systemctl disable --now cups avahi-daemon  # 关闭不需要的
sudo apt purge telnetd rsh-server               # 卸载不安全的老旧服务
```

原则：**不用的服务就关掉/卸载**；只需本机访问的服务绑定到 `127.0.0.1`，不要监听 `0.0.0.0`。

## 3\. 防火墙

默认拒绝入站，只开放必需端口，并限制管理端口的来源，见 [防火墙](0271_Tools_Networks_Firewall.md)：

``` bash
sudo ufw default deny incoming
sudo ufw allow from 203.0.113.0/24 to any port 22 proto tcp
sudo ufw enable
```

## 4\. 账号与认证

| 措施           | 做法                                                                       |
| ------------ | ------------------------------------------------------------------------ |
| 不直接用 root 登录 | 使用普通用户 + [sudo](0204_Tools_OS_sudo.md)；`PermitRootLogin no`              |
| 强口令策略        | `libpam-pwquality`，见 [PAM 认证](0065_Security_PAM.md)                      |
| 清理多余账号       | `lastlog -b 90` 找长期未用账号，锁定 `usermod -L`，见 [用户管理](0104_Ubuntu_UserAdd.md) |
| 检查空密码账号      | `sudo awk -F: '($2==""){print $1}' /etc/shadow`                          |
| 多因素认证        | PAM + TOTP（`libpam-google-authenticator`）                                |
| 管理员最小授权      | sudoers 限定命令，见 [sudo 与 sudoers](0204_Tools_OS_sudo.md)                   |

## 5\. SSH 加固

编辑 `/etc/ssh/sshd_config`（改前保持一个已登录会话，改后 `sshd -t` 检查语法再 reload）：

``` text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
AllowUsers alice bob              # 或 AllowGroups ssh-users
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding no             # 不需要端口转发时
```

``` bash
sudo sshd -t && sudo systemctl reload ssh
```

配套使用 [ssh
密钥](0188_Tools_Remote_ssh_Key.md)、[fail2ban](0289_Security_fail2ban.md)、必要时更换端口或限制源地址。

## 6\. 文件系统与权限

``` bash
find / -xdev -perm -4000 -type f 2>/dev/null          # 审计 SUID 文件，见特殊权限文章
find / -xdev -type f -perm -0002 2>/dev/null          # 全局可写文件
find / -xdev -nouser -o -nogroup 2>/dev/null          # 无属主文件
```

`/etc/fstab` 中为 `/tmp`、`/var/tmp`、`/dev/shm`、`/home`（如有独立分区）加上
`nodev,nosuid,noexec`，见 [mount 与
fstab](0260_Tools_OS_mount.md)、[特殊权限](0203_Linux_Permission_Special.md)。关键敏感数据盘用
[LUKS](0264_FileSystem_LUKS.md) 加密；配额限制见
[quota](0265_FileSystem_Quota.md)。

## 7\. 内核与网络参数

`/etc/sysctl.d/99-hardening.conf`：

``` text
net.ipv4.ip_forward = 0                    # 非路由器关闭转发
net.ipv4.conf.all.rp_filter = 1            # 反向路径过滤，防源地址伪造
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1                # 抵御 SYN Flood
kernel.dmesg_restrict = 1                  # 限制普通用户读 dmesg
kernel.kptr_restrict = 2                   # 隐藏内核指针
kernel.yama.ptrace_scope = 1               # 限制 ptrace
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
```

``` bash
sudo sysctl --system                       # 应用，参数见 sysctl 文章
```

内核加固详情见 [内核加固](0417_Linux_Kernel_Security_Hardening.md)、[sysctl
参数](0357_Linux_Kernel_sysctl.md)。

## 8\. 强制访问控制与隔离

  - 启用 [SELinux 与 AppArmor](0288_Security_SELinux.md)，保持 Enforcing。
  - 服务用专用低权限用户运行，并使用 systemd
    沙箱选项（`ProtectSystem`、`NoNewPrivileges`、`PrivateTmp`），见
    [unit 文件编写](0254_Linux_systemd_Unit.md)。
  - 用容器和命名空间隔离不同应用，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)、[seccomp](0366_Linux_Kernel_seccomp.md)、[Docker
    基础](0295_Linux_Container_Docker.md)。
  - 用 capabilities 取代"整个 root"，见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。

## 9\. 日志、审计与监控

``` bash
sudo systemctl enable --now auditd                  # 审计，见 auditd 文章
sudo apt install aide && sudo aideinit              # 文件完整性检测
sudo apt install rkhunter chkrootkit                # 检查 rootkit
last -a; sudo lastb                                 # 登录审计，见 last 文章
```

  - 日志集中到远程服务器，防止攻击者在本机清除痕迹，见 [rsyslog](0275_Tools_OS_rsyslog.md)。
  - 对异常登录、sudo、关键文件变动、端口变化设置告警。
  - 保持系统时间同步以确保日志时间可靠，见 [NTP 与 chrony](0280_Tools_OS_chrony.md)。

## 10\. 备份与恢复

加固不能保证绝不被入侵。定期备份并**演练恢复**：

  - 3-2-1 原则：3 份副本、2 种介质、1 份异地，见 [tar
    备份](0292_Linux_Backup_tar.md)、[快照](0293_Linux_Backup_Snapshot.md)、[rsync](0044_Tools_Remote_rsync.md)。
  - 备份本身要加密并限制访问，避免成为新的泄露点。
  - 事件发生时的恢复方法见 [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 自查工具

``` bash
sudo apt install lynis && sudo lynis audit system     # 综合安全审计，给出建议和评分
sudo apt install openscap-scanner                     # 对照 CIS/STIG 基线扫描
sudo nmap -sV -p- localhost                           # 对本机扫描端口，见 nmap 文章
```

CIS Benchmark、各发行版的安全指南是系统化加固的清单。基线工具的结论需结合业务判断，不要机械全部照做。

## 加固检查清单

| 项目                          | 完成 |
| --------------------------- | -- |
| 自动安全更新已启用                   | ☐  |
| 只开放必要端口，默认拒绝入站              | ☐  |
| ssh：仅密钥登录、禁 root、限制用户       | ☐  |
| 无多余服务、无空密码、无闲置账号            | ☐  |
| sudo 最小授权                   | ☐  |
| MAC（SELinux/AppArmor）已启用    | ☐  |
| 日志集中、auditd 与登录审计           | ☐  |
| 关键数据加密、分区使用 nosuid/noexec 等 | ☐  |
| 备份可恢复，并定期演练                 | ☐  |

## 常见问题

1.  **加固后服务不工作**：逐项变更并测试；MAC、防火墙、挂载选项是最常见的"误伤"，排查方法见各自文章。
2.  **把自己锁在服务器外面**：改 ssh/防火墙前保持第二个会话；有带外管理（IPMI/控制台）更稳妥；对防火墙变更可设置定时回滚。
3.  **只靠改端口、隐藏版本**：只是"模糊安全"，不能当作主要手段。
4.  **认为装了杀毒/IDS 就安全**：工具是辅助，基础配置、更新和权限才是根本。
5.  **忽视应用层**：Web 应用漏洞、弱口令、泄露的密钥，往往比系统层更容易被利用。

## 相关文章

  - [Security 总览](0123_Security.md)
  - [PAM 认证](0065_Security_PAM.md)
  - [防火墙](0271_Tools_Networks_Firewall.md)、[fail2ban](0289_Security_fail2ban.md)
  - [审计 auditd](0291_Security_auditd.md)
