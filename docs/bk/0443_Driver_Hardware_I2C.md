-----

| Title     | Driver Hardware I2C                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:21:38Z`                               |
| Updated @ | `2026-11-30T03:21:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/443) |

-----

# I2C

**I2C（Inter-Integrated Circuit）**是两线（**SDA** 数据、**SCL**
时钟）的低速串行总线，一个主机可挂多个从设备（传感器、EEPROM、PMIC、触摸屏、音频
codec），每个从设备有 7 位地址。它简单、引脚少，是嵌入式与笔记本（触控板、电池、温度传感器）里最常见的总线之一。Linux 的 I2C
子系统分为**适配器驱动（控制器）**和**客户端驱动（从设备）**，匹配机制见 [总线 设备
驱动](0436_Driver_Model_Bus.md)，设备描述见
[设备树](0439_Driver_Model_DeviceTree.md)。

## 总线与协议

``` mermaid
sequenceDiagram
    participant M as 主机 控制器
    participant S as 从设备 地址 0x48
    M->>S: START
    M->>S: 地址 0x48 加 W 位
    S-->>M: ACK
    M->>S: 寄存器号 0x00
    S-->>M: ACK
    M->>S: Repeated START
    M->>S: 地址 0x48 加 R 位
    S-->>M: ACK
    S-->>M: 数据字节 1
    M->>S: NACK 加 STOP 结束读
```

图中：

  - 每次传输由主机发起：**START → 7 位地址 + 读/写位 → 从设备 ACK → 数据字节（每字节后接收方 ACK）→
    STOP**。
  - 典型"读寄存器"是**先写寄存器号，再用 Repeated START 切换到读**，中间不释放总线（原子）。
  - 主机读到最后一个字节时发 **NACK** 告诉从设备停止发送。
  - 速度：标准 100 kHz、快速 400 kHz、快速+ 1 MHz、高速 3.4 MHz；开漏输出 + 上拉电阻，总线上所有设备共享。

## 内核模型

| 层     | 对象                   | 说明                                                                    |
| ----- | -------------------- | --------------------------------------------------------------------- |
| 适配器   | `struct i2c_adapter` | 一个 I2C 控制器（`/dev/i2c-N`），由 SoC/芯片组驱动注册（`i2c-designware`、`i2c-i801` 等） |
| 客户端   | `struct i2c_client`  | 总线上的**一个从设备**（地址），由设备树/ACPI 声明创建                                      |
| 客户端驱动 | `struct i2c_driver`  | 为某类从设备写的驱动，`probe(client)` 绑定                                         |
| 传输    | `struct i2c_msg`     | 一次读或写的描述（地址、标志、缓冲区、长度）                                                |

表中适配器驱动与具体 SoC 绑定，写**从设备驱动**时无需关心控制器细节，只调用通用 API。

## 编写客户端驱动

设备树声明：

``` text
&i2c0 {
    status = "okay";
    clock-frequency = <400000>;
    temp@48 {
        compatible = "vendor,mytemp";
        reg = <0x48>;
        interrupt-parent = <&gpio1>; interrupts = <5 IRQ_TYPE_EDGE_FALLING>;
    };
};
```

驱动：

``` c
#include <linux/i2c.h>
#include <linux/regmap.h>

static const struct regmap_config my_regmap_cfg = { .reg_bits = 8, .val_bits = 16 };

static int my_probe(struct i2c_client *client)
{
    struct regmap *map = devm_regmap_init_i2c(client, &my_regmap_cfg);   // 推荐：用 regmap 封装寄存器访问
    if (IS_ERR(map)) return PTR_ERR(map);

    unsigned int v;
    int ret = regmap_read(map, 0x00, &v);                                // 读 16 位寄存器
    if (ret) return ret;
    dev_info(&client->dev, "chip id 0x%04x\n", v);
    return 0;
}

static const struct of_device_id my_of[] = { { .compatible = "vendor,mytemp" }, { } };
MODULE_DEVICE_TABLE(of, my_of);
static const struct i2c_device_id my_id[] = { { "mytemp" }, { } };
MODULE_DEVICE_TABLE(i2c, my_id);

static struct i2c_driver my_driver = {
    .driver = { .name = "mytemp", .of_match_table = my_of },
    .probe = my_probe,
    .id_table = my_id,
};
module_i2c_driver(my_driver);
MODULE_LICENSE("GPL");
```

