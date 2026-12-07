-----

| Title     | Linux Driver Reset                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:37Z`                               |
| Updated @ | `2026-12-07T03:47:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/820) |

-----

# reset 控制器

SoC 为各外设提供**独立的复位线（reset
line）**，由**复位控制器**以位寄存器方式控制。驱动在**上电后、访问寄存器前**需要**释放复位（de-assert）**，故障时可**触发复位**重新初始化设备。**reset
controller 框架**统一这个接口，与 [clk 子系统](0818_Linux_Driver_Clk.md)、[regulator
子系统](0819_Linux_Driver_Regulator.md) 是外设上电三件套。

## 上电时序

``` mermaid
flowchart LR
    A["电源 regulator_enable 稳定"] --> B["时钟 clk_prepare_enable 稳定"]
    B --> C["复位释放 reset_control_deassert"]
    C --> D["访问寄存器 初始化 设备"]
    D -.出错 或 suspend.-> E["reset_control_assert 复位 然后再 deassert"]
```

图中：典型顺序为**电源 → 时钟 → 释放复位**；很多外设要在**有时钟的情况下**才能正确复位/释放，顺序错会导致外设无法工作或总线挂起。

## 消费者 API

``` c
#include <linux/reset.h>
struct reset_control *rst = devm_reset_control_get_exclusive(dev, "core");   // DT: resets = <&rcc 12>; reset-names = "core";
if (IS_ERR(rst)) return dev_err_probe(dev, PTR_ERR(rst), "reset\n");
reset_control_deassert(rst);                  // 释放复位（设备开始工作）
reset_control_assert(rst);                    // 保持复位
reset_control_reset(rst);                     // 脉冲复位（assert → 延迟 → deassert），某些控制器直接支持
reset_control_status(rst);                    // 查询状态
// 一次性并托管：devm_reset_control_get_optional_exclusive_deasserted(dev, "core")
// 多个：devm_reset_control_array_get_exclusive(dev) + reset_control_deassert
```

| 类型            | 说明                                                                    |
| ------------- | --------------------------------------------------------------------- |
| **exclusive** | 独占，驱动可 assert/deassert/reset                                          |
| **shared**    | 多个消费者共享一根复位线；**引用计数**，所有人 deassert 时才释放，最后一个 assert 才复位（不能 `reset()`） |
| optional      | 没有该复位也不报错（返回 NULL，API 对 NULL 安全）                                      |
| array         | 同时管理多个                                                                |

## 设备树

``` dts
rcc: reset-controller@40023800 {
    compatible = "vendor,soc-reset";
    reg = <0x40023800 0x400>;
    #reset-cells = <1>;
};
usb: usb@50000000 {
    compatible = "vendor,usb";
    resets = <&rcc 15>, <&rcc 16>;
    reset-names = "phy", "ctrl";
    clocks = <&clk CLK_USB>;
};
```

GPIO 控制的外部复位：`reset-gpios`（`gpiod`，`devm_gpiod_get(dev, "reset",
GPIOD_OUT_HIGH)`）或框架 `reset-gpio` 驱动，见
[GPIO](0445_Driver_Hardware_GPIO.md)。

## 控制器驱动

``` c
static int my_assert(struct reset_controller_dev *rcdev, unsigned long id) {
    return regmap_update_bits(map, RST_REG(id), BIT(id % 32), BIT(id % 32));      // 置位 = 复位
}
static int my_deassert(struct reset_controller_dev *rcdev, unsigned long id) {
    return regmap_update_bits(map, RST_REG(id), BIT(id % 32), 0);
}
static const struct reset_control_ops my_rst_ops = { .assert = my_assert, .deassert = my_deassert, .status = my_status, .reset = my_reset };
rcdev->ops = &my_rst_ops; rcdev->nr_resets = 64; rcdev->of_node = dev->of_node;
devm_reset_controller_register(dev, rcdev);
```

多数控制器用 [regmap](0816_Linux_Driver_Regmap.md) 访问寄存器；也有 `reset-simple`
通用实现，只需寄存器与位的映射。

## 调试

``` bash
sudo cat /sys/kernel/debug/reset 2>/dev/null           # 部分平台
dmesg | grep -i reset
sudo trace-cmd record -e reset 2>/dev/null
# 读复位寄存器当前状态（需要 devmem，见 [ioremap 与 MMIO](0737_Linux_Kernel_ioremap.md)）
sudo devmem2 0x40023810 w
```

| 常见问题              | 原因                                                                               |
| ----------------- | -------------------------------------------------------------------------------- |
| 访问外设寄存器总线卡死       | 复位未释放/时钟未开                                                                       |
| 偶发初始化失败           | 复位脉宽/释放后等待时间不足，需 `usleep_range`（数据手册规定）                                          |
| shared reset 行为异常 | 多驱动互相影响，只能 assert/deassert 而不能 `reset()`                                         |
| 探测延迟              | 控制器驱动未就绪，`EPROBE_DEFER`，见 [延迟探测 EPROBE\_DEFER](0823_Linux_Driver_EprobeDefer.md) |
| 复位 PHY/USB 后无法枚举  | 顺序：电源→时钟→PHY 复位→控制器复位                                                            |

## 其他复位概念

  - **系统复位/重启**：`reboot`、`restart handler`（PMIC/看门狗触发整机复位），见
    [watchdog](0828_Linux_Driver_Watchdog.md)。
  - **PCIe/USB FLR（Function Level Reset）**：协议内的设备复位，VFIO 直通依赖，见 [VFIO 与
    IOMMU](0788_Linux_Virt_VFIO.md)。

## Reference

  - [内核文档 reset](https://docs.kernel.org/driver-api/reset.html)
