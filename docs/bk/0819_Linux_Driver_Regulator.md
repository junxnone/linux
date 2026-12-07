-----

| Title     | Linux Driver Regulator                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:30Z`                               |
| Updated @ | `2026-12-07T03:47:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/819) |

-----

# regulator 子系统

SoC/板级有多路**稳压器（LDO、Buck DC-DC）**为各外设供电。**regulator
子系统**抽象这些电源：驱动可以**打开/关闭、设置电压/电流限制**，框架**按引用计数管理**、处理**依赖（父电源）、约束、上电时序**，并保护硬件不超出安全范围。

## 概念

| 概念                  | 说明                                 |
| ------------------- | ---------------------------------- |
| regulator（供应者）      | 稳压器硬件的驱动（PMIC 里的 LDO1、BUCK2）       |
| **consumer（消费者）**   | 使用电源的设备驱动（传感器、eMMC、屏）              |
| **constraints（约束）** | 板级允许的电压范围、是否 `always-on`/`boot-on` |
| supply（供电关系）        | 稳压器的输入电源（形成树）                      |
| 模式                  | 正常/省电（`idle`/`standby`），负载大时切换     |

``` mermaid
flowchart TD
    A["电池 或 5V 输入 系统电源"] --> B["PMIC Buck1 3.3V"]
    B --> C["LDO3 1.8V 供 传感器"]
    B --> D["eMMC VCC 3.3V"]
    C --> E["传感器驱动 consumer regulator_enable"]
    E -.引用计数 为 0 关闭.-> C
```

图中：稳压器形成**供电树**；consumer 申请（`get`）并 `enable` 时，框架递归使能其父级；全部 consumer
都释放后自动断电，**省电**。

## consumer API

``` c
#include <linux/regulator/consumer.h>
struct regulator *vdd = devm_regulator_get(dev, "vdd");          // DT: vdd-supply = <&ldo3>;
if (IS_ERR(vdd)) return dev_err_probe(dev, PTR_ERR(vdd), "vdd\n");   // 可能 EPROBE_DEFER
ret = regulator_enable(vdd);                                       // 上电（引用计数 +1）
regulator_set_voltage(vdd, 1800000, 1800000);                      // µV；需约束允许
int uv = regulator_get_voltage(vdd);
regulator_set_load(vdd, 20000);                                    // µA，帮助选择高效模式
regulator_disable(vdd);
// 多路：devm_regulator_bulk_get + regulator_bulk_enable
// 一次性并自动关闭：devm_regulator_get_enable(dev, "vdd")（6.x）
```

`regulator_enable` 内部可能**等待上电稳定（`enable_time`、ramp
delay）**，是**可睡眠**的；上电顺序不当会造成外设无响应，需要按数据手册时序（电源 →
复位释放 → 时钟，见 [reset 控制器](0820_Linux_Driver_Reset.md)、[clk
子系统](0818_Linux_Driver_Clk.md)）。

## 设备树

``` dts
pmic {
    regulators {
        ldo3: LDO3 {
            regulator-name = "vdd_1v8";
            regulator-min-microvolt = <1800000>;
            regulator-max-microvolt = <1800000>;
            regulator-always-on;               /* 永不关闭（如内存、CPU 核心电源） */
            regulator-boot-on;                 /* 启动时已开 */
            regulator-ramp-delay = <6250>;
            regulator-enable-ramp-delay = <200>;
        };
        buck1: BUCK1 {
            regulator-min-microvolt = <700000>; regulator-max-microvolt = <1300000>;
            regulator-allowed-modes = <0 1>;   /* 允许的运行模式 */
        };
    };
};
sensor@48 { compatible = "vendor,sensor"; reg = <0x48>; vdd-supply = <&ldo3>; };
```

约束 `min/max` 保护硬件：消费者设置超出范围会失败。**固定电压**稳压器（`regulator-fixed`，由 GPIO
控制使能）：

``` dts
vcc_3v3: regulator-3v3 { compatible = "regulator-fixed"; regulator-name = "3v3"; regulator-min-microvolt = <3300000>; regulator-max-microvolt = <3300000>; gpio = <&gpio 5 0>; enable-active-high; startup-delay-us = <20000>; };
```

## 提供者（PMIC 驱动）

``` c
static const struct regulator_ops my_ldo_ops = { .enable = regulator_enable_regmap, .disable = regulator_disable_regmap,
    .is_enabled = regulator_is_enabled_regmap, .list_voltage = regulator_list_voltage_linear,
    .set_voltage_sel = regulator_set_voltage_sel_regmap, .get_voltage_sel = regulator_get_voltage_sel_regmap };
static const struct regulator_desc my_ldo = { .name = "ldo3", .of_match = "LDO3", .regulators_node = "regulators",
    .ops = &my_ldo_ops, .type = REGULATOR_VOLTAGE, .owner = THIS_MODULE, .min_uV = 800000, .uV_step = 25000, .n_voltages = 64,
    .vsel_reg = REG_LDO3_VSEL, .vsel_mask = 0x3f, .enable_reg = REG_LDO3_EN, .enable_mask = BIT(0) };
devm_regulator_register(dev, &my_ldo, &cfg);                      // 基于 regmap，见 [regmap](0816_Linux_Driver_Regmap.md)
```

PMIC 通常是 I2C/SPI 设备，用 regmap 访问寄存器。

## 调试

``` bash
sudo cat /sys/kernel/debug/regulator/regulator_summary      # 树状：名称 使能计数 使用者 电压 电流
ls /sys/class/regulator/ ; cat /sys/class/regulator/regulator.3/{name,state,microvolts,num_users,status}
cat /sys/class/regulator/regulator.3/consumers 2>/dev/null
sudo trace-cmd record -e regulator sleep 3                  # regulator_enable/disable/set_voltage 事件
dmesg | grep -iE 'regulator|supply'
```

| 现象                                      | 原因                                                                                           |
| --------------------------------------- | -------------------------------------------------------------------------------------------- |
| `EPROBE_DEFER` / `supply xxx not found` | DT 缺 `xxx-supply`，或 PMIC 未 probe；缺省会使用 **dummy regulator**（`regulator-dummy`，并打印警告，实际没有控制电源） |
| 设备偶发失效/重启                               | 上电时序、电压不足、**电流/浪涌**，需示波器测量                                                                   |
| 功耗高                                     | 消费者未释放、`always-on` 过多，`regulator_summary` 看 `use` 计数                                         |
| 电压设置失败                                  | 超出 DT 约束；PMIC 步进不支持                                                                          |
| 板级无约束                                   | 系统不允许调压，未经约束的稳压器默认保持固件设置                                                                     |

## 与其它框架的协同

`runtime PM` 在设备挂起时关闭 regulator/clk/reset，恢复时重新开启，见 [runtime PM
内核实现](0798_Linux_Kernel_RuntimePM.md)；`cpufreq` 调频同时调 CPU
供电电压（OPP 表），见 [cpufreq 框架](0795_Linux_Kernel_cpufreq.md)；热管理见
[thermal 框架](0797_Linux_Kernel_thermal.md)。

## Reference

  - [内核文档 regulator](https://docs.kernel.org/driver-api/regulator.html)
