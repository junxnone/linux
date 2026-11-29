-----

| Title     | Tools OS logrotate                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:47:03Z`                               |
| Updated @ | `2026-11-29T16:47:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/276) |

-----

# logrotate

日志文件会不断增大，最终占满磁盘。logrotate
是日志**轮转**工具：按时间或大小把日志切成多份（`app.log`、`app.log.1`、`app.log.2.gz`…），压缩旧文件，删除过期文件，保证日志占用可控。系统默认每天运行一次，由
systemd timer 或 cron 触发。

## 轮转过程

``` mermaid
flowchart LR
    A["app.log 当前日志"] -->|"轮转"| B["app.log.1"]
    B --> C["app.log.2.gz 压缩"]
    C --> D["app.log.3.gz"]
    D -->|"超过保留份数"| E[删除]
    A2["新的空 app.log"] --> A
```

图中：

  - 每次轮转，当前日志改名为 `.1`，原有的 `.1` 变 `.2`（并压缩），依次后移，超过保留份数的最旧一份被删除。
  - 轮转后需要有一个新的空日志文件供程序继续写入，这一步的方式（`create` 或
    `copytruncate`）是配置中最容易出问题的部分。
  - 关键结论：**轮转只改文件名，程序必须重新打开日志文件**，否则它会继续往已被改名的旧文件里写。

## 配置文件

| 文件                          | 说明                                  |
| --------------------------- | ----------------------------------- |
| `/etc/logrotate.conf`       | 全局默认设置，并 `include /etc/logrotate.d` |
| `/etc/logrotate.d/*`        | 各软件的轮转配置（nginx、rsyslog、apt…），软件包自带  |
| `/var/lib/logrotate/status` | 记录上次轮转时间                            |

## 配置示例

`/etc/logrotate.d/myapp`：

``` text
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp adm
    dateext
    sharedscripts
    postrotate
        systemctl kill -s HUP myapp.service > /dev/null 2>&1 || true
    endscript
}
```

常用指令：

| 指令                             | 含义                                   |
| ------------------------------ | ------------------------------------ |
| `daily` / `weekly` / `monthly` | 轮转周期                                 |
| `size 100M`                    | 超过该大小才轮转（与周期互斥）                      |
| `maxsize 100M`                 | 周期未到但超过该大小也轮转                        |
| `rotate N`                     | 保留 N 份旧日志                            |
| `maxage N`                     | 删除 N 天前的旧日志                          |
| `compress` / `nocompress`      | 用 gzip 压缩旧日志；`compresscmd xz` 改用 xz  |
| `delaycompress`                | 延迟一次再压缩，最新的 `.1` 保持未压缩（程序可能仍在写它）     |
| `missingok`                    | 日志不存在不报错                             |
| `notifempty`                   | 日志为空不轮转                              |
| `create 0640 user group`       | 轮转后创建新日志并设置权限                        |
| `copytruncate`                 | 复制内容后把原文件截断为 0（不需要通知程序，但复制间隙可能丢少量日志） |
| `dateext`                      | 旧文件用日期后缀，如 `app.log-20261130`，而不是数字  |
| `sharedscripts`                | 通配符匹配多个文件时，postrotate 脚本只执行一次        |
| `postrotate … endscript`       | 轮转后执行的命令，常用于让程序重新打开日志                |
| `su user group`                | 以指定用户轮转（目录权限不安全时需要）                  |

文件权限与属主见 [权限](0184_Linux_Permission.md)。

## create 与 copytruncate

| 方式                         | 原理                           | 优点      | 缺点                     |
| -------------------------- | ---------------------------- | ------- | ---------------------- |
| `create` + `postrotate` 通知 | 改名后新建文件，并通知程序重新打开（常发 SIGHUP） | 不丢日志，高效 | 需要程序支持重新打开日志           |
| `copytruncate`             | 复制旧内容到 `.1`，再把原文件清空          | 程序无需配合  | 复制到截断之间产生的日志会丢；大文件复制耗时 |

程序支持信号时用前者；不支持（如某些 Java/Python 脚本）才用 `copytruncate`。信号见
[信号详解](0249_Tools_Process_Signal.md)，被 `rm` 但仍打开的日志占用空间的问题见
[lsof](0252_Tools_Process_lsof.md)。

## 手动运行与测试

``` bash
sudo logrotate -d /etc/logrotate.d/myapp      # -d 调试：只显示将做什么，不真正执行
sudo logrotate -v /etc/logrotate.d/myapp      # 详细执行
sudo logrotate -f /etc/logrotate.d/myapp      # -f 强制轮转，忽略时间/大小条件
sudo logrotate -f /etc/logrotate.conf         # 强制所有
cat /var/lib/logrotate/status                 # 上次轮转记录
```

**新写的配置先用 `-d` 检查**，确认语法与路径无误再启用。

## 触发时机

``` bash
systemctl list-timers | grep logrotate        # 新系统：logrotate.timer，见 systemd timer 文章
ls /etc/cron.daily/logrotate                  # 旧系统：cron.daily
```

对每小时轮转的需求：配置 `hourly` 并让 logrotate 每小时被调用（需要在 `/etc/cron.hourly` 或 timer
中增加），见 [systemd
timer](0253_Tools_TaskSchedule_SystemdTimer.md)、[crontab](0071_Tools_TaskSchedule_crontab.md)。

## 与 journald 的区别

systemd 的 journal 日志有自己的容量与保留策略（`SystemMaxUse`、`journalctl
--vacuum-size`），**不使用 logrotate**，见
[journalctl](0257_Tools_OS_journalctl.md)。logrotate 管理的是文本日志文件（rsyslog
输出、nginx、应用自写日志等），见 [rsyslog](0275_Tools_OS_rsyslog.md)。

## 为你自己的应用配置日志

1.  日志写到固定目录，如 `/var/log/myapp/`，并设置好属主。
2.  写一个 `/etc/logrotate.d/myapp` 配置。
3.  确认程序能在 HUP 信号下重新打开日志，否则用 `copytruncate`。
4.  用 `logrotate -d` 测试，再 `-f` 强制一次，检查结果。
5.  监控磁盘空间，见 [du df](0226_Tools_File_DiskUsage.md)。

## 常见问题

1.  **轮转后程序还在写旧文件**：没有通知程序重新打开日志；添加 postrotate 的信号，或改 `copytruncate`。
2.  **`error: skipping ... because parent directory has insecure
    permissions`**：日志目录被非 root 用户写，需 `su user group` 指令或修正目录权限。
3.  **配置没生效**：语法错误会让整个文件被跳过，用 `-d` 检查；确认被 `/etc/logrotate.d` 包含。
4.  **轮转了但磁盘没释放**：程序仍持有已删除的旧文件，见 lsof。
5.  **没有压缩**：配置了 `compress` 但被 `delaycompress` 延迟一次，属正常。
6.  **日志文件被压缩后无法 `tail -f`**：压缩文件用 `zcat`/`zgrep`/`zless` 查看，见 [cat less
    head tail](0223_Tools_File_View.md)。

## 相关文章

  - [系统 log](0127_Tools_OS_log.md)
  - [Logs 对照](0136_Logs.md)
  - [rsyslog](0275_Tools_OS_rsyslog.md)
  - [crontab](0071_Tools_TaskSchedule_crontab.md)
