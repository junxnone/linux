-----

| Title     | Linux systemd                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:18Z`                               |
| Updated @ | `2026-11-29T15:50:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/187) |

-----

# systemd

systemd 是现代 Linux 发行版（Ubuntu、Debian、RHEL、Fedora、Arch 等）默认的 init
系统，是内核启动后运行的第一个用户态进程（PID 1），负责启动、监督和管理系统服务。

## 为什么需要它

  - **并行启动**：按依赖关系并行启动服务，比传统 SysV init 的串行脚本更快。
  - **统一管理**：服务、挂载、定时器、套接字、设备等都用统一的 unit 描述。
  - **进程监督**：服务异常退出可以自动重启，并用 cgroup 跟踪服务的所有子进程。
  - **统一日志**：`journald` 收集服务 stdout/stderr 和系统日志，见 [系统
    log](0127_Tools_OS_log.md)。

## 核心概念

下图展示 systemd 的核心组件和它们之间的关系。

``` mermaid
flowchart TD
    K[内核] --> P1["PID 1: systemd"]
    P1 --> U[Unit 单元]
    U --> S[".service 服务"]
    U --> T[".target 目标"]
    U --> M[".mount / .automount 挂载"]
    U --> TM[".timer 定时器"]
    U --> SO[".socket 套接字"]
    P1 --> J[journald 日志]
    P1 --> L[logind 登录]
    P1 --> C[systemctl 命令行]
```

图中：

  - 内核启动后执行 `/sbin/init`，在 systemd 系统上它是指向 systemd 的链接，成为 PID 1。
  - Unit（单元）是 systemd 管理的最小对象，类型由后缀区分；systemd 根据 unit 文件中的依赖关系决定启动顺序。
  - `systemctl` 是用户操作 systemd 的入口，`journald` 和 `logind` 是同一项目提供的配套守护进程。
  - 关键结论：运维动作都归结为"对某个 unit 做什么"。

## Unit 类型

| 类型                | 后缀         | 作用                                  |
| ----------------- | ---------- | ----------------------------------- |
| service           | `.service` | 守护进程或一次性任务                          |
| target            | `.target`  | 一组 unit 的集合，相当于"运行级别"，见后续 target 文章 |
| timer             | `.timer`   | 定时触发其他 unit，替代 cron                 |
| socket            | `.socket`  | 套接字激活：有连接时才启动服务                     |
| mount / automount | `.mount`   | 文件系统挂载点，对应 fstab                    |
| path              | `.path`    | 监视路径变化触发 unit                       |
| slice             | `.slice`   | cgroup 资源分组                         |
| device            | `.device`  | 内核识别出的设备，由 udev 生成                  |

## unit 文件位置

优先级从高到低：

| 路径                                                   | 用途                    |
| ---------------------------------------------------- | --------------------- |
| `/etc/systemd/system/`                               | 管理员自定义、覆盖，**自己写的放这里** |
| `/run/systemd/system/`                               | 运行时临时生成               |
| `/usr/lib/systemd/system/`（或 `/lib/systemd/system/`） | 软件包安装的默认 unit，不要直接改   |

覆盖软件包 unit 的推荐方式：`sudo systemctl edit foo.service`，会在
`/etc/systemd/system/foo.service.d/override.conf` 中生成补丁文件。

## 依赖与顺序

| 指令                   | 含义                  |
| -------------------- | ------------------- |
| `Requires=`          | 强依赖：依赖项失败则自己也失败     |
| `Wants=`             | 弱依赖：尽量启动，失败不影响自己    |
| `After=` / `Before=` | 仅决定**启动顺序**，不决定是否启动 |
| `Conflicts=`         | 互斥                  |

表后说明：依赖（要不要启动）与顺序（先后）是两件独立的事，常需同时写，例如 `Wants=network-online.target` 加
`After=network-online.target`。

## 查看系统状态

``` bash
systemctl status                      # 总览
systemctl --failed                    # 失败的 unit
systemctl list-units --type=service   # 运行中的服务
systemd-analyze                       # 启动耗时
systemd-analyze blame                 # 各 unit 启动耗时排序
systemd-analyze critical-chain        # 启动关键路径
```

常用的服务启停操作见 [systemctl](0186_Tools_OS_systemctl.md)。

## 与传统 SysV init 对照

| 传统                    | systemd                       |
| --------------------- | ----------------------------- |
| `service nginx start` | `systemctl start nginx`       |
| `chkconfig nginx on`  | `systemctl enable nginx`      |
| `/etc/init.d/` 脚本     | `.service` unit 文件            |
| 运行级别 0–6              | target（如 `multi-user.target`） |
| `/var/log/messages`   | `journalctl`                  |

## 相关文章

  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [systemd 管理 V2Ray](0171_Tools_Networks_Proxy_V2Ray_Systemd.md)
  - [crontab](0071_Tools_TaskSchedule_crontab.md)
  - [进程管理总览](0032_Tools_Process.md)
  - [Logs 对照](0136_Logs.md)
