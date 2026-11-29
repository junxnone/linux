-----

| Title     | Tools OS journalctl                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:52Z`                               |
| Updated @ | `2026-11-29T16:34:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/257) |

-----

# journalctl

journalctl 用来查看 systemd 日志服务 `systemd-journald` 收集的日志。它统一收集了内核日志、系统服务的
stdout/stderr、syslog 消息和审计信息，并以**结构化**方式存储，支持按服务、时间、优先级等字段快速过滤。传统文本日志对照见
[系统 log](0127_Tools_OS_log.md) 与 [Logs 对照](0136_Logs.md)。

## 基本用法

``` bash
journalctl                       # 全部日志，从最早开始（可滚动）
journalctl -e                    # 跳到末尾
journalctl -f                    # 实时跟踪（类似 tail -f）
journalctl -n 50                 # 最近 50 行
journalctl -r                    # 倒序，最新的在前
journalctl --no-pager            # 不分页，便于管道处理
journalctl -x                    # 附带解释性信息
```

## 常用过滤

| 目的         | 命令                                                           |
| ---------- | ------------------------------------------------------------ |
| 某个服务       | `journalctl -u nginx`，可多次 `-u`                               |
| 本次启动       | `journalctl -b`                                              |
| 上一次启动      | `journalctl -b -1`                                           |
| 列出所有启动记录   | `journalctl --list-boots`                                    |
| 某用户的服务     | `journalctl --user -u myapp`                                 |
| 按优先级       | `journalctl -p err`（错误及更严重）                                  |
| 按时间        | `journalctl --since "2026-11-30 09:00" --until "1 hour ago"` |
| 今天 / 昨天    | `journalctl --since today`、`--since yesterday`               |
| 某个进程       | `journalctl _PID=1234`                                       |
| 某个可执行文件    | `journalctl /usr/sbin/sshd`                                  |
| 内核消息       | `journalctl -k`（相当于 dmesg，见 [dmesg](0277_Tools_OS_dmesg.md)） |
| 按关键字（grep） | `journalctl -g 'timeout'`                                    |

``` bash
journalctl -u nginx -u php-fpm --since "10 min ago" -p warning
journalctl -b -p err --no-pager | tail -50
journalctl -u myapp -f -o cat                  # 只输出消息，用于实时观察
```

## 优先级

与 syslog 一致，数字越小越严重：

| 数字 | 名称      | 含义     |
| -- | ------- | ------ |
| 0  | emerg   | 系统不可用  |
| 1  | alert   | 必须立即处理 |
| 2  | crit    | 严重     |
| 3  | err     | 错误     |
| 4  | warning | 警告     |
| 5  | notice  | 值得注意   |
| 6  | info    | 一般信息   |
| 7  | debug   | 调试     |

`-p err` 显示 0–3；`-p warning..err` 指定范围。

## 输出格式

``` bash
journalctl -o short            # 默认
journalctl -o short-iso        # ISO 时间戳
journalctl -o cat              # 仅消息体
journalctl -o json-pretty      # 完整结构化字段
journalctl -o json | jq .      # 配合 jq，见 jq 文章
```

JSON 输出能看到全部字段（`_SYSTEMD_UNIT`、`_PID`、`_UID`、`PRIORITY`、`MESSAGE`
等），可用于排查和分析，见 [jq](0232_Tools_Text_jq.md)。

## 日志的处理方式

``` mermaid
flowchart LR
    A[服务的 stdout / stderr] --> J[systemd-journald]
    B[内核 /dev/kmsg] --> J
    C["syslog 接口 /dev/log"] --> J
    D[审计与其他来源] --> J
    J --> S[(二进制日志 /var/log/journal 或 /run/log/journal)]
    J -->|转发| R[rsyslog 文本日志]
    S --> Q[journalctl 查询]
```

图中：

  - 所有来源先汇入 journald，再以结构化二进制格式存储，因此 `journalctl` 能按字段快速过滤。
  - journald 还可把日志转发给 [rsyslog](0275_Tools_OS_rsyslog.md)，生成传统的
    `/var/log/syslog` 等文本文件。
  - 关键结论：服务只要把日志打印到 stdout/stderr，就自动进入 journal，不必自己管理日志文件。

## 持久化

默认情况下，若不存在
`/var/log/journal/`，日志**只保存在内存**（`/run/log/journal`），重启后丢失。开启持久化：

``` bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
# 或在 /etc/systemd/journald.conf 中设置 Storage=persistent
```

## 空间管理

``` bash
journalctl --disk-usage                 # 当前占用
sudo journalctl --vacuum-size=500M      # 只保留 500M
sudo journalctl --vacuum-time=2weeks    # 只保留两周
sudo journalctl --rotate                # 立即轮转
```

`/etc/systemd/journald.conf` 中的长期限制：

``` ini
[Journal]
Storage=persistent
SystemMaxUse=1G
MaxRetentionSec=1month
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

占用问题见 [du df](0226_Tools_File_DiskUsage.md)，文本日志的轮转见
[logrotate](0276_Tools_OS_logrotate.md)。

## 典型排错

``` bash
systemctl status myapp                           # 先看摘要
journalctl -u myapp -b --no-pager | tail -100    # 本次启动的完整日志
journalctl -b -1 -p err                          # 上次启动（可能崩溃前）的错误
journalctl -u ssh -g 'Failed password' --since today    # 登录失败，见 PAM
journalctl _COMM=sudo                            # 谁用过 sudo
sudo journalctl -k -g 'Out of memory'            # OOM 事件
```

服务启动失败的系统性排查见 [服务依赖与排错](0258_Linux_systemd_Troubleshooting.md)。

## 常见问题

1.  **`No journal files were found`**：权限不足，把用户加入 `systemd-journal` 或
    `adm` 组，或用 sudo。
2.  **重启后看不到旧日志**：未持久化，见上文。
3.  **日志被限速丢弃（`Suppressed N messages`）**：调高 `RateLimitBurst`。
4.  **时间显示为 UTC**：journalctl 使用本地时区；`--utc` 强制 UTC，时区见 [时区与
    timedatectl](0279_Tools_OS_timedatectl.md)。
5.  **想要文本日志**：保留 rsyslog，或 `journalctl -o short-iso > out.log` 导出。
6.  **`-f` 输出卡顿**：通过管道时缓冲，使用 `grep --line-buffered`，见
    [管道](0185_Tools_Shell_Pipe.md)。

## 相关文章

  - [系统 log](0127_Tools_OS_log.md)、[Logs 对照](0136_Logs.md)
  - [systemctl](0186_Tools_OS_systemctl.md)
  - [systemd](0187_Linux_systemd.md)
