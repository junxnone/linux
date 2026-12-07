-----

| Title     | Linux systemd Analyze                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:47Z`                               |
| Updated @ | `2026-12-07T04:01:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/564) |

-----

# systemd-analyze

`systemd-analyze` 是分析 systemd 启动性能与配置正确性的工具：**为什么开机慢、哪个服务拖慢启动、unit
文件有没有语法问题、服务安全评分**。启动流程见 [init 与
systemd](0362_Linux_Boot_Init.md)。

## 启动耗时

``` bash
systemd-analyze                       # 总览：firmware / loader / kernel / userspace
# Startup finished in 5.2s (firmware) + 2.1s (loader) + 3.4s (kernel) + 8.8s (userspace) = 19.5s
systemd-analyze blame                 # 每个 unit 启动耗时，降序
systemd-analyze critical-chain        # 关键路径（决定总时间的依赖链）
systemd-analyze critical-chain sshd.service
systemd-analyze plot > boot.svg       # 生成甘特图
```

``` mermaid
flowchart LR
    A["firmware"] --> B["bootloader"]
    B --> C["kernel + initrd"]
    C --> D["userspace systemd 启动各 unit"]
    D --> E["default.target 到达"]
```

图中：总开机时间由四段组成，`blame` 只看到 userspace 段内各服务的耗时；**耗时大不等于拖慢开机**，真正影响的是
`critical-chain` 上的服务。

## 优化步骤

1.  `systemd-analyze blame | head` 找出耗时 unit。
2.  `critical-chain` 判断它是否在关键路径。
3.  对非必需服务 `systemctl disable` 或
    `mask`；对网络等待服务（`NetworkManager-wait-online`）视需要禁用。
4.  用 socket 激活或 timer 延迟启动，见 [systemd socket
    激活](0562_Linux_systemd_Socket.md)。
5.  再次测量。

## 配置检查

``` bash
systemd-analyze verify /etc/systemd/system/myapp.service      # 检查 unit 语法、依赖
systemd-analyze calendar 'Mon..Fri *-*-* 09:00'              # 验证 OnCalendar 表达式并显示下次触发
systemd-analyze timespan 1h30m                                # 时间表达式换算
systemd-analyze cat-config systemd/system.conf               # 合并后的配置
systemd-analyze dot | dot -Tsvg > deps.svg                    # 依赖关系图（需 graphviz）
systemd-analyze syscall-filter                                # 系统调用组
systemd-analyze security                                      # 服务安全评分
systemd-analyze log-level debug                               # 动态调整 systemd 日志级别
```

`security` 的用法见 [systemd
服务沙箱加固](0563_Linux_systemd_Hardening.md)；`calendar` 对
[systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md) 特别有用。

## 常用子命令

| 子命令                     | 作用         |
| ----------------------- | ---------- |
| `time`                  | 启动时间概览（默认） |
| `blame`                 | unit 耗时排行  |
| `critical-chain`        | 关键路径       |
| `plot`                  | SVG 时序图    |
| `verify`                | 检查 unit 文件 |
| `calendar` / `timespan` | 时间表达式      |
| `security`              | 沙箱评分       |
| `dot`                   | 依赖图        |

## 注意

  - 容器里 `systemd-analyze` 通常不可用。
  - 配合 [journalctl](0257_Tools_OS_journalctl.md) 的 `-b` 查看本次启动日志；启动更多优化见
    [启动耗时优化](0709_Linux_Boot_Optimize.md)。

## Reference

  - `man systemd-analyze`
