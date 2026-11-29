-----

| Title     | Tools TaskSchedule SystemdTimer                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:32Z`                               |
| Updated @ | `2026-11-29T16:34:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/253) |

-----

# systemd timer

systemd timer 是 systemd 提供的**定时任务**机制，可以替代 cron。一个 timer
单元（`.timer`）负责"什么时候触发"，触发后启动同名的 service
单元（`.service`）执行具体任务。传统 cron 见
[crontab](0071_Tools_TaskSchedule_crontab.md)。

## 为什么用 timer

| 特性           | cron           | systemd timer                                 |
| ------------ | -------------- | --------------------------------------------- |
| 日志           | 邮件或自己重定向       | 自动进 journal，`journalctl -u` 查看                |
| 错过的任务（关机/休眠） | 丢失（除非 anacron） | `Persistent=true` 开机后补执行                      |
| 依赖与环境控制      | 弱，环境变量少        | 可声明依赖、资源限制、沙箱                                 |
| 随机延迟避免同时触发   | 需自己写           | `RandomizedDelaySec`                          |
| 立即手动触发测试     | 不方便            | `systemctl start xxx.service`                 |
| 配置复杂度        | 一行             | 两个文件                                          |
| 调试           | 较难             | `systemctl status`、`systemd-analyze calendar` |

## 组成

``` mermaid
flowchart LR
    T["backup.timer 何时触发"] -->|"到点激活"| S["backup.service 执行什么"]
    S --> P["ExecStart 实际命令 脚本"]
    S --> J["stdout / stderr 写入 journal"]
```

图中：

  - timer 与 service **默认同名**（`backup.timer` 触发 `backup.service`），也可用
    `Unit=` 指定。
  - timer 只负责时间；service 描述如何运行任务（用户、环境、超时等）。
  - 关键结论：先把任务写成 oneshot service 并能手动运行成功，再加 timer。

## 示例：每天凌晨 2 点备份

`/etc/systemd/system/backup.service`：

``` ini
[Unit]
Description=Daily backup

[Service]
Type=oneshot
User=backup
ExecStart=/usr/local/bin/backup.sh
Nice=10
IOSchedulingClass=idle
```

`/etc/systemd/system/backup.timer`：

``` ini
[Unit]
Description=Run backup daily at 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=10min

[Install]
WantedBy=timers.target
```

启用：

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer      # 启用的是 timer，不是 service
systemctl list-timers --all                   # 查看所有定时器与下次触发时间
systemctl status backup.timer
journalctl -u backup.service -e               # 看执行日志
sudo systemctl start backup.service           # 手动立即执行一次，用于测试
```

命令见 [systemctl](0186_Tools_OS_systemctl.md)，unit 写法见 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## 触发方式

timer 有两类触发：

| 类型   | 指令                                                                   | 含义             |
| ---- | -------------------------------------------------------------------- | -------------- |
| 日历时间 | `OnCalendar=`                                                        | 按墙上时钟（类似 cron） |
| 单调时间 | `OnBootSec=`、`OnStartupSec=`、`OnUnitActiveSec=`、`OnUnitInactiveSec=` | 相对某个事件经过一段时间   |

``` ini
OnBootSec=5min              # 开机后 5 分钟执行
OnUnitActiveSec=1h          # 上次激活后每隔 1 小时
OnCalendar=hourly           # 每小时（简写：minutely/hourly/daily/weekly/monthly/yearly）
```

## OnCalendar 语法

格式：`星期 年-月-日 时:分:秒`，各部分可省略，`*` 表示任意，`,` 列表，`..` 范围，`/` 步长。

| 表达式                    | 含义         |
| ---------------------- | ---------- |
| `*-*-* 02:00:00`       | 每天 02:00   |
| `Mon *-*-* 09:00`      | 每周一 09:00  |
| `Mon..Fri *-*-* 18:30` | 工作日 18:30  |
| `*-*-01 00:00`         | 每月 1 日 0 点 |
| `*:0/15`               | 每 15 分钟    |
| `2026-12-31 23:59:59`  | 指定时间点      |
| `weekly`               | 每周一 00:00  |

校验表达式：

``` bash
systemd-analyze calendar 'Mon..Fri *-*-* 18:30'
systemd-analyze calendar --iterations=5 '*:0/15'     # 显示接下来 5 次触发时间
```

输出的 `Normalized form` 与 `Next elapse` 能让你确认表达式含义。

## 重要参数

| 参数                    | 含义                        |
| --------------------- | ------------------------- |
| `Persistent=true`     | 若在应触发的时刻机器是关机的，下次开机后补执行一次 |
| `RandomizedDelaySec=` | 随机延迟，避免大量机器同时触发           |
| `AccuracySec=`        | 允许的时间误差（默认 1 分钟，用于合并唤醒节能） |
| `Unit=`               | 指定要激活的 unit（默认同名 service） |
| `WakeSystem=true`     | 休眠时唤醒系统执行                 |

## 用户级 timer

不需要 root，放在 `~/.config/systemd/user/`：

``` bash
systemctl --user enable --now mytask.timer
loginctl enable-linger $USER          # 未登录时也能运行
```

## 一次性定时：systemd-run

``` bash
systemd-run --on-active=30min /usr/local/bin/task.sh         # 30 分钟后执行一次
systemd-run --on-calendar='tomorrow 08:00' ./report.sh
systemd-run --user --on-active=10 notify-send hi
```

与 [at](0037_Tools_TaskSchedule_at.md) 类似，但日志和管理更统一。

## 常见问题

1.  **timer 启用了但没触发**：确认 enable 的是 `.timer`，`list-timers` 看 `NEXT`；检查
    `OnCalendar` 表达式。
2.  **service 启动失败**：先手动 `systemctl start xxx.service`，看 `journalctl -u
    xxx.service`。
3.  **环境变量缺失**：service 里用 `Environment=` 或 `EnvironmentFile=`，不会继承你的
    Shell，见 [环境变量与 PATH](0202_Tools_Shell_Env.md)。
4.  **时区问题**：`OnCalendar` 使用系统本地时区，可显式写 `... UTC`，时区设置见 [时区与
    timedatectl](0279_Tools_OS_timedatectl.md)。
5.  **任务重叠运行**：`Type=oneshot` 的 service 在运行期间不会被重复触发。
6.  **从 cron 迁移**：可用 `systemd-cron` 兼容，或手动改写。

## 相关文章

  - [任务调度总览](0040_Tools_TaskSchedule.md)
  - [crontab](0071_Tools_TaskSchedule_crontab.md)、[at](0037_Tools_TaskSchedule_at.md)
  - [systemd](0187_Linux_systemd.md)
