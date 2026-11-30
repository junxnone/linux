-----

| Title     | Driver Hardware SPI                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:21:44Z`                               |
| Updated @ | `2026-11-30T03:21:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/444) |

-----

# SPI

**SPI（Serial Peripheral Interface）**是**四线全双工**同步串行总线：**SCLK**
时钟、**MOSI** 主出从入、**MISO** 主入从出、**CS**（片选，每个从设备一根）。比
[I2C](0443_Driver_Hardware_I2C.md) 快得多（几十 MHz），没有地址与 ACK，适合
Flash（NOR/NAND）、显示屏、ADC/DAC、无线芯片、SD 卡。代价是每个从设备要一根片选线，没有标准的错误检测。

## 信号与模式

``` mermaid
flowchart LR
    M["主机 SPI 控制器"] -->|"SCLK"| S["从设备"]
    M -->|"MOSI 主出从入"| S
    S -->|"MISO 主入从出"| M
    M -->|"CS0 低电平选中"| S
    M -->|"CS1"| S2["从设备 2"]
```

图中：

  - 主机拉低某个 **CS** 选中从设备，之后在每个 **SCLK**
    周期**同时**移出一位（MOSI）和移入一位（MISO），所以"读"必然伴随"写"（读时发送哑数据）。
  - 多个从设备共享 SCLK/MOSI/MISO，**各自独立 CS**。

SPI 有 4 种**模式**（时钟极性 CPOL、相位 CPHA 的组合），主从必须一致：

| 模式 | CPOL | CPHA | 空闲时钟 | 采样边沿 |
| -- | ---- | ---- | ---- | ---- |
| 0  | 0    | 0    | 低    | 上升沿  |
| 1  | 0    | 1    | 低    | 下降沿  |
| 2  | 1    | 0    | 高    | 下降沿  |
| 3  | 1    | 1    | 高    | 上升沿  |

表中 CPOL 是空闲时 SCLK 的电平，CPHA 决定在第一个还是第二个边沿采样；**模式写错会得到全 0 或错位数据**，是 SPI
调试最常见的问题，芯片手册会明确写出。

## 内核模型

| 对象                                       | 说明                                                   |
| ---------------------------------------- | ---------------------------------------------------- |
| `struct spi_controller`（旧称 `spi_master`） | SPI 控制器，由 SoC 驱动注册（`spi-pl022`、`spi-dw`、`spi-intel`） |
| `struct spi_device`                      | 一个从设备：片选号、最大速度、模式、位宽                                 |
| `struct spi_driver`                      | 从设备驱动，`probe(spi)`                                   |
| `struct spi_transfer` / `spi_message`    | 一次传输的片段 / 由多个片段组成的原子消息（片选在整条消息内保持）                   |

设备树：

``` text
&spi0 {
    status = "okay";
    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;                          /* 片选 0 */
        spi-max-frequency = <50000000>;
        spi-cpol; spi-cpha;                 /* 模式 3 */
    };
};
```

## 编写从设备驱动

``` c
#include <linux/spi/spi.h>
#include <linux/regmap.h>

static int my_probe(struct spi_device *spi)
{
    spi->mode = SPI_MODE_0;
    spi->bits_per_word = 8;
    int ret = spi_setup(spi);
    if (ret) return ret;

    u8 tx[2] = { 0x80 | 0x0F, 0 };            // 读寄存器 0x0F：高位置 1 表示读（芯片约定）
    u8 rx[2];
    struct spi_transfer t = { .tx_buf = tx, .rx_buf = rx, .len = 2 };
    struct spi_message m;
    spi_message_init_with_transfers(&m, &t, 1);
    ret = spi_sync(spi, &m);                   // 同步传输（可睡眠）
    if (ret) return ret;
    dev_info(&spi->dev, "WHO_AM_I=0x%02x\n", rx[1]);
    return 0;
}

static struct spi_driver my_driver = {
    .driver = { .name = "myspi", .of_match_table = my_of },
    .probe = my_probe,
};
module_spi_driver(my_driver);
```

| API                                    | 说明                             |
| -------------------------------------- | ------------------------------ |
| `spi_sync(spi, msg)`                   | 同步传输，进程上下文，睡眠等待                |
| `spi_async(spi, msg)`                  | 异步，完成时回调（可在软中断上下文）             |
| `spi_write_then_read()` / `spi_w8r8()` | 常见的"先写后读"简化函数                  |
| `devm_regmap_init_spi()`               | regmap 封装寄存器访问                 |
| `spi_message_init_with_transfers`      | 把多个 transfer 绑成一个原子消息（片选保持低电平） |

SPI 控制器常用 **DMA** 传输大块数据（显示屏帧缓冲、Flash 读写），见
[DMA](0442_Driver_Hardware_DMA.md)；传输缓冲区必须是**可 DMA 的内存**（不能在栈上）。

## 用户态与 Flash

``` bash
ls /dev/spidev*                              # 用户态直接访问（spidev 驱动；设备树 compatible="rohm,dh2228fv" 等触发）
sudo apt install spi-tools
sudo spi-config -d /dev/spidev0.0 -q         # 查看模式
echo -ne '\x9f' | spi-pipe -d /dev/spidev0.0 -s 1000000 -n 1 | xxd    # 读 JEDEC ID
ls /sys/bus/spi/devices/                     # spi0.0
cat /sys/class/spi_master/spi0/statistics/messages 2>/dev/null
cat /proc/mtd                                 # SPI NOR Flash 会显示为 MTD 设备
sudo flashrom -p linux_spi:dev=/dev/spidev0.0 -r bios.bin     # 读取主板 BIOS SPI Flash（需要 spidev）
```

x86 笔记本里 **BIOS 固件常存于 SPI NOR Flash**，由 `intel-spi` 驱动访问，`flashrom`
可读写（有写保护，需谨慎，见 [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)）。

## 常见问题

1.  **读到全 0 或全 0xFF**：模式（CPOL/CPHA）错；CS 未接/极性错；MISO 没接好；设备没上电。
2.  **速度提高后数据错**：`spi-max-frequency` 超过信号完整性允许；线过长；降速重试。
3.  **多设备同总线互相干扰**：未使用的 CS 被拉低；片选 GPIO 未正确声明（`cs-gpios`），见
    [GPIO](0445_Driver_Hardware_GPIO.md)。
4.  **SPI 与 I2C 怎么选**：速度/吞吐用 SPI；引脚少、多设备用 I2C。
5.  **用户态 spidev 与内核驱动冲突**：同一个 CS 只能被一个绑定；先 unbind 内核驱动。
6.  **`spi_sync` 在中断上半部调用崩溃**：会睡眠，不能用于原子上下文，用线程化中断，见
    [中断处理](0441_Driver_Hardware_IRQ.md)。

## 相关文章

  - [I2C](0443_Driver_Hardware_I2C.md)
  - [GPIO](0445_Driver_Hardware_GPIO.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [设备树](0439_Driver_Model_DeviceTree.md)
