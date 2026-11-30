-----

| Title     | Driver Model Platform                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:30Z`                               |
| Updated @ | `2026-11-30T03:16:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/437) |

-----

# platform 驱动

PCI、USB 这类总线可以**自己枚举**设备，但 SoC 上的大量外设（UART、I2C 控制器、GPIO、定时器、网卡 MAC）**挂在
CPU 地址总线上，无法探测**，必须由**固件告诉内核**它们在哪、用哪些中断。Linux 用虚拟的 **platform
总线**承载这些设备，设备信息来自**设备树**（ARM/RISC-V）或 **ACPI**（x86/ARM
服务器），驱动用 `platform_driver` 注册。匹配机制见 [总线 设备
驱动](0436_Driver_Model_Bus.md)。

## 设备从哪里来

``` mermaid
flowchart TD
    A["设备树 dts 节点 compatible reg interrupts"] --> D["内核启动解析 为每个节点创建 platform_device"]
    B["ACPI 表 DSDT 设备 HID"] --> D
    C["板级代码 platform_device_register 旧方式"] --> D
    D --> E["platform 总线 match 比较 compatible 或 ACPI ID 或名字"]
    E --> F["platform_driver.probe 获取资源 初始化"]
```

图中：

  - 现代内核里设备**几乎全部来自固件描述**：设备树见
    [设备树](0439_Driver_Model_DeviceTree.md)，ACPI 见
    [ACPI](0440_Driver_Model_ACPI.md)；板级 C 代码手工注册 `platform_device`
    的方式已基本淘汰。
  - 内核解析固件后为每个节点创建 `platform_device`，其\*\*资源（`struct
    resource`）\*\*就是寄存器地址范围与中断号。
  - platform 总线 `match` 优先按设备树 `compatible`，其次 ACPI ID，最后按名字比较。

## 驱动骨架

``` c
#include <linux/platform_device.h>
#include <linux/of.h>

struct my_priv { void __iomem *base; int irq; struct clk *clk; };

static irqreturn_t my_isr(int irq, void *data) { /* 见中断处理 */ return IRQ_HANDLED; }

static int my_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct my_priv *p;
    int ret;

    p = devm_kzalloc(dev, sizeof(*p), GFP_KERNEL);            // 托管内存，自动释放
    if (!p) return -ENOMEM;

    p->base = devm_platform_ioremap_resource(pdev, 0);        // 第 0 个 IORESOURCE_MEM：映射寄存器
    if (IS_ERR(p->base)) return PTR_ERR(p->base);

    p->irq = platform_get_irq(pdev, 0);                        // 第 0 个中断
    if (p->irq < 0) return p->irq;
    ret = devm_request_irq(dev, p->irq, my_isr, 0, dev_name(dev), p);
    if (ret) return ret;

    p->clk = devm_clk_get(dev, NULL);                          // 时钟
    if (IS_ERR(p->clk)) return dev_err_probe(dev, PTR_ERR(p->clk), "no clk\n");   // 自动处理 -EPROBE_DEFER
    clk_prepare_enable(p->clk);

    platform_set_drvdata(pdev, p);                             // 保存私有数据，remove 时取回
    dev_info(dev, "probed, irq %d\n", p->irq);
    return 0;
}

static void my_remove(struct platform_device *pdev)             // 6.11 起返回 void；旧版返回 int
{
    struct my_priv *p = platform_get_drvdata(pdev);
    clk_disable_unprepare(p->clk);
}

static const struct of_device_id my_of_match[] = {
    { .compatible = "vendor,my-device" },                       // 与 dts 中 compatible 对应
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static struct platform_driver my_driver = {
    .probe  = my_probe,
    .remove = my_remove,
    .driver = { .name = "my-device", .of_match_table = my_of_match },
};
module_platform_driver(my_driver);                              // 自动生成 init/exit
MODULE_LICENSE("GPL");
```

对应的设备树节点（见 [设备树](0439_Driver_Model_DeviceTree.md)）：

``` text
my_dev: my-device@10010000 {
    compatible = "vendor,my-device";
    reg = <0x10010000 0x1000>;            /* 寄存器基址与长度 */
    interrupts = <GIC_SPI 12 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&clk_ctl 5>;
    status = "okay";
};
```

## 常用 API

| API                                                                 | 作用                                                |
| ------------------------------------------------------------------- | ------------------------------------------------- |
| `platform_get_resource(pdev, IORESOURCE_MEM, n)`                    | 取第 n 个资源（地址范围）                                    |
| `devm_platform_ioremap_resource(pdev, n)`                           | 一步完成取资源 + 申请 + 映射                                 |
| `platform_get_irq(pdev, n)` / `platform_get_irq_byname`             | 取中断号，见 [中断处理](0441_Driver_Hardware_IRQ.md)        |
| `of_property_read_u32(np, "prop", &v)` / `device_property_read_*()` | 读取固件属性（后者设备树与 ACPI 通用，**推荐**）                     |
| `devm_clk_get` / `devm_regulator_get` / `devm_gpiod_get`            | 时钟、电源、GPIO，见 [GPIO](0445_Driver_Hardware_GPIO.md) |
| `dev_err_probe()`                                                   | 报错并正确处理 `-EPROBE_DEFER`                           |
| `platform_set_drvdata` / `platform_get_drvdata`                     | 保存/取回私有数据                                         |
| `module_platform_driver()`                                          | 免写 init/exit 样板                                   |

表中的 `devm_*` 系列把资源生命周期绑定到 `struct device`：probe 失败或设备移除时自动释放，是写 platform
驱动的惯用方式。

## 观察

``` bash
ls /sys/bus/platform/devices/                          # 所有 platform 设备
ls /sys/bus/platform/drivers/                          # 所有 platform 驱动
ls -l /sys/bus/platform/devices/10010000.my-device/    # 看 driver 链接、of_node
cat /sys/bus/platform/devices/*/uevent | head
ls /proc/device-tree/ 2>/dev/null                      # 设备树（ARM 等）
dmesg -T | grep -i 'my-device'                         # 见 dmesg 文章
```

x86 上 platform 设备主要来自 ACPI（如 `INT3432:00`、`PNP0C0A:00`）：`ls
/sys/bus/platform/devices/`。

## 常见问题

1.  **驱动不 probe**：`compatible` 字符串不一致；节点 `status =
    "disabled"`；驱动没编译/没加载。
2.  **`-EPROBE_DEFER` 反复**：依赖的时钟/regulator/GPIO 提供者驱动还没加载，看
    `/sys/kernel/debug/devices_deferred`。
3.  **读寄存器全是 0xffffffff**：时钟或电源没打开，或地址/大小写错。
4.  **同一驱动支持多种芯片**：`of_device_id` 的 `.data` 放芯片差异参数，用
    `of_device_get_match_data()` 取出。
5.  **x86 上同时有设备树与 ACPI**：用 `device_property_*` 统一接口读属性。
6.  **移除后用户态仍打开设备**：用引用计数与 `devm`，不要在 remove 里直接 `kfree` 被 cdev 引用的对象，见
    [cdev 与设备号](0430_Driver_Char_cdev.md)。

## 相关文章

  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [设备树](0439_Driver_Model_DeviceTree.md)
  - [ACPI](0440_Driver_Model_ACPI.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
