-----

| Title     | Linux Driver IIO                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:25:56Z`                               |
| Updated @ | `2026-12-07T03:45:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/826) |

-----

# ADC 与 IIO 子系统

**IIO（Industrial I/O）**
是内核面向**传感器与数据转换器**（ADC、DAC、加速度计、陀螺仪、磁力计、温度/压力/光传感器、IMU）的子系统：统一**通道模型、sysfs
接口、缓冲采样、触发器、事件**。比 `hwmon`、`input` 更通用。

## 通道与 sysfs

``` bash
ls /sys/bus/iio/devices/                                   # iio:device0 ...
cd /sys/bus/iio/devices/iio:device0
cat name ; ls                                              # in_voltage0_raw  in_voltage_scale  in_temp_input  sampling_frequency ...
raw=$(cat in_voltage0_raw) ; scale=$(cat in_voltage_scale) ; echo "$raw * $scale" | bc -l          # 电压 (mV) = raw × scale
cat in_voltage_scale_available sampling_frequency_available
echo 100 | sudo tee sampling_frequency
```

| 属性                                                                     | 含义                                               |
| ---------------------------------------------------------------------- | ------------------------------------------------ |
| `in_voltageN_raw`                                                      | 原始码值                                             |
| `in_voltage_scale`、`in_voltageN_offset`                                | **物理值 = (raw + offset) × scale**                 |
| `in_accel_x_raw`、`in_anglvel_z_raw`、`in_magn_*`、`in_illuminance_input` | 各类传感器通道                                          |
| `sampling_frequency`、`oversampling_ratio`                              | 采样配置                                             |
| `events/`                                                              | 阈值事件（`in_voltage0_thresh_rising_value`、`..._en`） |
| `buffer/`、`scan_elements/`                                             | 缓冲采集配置                                           |

## 缓冲采集（高速）

``` mermaid
flowchart LR
    A["触发源 硬件 定时器 数据就绪中断 sysfs 触发"] --> B["iio_trigger"]
    B --> C["驱动 trigger handler 读取各通道"]
    C --> D["iio_push_to_buffers_with_timestamp"]
    D --> E["环形缓冲 /dev/iio:device0"]
    E --> F["用户态 read 或 libiio iio_readdev"]
```

图中：触发器决定"何时采样"；驱动在触发回调中读取所有使能通道并推入缓冲，用户态从字符设备读取连续数据流（可带时间戳）。

``` bash
echo 1 | sudo tee scan_elements/in_voltage0_en scan_elements/in_timestamp_en
echo 100 | sudo tee buffer/length
echo hrtimer-trigger-0 | sudo tee trigger/current_trigger         # 先 mkdir /sys/kernel/config/iio/triggers/hrtimer/hrtimer-trigger-0
echo 1 | sudo tee buffer/enable
sudo iio_readdev -s 100 -b 100 iio:device0 | xxd | head           # libiio 工具
```

## 驱动骨架

``` c
static const struct iio_chan_spec my_chans[] = {
    { .type = IIO_VOLTAGE, .indexed = 1, .channel = 0, .info_mask_separate = BIT(IIO_CHAN_INFO_RAW),
      .info_mask_shared_by_type = BIT(IIO_CHAN_INFO_SCALE),
      .scan_index = 0, .scan_type = { .sign = 'u', .realbits = 12, .storagebits = 16, .endianness = IIO_LE } },
    IIO_CHAN_SOFT_TIMESTAMP(1),
};
static int my_read_raw(struct iio_dev *i, const struct iio_chan_spec *c, int *val, int *val2, long mask) {
    switch (mask) {
    case IIO_CHAN_INFO_RAW:   *val = my_read_adc(c->channel); return IIO_VAL_INT;
    case IIO_CHAN_INFO_SCALE: *val = 3300; *val2 = 12; return IIO_VAL_FRACTIONAL_LOG2;      // 3300mV / 2^12
    } return -EINVAL;
}
static const struct iio_info my_info = { .read_raw = my_read_raw };
indio = devm_iio_device_alloc(dev, sizeof(*d)); indio->info = &my_info; indio->channels = my_chans; indio->num_channels = ARRAY_SIZE(my_chans);
indio->modes = INDIO_DIRECT_MODE; devm_iio_device_register(dev, indio);
```

I2C/SPI 传感器用 [regmap](0816_Linux_Driver_Regmap.md) 访问；电源/时钟用 [regulator
子系统](0819_Linux_Driver_Regulator.md)、[clk
子系统](0818_Linux_Driver_Clk.md)。

## 对比其他子系统

| 子系统                         | 适合                                                        |
| --------------------------- | --------------------------------------------------------- |
| **IIO**                     | ADC/DAC、IMU、环境传感器，需要缓冲与触发                                 |
| `hwmon`                     | 温度/电压/风扇监控，见 [hwmon](0831_Linux_Driver_hwmon.md)          |
| `input`                     | 事件型设备（按键、触摸、摇杆），见 [input 子系统](0829_Linux_Driver_Input.md) |
| `thermal`                   | 温控，见 [thermal 框架](0797_Linux_Kernel_thermal.md)           |
| `iio-hwmon` / `iio-input` 桥 | 把 IIO 通道导出为 hwmon/input                                   |

设备树：`io-channels = <&adc 0>;` 引用通道；`iio-hwmon` 节点把 ADC 电压作为
hwmon。工具：`iio_info`、`iio_generic_buffer`、libiio、`iio_event_monitor`。

## 调试

``` bash
sudo iio_info | head -40 ; ls /sys/kernel/debug/iio/iio:device0/    # direct_reg_access 读写寄存器
dmesg | grep -i iio
```

量化噪声：ADC 的 **ENOB**、参考电压稳定性、采样保持时间、输入阻抗决定精度；PCB/电源噪声常是主因。

## Reference

  - [内核文档 IIO](https://docs.kernel.org/driver-api/iio/index.html)
  - [libiio](https://github.com/analogdevicesinc/libiio)
