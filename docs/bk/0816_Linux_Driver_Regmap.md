-----

| Title     | Linux Driver Regmap                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:09Z`                               |
| Updated @ | `2026-12-06T04:21:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/816) |

-----

# regmap

**regmap** 是内核对**寄存器映射类设备（I2C、SPI、MMIO、SPMI、SDW）的统一抽象**：驱动只写"读/写寄存器"，由
regmap 负责**总线访问、字节序/位宽、缓存、锁、范围检查、位操作、中断、调试接口**。避免每个驱动重复写
`i2c_smbus_*`/`spi_write` 样板代码，并可在**总线类型改变**（I2C ↔ SPI）时复用驱动。

## 初始化

``` c
#include <linux/regmap.h>
static const struct regmap_config my_regmap_cfg = {
    .reg_bits = 8, .val_bits = 8,                      // 寄存器地址与值的位宽
    .max_register = 0x7f,
    .cache_type = REGCACHE_RBTREE,                      // 寄存器缓存（减少总线访问）
    .volatile_reg = my_volatile, .writeable_reg = my_writeable, .readable_reg = my_readable,
    .val_format_endian = REGMAP_ENDIAN_BIG,
};
// I2C 设备
d->map = devm_regmap_init_i2c(client, &my_regmap_cfg);
// SPI
d->map = devm_regmap_init_spi(spi, &my_regmap_cfg);
// MMIO
d->map = devm_regmap_init_mmio(&pdev->dev, base, &my_regmap_cfg);
if (IS_ERR(d->map)) return PTR_ERR(d->map);
```

## 访问

``` c
unsigned int v;
regmap_read(d->map, REG_ID, &v);
regmap_write(d->map, REG_CTRL, 0x01);
regmap_update_bits(d->map, REG_CTRL, GENMASK(3, 2), BIT(2) | BIT(3) & 0x4);   // 读-改-写，只改指定位
regmap_set_bits(d->map, REG_CTRL, BIT(0)); regmap_clear_bits(d->map, REG_CTRL, BIT(0));
regmap_bulk_read(d->map, REG_DATA, buf, 6);             // 连续多个寄存器
regmap_multi_reg_write(d->map, seq, ARRAY_SIZE(seq));    // 初始化序列
regmap_field_*  与 REG_FIELD()                            // 位域抽象，避免移位/掩码出错
regmap_read_poll_timeout(d->map, REG_STAT, v, v & READY, 10, 1000);    // 轮询等待就绪（µs）
```

## 缓存

| 缓存类型                  | 说明            |
| --------------------- | ------------- |
| `REGCACHE_NONE`       | 无缓存（每次都访问硬件）  |
| `REGCACHE_RBTREE`     | 稀疏寄存器（红黑树）    |
| `REGCACHE_MAPLE`（6.x） | 新实现，替代 rbtree |
| `REGCACHE_FLAT`       | 小而密集的寄存器区     |

结合 `reg_defaults`（上电默认值）、`volatile_reg`（硬件自行改变的寄存器，如状态/中断位，**不缓存**）使用：

``` c
regcache_cache_only(d->map, true);       // 挂起期间：只写缓存不访问硬件
regcache_mark_dirty(d->map);
regcache_sync(d->map);                    // 恢复后把缓存同步回硬件（系统睡眠 resume 常用）
```

对应 [runtime PM
内核实现](0798_Linux_Kernel_RuntimePM.md)、[系统睡眠流程](0799_Linux_Kernel_Suspend.md)：断电后寄存器丢失，用缓存回写恢复。

## 中断与 IRQ chip

``` c
static const struct regmap_irq irqs[] = { REGMAP_IRQ_REG(MY_IRQ_A, 0, BIT(0)), REGMAP_IRQ_REG(MY_IRQ_B, 0, BIT(1)) };
static const struct regmap_irq_chip chip = { .name = "my", .status_base = REG_INT_STATUS, .mask_base = REG_INT_MASK,
    .num_regs = 1, .irqs = irqs, .num_irqs = ARRAY_SIZE(irqs) };
devm_regmap_add_irq_chip(dev, d->map, client->irq, IRQF_ONESHOT, 0, &chip, &d->irq_data);
```

自动处理状态/屏蔽/应答寄存器，并对外提供 **irq\_domain**，见
[中断处理](0441_Driver_Hardware_IRQ.md)。

## 调试

``` bash
sudo ls /sys/kernel/debug/regmap/                              # 每个 regmap 一个目录
sudo cat /sys/kernel/debug/regmap/1-0068/registers             # 列出所有寄存器当前值（缓存或读取）
echo 0x10 0x55 | sudo tee /sys/kernel/debug/regmap/1-0068/registers 2>/dev/null     # 需 CONFIG_REGMAP_... 写支持
sudo cat /sys/kernel/debug/regmap/1-0068/{name,range,access,cache_only}
sudo trace-cmd record -e regmap sleep 3                         # regmap_reg_read/write tracepoint
```

`regmap_reg_write/read` tracepoint 是排查"驱动写了什么寄存器"最方便的方法，比逻辑分析仪便宜得多。

## 优点与限制

| 优点     | 说明                                                                                                                               |
| ------ | -------------------------------------------------------------------------------------------------------------------------------- |
| 总线无关   | 同一驱动核心支持 I2C/SPI 版本芯片（如 `bme280` core + i2c/spi 前端），见 [I2C](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect) |
| 缓存/一致性 | 内置，睡眠恢复简单                                                                                                                        |
| 位操作安全  | `update_bits`、`regmap_field`                                                                                                     |
| 调试方便   | debugfs、tracepoint                                                                                                               |
| 锁      | 默认内部锁，可配置（`disable_locking`、`fast_io`）                                                                                           |

限制：对**极致性能的 MMIO 热路径**，直接 `readl/writel` 更快（regmap
有函数指针与锁开销）；非线性/带地址空间复杂的设备（分页寄存器）需要
`regmap_range`/`regmap_bus` 自定义。

## Reference

  - [内核文档 regmap](https://docs.kernel.org/driver-api/regmap.html)
