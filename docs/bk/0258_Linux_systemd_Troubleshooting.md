-----

| Title     | Linux systemd Troubleshooting                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:56Z`                               |
| Updated @ | `2026-11-29T16:34:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/258) |

-----

# 服务依赖与排错

服务起不来、起来又退出、开机时慢，是 systemd 最常见的问题。排查要有顺序：先看状态，再看日志，再看依赖，最后看环境差异。

## 排错流程

``` mermaid
flowchart TD
    A[服务异常] --> B["systemctl status：状态与最近日志"]
    B --> C["journalctl -u 服务 -b：完整日志"]
    C --> D{错误类型}
    D -->|"Exec 失败 / 找不到文件"| E["检查 ExecStart 路径、权限、User"]
    D -->|"依赖失败 dependency failed"| F["systemctl list-dependencies 与依赖服务状态"]
    D -->|"超时 timeout"| G["检查 Type、TimeoutStartSec、服务是否阻塞"]
    D -->|"启动即退出"| H["手动以同一用户运行命令，对比环境"]
    D -->|"启动太频繁 start-limit-hit"| I["reset-failed 并修复根因"]
    E --> J[修复后 daemon-reload 与 restart]
    F --> J
    G --> J
    H --> J
    I --> J
```

图中：

  - 起点永远是 `status` 与 `journalctl`，错误信息通常已经指明方向。
  - 五类常见错误对应不同的检查点；修复后记得 `daemon-reload`（改了 unit 文件）再 `restart`。
  - 关键结论：先读日志，再动手改，不要盲目重启。

## 第一步：状态与日志

``` bash
systemctl status myapp                 # Active 状态、退出码、最近日志
systemctl status myapp -l --no-pager   # 不截断
journalctl -u myapp -b --no-pager      # 本次启动的日志
journalctl -u myapp -f                 # 另一个终端实时看，同时重启服务
systemctl --failed                     # 所有失败的 unit
```

读 status 要点：

| 字段                                   | 判断                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------ |
| `Active: failed (Result: exit-code)` | 进程以非零退出，看 `code=exited, status=N`                                              |
| `Result: signal`                     | 被信号杀死（如 `SIGSEGV` 崩溃、`SIGKILL` 可能是 OOM），见 [信号详解](0249_Tools_Process_Signal.md) |
| `Result: timeout`                    | 启动或停止超时                                                                        |
| `Result: start-limit-hit`            | 重启过于频繁，被 systemd 限流                                                            |
| `Active: activating (auto-restart)`  | 正处于重启循环                                                                        |

## 第二步：依赖关系

``` bash
systemctl list-dependencies myapp              # 它依赖什么
systemctl list-dependencies --reverse myapp    # 谁依赖它
systemctl list-dependencies --after myapp      # 排在它前面启动的
systemd-analyze critical-chain myapp.service   # 启动关键路径与耗时
systemd-analyze blame | head -20               # 哪些服务拖慢开机
systemd-analyze plot > boot.svg                # 启动时间图
```

依赖相关指令回顾：

| 指令                   | 作用                      |
| -------------------- | ----------------------- |
| `Requires=`          | 强依赖：依赖项失败/停止，自己也失败/停止   |
| `Wants=`             | 弱依赖：尽量启动，失败不影响自己        |
| `After=` / `Before=` | 只定顺序，**不会触发依赖启动**       |
| `BindsTo=`           | 比 Requires 更严格，随依赖项一起停止 |
| `Conflicts=`         | 互斥                      |

**常见错误**：只写了 `After=postgresql.service` 而没写
`Wants=`/`Requires=`，则被依赖的服务没启用时不会被拉起。

### 网络与挂载依赖

``` ini
After=network-online.target
Wants=network-online.target          # 需要真正联网
RequiresMountsFor=/data              # 依赖某路径所在的挂载点（fstab 或 mount unit）
```

`network.target` 只表示网络栈已配置，不代表已联网，见 [target
与启动级别](0255_Linux_systemd_Target.md)。挂载见 [mount 与
fstab](0260_Tools_OS_mount.md)。

## 第三步：手动复现

systemd 的运行环境与终端不同。手动以相同条件运行：

