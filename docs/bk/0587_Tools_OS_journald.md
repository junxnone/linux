-----

| Title     | Tools OS journald                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:12:02Z`                               |
| Updated @ | `2026-12-07T04:05:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/587) |

-----

# journald 配置与持久化

`systemd-journald` 收集内核、服务和 syslog 的日志，以**结构化二进制**格式存储，用
[journalctl](0257_Tools_OS_journalctl.md)
查询。默认配置下很多发行版的日志**只存于内存**（`/run/log/journal`，重启丢失），生产环境应启用持久化并限制大小。

## 存储位置

| 目录                  | 含义                 |
| ------------------- | ------------------ |
| `/run/log/journal/` | 易失（内存 tmpfs），重启后消失 |
| `/var/log/journal/` | 持久，磁盘              |

`Storage=` 设置：

| 值            | 行为                             |
| ------------ | ------------------------------ |
| `volatile`   | 仅内存                            |
| `persistent` | 仅磁盘，目录不存在会自动创建                 |
| `auto`（默认）   | `/var/log/journal` 存在则持久化，否则内存 |
| `none`       | 丢弃（转发到 syslog 除外）              |

## 启用持久化

``` bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
journalctl --list-boots                 # 能看到多次启动记录说明成功
journalctl --disk-usage
```

## 配置

`/etc/systemd/journald.conf`（或 drop-in
`/etc/systemd/journald.conf.d/*.conf`）：

``` ini
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=1G            # 日志最多占用磁盘
SystemKeepFree=2G          # 至少保留空闲空间
SystemMaxFileSize=100M     # 单文件大小
MaxRetentionSec=1month     # 保留时间
RuntimeMaxUse=200M
RateLimitIntervalSec=30s   # 速率限制：窗口内
RateLimitBurst=10000       # 最多条数，超出会丢弃并记录 "Suppressed N messages"
ForwardToSyslog=no
MaxLevelStore=info         # 低于 info 的不存储（debug 丢弃）
```

``` bash
sudo systemctl restart systemd-journald
```

## 清理与校验

``` bash
sudo journalctl --vacuum-size=500M      # 按大小清理旧日志
sudo journalctl --vacuum-time=2weeks
sudo journalctl --vacuum-files=5
sudo journalctl --rotate                # 立即轮转
sudo journalctl --verify                # 检查日志文件完整性
```

## 数据流

``` mermaid
flowchart LR
    A["内核 kmsg"] --> J["journald"]
    B["服务 stdout stderr"] --> J
    C["syslog 接口 /dev/log"] --> J
    D["sd_journal_print 结构化"] --> J
    J --> E["内存 /run/log/journal"]
    J --> F["磁盘 /var/log/journal"]
    J --> G["转发到 rsyslog 或 远程"]
```

图中：journald 汇集各来源并补充元数据（UID、unit、PID、cgroup）；可同时转发给
[rsyslog](0275_Tools_OS_rsyslog.md) 保留传统文本日志或发往集中日志系统，见 [集中日志 Loki 与
ELK](0588_Tools_OS_LogCentral.md)。

## 查询技巧

``` bash
journalctl -b -1 -p err                 # 上一次启动的错误
journalctl -u nginx --since "1 hour ago"
journalctl _UID=1000 _COMM=sshd
journalctl -o json-pretty -n 1          # 看所有字段
journalctl -k                           # 内核日志，等同 dmesg
```

## 注意

  - 只允许 `systemd-journal` 与 `adm` 组读取，普通用户使用 `sudo` 或加入组。
  - 容器内无 journald 时，应用日志输出到 stdout，由运行时收集。
  - 日志过量的原因多是死循环报错，先找源头而不仅是调大限制。

## Reference

  - `man journald.conf`
