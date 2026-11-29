-----

| Title     | Linux systemd Autostart                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:46Z`                               |
| Updated @ | `2026-11-29T16:34:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/256) |

-----

# 开机自启

让一个程序在系统启动时自动运行，在 Linux 上有多种方法。**推荐用 systemd 服务**，其次是 cron 的 `@reboot`
等简易办法。桌面应用的自启则走桌面环境的 autostart 机制。

## 方法对比

| 方法              | 适用            | 优点                 | 缺点               |
| --------------- | ------------- | ------------------ | ---------------- |
| systemd 服务      | 后台服务、守护进程     | 依赖管理、自动重启、日志、资源限制  | 需编写 unit         |
| systemd 用户服务    | 不需 root 的个人服务 | 无需 root            | 默认需用户登录，或 linger |
| cron `@reboot`  | 简单脚本          | 一行即可，不需 root       | 无依赖控制、无自动重启      |
| `/etc/rc.local` | 遗留系统          | 简单                 | 许多发行版默认禁用，不推荐    |
| 桌面 autostart    | 带图形界面的应用      | 在用户登录桌面后启动         | 非开机、非系统级         |
| 容器重启策略          | Docker 容器     | `--restart=always` | 依赖 Docker 守护进程   |

## 方法一：systemd 服务（推荐）

1.  写 unit 文件 `/etc/systemd/system/myapp.service`（详见 [unit
    文件编写](0254_Linux_systemd_Unit.md)）：

<!-- end list -->

``` ini
[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/opt/myapp/run.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

2.  启用并启动：

<!-- end list -->

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp.service
systemctl is-enabled myapp       # enabled
systemctl status myapp
```

``` mermaid
flowchart LR
    A["systemctl enable myapp"] --> B["创建符号链接 multi-user.target.wants/myapp.service"]
    B --> C[下次开机 multi-user.target 启动]
    C --> D[自动拉起 myapp]
```

图中：

  - `enable` 的本质只是建立符号链接，**并不立即启动**服务；`enable --now` 同时启动。
  - 开机时 systemd 到达 `multi-user.target`，会把其 `.wants/` 目录里的服务一并启动，见
    [target 与启动级别](0255_Linux_systemd_Target.md)。
  - 取消自启：`systemctl disable myapp`；彻底禁止被启动：`systemctl mask myapp`。

对现有软件包提供的服务，直接启用即可：

``` bash
sudo systemctl enable --now nginx ssh docker
systemctl list-unit-files --state=enabled      # 查看已启用的服务
```

## 方法二：用户级 systemd 服务

``` bash
mkdir -p ~/.config/systemd/user
# 编写 ~/.config/systemd/user/myapp.service，[Install] 使用 WantedBy=default.target
systemctl --user daemon-reload
systemctl --user enable --now myapp
loginctl enable-linger $USER          # 即使没有登录，开机也启动
```

不开启 linger 时，用户服务在**用户登录后**才启动、**登出后**停止。

## 方法三：cron 的 @reboot

``` bash
crontab -e
# 添加：
@reboot /home/alice/start.sh >> /home/alice/start.log 2>&1
```

特点：以该用户身份运行，环境变量很少（使用绝对路径），没有依赖控制，见
[crontab](0071_Tools_TaskSchedule_crontab.md)。需要等待网络时可在脚本里加 `sleep`
或检测，不如 systemd 可靠。

## 方法四：/etc/rc.local

``` bash
sudo tee /etc/rc.local <<'EOF'
#!/bin/bash
/opt/myapp/start.sh &
exit 0
EOF
sudo chmod +x /etc/rc.local
sudo systemctl enable rc-local     # 部分系统需启用兼容服务
```

这是 SysV 时代的遗留机制，新系统不推荐。

## 方法五：桌面应用自启

在 `~/.config/autostart/` 中放置 `.desktop` 文件：

``` ini
[Desktop Entry]
Type=Application
Name=MyApp
Exec=/usr/bin/myapp --minimized
X-GNOME-Autostart-enabled=true
```

或使用桌面环境的"启动应用程序"设置，GNOME/KDE 见
[GNOME](0118_Desktop_GNOME.md)、[KDE](0117_Desktop_KDE.md)。

## 验证与排错

``` bash
sudo reboot                               # 实际重启验证
systemd-analyze blame | head              # 开机时各服务耗时
systemctl --failed                        # 失败的服务
journalctl -b -u myapp                    # 本次启动以来该服务的日志
journalctl -b -p err                      # 本次启动的错误日志
```

## 常见问题

1.  **手动能运行，开机不启动**：多数是环境差异（PATH、HOME、工作目录）或依赖顺序（网络、挂载点未就绪）。在 unit
    中显式设置并加 `After=`/`RequiresMountsFor=`。
2.  **启动时网络未就绪**：用 `After=network-online.target` +
    `Wants=network-online.target`。
3.  **脚本没有执行权限**：`chmod +x`，见 [权限](0184_Linux_Permission.md)。
4.  **服务启动后立刻退出**：程序自己进入后台，`Type=simple` 会误判；让它前台运行。
5.  **想临时禁止自启但保留**：`systemctl disable`；想彻底禁止：`mask`。
6.  **Docker 容器开机启动**：`docker run --restart=unless-stopped`，并确保
    `docker.service` 已启用，见 [Docker 基础](0295_Linux_Container_Docker.md)。

## 相关文章

  - [systemd](0187_Linux_systemd.md)
  - [systemctl](0186_Tools_OS_systemctl.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [任务调度总览](0040_Tools_TaskSchedule.md)
