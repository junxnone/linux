-----

| Title     | Tools OS systemctl                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:16Z`                               |
| Updated @ | `2026-11-29T15:50:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/186) |

-----

# systemctl

systemctl 是查询和控制 systemd 的命令行工具，用来启停服务、设置开机自启、查看状态和重载配置。概念见
[systemd](0187_Linux_systemd.md)。

## 服务启停

``` bash
sudo systemctl start nginx        # 启动
sudo systemctl stop nginx         # 停止
sudo systemctl restart nginx      # 重启（先停再启）
sudo systemctl reload nginx       # 重载配置，不中断服务（需服务支持）
sudo systemctl reload-or-restart nginx
systemctl status nginx            # 状态、最近日志、主进程 PID
systemctl is-active nginx         # 输出 active/inactive，适合脚本
systemctl is-enabled nginx        # 输出 enabled/disabled/masked
```

`status` 输出里的关键字段：

| 字段         | 含义                                                       |
| ---------- | -------------------------------------------------------- |
| `Loaded`   | unit 文件路径，以及 `enabled`/`disabled`（是否开机自启）                |
| `Active`   | `active (running)` 运行中；`inactive (dead)` 未运行；`failed` 失败 |
| `Main PID` | 主进程 PID                                                  |
| `CGroup`   | 该服务的进程树                                                  |
| 末尾日志       | 来自 journald 的最近日志                                        |

## 开机自启

``` bash
sudo systemctl enable nginx            # 开机自启（创建符号链接）
sudo systemctl enable --now nginx      # 自启并立即启动
sudo systemctl disable nginx           # 取消自启
sudo systemctl disable --now nginx
sudo systemctl mask nginx              # 彻底屏蔽，手动 start 也不行
sudo systemctl unmask nginx
```

  - `enable` 只是把 unit 链接到某个 target 的 `.wants` 目录，不会启动服务；`enable` 与
    `start` 彼此独立。
  - `mask` 把 unit 指向 `/dev/null`，用于彻底禁止某个服务被拉起。

## 列表与依赖

``` bash
systemctl list-units --type=service              # 当前已加载的服务
systemctl list-units --type=service --state=failed
systemctl list-unit-files --type=service         # 所有已安装的 unit 及其 enable 状态
systemctl list-dependencies nginx                # 依赖树
systemctl list-dependencies --reverse nginx      # 谁依赖它
systemctl list-timers                            # 定时器
```

## 查看与编辑 unit

``` bash
systemctl cat nginx                  # 显示生效的 unit 文件内容（含 override）
systemctl show nginx -p ExecStart    # 查看属性
sudo systemctl edit nginx            # 创建 override.conf 补丁
sudo systemctl edit --full nginx     # 复制完整 unit 并编辑
sudo systemctl daemon-reload         # 修改 unit 文件后必须执行
```

**修改或新增 unit 文件后必须执行 `daemon-reload`**，否则 systemd 仍使用旧配置。`edit`
命令会自动执行一次。

## 系统电源与目标

``` bash
sudo systemctl reboot
sudo systemctl poweroff
sudo systemctl suspend
systemctl get-default                        # 默认 target
sudo systemctl set-default multi-user.target # 默认进入命令行
sudo systemctl isolate rescue.target         # 切换到救援模式
```

## 用户级 unit

不需要 root 的服务可以放在用户目录：

``` bash
systemctl --user status
systemctl --user enable --now myapp.service    # unit 位于 ~/.config/systemd/user/
loginctl enable-linger $USER                   # 让用户服务在未登录时也运行
```

## 常见排错

1.  **`Failed to start ...`**：先 `systemctl status foo` 看摘要，再 `journalctl
    -u foo -e` 看完整日志。
2.  **`Unit foo.service not found`**：检查文件名、位置，并运行 `daemon-reload`。
3.  **`start-limit-hit`**：短时间内重启次数过多，先 `sudo systemctl reset-failed foo`
    清除状态。
4.  **修改后不生效**：是否执行了 `daemon-reload` 并 `restart`；用 `systemctl cat` 确认
    override 是否被加载。
5.  **服务在终端能跑、systemd 下失败**：多是环境变量（PATH、HOME）或工作目录不同，systemd 不会加载你的
    `~/.bashrc`。

## 命令速查

| 目的         | 命令                        |
| ---------- | ------------------------- |
| 启动 / 停止    | \`systemctl start         |
| 开机自启 / 取消  | \`systemctl enable        |
| 状态         | `systemctl status foo`    |
| 失败列表       | `systemctl --failed`      |
| 重载 unit 文件 | `systemctl daemon-reload` |
| 日志         | `journalctl -u foo -f`    |

## 相关文章

  - [systemd](0187_Linux_systemd.md)
  - [systemd 管理 V2Ray](0171_Tools_Networks_Proxy_V2Ray_Systemd.md)
  - [系统 log](0127_Tools_OS_log.md)
  - [crontab](0071_Tools_TaskSchedule_crontab.md)
