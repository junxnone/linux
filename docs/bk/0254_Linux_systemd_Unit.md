-----

| Title     | Linux systemd Unit                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:37Z`                               |
| Updated @ | `2026-11-29T16:34:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/254) |

-----

# unit 文件编写

systemd 用 **unit 文件**描述一个服务（或挂载、定时器等）。把自己的程序写成 `.service`
单元，就能获得开机自启、崩溃自动重启、统一日志、资源限制等能力。概念见
[systemd](0187_Linux_systemd.md)，操作命令见
[systemctl](0186_Tools_OS_systemctl.md)。

## 文件位置与基本结构

自己编写的放在 `/etc/systemd/system/myapp.service`。文件是 INI 风格，分为若干段：

``` ini
[Unit]
Description=My Application
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment=APP_ENV=production
EnvironmentFile=-/etc/myapp/env
ExecStart=/opt/myapp/bin/server --port 8080
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp.service
systemctl status myapp
journalctl -u myapp -f
```

## 三个段

``` mermaid
flowchart TD
    A["[Unit] 描述与依赖关系"] --> B["[Service] 如何运行"]
    B --> C["[Install] 如何被启用 enable"]
```

图中：

  - `[Unit]`：元信息和依赖顺序，不含运行细节。
  - `[Service]`（对于其他类型则是 `[Timer]`、`[Socket]`、`[Mount]` 等）：怎么启动、停止、重启。
  - `[Install]`：仅在 `systemctl enable` 时使用，决定被哪个 target 拉起。

## \[Unit\] 段

| 指令                     | 含义                 |
| ---------------------- | ------------------ |
| `Description=`         | 一句话描述，`status` 里显示 |
| `Documentation=`       | 文档链接               |
| `After=` / `Before=`   | **启动顺序**：在谁之后 / 之前 |
| `Requires=`            | 强依赖，依赖失败则自己也失败     |
| `Wants=`               | 弱依赖，推荐优先使用         |
| `BindsTo=` / `PartOf=` | 生命周期绑定             |
| `Conflicts=`           | 互斥                 |
| `ConditionPathExists=` | 条件不满足则跳过启动         |

需要网络可用时：`After=network-online.target` 与 `Wants=network-online.target`
配合使用。依赖与排错见 [服务依赖与排错](0258_Linux_systemd_Troubleshooting.md)。

## \[Service\] 段

### Type：启动类型

| Type         | 含义                               | 适用                   |
| ------------ | -------------------------------- | -------------------- |
| `simple`（默认） | `ExecStart` 的进程就是主进程，立即视为已启动     | 前台运行的服务              |
| `exec`       | 同 simple，但等 `exec()` 成功才算启动      | 同上，更严格               |
| `forking`    | 进程 fork 后父进程退出，子进程是主进程           | 传统守护进程，需配 `PIDFile=` |
| `oneshot`    | 执行一次后退出，常配 `RemainAfterExit=yes` | 初始化脚本、被 timer 触发的任务  |
| `notify`     | 服务通过 `sd_notify` 通知就绪            | 支持 systemd 的程序       |
| `idle`       | 等其他任务完成后再启动                      | 控制台输出等               |

**现代服务建议让程序前台运行，用 `Type=simple`**，不要自己 daemonize。

### 执行相关

| 指令                                     | 含义                                         |
| -------------------------------------- | ------------------------------------------ |
| `ExecStart=`                           | 启动命令，**必须使用绝对路径**；不是 Shell，没有管道、重定向、`~` 展开 |
| `ExecStartPre=` / `ExecStartPost=`     | 启动前 / 后执行                                  |
| `ExecStop=` / `ExecReload=`            | 停止 / 重载命令；`$MAINPID` 为主进程 PID              |
| `WorkingDirectory=`                    | 工作目录                                       |
| `User=` / `Group=`                     | 以哪个用户运行（避免用 root）                          |
| `Environment=` / `EnvironmentFile=`    | 环境变量；文件路径前加 `-` 表示文件不存在也不报错                |
| `TimeoutStartSec=` / `TimeoutStopSec=` | 启动 / 停止超时                                  |

