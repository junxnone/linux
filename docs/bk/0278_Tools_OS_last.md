-----

| Title     | Tools OS last                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:47:13Z`                               |
| Updated @ | `2026-11-29T16:47:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/278) |

-----

# last 与 lastb

`last` 和 `lastb`
用来查看**用户登录历史**：谁在什么时候、从哪里登录、登录了多久；以及失败的登录尝试。排查可疑登录、审计账号使用、确认系统重启时间时很常用。

## 数据来源

| 文件                             | 内容                      | 读取命令              |
| ------------------------------ | ----------------------- | ----------------- |
| `/var/log/wtmp`                | 成功的登录、登出、重启、关机记录（二进制）   | `last`            |
| `/var/log/btmp`                | **失败**的登录尝试（二进制，需 root） | `lastb`           |
| `/var/run/utmp`（或 `/run/utmp`） | **当前**已登录的用户            | `who`、`w`、`users` |
| `/var/log/lastlog`             | 每个用户**最后一次**登录          | `lastlog`         |

这些是二进制文件，**不能用 `cat`** 直接读取，要用对应命令。它们由 login、sshd、gdm 等程序写入，与 PAM
认证流程配合，见 [PAM 认证](0065_Security_PAM.md)。

## last：登录历史

``` bash
last                          # 全部历史，最新的在最前
last -n 20                    # 最近 20 条
last -a                       # 把登录来源主机放在最后一列
last -i                       # 显示 IP 地址而非主机名
last -F                       # 显示完整日期时间（含年份和秒）
last alice                    # 某个用户
last pts/0                    # 某个终端
last reboot                   # 系统重启记录
last shutdown                 # 关机记录
last -s yesterday -t today    # 指定时间范围（since / until）
last -f /var/log/wtmp.1       # 读取轮转后的旧文件
```

输出：

``` text
alice    pts/0        192.168.1.20     Sun Nov 29 09:10   still logged in
bob      pts/1        10.0.0.5         Sat Nov 28 18:00 - 18:45  (00:45)
reboot   system boot  6.8.0-45-generic Fri Nov 27 08:00   still running
```

| 列     | 含义                                                                     |
| ----- | ---------------------------------------------------------------------- |
| 用户名   | 登录的账号；`reboot` 是系统启动记录                                                 |
| 终端    | `pts/N` 远程伪终端（ssh）、`tty1` 本地控制台、`system boot` 系统启动                     |
| 来源    | 登录的主机或 IP（本地登录为空或显示 `:0`）                                              |
| 时间    | 登录时间                                                                   |
| 结束/时长 | `- 18:45 (00:45)` 登出时间与时长；`still logged in` 仍在线；`crash`、`down` 表示异常或关机 |

`last reboot` 能快速看到所有重启时间，并且**重启时间与上次崩溃/掉电的关系**可从 `crash` 与 `down` 标记判断。

## lastb：失败登录

``` bash
sudo lastb                    # 失败的登录尝试
sudo lastb -n 20
sudo lastb -a -i              # 显示来源 IP
sudo lastb | awk '{print $3}' | sort | uniq -c | sort -rn | head   # 攻击来源 IP 排行
```

统计方法见 [uniq 与 wc](0229_Tools_Text_uniq.md)。公网 ssh
服务器上通常有大量失败登录（暴力破解扫描）。`btmp`
文件可能增长很快，由 logrotate 管理，见 [logrotate](0276_Tools_OS_logrotate.md)。

## 其他相关命令

``` bash
who                           # 当前登录的用户
w                             # 当前登录用户及其正在运行的命令、系统负载
users                         # 简洁列出
lastlog                       # 每个账号最后一次登录
lastlog -u alice
lastlog -b 90                 # 超过 90 天没登录的账号
last -x                       # 同时显示运行级别变更与关机事件
who -b                        # 上次启动时间
uptime -s                     # 系统启动时间点
journalctl _COMM=sshd | grep -E 'Accepted|Failed'    # 更详细的 ssh 认证日志
```

`lastlog -b N` 适合审计长期未使用的账号。更细致的认证过程查 `/var/log/auth.log`（RedHat 系
`/var/log/secure`）或 [journalctl](0257_Tools_OS_journalctl.md)，见 [Logs
对照](0136_Logs.md)。

## 审计示例

``` mermaid
flowchart TD
    A[怀疑账号被入侵] --> B["last -a -i 查看登录来源"]
    B --> C{有陌生 IP 或时间}
    C -->|否| D["lastb 看是否有大量失败尝试"]
    C -->|是| E["who / w 查看当前会话 并终止"]
    E --> F["journalctl 或 auth.log 查认证细节"]
    F --> G["修改密码 停用密码登录 检查 authorized_keys"]
    D --> H["配置 fail2ban 或限制来源"]
```

图中：

  - 先用 `last` 判断是否有陌生来源，再用 `lastb` 判断是否被暴力破解。
  - 发现可疑会话后立即处置：终止会话、查看认证细节、修改凭据、检查 [ssh
    密钥](0188_Tools_Remote_ssh_Key.md) 中的 `authorized_keys`。
  - 长期防护见 [fail2ban](0289_Security_fail2ban.md) 与
    [系统加固](0290_Security_Hardening.md)。

<!-- end list -->

``` bash
sudo pkill -KILL -t pts/1             # 终止某个终端的会话，见 kill 文章
sudo pkill -KILL -u baduser           # 终止某用户所有进程
```

## 常见问题

1.  **`last` 提示 `wtmp begins ...` 就结束了**：日志被轮转，旧记录在 `wtmp.1` 里，用 `last
    -f`。
2.  **`lastb: cannot open /var/log/btmp`**：需要 root，或系统没有启用该文件。
3.  **看不到图形界面/ssh 登录**：对应程序未写 wtmp（某些容器环境、`ssh -T` 等）；以 journal 为准。
4.  **记录可以被篡改**：攻击者获得 root 后可清除 wtmp，重要系统应将日志转发到远程，见
    [rsyslog](0275_Tools_OS_rsyslog.md)。
5.  **时间显示异常**：时区问题，见 [时区与 timedatectl](0279_Tools_OS_timedatectl.md)。
6.  **`reboot` 记录与实际不符**：`down`/`crash` 提示不正常关机；需要结合 journal 排查原因。

## 相关文章

  - [Security 总览](0123_Security.md)
  - [系统 log](0127_Tools_OS_log.md)
  - [用户管理](0104_Ubuntu_UserAdd.md)
  - [审计 auditd](0291_Security_auditd.md)
