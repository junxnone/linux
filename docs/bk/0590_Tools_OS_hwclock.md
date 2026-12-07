-----

| Title     | Tools OS hwclock                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:12:26Z`                               |
| Updated @ | `2026-12-07T04:05:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/590) |

-----

# hwclock 硬件时钟

计算机有两个时钟：**系统时钟**（内核维护，软件时钟）和**硬件时钟（RTC，Real Time
Clock）**，由主板电池供电，关机后仍走时。`hwclock` 读写 RTC
并在二者之间同步。时区与 NTP 见 [时区与 timedatectl](0279_Tools_OS_timedatectl.md)、[NTP
与 chrony](0280_Tools_OS_chrony.md)。

## 两个时钟的关系

``` mermaid
flowchart LR
    A["开机"] --> B["内核从 RTC 读取时间 设置系统时钟"]
    B --> C["运行期间 系统时钟由内核计时 NTP 校准"]
    C --> D["关机或定期 把系统时间写回 RTC"]
```

图中：开机时 RTC → 系统时钟；运行中由 NTP 保证系统时钟准确；关机时系统时钟 → RTC。内核有 "11 分钟模式"：当 NTP
同步良好时，每 11 分钟自动把系统时间写回 RTC。

## 命令

``` bash
sudo hwclock --show                 # 显示 RTC 时间（也可写 -r）
sudo hwclock --systohc              # 系统时间 → 硬件时钟（NTP 校准后执行）
sudo hwclock --hctosys              # 硬件时钟 → 系统时间
sudo hwclock --systohc --utc        # 以 UTC 写入
sudo hwclock --set --date="2025-06-01 12:00:00"
timedatectl                         # 同时显示 Local time、UTC、RTC time、RTC in local TZ
cat /sys/class/rtc/rtc0/{date,time,name}
```

## RTC 存 UTC 还是本地时间

| 做法                | 说明                                 |
| ----------------- | ---------------------------------- |
| **UTC**（Linux 推荐） | RTC 保存 UTC，系统按时区转换显示；切换夏令时无需调整 RTC |
| 本地时间（Windows 默认）  | 与 Windows 双系统时会出现时间差 8 小时（中国）      |

双系统解决方式：

``` bash
sudo timedatectl set-local-rtc 1 --adjust-system-clock     # Linux 改用本地时间
# 或让 Windows 使用 UTC：注册表 RealTimeIsUniversal=1
```

见 [双系统](0196_Linux_Install_DualBoot.md)。

## 常见问题

| 现象                                             | 原因与处理                                      |
| ---------------------------------------------- | ------------------------------------------ |
| 每次开机时间都错                                       | 主板电池没电（CR2032）；更换                          |
| 双系统时间差 8 小时                                    | RTC 时区约定不同，见上                              |
| 虚拟机时间不对                                        | 宿主休眠/迁移；启用 guest 时间同步或 chrony 的 `makestep` |
| `hwclock` 报 `Cannot access the Hardware Clock` | 没有 RTC 设备（如容器、部分 ARM 板），用 NTP 即可           |
| 偏移累积                                           | RTC 晶振有漂移，`/etc/adjtime` 记录漂移系数            |

## 与 systemd 的关系

`systemd-timesyncd`/`chrony` 负责系统时钟，开机早期 systemd 读取 RTC；`chronyd` 配置
`rtcsync` 让内核同步 RTC：

``` text
# /etc/chrony/chrony.conf
rtcsync
makestep 1.0 3
```

## 嵌入式场景

没有电池的板子上，`fake-hwclock` 在关机时保存时间戳，开机恢复，避免时间倒回到 1970（会导致证书校验失败）。精确同步见
[PTP 精确时间](0591_Tools_OS_PTP.md)。

## Reference

  - `man hwclock`
