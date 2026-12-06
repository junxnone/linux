-----

| Title     | Linux systemd User                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:55Z`                               |
| Updated @ | `2026-12-06T03:07:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/565) |

-----

# 用户级 service

systemd 不仅管理系统服务，还为每个登录用户运行一个**用户级 systemd 实例**（`systemd --user`）。普通用户无需
root 就能创建自己的服务、定时器、socket，适合个人后台任务（同步、爬虫、开发服务）。系统服务见 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## 位置

| 路径                        | 说明         |
| ------------------------- | ---------- |
| `~/.config/systemd/user/` | 用户自己的 unit |
| `/etc/systemd/user/`      | 管理员为所有用户提供 |
| `/usr/lib/systemd/user/`  | 软件包提供      |

## 示例

``` ini
# ~/.config/systemd/user/syncthing.service
[Unit]
Description=Syncthing

[Service]
ExecStart=/usr/bin/syncthing serve --no-browser
Restart=on-failure

[Install]
WantedBy=default.target
```

``` bash
systemctl --user daemon-reload
systemctl --user enable --now syncthing.service
systemctl --user status syncthing
journalctl --user -u syncthing -f
systemctl --user list-timers
```

注意 `WantedBy=default.target`（不是 `multi-user.target`），并且命令要带
`--user`，**不要用 sudo**。

## 让用户服务开机即运行

默认用户实例在**首次登录时启动，最后一个会话退出时停止**。要让服务在开机时运行、登出后保持：

``` bash
sudo loginctl enable-linger $USER
loginctl show-user $USER | grep Linger
```

``` mermaid
flowchart TD
    A["用户登录"] --> B["启动 user@UID.service 即 systemd --user"]
    B --> C["启动 default.target 的用户服务"]
    D["用户全部登出"] --> E{"Linger 已启用"}
    E -->|是| F["用户实例继续运行"]
    E -->|否| G["用户实例与服务停止"]
```

图中：`enable-linger` 让用户实例脱离登录会话的生命周期，类似系统服务。

## 环境变量

用户服务的环境很干净，不继承登录 Shell 的 `PATH` 等。

``` bash
systemctl --user import-environment PATH DISPLAY       # 导入当前环境
systemctl --user set-environment FOO=bar
```

``` ini
[Service]
Environment=PATH=%h/.local/bin:/usr/bin
EnvironmentFile=%h/.config/myapp/env
```

`%h` 表示家目录，`%t` 表示 `$XDG_RUNTIME_DIR`，更多说明符见 `man systemd.unit`。

## 对比 cron 与 nohup

| 需求          | 方案                                                                                                                   |
| ----------- | -------------------------------------------------------------------------------------------------------------------- |
| 后台长期运行并自动重启 | 用户级 service                                                                                                          |
| 定时任务        | 用户级 timer，见 [systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md)，或 [crontab](0071_Tools_TaskSchedule_crontab.md) |
| 临时后台        | [nohup 与 disown](0251_Tools_Process_nohup.md)、[tmux](0051_Tools_Remote_tmux.md)                                      |

## 常见问题

  - `Failed to connect to bus: No medium found`：通过 `su`/`sudo` 切换用户后
    `XDG_RUNTIME_DIR` 缺失，使用 `machinectl shell user@` 或 `export
    XDG_RUNTIME_DIR=/run/user/$(id -u)`。
  - 服务访问图形界面需要 `DISPLAY`/`WAYLAND_DISPLAY`，见上面的 `import-environment`。

## Reference

  - `man systemd.unit`、`man loginctl`
  - [ArchWiki
    systemd/User](https://wiki.archlinux.org/title/Systemd/User)
