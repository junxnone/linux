-----

| Title     | Driver Model DeviceTree                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:40Z`                               |
| Updated @ | `2026-11-30T03:16:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/439) |

-----

# 设备树

**设备树（Device
Tree，DT）**是一种**描述硬件的数据结构**：用文本（`.dts`）写出板子上有哪些设备、寄存器地址、中断、时钟、引脚连接，编译成二进制
**`.dtb`**，由引导程序（U-Boot/UEFI）传给内核。这样**同一份内核镜像可以支持多块不同的板子**，内核不再需要为每块板子写
C 代码。ARM、ARM64、RISC-V、PowerPC 普遍使用；x86 以 ACPI 为主，见
[ACPI](0440_Driver_Model_ACPI.md)。设备如何变成驱动，见 [platform
驱动](0437_Driver_Model_Platform.md)。

## 为什么需要设备树

``` mermaid
flowchart LR
    A["旧方式 每块板一份 C 板级文件 内核里充满 board 代码"] -->|"维护爆炸"| B["设备树 硬件描述与内核代码分离"]
    B --> C["dts 源文件 描述硬件"]
    C --> D["dtc 编译成 dtb"]
    D --> E["U-Boot 加载 dtb 与内核"]
    E --> F["内核解析 dtb 创建 platform_device"]
```

图中：

  - 以前 ARM 内核的每块板子都有一个 `arch/arm/mach-xxx/board-xxx.c`
    手写设备注册，数量失控，社区因此引入设备树。
  - 现在**硬件描述由 dts 提供、驱动由内核提供**，增加新板子只需新增一个 dts，不改驱动。
  - 引导阶段 U-Boot 把 dtb 放入内存并把地址传给内核，见
    [U-Boot](0472_Linux_Embedded_UBoot.md)、[启动流程](0362_Linux_Boot_Init.md)。

## 语法

``` text
/dts-v1/;
#include <dt-bindings/interrupt-controller/arm-gic.h>

/ {
    model = "My Board";
    compatible = "vendor,myboard", "vendor,soc";
    #address-cells = <1>;
    #size-cells = <1>;

    memory@80000000 {
        device_type = "memory";
        reg = <0x80000000 0x40000000>;                /* 基址 大小 */
    };

    soc {
        compatible = "simple-bus";
        #address-cells = <1>;
        #size-cells = <1>;
        ranges;

        uart0: serial@10000000 {                      /* label: 节点名@单元地址 */
            compatible = "ns16550a";                  /* 与驱动匹配 */
            reg = <0x10000000 0x100>;
            interrupts = <GIC_SPI 10 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&osc 0>;
            status = "okay";
        };

        i2c0: i2c@10010000 {
            compatible = "vendor,soc-i2c";
            reg = <0x10010000 0x100>;
            #address-cells = <1>;
            #size-cells = <0>;

            sensor@48 {                               /* I2C 从设备，单元地址是 I2C 地址 */
                compatible = "ti,tmp102";
                reg = <0x48>;
            };
        };
    };
};
```

| 元素                                    | 含义                                                            |
| ------------------------------------- | ------------------------------------------------------------- |
| 节点 `name@addr { }`                    | 一个设备或总线，`addr` 是主要地址（仅用于命名与区分）                                |
| `compatible`                          | **匹配驱动的字符串**，从最具体到最通用的列表                                      |
| `reg`                                 | 地址与长度，格式由父节点的 `#address-cells`/`#size-cells` 决定               |
| `interrupts` / `interrupt-parent`     | 中断号与触发类型，见 [中断处理](0441_Driver_Hardware_IRQ.md)                |
| `clocks` / `resets` / `power-domains` | 对其它提供者节点的引用（`&label`）                                         |
| `status`                              | `okay` 启用、`disabled` 禁用                                       |
| `label:` 与 `&label`                   | 引用另一个节点，便于在板级 dts 中覆盖                                         |
| `#include`                            | dts 与 dtsi（SoC 公共部分）组合，板级文件 `#include "soc.dtsi"` 后改 `status` |

表中 `#address-cells` 与 `#size-cells` 是最容易困惑的地方：它们决定**子节点 `reg` 中每个数字占几个
32 位单元**，所以 I2C 从设备的 `reg = <0x48>` 只有地址没有大小。

## 编译与查看

``` bash
dtc -I dts -O dtb -o my.dtb my.dts              # dts → dtb（内核树里用 make dtbs）
dtc -I dtb -O dts -o - my.dtb | less             # 反编译 dtb 查看（调试"我的节点有没有被覆盖"）
ls /proc/device-tree/                            # 运行时的设备树（ARM 等）
cat /proc/device-tree/model
ls /sys/firmware/devicetree/base/
```

内核树中：`make ARCH=arm64 dtbs` 生成
`arch/arm64/boot/dts/<vendor>/*.dtb`；设备树**绑定文档**在
`Documentation/devicetree/bindings/`（YAML schema，`make dt_binding_check`
校验）。

## 驱动如何使用

``` c
static const struct of_device_id my_of_match[] = {
    { .compatible = "vendor,soc-i2c", .data = &soc_a_cfg },
    { .compatible = "vendor,soc-i2c-v2", .data = &soc_b_cfg },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

// probe 中读取属性
u32 freq;
if (device_property_read_u32(dev, "clock-frequency", &freq)) freq = 100000;     // 默认值
const struct my_cfg *cfg = device_get_match_data(dev);                          // 取 .data
bool wake = device_property_read_bool(dev, "wakeup-source");
```

匹配规则：内核对每个设备树节点，用 `compatible` 列表依次与驱动 `of_match_table`
比较，**列表中靠前（更具体）的优先**。`MODULE_DEVICE_TABLE(of,
...)` 使 udev 能通过 `MODALIAS=of:N*T*Cvendor,soc-i2c` 自动加载模块，见 [udev
规则](0438_Driver_Model_udev.md)。

## 设备树叠加（overlay）

**Overlay（`.dtbo`）**在基础 dtb 之上**动态添加/修改**节点，用于扩展板（树莓派 HAT、BeagleBone
cape）：

``` text
/dts-v1/; /plugin/;
&i2c0 {
    status = "okay";
    sensor@48 { compatible = "ti,tmp102"; reg = <0x48>; };
};
```

``` bash
dtc -@ -I dts -O dtb -o sensor.dtbo sensor.dts
# 树莓派：config.txt 里 dtoverlay=sensor；运行时用 configfs 或 dtoverlay 工具加载
```

## 常见问题

1.  **驱动没 probe**：`compatible` 拼错；节点
    `status="disabled"`；父总线节点没启用；驱动没编译进内核。
2.  **`reg` 值不对**：检查父节点 `#address-cells/#size-cells`，用反编译 dts 确认最终展开。
3.  **中断不来**：`interrupts` 的触发类型与硬件不符，或 `interrupt-parent` 指向错误。
4.  **引脚冲突/功能不对**：pinctrl 配置缺失，见 [GPIO](0445_Driver_Hardware_GPIO.md)。
5.  **修改 dts 后没有生效**：dtb 没重新编译/没拷到启动分区，bootloader 加载了旧的 dtb，见
    [U-Boot](0472_Linux_Embedded_UBoot.md)。
6.  **x86 有设备树吗**：通常没有，用 ACPI；个别嵌入式 x86 板（Intel CE）用过。

## 相关文章

  - [platform 驱动](0437_Driver_Model_Platform.md)
  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [ACPI](0440_Driver_Model_ACPI.md)
  - [U-Boot](0472_Linux_Embedded_UBoot.md)
