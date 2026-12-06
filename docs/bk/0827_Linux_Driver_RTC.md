-----

| Title     | Linux Driver RTC                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:03Z`                               |
| Updated @ | `2026-12-06T04:26:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/827) |

-----

# RTC

**RTC（Real Time Clock）** 驱动为硬件时钟芯片（Maxim DS1307/DS3231、PCF8563、SoC 内置
RTC）提供统一接口：**读写时间、闹钟、唤醒系统**。设备节点 `/dev/rtc0`，sysfs
`/sys/class/rtc/rtc0/`。系统时钟与硬件时钟关系见 [hwclock
硬件时钟](0590_Tools_OS_hwclock.md)。

## 用户态

``` bash
ls /dev/rtc* ; cat /sys/class/rtc/rtc0/{name,date,time,since_epoch,wakealarm,hctosys}
sudo hwclock -r ; sudo hwclock --systohc ; sudo hwclock --hctosys
echo 0 | sudo tee /sys/class/rtc/rtc0/wakealarm ; echo +120 | sudo tee /sys/class/rtc/rtc0/wakealarm    # 120 秒后唤醒
sudo rtcwake -m mem -s 60                                  # 睡眠并 60 秒后唤醒，见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)
dmesg | grep -iE 'rtc|hctosys'                             # "setting system clock to ..."（CONFIG_RTC_HCTOSYS）
```

## 内核接口与驱动

``` c
static const struct rtc_class_ops my_rtc_ops = { .read_time = my_read_time, .set_time = my_set_time,
    .read_alarm = my_read_alarm, .set_alarm = my_set_alarm, .alarm_irq_enable = my_alarm_irq };
rtc = devm_rtc_allocate_device(dev);
rtc->ops = &my_rtc_ops;
rtc->range_min = RTC_TIMESTAMP_BEGIN_2000; rtc->range_max = RTC_TIMESTAMP_END_2099;      // 硬件支持的日期范围
devm_rtc_register_device(rtc);
device_init_wakeup(dev, true);                             // 作为唤醒源
// 闹钟中断： rtc_update_irq(rtc, 1, RTC_IRQF | RTC_AF);
```

I2C RTC 常用
[regmap](0816_Linux_Driver_Regmap.md)（`rtc-ds1307`、`rtc-pcf8563`），时间字段多为
**BCD 编码**（`bcd2bin/bin2bcd`）。设备树：

``` dts
&i2c1 { rtc@68 { compatible = "dallas,ds3231"; reg = <0x68>; interrupt-parent = <&gpio>; interrupts = <5 IRQ_TYPE_EDGE_FALLING>; wakeup-source; }; };
```

## 系统使用流程

``` mermaid
flowchart LR
    A["启动 内核 rtc_hctosys 读 RTC 设系统时间 可选"] --> B["运行 systemd-timesyncd chrony NTP 校准系统时间"]
    B --> C["关机 或 周期 systemd hwclock --systohc 写回 RTC"]
    D["设置 wakealarm"] --> E["睡眠 或 关机 RTC 闹钟中断唤醒 设备"]
```

图中：RTC 在无网络、无电的情况下保存时间（需纽扣电池）；联网后以 NTP 为准，见 [NTP 与
chrony](0280_Tools_OS_chrony.md)。

## 要点

| 点        | 说明                                                                                        |
| -------- | ----------------------------------------------------------------------------------------- |
| 晶振精度     | 普通 32.768kHz 晶振 ±20ppm ≈ 每月 ±1 分钟；DS3231（温补）≈ ±2ppm                                       |
| 备份电池     | CR2032，没电则每次开机时间复位（1970 或 2000）                                                           |
| 时间格式     | RTC 存 UTC 还是本地时间，双系统冲突，见 [hwclock 硬件时钟](0590_Tools_OS_hwclock.md)                         |
| 范围/Y2038 | `range_max` 限制，32 位 `time_t` 溢出（2038）问题                                                   |
| 多个 RTC   | `rtc0` 为 `hctosys` 使用的那个；用 udev 规则或 `/etc/udev` 链接 `/dev/rtc`                             |
| 无电池嵌入式   | `fake-hwclock` 保存关机时间                                                                     |
| 唤醒       | 需要 `wakeup-source`（DT）与 `device_init_wakeup`；睡眠流程见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md) |
| 用户态中断    | 对 `/dev/rtc` 用 `RTC_UIE_ON`、`RTC_AIE_ON`、`RTC_WKALM_SET` ioctl                            |

## 排错

`hwclock: select() to /dev/rtc0 to wait for clock tick timed out` → RTC
不走（电池/晶振/驱动问题）；时间每次重启倒退 → 电池或 `hctosys` 与 NTP 顺序；`rtcwake` 不唤醒 →
唤醒源未使能 `cat /sys/class/rtc/rtc0/device/power/wakeup`。

## Reference

  - [内核文档 RTC](https://docs.kernel.org/admin-guide/rtc.html)
  - `man 4 rtc`