``` bash
systemctl cat myapp                              # 看真正生效的 unit
sudo -u myapp env -i /opt/myapp/bin/server       # 同用户、干净环境运行
sudo systemd-run --pty --property=User=myapp /opt/myapp/bin/server   # 在类似 systemd 的环境里运行
```

常见环境差异：

| 差异                                 | 现象                    | 处理                                                                        |
| ---------------------------------- | --------------------- | ------------------------------------------------------------------------- |
| 无登录 Shell 的环境变量（`PATH`、`HOME`）     | 找不到命令                 | `Environment=`、`ExecStart` 使用绝对路径，见 [环境变量与 PATH](0202_Tools_Shell_Env.md) |
| 用户与权限                              | `Permission denied`   | 检查 `User=`、文件属主和 [权限](0184_Linux_Permission.md)                           |
| 沙箱选项（`ProtectSystem`、`PrivateTmp`） | 写不了文件                 | 加 `ReadWritePaths=`                                                       |
| 资源限制                               | `Too many open files` | `LimitNOFILE=`，见 [ulimit](0041_Tools_OS_ulimit.md)                        |
| SELinux/AppArmor                   | 无明显报错但被拒绝             | 查审计日志，见 [SELinux 与 AppArmor](0288_Security_SELinux.md)                    |
| 工作目录                               | 相对路径失效                | `WorkingDirectory=`                                                       |

## 常见错误对照

| 日志关键字                                | 可能原因                                    | 处理                                                                 |
| ------------------------------------ | --------------------------------------- | ------------------------------------------------------------------ |
| `status=203/EXEC`                    | ExecStart 无法执行：路径错、无执行权限、解释器不存在、CRLF 换行 | 检查路径与权限，`file` 命令确认                                                |
| `status=200/CHDIR`                   | `WorkingDirectory` 不存在                  | 创建目录或修正                                                            |
| `status=217/USER`                    | `User=` 的用户不存在                          | 创建用户，见 [用户组与 id](0205_Linux_Group.md)                              |
| `status=226/NAMESPACE`               | 沙箱需要的目录不存在                              | 创建 `ReadWritePaths` 路径                                             |
| `Failed with result 'timeout'`       | `Type=` 与实际行为不符                         | 前台程序用 `simple`；forking 程序要写 `PIDFile`                              |
| `start request repeated too quickly` | 反复崩溃                                    | 查崩溃原因；`systemctl reset-failed`                                     |
| `Dependency failed for ...`          | 依赖的服务失败                                 | 先修依赖                                                               |
| `Unit ... not found` / `masked`      | 文件不在、被 mask                             | `systemctl cat`、`unmask`，见 [systemctl](0186_Tools_OS_systemctl.md) |

## 开机慢的排查

``` bash
systemd-analyze                  # 总耗时：firmware、loader、kernel、userspace
systemd-analyze blame            # 各 unit 耗时排序
systemd-analyze critical-chain   # 关键路径（谁在等谁）
```

典型原因：`NetworkManager-wait-online`、`apt-daily` 等等待网络；fstab 中有不可达的挂载点（加
`nofail`、`x-systemd.device-timeout=`）。

## 救援方式

服务导致系统无法启动时，进入救援模式，见 [target
与启动级别](0255_Linux_systemd_Target.md)、[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)：

``` bash
# 在 GRUB 中编辑启动参数，添加 systemd.unit=rescue.target
sudo systemctl disable --now badservice
sudo systemctl mask badservice
```

## 常见问题

1.  **改 unit 后仍是旧行为**：`daemon-reload` 并 `restart`；`systemctl cat`
    确认实际内容。
2.  **重启循环占满 CPU**：设置 `RestartSec=` 与 `StartLimitBurst=`。
3.  **服务看似 active，但功能不通**：`active` 只说明主进程在运行，需要业务层检查（端口、日志），见
    [端口](0133_Tools_OS_Port.md)。
4.  **停止服务耗时很久**：进程不响应 SIGTERM，调小 `TimeoutStopSec=` 或修复程序。
5.  **日志没有任何输出**：程序可能写日志文件而不是 stdout，或被限速，见
    [journalctl](0257_Tools_OS_journalctl.md)。

## 相关文章

  - [systemd](0187_Linux_systemd.md)
  - [unit 文件编写](0254_Linux_systemd_Unit.md)
  - [开机自启](0256_Linux_systemd_Autostart.md)
