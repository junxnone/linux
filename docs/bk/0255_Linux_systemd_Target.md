-----

| Title     | Linux systemd Target                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:42Z`                               |
| Updated @ | `2026-11-29T16:34:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/255) |

-----

# target 与启动级别

target 是 systemd 中的**同步点和分组**，把一组 unit 归为一个"系统状态"。它取代了传统 SysV init
的"运行级别"（runlevel 0–6）：例如"多用户命令行模式"对应
`multi-user.target`，"图形界面"对应 `graphical.target`。

## 与运行级别的对应

| SysV 运行级别 | systemd target      | 含义                 |
| --------- | ------------------- | ------------------ |
| 0         | `poweroff.target`   | 关机                 |
| 1         | `rescue.target`     | 单用户救援模式            |
| 2、3、4     | `multi-user.target` | 多用户，命令行，网络可用       |
| 5         | `graphical.target`  | 图形界面登录             |
| 6         | `reboot.target`     | 重启                 |
| —         | `emergency.target`  | 紧急模式：只挂载根分区只读，最小环境 |

## 启动过程中的 target

``` mermaid
flowchart TD
    A[sysinit.target 系统初始化] --> B[basic.target 基础系统就绪]
    B --> C["network.target 与 network-online.target"]
    B --> D[sockets.target / timers.target]
    C --> E[multi-user.target]
    D --> E
    E --> F[graphical.target]
```

图中：

  - 启动像"关卡"：`sysinit` → `basic` → `multi-user` → `graphical`，每个 target
    在它所依赖的 unit 都就绪后达成。
  - target 之间用 `Requires`/`Wants`/`After` 建立依赖；达成 `graphical.target`
    意味着图形登录界面已可用。
  - 关键结论：服务通过 `WantedBy=multi-user.target` 挂到某个关卡，随该关卡一起启动，见 [unit
    文件编写](0254_Linux_systemd_Unit.md)。

## 常见 target

| target                            | 说明                                                                  |
| --------------------------------- | ------------------------------------------------------------------- |
| `default.target`                  | 默认启动目标，是指向 `multi-user` 或 `graphical` 的符号链接                         |
| `network.target`                  | 网络栈已配置（不保证已联网）                                                      |
| `network-online.target`           | 网络真正可用（有 IP，能联通），需要联网的服务应依赖它                                        |
| `basic.target`                    | 基础服务就绪（挂载、套接字、定时器等）                                                 |
| `sysinit.target`                  | 早期初始化完成                                                             |
| `local-fs.target`                 | 本地文件系统已挂载                                                           |
| `remote-fs.target`                | 网络文件系统已挂载，见 [NFS](0238_Tools_Remote_NFS.md)                         |
| `timers.target`                   | 所有 timer，见 [systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md) |
| `sleep.target` / `suspend.target` | 休眠、睡眠                                                               |
| `shutdown.target`                 | 关机过程                                                                |

## 查看与切换

``` bash
systemctl get-default                          # 默认 target
sudo systemctl set-default multi-user.target   # 开机进入命令行（服务器常用）
sudo systemctl set-default graphical.target    # 开机进入图形界面

systemctl list-units --type=target             # 当前已激活的 target
systemctl list-dependencies graphical.target   # 依赖树
sudo systemctl isolate multi-user.target       # 立即切换（会停止不属于该 target 的服务）
sudo systemctl isolate rescue.target           # 进入救援模式
```

`isolate` 会停止所有不被目标 target 依赖的 unit，**在图形桌面中执行 `isolate
multi-user.target` 会立即关闭桌面**。

## 一次性进入特定模式

在 GRUB 菜单中按 `e` 编辑启动项，在 `linux` 行末尾添加：

| 参数                               | 效果                 |
| -------------------------------- | ------------------ |
| `systemd.unit=rescue.target`     | 进入救援模式（需要 root 密码） |
| `systemd.unit=emergency.target`  | 紧急模式               |
| `systemd.unit=multi-user.target` | 本次以命令行启动           |
| `single` 或 `1`                   | 单用户（等价于 rescue）    |

用于修复无法正常启动的系统、重置密码等，见
[GRUB](0360_Linux_Boot_GRUB.md)、[忘记密码](0093_Ubuntu_ForgetPassword.md)、[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 自定义 target

多个服务要统一管理时，可以建自己的 target：

``` ini
# /etc/systemd/system/myapp.target
[Unit]
Description=My Application Stack
Requires=myapp-web.service myapp-worker.service
After=myapp-web.service myapp-worker.service

[Install]
WantedBy=multi-user.target
```

之后 `systemctl start myapp.target` 一次启动全部相关服务。

## 如何让服务挂到 target

`systemctl enable` 的本质就是：在 `<target>.wants/` 目录下创建指向 unit 文件的符号链接：

``` bash
ls -l /etc/systemd/system/multi-user.target.wants/
# ssh.service -> /usr/lib/systemd/system/ssh.service
```

所以 `WantedBy=multi-user.target` 对应 `multi-user.target.wants/` 里的链接，见
[开机自启](0256_Linux_systemd_Autostart.md)。

## 与传统 runlevel 命令对照

| 传统命令                   | systemd 命令                                    |
| ---------------------- | --------------------------------------------- |
| `runlevel`             | `systemctl list-units --type=target`、`who -r` |
| `init 3`               | `systemctl isolate multi-user.target`         |
| `init 5`               | `systemctl isolate graphical.target`          |
| `init 0`               | `systemctl poweroff`                          |
| `init 6`               | `systemctl reboot`                            |
| 修改 `/etc/inittab` 默认级别 | `systemctl set-default xxx.target`            |

## 常见问题

1.  **服务器启动慢，卡在
    `network-online.target`**：等待网络就绪，检查网络配置，或把不需要联网的服务去掉对它的依赖，用
    `systemd-analyze critical-chain` 定位，见
    [systemd](0187_Linux_systemd.md)。
2.  **进入图形界面失败**：切换到 `multi-user.target` 修复显卡驱动，见 [NVIDIA
    驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)。
3.  **`isolate` 报错 "is not isolatable"**：该 target 没有设置
    `AllowIsolate=yes`。
4.  **忘记当前是什么模式**：`systemctl get-default`（默认）与 `systemctl list-units
    --type=target`（当前）。

## 相关文章

  - [systemd](0187_Linux_systemd.md)
  - [systemctl](0186_Tools_OS_systemctl.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [init 与 systemd](0362_Linux_Boot_Init.md)