需要 Shell 特性时：`ExecStart=/bin/bash -c 'cmd1 | cmd2 > /var/log/x'`，Shell
语法见 [管道](0185_Tools_Shell_Pipe.md) 与
[重定向](0183_Tools_Shell_Redirect.md)。

### 重启策略

| `Restart=`    | 何时重启               |
| ------------- | ------------------ |
| `no`（默认）      | 从不                 |
| `on-failure`  | 非零退出码、被信号杀死、超时     |
| `on-abnormal` | 被信号杀死、超时           |
| `always`      | 无论如何都重启（除非手动 stop） |

``` ini
Restart=on-failure
RestartSec=5
StartLimitIntervalSec=60
StartLimitBurst=5          # 60 秒内最多重启 5 次，否则进入 failed
```

### 资源与安全加固

``` ini
LimitNOFILE=65536          # 对应 ulimit -n，见 ulimit 文章
MemoryMax=1G               # cgroup 内存上限
CPUQuota=50%               # CPU 限额
Nice=10
NoNewPrivileges=yes
ProtectSystem=strict       # 文件系统只读
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/myapp
StateDirectory=myapp       # 自动创建 /var/lib/myapp 并设置属主
```

这些选项让服务在沙箱中运行，即使被入侵影响也有限。`systemd-analyze security myapp` 可以对服务的安全性打分。

## \[Install\] 段

| 指令                           | 含义                              |
| ---------------------------- | ------------------------------- |
| `WantedBy=multi-user.target` | enable 后，在进入多用户（命令行）运行级别时启动；最常用 |
| `WantedBy=graphical.target`  | 桌面环境才需要                         |
| `Alias=`                     | 别名                              |

target 的含义见 [target 与启动级别](0255_Linux_systemd_Target.md)。

## 覆盖已有 unit（drop-in）

不要直接改 `/usr/lib/systemd/system/` 中软件包提供的文件，用 override：

``` bash
sudo systemctl edit nginx           # 生成 /etc/systemd/system/nginx.service.d/override.conf
```

``` ini
[Service]
LimitNOFILE=100000
ExecStart=
ExecStart=/usr/sbin/nginx -g 'daemon off;'
```

注意：对列表类指令（如 `ExecStart=`）要**先写一个空赋值清空**，再写新值。

## 模板单元

文件名以 `@` 结尾，如 `worker@.service`，用 `%i` 引用实例名：

``` ini
[Service]
ExecStart=/opt/app/worker --id %i
```

``` bash
sudo systemctl enable --now worker@1 worker@2
```

## 验证与调试

``` bash
systemd-analyze verify /etc/systemd/system/myapp.service    # 检查语法
systemctl cat myapp                                         # 查看实际生效内容
systemctl show myapp -p ExecStart,Restart                   # 查看属性
journalctl -u myapp -b                                      # 本次启动以来的日志
```

## 常见问题

1.  **`Failed to execute ... No such file or directory`**：`ExecStart`
    没有写绝对路径，或文件无执行权限，见 [权限](0184_Linux_Permission.md)。
2.  **改了文件不生效**：忘记 `daemon-reload`。
3.  **服务立即退出**：`Type=simple` 的程序自己 fork 到后台；改为前台运行或用 `Type=forking`。
4.  **环境变量没有 `$HOME`、`$PATH`**：systemd 不加载 Shell 配置，显式设置 `Environment=`。
5.  **`$VAR` 没被展开**：`ExecStart` 里的 `$VAR` 来自 unit 的环境，不是 Shell 变量；需要
    Shell 展开用 `bash -c`。
6.  **百分号 `%`**：unit 文件中 `%` 是特殊字符，字面百分号写 `%%`。

## 相关文章

  - [systemd](0187_Linux_systemd.md)
  - [systemctl](0186_Tools_OS_systemctl.md)
  - [systemd 管理 V2Ray](0171_Tools_Networks_Proxy_V2Ray_Systemd.md)
  - [开机自启](0256_Linux_systemd_Autostart.md)
