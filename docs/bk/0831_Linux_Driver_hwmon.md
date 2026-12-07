-----

| Title     | Linux Driver hwmon                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:31Z`                               |
| Updated @ | `2026-12-07T03:48:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/831) |

-----

# hwmon

**hwmon（硬件监控）** 子系统导出**温度、电压、电流、功耗、风扇转速、湿度**等传感器，统一在
`/sys/class/hwmon/hwmonN/`，用户态工具
**lm-sensors**（`sensors`）、`fancontrol`、监控系统（node\_exporter）读取。CPU
温度（`coretemp`）、NVMe 温度、PMIC、EC 风扇、ADC 都通过它暴露。

## sysfs

``` bash
ls /sys/class/hwmon/ ; for h in /sys/class/hwmon/hwmon*; do echo "$h: $(cat $h/name)"; done
cat /sys/class/hwmon/hwmon2/{temp1_input,temp1_label,temp1_max,temp1_crit,fan1_input,in0_input,power1_input,curr1_input}
# 单位：温度 毫摄氏度，电压 毫伏，电流 毫安，功耗 微瓦，风扇 RPM
sudo apt install lm-sensors ; sudo sensors-detect ; sensors ; sensors -u
echo 120 | sudo tee /sys/class/hwmon/hwmon3/pwm1 ; echo 1 | sudo tee /sys/class/hwmon/hwmon3/pwm1_enable    # 风扇 PWM 手动
```

| 属性                                     | 含义                                |
| -------------------------------------- | --------------------------------- |
| `tempN_input/_max/_crit/_label/_alarm` | 温度读数与阈值、报警                        |
| `inN_input/_min/_max`                  | 电压                                |
| `fanN_input/_target/_min`              | 风扇转速                              |
| `pwmN`、`pwmN_enable`                   | 风扇 PWM（0–255）与模式（0 全速、1 手动、2+ 自动） |
| `currN_input`、`powerN_input/_average`  | 电流、功耗（RAPL 通过 `intel-rapl`）       |
| `update_interval`、`name`               | 采样间隔、芯片名                          |

## 驱动（`with_info` 接口）

``` c
static const struct hwmon_channel_info *const my_info[] = {
    HWMON_CHANNEL_INFO(temp, HWMON_T_INPUT | HWMON_T_MAX | HWMON_T_LABEL),
    HWMON_CHANNEL_INFO(fan,  HWMON_F_INPUT),
    NULL,
};
static umode_t my_is_visible(const void *d, enum hwmon_sensor_types t, u32 attr, int ch) { return 0444; }
static int my_read(struct device *dev, enum hwmon_sensor_types t, u32 attr, int ch, long *val) {
    switch (t) { case hwmon_temp: if (attr == hwmon_temp_input) { *val = read_temp_mC(); return 0; } break;
                 case hwmon_fan: *val = read_rpm(); return 0; default: break; }
    return -EOPNOTSUPP;
}
static const struct hwmon_ops my_ops = { .is_visible = my_is_visible, .read = my_read };
static const struct hwmon_chip_info my_chip = { .ops = &my_ops, .info = my_info };
hdev = devm_hwmon_device_register_with_info(dev, "mychip", d, &my_chip, NULL);
```

框架自动创建 sysfs 属性。同时可注册为 [thermal 框架](0797_Linux_Kernel_thermal.md)
的温度传感器（`HWMON_C_REGISTER_TZ`，默认开）。ADC 通道可通过 `iio-hwmon`
暴露，见 [ADC 与 IIO 子系统](0826_Linux_Driver_IIO.md)。

## 常见来源

| 芯片/驱动                       | 说明                                                              |
| --------------------------- | --------------------------------------------------------------- |
| `coretemp`、`k10temp`        | CPU 核心/封装温度                                                     |
| `nvme`、`drivetemp`          | SSD / SATA 盘温度，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md)        |
| Super I/O（`nct6775`、`it87`） | 主板温度/电压/风扇，需 `sensors-detect` 指示                                |
| BMC/IPMI                    | `ipmitool sensor`，见 [ipmitool 与 BMC](0840_Tools_OS_ipmitool.md) |
| `amdgpu`、`nvidia-smi`       | GPU 温度/功耗，见 [nvidia-smi 与 nvtop](0842_Tools_OS_nvidiasmi.md)    |
| PMIC/ADC、`ina2xx`（电流功率监测）   | 嵌入式功耗测量                                                         |

## 监控与告警

``` bash
# Prometheus node_exporter 的 hwmon 采集器：node_hwmon_temp_celsius{chip="...",sensor="temp1"}
watch -n1 sensors
# 超温保护：fancontrol 或 thermald，见 [thermal 框架](0797_Linux_Kernel_thermal.md)
```

## 注意

  - 同名驱动可有多个实例，`hwmonN` 编号**不固定**，应通过 `name` 或 `device` 链接/`/dev/...`
    稳定路径匹配（`sensors` 以 chip 名稳定）。
  - 非标准单位/读数需看数据手册；**风扇 0 RPM** 可能是传感器断开。
  - 与 ACPI/EC 冲突（`acpi_enforce_resources=lax`）加载 Super I/O
    驱动需谨慎，可能与固件争用硬件。
  - 采样间隔太小增加总线负载（I2C/SMBus 争用）。

## Reference

  - [内核文档 hwmon](https://docs.kernel.org/hwmon/index.html)
  - [lm-sensors](https://github.com/lm-sensors/lm-sensors)
