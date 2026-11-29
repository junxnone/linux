-----

| Title     | Tools OS uptime                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:27Z`                               |
| Updated @ | `2026-11-29T17:06:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/306) |

-----

# uptime

`uptime` 用一行输出告诉你：**系统运行了多久、有几个用户登录、最近 1/5/15
分钟的平均负载**。它是排查性能问题时的第一条命令（"前
60 秒"的第一步），也常被用来确认机器是否刚重启过。

## 用法

``` bash
uptime
#  10:30:00 up 5 days,  2:11,  3 users,  load average: 2.15, 1.80, 1.20
uptime -p            # 人性化显示：up 5 days, 2 hours, 11 minutes
uptime -s            # 启动时间点：2026-11-25 08:19:00
uptime -V            # 版本
w                    # 同样显示这行，并列出每个用户在做什么
```

## 输出解读

| 字段                               | 含义                                                        |
| -------------------------------- | --------------------------------------------------------- |
| `10:30:00`                       | 当前时间                                                      |
| `up 5 days, 2:11`                | **系统已连续运行**的时间，自上次开机起算                                    |
| `3 users`                        | 当前登录的用户数（来自 utmp，见 [last 与 lastb](0278_Tools_OS_last.md)） |
| `load average: 2.15, 1.80, 1.20` | 最近 1、5、15 分钟的平均负载                                         |

重点是平均负载，含义与判断方法详见 [负载与 load average](0304_Linux_Perf_LoadAverage.md)：与
CPU 核数对比，并观察三个数字的趋势（1 分钟大于 15 分钟说明负载在上升）。

## 与核数对比的快速判断

``` bash
echo "load: $(cut -d' ' -f1 /proc/loadavg)  cpus: $(nproc)"
awk -v n="$(nproc)" '{printf "load per cpu: %.2f\n", $1/n}' /proc/loadavg
```

结果大于 1 说明有任务在排队等待。`/proc/loadavg` 是 `uptime` 读取数据的来源：

``` bash
cat /proc/loadavg          # 2.15 1.80 1.20 3/512 28345
cat /proc/uptime           # 运行秒数 与 各 CPU 空闲秒数合计
```

`/proc/uptime` 第一个数是系统运行秒数，第二个是所有 CPU 累计空闲时间。见 [proc 与 sys
文件系统](0358_Linux_Kernel_ProcSys.md)。

## 用途

### 1\. 确认是否发生过重启

``` bash
uptime -s                  # 上次启动时间
last reboot | head         # 历史重启记录，见 last 与 lastb
journalctl --list-boots    # 各次启动，见 journalctl 文章
```

`up 2 min` 但没人重启过？可能是**意外重启**（掉电、内核崩溃、OOM 后的自动重启），用上述命令与 [kdump 与
crash](0351_Linux_Debug_kdump.md)、`dmesg` 进一步排查。

### 2\. 监控脚本

``` bash
#!/usr/bin/env bash
load1=$(cut -d' ' -f1 /proc/loadavg)
cpus=$(nproc)
if awk -v l="$load1" -v c="$cpus" 'BEGIN{exit !(l > c*2)}'; then
    echo "WARN: load $load1 exceeds 2x CPUs ($cpus)" | logger -t loadwatch
fi
```

`logger` 写入 syslog，见 [rsyslog](0275_Tools_OS_rsyslog.md)；放进 cron 或
[systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md) 周期执行。

### 3\. 长时间运行的服务器

`uptime` 很长（几百天）通常被视为"稳定"，但也意味着**可能很久没有更新内核/重启**，存在已知漏洞未修复的风险，见
[系统加固](0290_Security_Hardening.md)、[内核升级](0073_Tools_OS_KernelUpgrade.md)。

## 同类命令对比

| 命令                | 提供的信息                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| `uptime`          | 运行时长、登录用户数、平均负载                                                                                |
| `w`               | `uptime` 一行 + 每个登录用户的终端与正在运行的命令                                                                |
| `top` / `htop`    | 第一行同样是 uptime 信息，并实时显示进程，见 [top](0009_Tools_Process_top.md)、[htop](0247_Tools_Process_htop.md) |
| `vmstat`          | 运行队列、内存、交换、I/O、CPU 的**时间序列**，见 [vmstat](0307_Tools_OS_vmstat.md)                               |
| `sar -q`          | 平均负载的**历史**记录，见 [sar](0048_Tools_Networks_sar.md)                                              |
| `systemd-analyze` | 本次启动用时，见 [systemd](0187_Linux_systemd.md)                                                      |

## 局限

  - `uptime` 只给出**三个汇总数字**，无法说明负载来自哪个资源、哪个进程，需要进一步用 `vmstat`、`top` 等确认。
  - 在容器内显示的是宿主机的负载与运行时间（容器的 `uptime` 通常显示宿主机的数字），不能用来评估容器自身。
  - 系统挂起/休眠期间的时间是否计入，取决于实现（`uptime` 通常不含休眠时间，`/proc/uptime` 会有差异）。

## 常见问题

1.  **`uptime` 的 users 数和 `who` 不一致**：users 统计登录会话数而非不同用户数。
2.  **运行时间显示异常大/小**：时间被重置（虚拟机恢复、时钟跳变）或实际发生了重启。
3.  **负载很高，是否要立刻处理**：先对比核数与趋势，再用 [vmstat](0307_Tools_OS_vmstat.md) 区分
    CPU 与 I/O，见 [排错流程](0302_Linux_Perf_Troubleshooting.md)。
4.  **想在远程批量查看**：`ssh host uptime`，或结合 [管道](0185_Tools_Shell_Pipe.md)
    和循环批量执行。

## 相关文章

  - [负载与 load average](0304_Linux_Perf_LoadAverage.md)
  - [vmstat](0307_Tools_OS_vmstat.md)
  - [top](0009_Tools_Process_top.md)
  - [OS 工具总览](0122_Tools_OS.md)
