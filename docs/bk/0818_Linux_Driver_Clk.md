-----

| Title     | Linux Driver Clk                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:23Z`                               |
| Updated @ | `2026-12-07T03:45:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/818) |

-----

# clk 子系统

SoC 里每个外设都需要**时钟**；时钟由晶振经 PLL、分频器、多路选择器、门控形成**时钟树**。**clk 子系统（Common
Clock Framework，CCF）** 把时钟树抽象为 `struct
clk`，让驱动**使能/关闭、获取频率、设置频率**，并自动处理父子依赖与引用计数，从而**省电**（用时才开）。

## 时钟树

``` mermaid
flowchart TD
    A["晶振 24MHz osc"] --> B["PLL 倍频 1GHz"]
    B --> C["多路选择 mux 选择来源"]
    C --> D["分频 divider 除 4"]
    D --> E["门控 gate 开关"]
    E --> F["外设时钟 UART I2C SPI"]
    A --> G["固定频率 fixed-clock"]
```

图中：基本构件为
**fixed-rate、gate、divider、mux、PLL、composite（组合）**；向上到父时钟，**使能子时钟会递归使能父时钟**，关闭则相反，整棵树按引用计数自动管理。

## 驱动 API

``` c
#include <linux/clk.h>
struct clk *clk = devm_clk_get(dev, "apb");              // 对应 DT 的 clock-names；NULL 取第一个
if (IS_ERR(clk)) return dev_err_probe(dev, PTR_ERR(clk), "no clk\n");   // 支持 EPROBE_DEFER
ret = clk_prepare_enable(clk);                            // prepare（可睡眠）+ enable（原子）
rate = clk_get_rate(clk);
clk_set_rate(clk, 48000000);                              // 设置频率：向上调整 PLL/分频；可能影响兄弟时钟
clk_set_parent(clk, parent);
clk_disable_unprepare(clk);

// 更简洁：probe 时直接使能，随设备自动关闭
clk = devm_clk_get_enabled(dev, NULL);
```

| 操作                                              | 说明                                                            |
| ----------------------------------------------- | ------------------------------------------------------------- |
| `clk_prepare()` / `clk_unprepare()`             | 可能睡眠的准备工作（如等待 PLL 锁定、I2C 控制的时钟）                               |
| `clk_enable()` / `clk_disable()`                | **原子**的开关（可在中断/自旋锁内调用）                                        |
| `clk_prepare_enable()`                          | 常用组合（进程上下文）                                                   |
| `clk_get_rate`/`round_rate`/`set_rate`          | 频率查询与设置                                                       |
| `clk_set_rate_range` / `clk_rate_exclusive_get` | 限制/独占频率，避免其他用户改动                                              |
| `devm_clk_get_enabled` / `_optional`            | 托管 + 自动使能 / 可选时钟，见 [devres 托管资源](0814_Linux_Driver_devres.md) |

引用计数：多次 `enable` 需对等次数 `disable`；`prepare/enable` 在整个子树共享。

## 设备树

``` dts
clocks: clock-controller@10000 {
    compatible = "vendor,soc-clk";
    reg = <0x10000 0x1000>;
    #clock-cells = <1>;                     /* 使用者通过 <&clocks CLK_UART0> 引用 */
    clocks = <&osc24m>;
};
uart0: serial@20000 {
    compatible = "vendor,uart";
    clocks = <&clocks CLK_UART0>, <&clocks CLK_UART0_GATE>;
    clock-names = "baud", "apb";
    assigned-clocks = <&clocks CLK_UART0>;  /* probe 前预设 */
    assigned-clock-rates = <48000000>;
};
```

`assigned-clocks`/`assigned-clock-parents`/`assigned-clock-rates`
让设备树在驱动 probe 前**预设**时钟父子与频率。设备树见
[设备树](0439_Driver_Model_DeviceTree.md)。

## 时钟提供者（clock controller 驱动）

``` c
static struct clk_hw *hw = clk_hw_register_gate(dev, "uart0_gate", "apb", 0, base + 0x20, 3, 0, &lock);   // 位 3 门控
static const struct clk_ops my_pll_ops = { .recalc_rate = my_recalc, .round_rate = my_round, .set_rate = my_set_rate,
    .enable = my_pll_enable, .disable = my_pll_disable };
struct clk_init_data init = { .name = "pll", .ops = &my_pll_ops, .parent_names = (const char *[]){ "osc24m" }, .num_parents = 1 };
```

公共类型：`clk-fixed-rate`、`clk-gate`、`clk-divider`、`clk-mux`、`clk-fixed-factor`、`clk-composite`；注册后
`of_clk_add_hw_provider` 导出给设备树。

## 调试

``` bash
sudo cat /sys/kernel/debug/clk/clk_summary          # 时钟树：名称、使能计数、准备计数、频率、父子
sudo cat /sys/kernel/debug/clk/clk_dump | head
sudo cat /sys/kernel/debug/clk/<clk>/clk_rate
echo 1 | sudo tee /sys/kernel/debug/clk/<clk>/clk_enable_count 2>/dev/null
sudo trace-cmd record -e clk sleep 3                  # clk_enable/clk_disable/clk_set_rate tracepoint
dmesg | grep -i 'clk'
```

`clk_summary` 是**最重要的诊断**：看到 `enable_cnt` 异常高、不应使能的时钟常开 → 功耗问题；频率不对 →
外设行为异常（如波特率不准、I2C 速率错误、音频杂音）。

## 常见问题

| 现象                  | 原因                                                                   |
| ------------------- | -------------------------------------------------------------------- |
| 访问寄存器时系统挂死（总线错误/卡住） | **外设时钟未使能**就读写寄存器                                                    |
| `EPROBE_DEFER`      | 时钟控制器驱动尚未加载，见 [延迟探测 EPROBE\_DEFER](0823_Linux_Driver_EprobeDefer.md) |
| 频率与预期不符             | 父时钟/PLL 不同、`round_rate` 取整、共享时钟被他人改变                                 |
| 功耗高                 | 忘记 `disable_unprepare`；`clk_ignore_unused` 内核参数掩盖了问题（调试用）            |
| 没有 `clk_summary`    | 需 `CONFIG_COMMON_CLK` 与 debugfs                                      |

内核默认在启动末尾**关闭未被使用的时钟**（`clk_disable_unused`），所以驱动必须自己 `enable`。电源见
[runtime PM 内核实现](0798_Linux_Kernel_RuntimePM.md)，电源域/电压见 [regulator
子系统](0819_Linux_Driver_Regulator.md)。

## Reference

  - [内核文档 CCF](https://docs.kernel.org/driver-api/clk.html)
  - [clock DT
    绑定](https://docs.kernel.org/devicetree/bindings/clock/clock-bindings.html)
