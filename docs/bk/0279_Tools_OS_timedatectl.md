-----

| Title     | Tools OS timedatectl                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:47:18Z`                               |
| Updated @ | `2026-11-29T16:47:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/279) |

-----

# 时区与 timedatectl

系统时间影响日志时间戳、证书校验、计划任务、集群同步等几乎所有事情。Linux 里有几个"时间"的概念，`timedatectl` 是
systemd 提供的统一管理入口，用来查看和设置时间、时区，以及是否启用网络时间同步。

## 几个概念

| 概念                 | 含义                                                               |
| ------------------ | ---------------------------------------------------------------- |
| 系统时间（system clock） | 内核维护的软件时钟，应用读取的就是它                                               |
| 硬件时钟（RTC，实时时钟）     | 主板电池供电的时钟，断电后仍然走，开机时用来初始化系统时间                                    |
| UTC                | 协调世界时，不受时区和夏令时影响；内部和服务器通常使用 UTC                                  |
| 时区（timezone）       | 本地时间 = UTC + 偏移（如北京时间 UTC+8），由 tz 数据库描述                          |
| NTP                | 网络时间协议，用于把系统时间校准到标准时间源，见 [NTP 与 chrony](0280_Tools_OS_chrony.md) |

``` mermaid
flowchart LR
    NTP[NTP 服务器] -->|"chrony / systemd-timesyncd 校时"| SYS[系统时间 UTC]
    SYS -->|"timedatectl set-timezone"| LOC["本地时间显示"]
    SYS <-->|"hwclock 同步"| RTC["硬件时钟 RTC"]
```

图中：

  - 系统时间内部以 UTC 保存，显示给用户时再根据时区转换成本地时间。
  - NTP 服务负责持续校准系统时间；硬件时钟在开机时初始化系统时间、关机时被写回。
  - 关键结论：**服务器建议 RTC 使用 UTC，应用层按时区显示**；与 Windows 双系统时因 Windows 默认把 RTC
    当本地时间而出现错误，见 [双系统](0196_Linux_Install_DualBoot.md)。

## 查看

``` bash
timedatectl                    # 总览
```

``` text
               Local time: Sun 2026-11-29 22:30:00 CST
           Universal time: Sun 2026-11-29 14:30:00 UTC
                 RTC time: Sun 2026-11-29 14:30:00
                Time zone: Asia/Shanghai (CST, +0800)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

| 字段                        | 含义                  |
| ------------------------- | ------------------- |
| Local / Universal time    | 本地时间 / UTC          |
| RTC time                  | 硬件时钟的值              |
| Time zone                 | 当前时区                |
| System clock synchronized | 系统时间是否已与 NTP 同步     |
| NTP service               | NTP 同步服务是否运行        |
| RTC in local TZ           | 硬件时钟是否使用本地时间（建议 no） |

## 设置时区

``` bash
timedatectl list-timezones | grep -i shanghai    # 查找时区名，见 grep 文章
sudo timedatectl set-timezone Asia/Shanghai      # 设置时区
sudo timedatectl set-timezone UTC                # 服务器常用
ls -l /etc/localtime                             # 指向 /usr/share/zoneinfo/... 的符号链接
cat /etc/timezone                                # Debian 系保存时区名
```

时区使用 `区域/城市` 的 IANA
名称（`Asia/Shanghai`、`America/New_York`、`Europe/London`），而不是
`CST`、`EST` 这类缩写（缩写有歧义）。修改时区后，运行中的服务可能仍使用旧时区，需要重启，或让应用读取 `TZ` 环境变量，见
[环境变量与 PATH](0202_Tools_Shell_Env.md)：

``` bash
TZ=America/New_York date              # 临时以另一时区显示
date -u                               # 显示 UTC
```

## 设置时间

``` bash
sudo timedatectl set-ntp true                      # 开启 NTP 自动同步（推荐）
sudo timedatectl set-ntp false                     # 关闭后才能手动设时间
sudo timedatectl set-time '2026-11-30 09:00:00'    # 手动设置（NTP 开启时会失败）
sudo timedatectl set-local-rtc 0                   # RTC 使用 UTC（推荐）
sudo timedatectl set-local-rtc 1                   # RTC 使用本地时间（双系统迁就 Windows）
```

手动设置只用于无网络的特殊环境；有网络时应使用 NTP，不要手动调时间。

## date 与 hwclock

``` bash
date                                   # 显示当前时间
date '+%F %T %Z'                       # 格式化：2026-11-29 22:30:00 CST
date -d '2 days ago' +%F               # 日期计算
date -d @1700000000                    # 从 Unix 时间戳转换
date +%s                               # 当前 Unix 时间戳

sudo hwclock --show                    # 读取硬件时钟
sudo hwclock --systohc                 # 系统时间 → 硬件时钟
sudo hwclock --hctosys                 # 硬件时钟 → 系统时间
```

`date` 格式的详细说明见 [date](0024_Tools_date.md)。

## 常用格式化符号

| 符号                 | 含义              | 符号                 | 含义            |
| ------------------ | --------------- | ------------------ | ------------- |
| `%F`               | 日期 `YYYY-MM-DD` | `%T`               | 时间 `HH:MM:SS` |
| `%Y` / `%m` / `%d` | 年 / 月 / 日       | `%H` / `%M` / `%S` | 时 / 分 / 秒     |
| `%s`               | Unix 时间戳        | `%z` / `%Z`        | 时区偏移 / 名称     |
| `%a` / `%A`        | 星期缩写 / 全称       | `%j`               | 一年中的第几天       |

## 对其他程序的影响

| 场景                   | 影响                                                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 证书 / HTTPS           | 时间偏差大导致"证书尚未生效/已过期"错误                                                                                            |
| Kerberos / 分布式系统     | 时间偏差超过几分钟认证失败，一致性出问题                                                                                             |
| cron / systemd timer | 按本地时区触发，见 [crontab](0071_Tools_TaskSchedule_crontab.md)、[systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md) |
| 日志                   | 时间戳含时区，跨时区排查时建议统一用 UTC，见 [journalctl](0257_Tools_OS_journalctl.md)（`--utc`）                                      |
| 数据库 / 应用             | 存储用 UTC，展示时转换                                                                                                    |
| 虚拟机 / 容器             | 虚拟机时钟可能在挂起/迁移后漂移；容器共享宿主机内核时钟，时区可单独设置                                                                             |

## 常见问题

1.  **时间差几分钟或几小时**：NTP 未启用/不通，见 [NTP 与
    chrony](0280_Tools_OS_chrony.md)；时区错误；RTC 与 Windows 冲突。
2.  **`Failed to set time: Automatic time synchronization is
    enabled`**：先 `set-ntp false` 再设置。
3.  **修改时区后日志仍是旧时区**：服务读取时区在启动时，重启服务；或应用使用自己的时区配置。
4.  **容器时间不对**：挂载 `/etc/localtime:/etc/localtime:ro` 或设置 `TZ` 环境变量。
5.  **夏令时**：使用 IANA 时区名由系统自动处理；不要手动加减小时。
6.  **时间突然跳变**：NTP 首次大幅校正，可能导致依赖单调时间的程序异常，服务启动前确保时间已同步。

## 相关文章

  - [date](0024_Tools_date.md)、[cal](0007_Tools_cal.md)
  - [NTP 与 chrony](0280_Tools_OS_chrony.md)
  - [hostname](0072_Tools_OS_hostname.md)
  - [OS 工具总览](0122_Tools_OS.md)