常用 API：

| API                                                                            | 作用                                             |
| ------------------------------------------------------------------------------ | ---------------------------------------------- |
| `i2c_smbus_read_byte_data(client, reg)` / `write_byte_data` / `read_word_data` | **SMBus 风格**的简单寄存器读写，适配器不支持完整 I2C 时也可用         |
| `i2c_transfer(adap, msgs, n)`                                                  | 完整 I2C 传输（多段 `i2c_msg`，含 Repeated START）       |
| `regmap_*`                                                                     | 对寄存器访问做抽象（缓存、字节序、位域），I2C/SPI/MMIO 通用，**新驱动推荐** |
| `devm_regmap_init_i2c()`                                                       | 初始化托管的 regmap                                  |

传输在**进程上下文**，可能**睡眠**，所以**不能在中断上半部调用**；从设备的中断通常用线程化中断读取状态，见
[中断处理](0441_Driver_Hardware_IRQ.md)。

## 用户态访问与调试

``` bash
sudo apt install i2c-tools
i2cdetect -l                              # 列出所有适配器 i2c-0 i2c-1 ...
sudo i2cdetect -y 1                       # 扫描总线 1 上的从设备地址（有 ACK 的显示地址）
sudo i2cget -y 1 0x48 0x00 w              # 读 0x48 设备的 0x00 寄存器（16 位）
sudo i2cset -y 1 0x48 0x01 0x1234 w       # 写
sudo i2cdump -y 1 0x48                    # 导出所有寄存器
ls /sys/bus/i2c/devices/                  # 1-0048 形式：总线号-地址
cat /sys/bus/i2c/devices/1-0048/name
```

内核需要启用 `CONFIG_I2C_CHARDEV` 才有 `/dev/i2c-N`（用户态 `ioctl(I2C_RDWR)`
可直接收发，适合原型验证）。**不要对已被内核驱动占用的设备在用户态随意写**，可能破坏其状态（`i2cdetect`
显示 `UU` 表示该地址已被内核驱动绑定）。

``` bash
dmesg -T | grep -iE 'i2c|0x48'            # 见 dmesg 文章
sudo i2cdetect -y -r 1                    # 使用读字节方式探测
```

## 常见问题

1.  **`i2cdetect` 扫不到设备**：接线/上拉电阻缺失；电源未上；地址其实是 8 位写地址（7 位地址 = 8 位值 \>\>
    1）。
2.  **`probe` 报 `-ENODEV`/`-EIO`**：设备树 `reg` 地址错；从设备未供电；总线速度过高。
3.  **时序错误 `i2c i2c-1: timeout`**：总线被某设备拉住（SDA 被锁住），需要**总线恢复**（9
    个时钟脉冲）；检查从设备供电。
4.  **多个设备地址冲突**：使用 I2C 多路复用器（`i2c-mux`，如 PCA9548）分成多个子总线。
5.  **用户态读写与内核驱动冲突**：内核驱动已占用时尽量使用其 sysfs/hwmon 接口，见
    [lm-sensors](0284_Tools_OS_sensors.md)。
6.  **I2C 和 SMBus 区别**：SMBus 是 I2C 的子集（更严格的电气与协议约定，PC 常用）；`i2c_smbus_*`
    在 SMBus 控制器上也能工作。

## 相关文章

  - [SPI](0444_Driver_Hardware_SPI.md)
  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [设备树](0439_Driver_Model_DeviceTree.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
