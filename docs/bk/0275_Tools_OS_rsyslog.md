-----

| Title     | Tools OS rsyslog                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:46:59Z`                               |
| Updated @ | `2026-11-29T16:46:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/275) |

-----

# rsyslog

rsyslog 是 Linux 上经典的系统日志守护进程：接收各程序通过 syslog 接口发来的日志，按规则写入 `/var/log/`
下的文本文件，也能转发到远程日志服务器。Debian/Ubuntu 默认安装，是
`/var/log/syslog`、`/var/log/auth.log` 的来源。与 systemd 的
[journalctl](0257_Tools_OS_journalctl.md) 并存并互补。

## 日志管线

``` mermaid
flowchart LR
    A["应用 syslog() 或 logger"] --> D["/dev/log"]
    K["内核消息"] --> J
    D --> J[systemd-journald]
    J -->|"转发 ForwardToSyslog"| R[rsyslogd]
    R --> F1["/var/log/syslog"]
    R --> F2["/var/log/auth.log"]
    R --> F3["远程日志服务器 514 或 TLS"]
```

图中：

  - 在 systemd 系统中，日志先被 journald 收集，再按需转发给 rsyslog；rsyslog
    负责按规则写文本文件或发往远程。
  - 两者可以并存：journald 保留结构化日志，rsyslog 提供传统文本文件，便于 `grep`、`tail` 和对接旧的日志工具。
  - 关键结论：**设施（facility）+ 优先级（priority）+ 动作（action）** 是 syslog 规则的核心。

## 设施与优先级

| 设施（facility）        | 含义               |
| ------------------- | ---------------- |
| `kern`              | 内核消息             |
| `auth` / `authpriv` | 认证、授权相关（登录、sudo） |
| `daemon`            | 系统守护进程           |
| `mail`              | 邮件系统             |
| `cron`              | 计划任务             |
| `syslog`            | syslog 本身        |
| `user`              | 用户进程             |
| `local0`–`local7`   | 自定义设施，供应用单独使用    |

优先级与 journald 一致：`emerg(0) alert crit err warning notice info
debug(7)`，见 [journalctl](0257_Tools_OS_journalctl.md)。

## 配置

主配置 `/etc/rsyslog.conf`，附加配置在 `/etc/rsyslog.d/*.conf`（按文件名顺序加载）。

规则格式：`选择器 动作`

``` text
# 选择器：设施.优先级    动作：写入的文件
auth,authpriv.*              /var/log/auth.log
*.*;auth,authpriv.none       -/var/log/syslog
kern.*                       -/var/log/kern.log
mail.err                     /var/log/mail.err
local3.*                     /var/log/myapp.log

# 把所有 err 及以上发给远程服务器（@ 表示 UDP，@@ 表示 TCP）
*.err                        @@loghost.example.com:514
```

| 写法                 | 含义                        |
| ------------------ | ------------------------- |
| `auth.*`           | auth 设施的所有优先级             |
| `*.err`            | 所有设施的 err 及更严重            |
| `mail.=info`       | 仅 info 这一个优先级             |
| `*.*;auth.none`    | 所有，但排除 auth               |
| 路径前加 `-`           | 异步写入，不每次同步落盘，性能更好但可能丢最后几条 |
| `@host` / `@@host` | 转发到远程（UDP / TCP）          |
| `:omusrmsg:*`      | 发送给所有登录用户                 |

### 新式（RainerScript）语法示例

``` text
if $programname == 'myapp' then /var/log/myapp.log
& stop
template(name="json" type="list") { constant(value="{\"time\":\"") property(name="timereported") constant(value="\",\"msg\":\"") property(name="msg") constant(value="\"}\n") }
```

`& stop` 表示匹配后不再继续处理，避免同一条日志重复写入 `/var/log/syslog`。

## 管理

``` bash
sudo systemctl status rsyslog          # 见 systemctl 文章
sudo systemctl restart rsyslog         # 修改配置后重启
sudo rsyslogd -N1                      # 检查配置语法
logger -p local3.info "hello from script"      # 发送测试日志
logger -t myapp -p user.err "something failed"
tail -f /var/log/syslog                # 观察，见 cat less head tail 文章
```

脚本里可用 `logger` 把消息发给 syslog，实现统一收集。

## 集中式日志服务器

接收端（服务器）启用 TCP 监听，`/etc/rsyslog.d/10-server.conf`：

``` text
module(load="imtcp")
input(type="imtcp" port="514")
template(name="remote" type="string" string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")
if $fromhost-ip != '127.0.0.1' then ?remote
& stop
```

发送端（客户端）`/etc/rsyslog.d/50-forward.conf`：

``` text
*.* action(type="omfwd" target="loghost.example.com" port="514" protocol="tcp"
           action.resumeRetryCount="-1" queue.type="LinkedList" queue.size="10000")
```

要点：使用 TCP + 队列，避免网络短暂故障时丢日志；需要加密时使用 TLS（`gtls` 模块）；防火墙放行对应端口，见
[防火墙](0271_Tools_Networks_Firewall.md)。

## 日志文件与轮转

文本日志会不断增长，由 [logrotate](0276_Tools_OS_logrotate.md) 定期切割、压缩、删除：

``` bash
ls -lh /var/log/syslog*       # syslog  syslog.1  syslog.2.gz ...
```

rsyslog 在轮转后需要重新打开日志文件，logrotate 的 `postrotate` 会 `systemctl kill -s HUP
rsyslog` 或 `rsyslog-rotate`。

## 常用日志文件

| 文件                  | 内容（Debian/Ubuntu） | RedHat 系对应          |
| ------------------- | ----------------- | ------------------- |
| `/var/log/syslog`   | 全局系统日志            | `/var/log/messages` |
| `/var/log/auth.log` | 登录、sudo、ssh       | `/var/log/secure`   |
| `/var/log/kern.log` | 内核消息              | 同 messages          |
| `/var/log/cron.log` | 计划任务（需启用）         | `/var/log/cron`     |
| `/var/log/dpkg.log` | 软件包安装记录           | `/var/log/dnf.log`  |

更多对照见 [Logs 对照](0136_Logs.md)、[系统 log](0127_Tools_OS_log.md)。

## 常见问题

1.  **`/var/log/syslog` 不存在**：新系统可能没装 rsyslog，只用 journal，`sudo apt
    install rsyslog`。
2.  **日志重复**：规则匹配多次，使用 `& stop`。
3.  **修改配置不生效**：`rsyslogd -N1` 检查语法后重启；有错误时 rsyslog 可能忽略该文件。
4.  **远程日志丢失**：UDP 不可靠，改 TCP + 队列；检查网络与防火墙。
5.  **日志磁盘写满**：配合 logrotate 和监控，见 [du df](0226_Tools_File_DiskUsage.md)。
6.  **应用日志没出现**：应用没有使用 syslog，需要应用自己配置，或交给 systemd 捕获其 stdout，见 [unit
    文件编写](0254_Linux_systemd_Unit.md)。

## 相关文章

  - [系统 log](0127_Tools_OS_log.md)
  - [Logs 对照](0136_Logs.md)
  - [logrotate](0276_Tools_OS_logrotate.md)
  - [journalctl](0257_Tools_OS_journalctl.md)
