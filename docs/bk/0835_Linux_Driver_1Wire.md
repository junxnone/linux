-----

| Title     | Linux Driver 1Wire                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:58Z`                               |
| Updated @ | `2026-12-06T04:26:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/835) |

-----

# 1-Wire

**1-Wire**（Maxim/Dallas）用**一根数据线（加地）**实现**多从设备总线**，设备靠**64 位唯一 ROM
ID**寻址，供电可**寄生取电**。常见器件：**DS18B20 温度传感器**、DS2431 EEPROM、iButton
钥匙、电池认证芯片。速度慢（16kbps 标准），线短，适合低速传感。

## 总线特点

| 项目   | 说明                                                  |
| ---- | --------------------------------------------------- |
| 拓扑   | 单主多从，**一根 DQ 线 + GND**，4.7kΩ 上拉到 3.3V/5V            |
| 地址   | 64 位 ROM：8 位家族码 + 48 位序列号 + 8 位 CRC                 |
| 时序   | 复位脉冲 → 存在脉冲 → ROM 命令（搜索、匹配、跳过）→ 功能命令；**位级时序严格（微秒）** |
| 寄生供电 | 数据线上拉给电容充电，转换期间需**强上拉**（DS18B20 转换时电流大）             |
| 距离   | 几十米（线材、拓扑影响），长线要降速/强驱动                              |

``` mermaid
flowchart TD
    A["主机 总线主控 w1 master"] -->|复位 读写 位时序| B["DQ 数据线 4.7k 上拉"]
    B --> C["DS18B20 ROM 28-0316a2e3"]
    B --> D["DS2431 EEPROM ROM 2d-..."]
    B --> E["更多 从设备 搜索算法 枚举"]
```

图中：主机用**ROM 搜索算法**枚举总线上所有设备的 64 位 ID，之后可按 ID 单独通信。

## Linux 使用（w1 子系统）

``` bash
# 树莓派：config.txt  dtoverlay=w1-gpio,gpiopin=4 ；或设备树启用
sudo modprobe w1-gpio w1-therm                   # w1-therm 支持 DS18B20/DS18S20/DS1822
ls /sys/bus/w1/devices/                           # 28-xxxxxxxxxxxx  w1_bus_master1
cat /sys/bus/w1/devices/28-*/w1_slave             # 读数
# 5c 01 4b 46 7f ff 0c 10 d3 : crc=d3 YES
# 5c 01 4b 46 7f ff 0c 10 d3 t=21750      ← 温度 21.750 °C（毫度）
cat /sys/bus/w1/devices/28-*/temperature          # 新内核直接给毫度值
cat /sys/bus/w1/devices/w1_bus_master1/w1_master_slaves
dmesg | grep -i w1
```

`crc=... YES` 表示校验通过，**必须检查 `YES`**，否则数据可能错误（线长、干扰）；读数 `85000`（85°C）是
DS18B20 上电默认值，常表示转换未完成/供电不足。

## 设备树

``` dts
onewire { compatible = "w1-gpio"; gpios = <&gpio 4 GPIO_ACTIVE_HIGH>; #address-cells = <1>; #size-cells = <0>; };   /* 位级 bit-banging */
/* 或使用硬件 1-Wire 主控：ds2482（I2C 桥接）、omap-hdq、imx w1 */
```

GPIO 软件模拟（bit-banging）在高负载或中断多的系统上**时序易被抖动破坏**（微秒级时序），使用 `ds2482`（I2C 转
1-Wire 桥）或把 w1 线程提到较高优先级更可靠。GPIO 配置见
[GPIO](0445_Driver_Hardware_GPIO.md)，引脚复用见 [pinctrl
子系统](0817_Linux_Driver_Pinctrl.md)。

## 内核结构

| 组件                                          | 作用                                                                   |
| ------------------------------------------- | -------------------------------------------------------------------- |
| `w1` core（`drivers/w1/`）                    | 总线、设备枚举（`w1_master` 线程定时搜索）                                          |
| 主控驱动（`w1-gpio`、`ds2482`、`ds2490` USB）       | 实现 `w1_bus_master`（`read_bit/write_bit/reset_bus` 或字节级）              |
| 从设备驱动（`w1_therm`、`w1_ds2431`、`w1_ds28e04`…） | 按家族码绑定，暴露 sysfs                                                      |
| 与 hwmon                                     | 部分温度传感可通过 `w1_therm` 暴露为 hwmon，见 [hwmon](0831_Linux_Driver_hwmon.md) |

## 常见问题

| 现象              | 原因                                                    |
| --------------- | ----------------------------------------------------- |
| 没有 `28-*` 设备    | 未启用 overlay/驱动；缺 4.7kΩ 上拉；接线（DQ/VCC/GND）错；GPIO 引脚冲突   |
| 读数不稳 / `crc NO` | 线太长、干扰、供电不足、总线设备过多；加强上拉（降到 2.2kΩ），屏蔽线                 |
| 85°C            | 转换未完成，延时不足，供电（寄生）不够                                   |
| 多传感器顺序变化        | 按 ROM ID 固定映射（不要依赖枚举顺序）                               |
| 延迟大             | DS18B20 12 位分辨率转换约 **750ms**，降低分辨率可缩短                 |
| 在 RT 系统不稳       | 软件时序受调度影响，见 [PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md) |

## 其他同类低速总线

I2C/SPI 更快更通用，见
[I2C](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)；一般传感器优先
I2C，1-Wire 优势是**接线少、长距离、热插拔、唯一 ID**。

## Reference

  - [内核文档 w1](https://docs.kernel.org/w1/index.html)
  - [DS18B20 数据手册](https://www.analog.com/en/products/ds18b20.html)
