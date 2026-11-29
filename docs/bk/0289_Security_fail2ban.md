-----

| Title     | Security fail2ban                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:41Z`                               |
| Updated @ | `2026-11-29T16:53:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/289) |

-----

# fail2ban

公网服务器上的 ssh、Web 登录页、邮件服务会持续遭到暴力破解和扫描。fail2ban 通过**监控日志**，发现短时间内多次失败的来源
IP，自动用防火墙把它**临时封禁**，是低成本且有效的第一层防护。它不能替代强口令、[ssh
密钥登录](0188_Tools_Remote_ssh_Key.md) 和
[防火墙](0271_Tools_Networks_Firewall.md)，而是补充。

## 工作原理

``` mermaid
flowchart LR
    L["日志 auth.log / journal / nginx 访问日志"] --> F["filter：正则匹配失败行并提取 IP"]
    F --> C{"在 findtime 内失败次数 大于等于 maxretry"}
    C -->|否| W[继续观察]
    C -->|是| A["action：调用防火墙封禁 IP"]
    A --> U["bantime 到期后自动解封"]
```

图中：

  - **filter** 用正则从日志中识别"失败的登录"并提取来源 IP；每个服务有一个 filter（如
    `sshd`、`nginx-http-auth`）。
  - \*\*jail（牢笼）\*\*把 filter、日志路径、阈值（`maxretry`、`findtime`、`bantime`）和
    **action** 绑在一起，一个 jail 保护一个服务。
  - 超过阈值后执行 action（通常是往
    [iptables/nftables](0271_Tools_Networks_Firewall.md) 添加规则），`bantime`
    之后自动撤销。
  - 关键结论：fail2ban 只依赖日志与防火墙，不需要改被保护服务本身。

## 安装与启动

``` bash
sudo apt install fail2ban             # Debian/Ubuntu
sudo dnf install fail2ban             # RedHat 系（EPEL）
sudo systemctl enable --now fail2ban
sudo fail2ban-client status           # 查看已启用的 jail
```

服务管理见 [systemctl](0186_Tools_OS_systemctl.md)。

## 配置

**不要直接改 `jail.conf`**（升级会覆盖）。创建 `/etc/fail2ban/jail.local` 或
`/etc/fail2ban/jail.d/*.local`：

``` ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 ::1 192.168.1.0/24    # 白名单：不会被封禁的地址
banaction = nftables-multiport                # 或 iptables-multiport、ufw
backend = systemd                              # 从 journal 读取日志

[sshd]
enabled  = true
port     = ssh
maxretry = 3
bantime  = 24h
```

| 参数                         | 含义                                           |
| -------------------------- | -------------------------------------------- |
| `bantime`                  | 封禁时长；`-1` 表示永久；支持 `10m`、`1h`、`1d`            |
| `findtime`                 | 统计失败次数的时间窗口                                  |
| `maxretry`                 | 窗口内允许的失败次数，超过即封禁                             |
| `ignoreip`                 | 白名单，务必加上自己的固定 IP/内网，**避免把自己封掉**              |
| `backend`                  | 日志读取方式：`auto`、`polling`、`systemd`（读 journal） |
| `banaction`                | 封禁用的防火墙动作                                    |
| `bantime.increment = true` | 累犯递增封禁时间（`bantime.factor`、`bantime.maxtime`） |

修改后：

``` bash
sudo fail2ban-client reload
sudo fail2ban-client -t               # 测试配置
```

## 日常管理

``` bash
sudo fail2ban-client status sshd                  # 某个 jail 的状态：失败数、已封禁 IP 列表
sudo fail2ban-client set sshd banip 1.2.3.4       # 手动封禁
sudo fail2ban-client set sshd unbanip 1.2.3.4     # 手动解封（误封时）
sudo fail2ban-client get sshd bantime
sudo tail -f /var/log/fail2ban.log                # 观察封禁/解封
sudo iptables -L -n | grep f2b                    # 对应的防火墙链（iptables 后端）
sudo nft list ruleset | grep -i f2b               # nftables 后端
```

日志位置与查看见 [系统 log](0127_Tools_OS_log.md)、[tail](0223_Tools_File_View.md)。

## 其他常见 jail

``` ini
[nginx-http-auth]
enabled = true

[nginx-botsearch]
enabled = true
logpath = /var/log/nginx/access.log

[postfix]
enabled = true

[recidive]            # 对反复被封的 IP 做长期封禁
enabled  = true
bantime  = 1w
findtime = 1d
maxretry = 3
```

列出所有可用的 filter：`ls /etc/fail2ban/filter.d/`。

## 自定义 filter（保护你自己的应用）

假设应用日志出现 `Login failed for user x from 1.2.3.4`：

`/etc/fail2ban/filter.d/myapp.conf`：

``` ini
[Definition]
failregex = ^.*Login failed for user .* from <HOST>.*$
ignoreregex =
```

`/etc/fail2ban/jail.d/myapp.local`：

``` ini
[myapp]
enabled  = true
filter   = myapp
logpath  = /var/log/myapp/auth.log
maxretry = 5
port     = 8080
```

测试正则：

``` bash
sudo fail2ban-regex /var/log/myapp/auth.log /etc/fail2ban/filter.d/myapp.conf
```

`<HOST>` 是 fail2ban 特殊占位符，匹配并提取 IP；正则基础见
[正则表达式](0227_Tools_Text_Regex.md)。

## 限制与替代

| 说明        | 解释                                                  |
| --------- | --------------------------------------------------- |
| 只能事后反应    | 需要先发生若干次失败才封禁                                       |
| 无法阻止分布式攻击 | 攻击者使用大量 IP 各尝试少数几次时无效                               |
| 依赖日志格式    | 日志格式改变、被 journal 限速都可能失效                            |
| 最好的防御     | 关闭密码登录、使用密钥、改非标准端口只是缓解；限制来源 IP、VPN、Port Knocking    |
| 替代 / 补充   | `sshguard`、`CrowdSec`（社区共享黑名单）、防火墙 `ufw limit`、云安全组 |

查看被攻击情况：[last 与
lastb](0278_Tools_OS_last.md)（失败登录），[auditd](0291_Security_auditd.md)。

## 常见问题

1.  **自己被封了**：用控制台或其他网络登录，`fail2ban-client set sshd unbanip <ip>`；并把自己的
    IP 加入 `ignoreip`。
2.  **没有封禁任何 IP**：日志路径/后端不对（Ubuntu 22.04+ 的 ssh 日志在 journal，需 `backend =
    systemd`）；`fail2ban-regex` 测试匹配；防火墙后端与实际使用的不一致。
3.  **与 ufw 冲突**：设置 `banaction = ufw`，或确认规则顺序。
4.  **服务重启后封禁列表清空**：fail2ban 默认把封禁保存在数据库中并在重启后恢复（`dbfile`），若被清空检查数据库权限。
5.  **内存/CPU 占用高**：日志文件巨大、正则复杂，缩小 `logpath`，用 systemd 后端。
6.  **封禁了大量误报来源**：提高 `maxretry` 或加入白名单，并检查应用是否把正常行为记录为失败。

## 相关文章

  - [防火墙](0271_Tools_Networks_Firewall.md)
  - [系统加固](0290_Security_Hardening.md)
  - [Security 总览](0123_Security.md)
  - [ssh](0011_Tools_Remote_ssh.md)
