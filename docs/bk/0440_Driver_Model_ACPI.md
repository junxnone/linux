-----

| Title     | Driver Model ACPI                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:45Z`                               |
| Updated @ | `2026-11-30T03:16:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/440) |

-----

# ACPI

**ACPI（Advanced Configuration and Power Interface，高级配置与电源接口）**是 x86
PC/服务器（以及 ARM 服务器）上**固件向操作系统描述硬件并提供电源管理**的标准。作用类似 ARM 上的
[设备树](0439_Driver_Model_DeviceTree.md)：告诉内核有哪些设备、中断路由、电源状态，但它还**包含可执行的字节码（AML）**，OS
通过解释它来控制电源、热管理、热插拔。启动阶段固件见 [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)。

## 结构

``` mermaid
flowchart TD
    A["固件 UEFI BIOS"] --> B["RSDP 根指针 在 UEFI 配置表中"]
    B --> C["XSDT 表目录"]
    C --> D["FADT 固定硬件 电源管理寄存器"]
    C --> E["MADT 中断控制器 CPU 核"]
    C --> F["DSDT SSDT 设备与 AML 方法"]
    C --> G["MCFG PCIe 配置空间 HPET SRAT 内存与 NUMA 拓扑 等"]
    F --> H["内核 ACPICA 解释器执行 AML"]
    H --> I["枚举设备 platform_device 电源状态 热管理 电池"]
```

图中：

  - 固件把一组**表**放在内存里，内核从 **RSDP → XSDT** 找到所有表。
  - **静态表**（FADT、MADT、MCFG、SRAT…）是固定格式的数据：CPU/中断/NUMA 拓扑等，见
    [NUMA](0388_Linux_Kernel_Memory_NUMA.md)。
  - **DSDT/SSDT** 含 **AML 字节码**：描述设备树（`\_SB`
    下的设备）、资源（`_CRS`）、电源方法（`_PS0/_PS3`）、热区（`_TMP`）；内核的
    **ACPICA** 解释器执行它。

## 设备与硬件 ID

ACPI 设备用 \*\*HID（Hardware ID）\*\*标识，例如 `PNP0C0A`（电池）、`INT3432`（Intel
处理器电源管理）、`MSFT0101`（TPM）。内核创建对应的 `acpi_device`，并为大多数设备创建
**platform\_device**，让 [platform 驱动](0437_Driver_Model_Platform.md) 通过
ACPI ID 匹配：

``` c
static const struct acpi_device_id my_acpi_ids[] = {
    { "INT3432", 0 },
    { }
};
MODULE_DEVICE_TABLE(acpi, my_acpi_ids);

static struct platform_driver my_driver = {
    .probe = my_probe,
    .driver = { .name = "my", .acpi_match_table = my_acpi_ids, .of_match_table = my_of_match },
};
```

用统一的 `device_property_read_*` 接口读取属性，则同一驱动**同时支持 ACPI 与设备树**。

| 对比   | ACPI                     | 设备树            |
| ---- | ------------------------ | -------------- |
| 描述内容 | 设备 + **可执行方法**（电源、热、热插拔） | 纯静态数据          |
| 典型平台 | x86 PC/服务器、ARM 服务器（SBSA） | 嵌入式 ARM/RISC-V |
| 修改方式 | 固件提供，用户难改（可 SSDT 覆盖）     | 改 dts 重新编译     |
| 内核解释 | 需要 AML 解释器               | 只需解析数据         |
| 匹配依据 | HID/CID                  | `compatible`   |

表中最大差异在于"是否有可执行代码"：ACPI 把部分硬件差异封装进 AML 方法，驱动不需要知道细节，但也让调试更复杂。

## 电源状态

| 层次  | 状态                                        | 含义                                                            |
| --- | ----------------------------------------- | ------------------------------------------------------------- |
| 全局  | G0/S0 工作；S3 睡眠（挂起到内存）；S4 休眠（挂起到磁盘）；S5 软关机 | 整机状态，见 [电源管理](0448_Driver_Hardware_PowerManagement.md)        |
| 处理器 | C0 运行；C1/C3/C6/C10…                       | CPU 空闲深度，越深越省电、唤醒越慢，见 [turbostat](0314_Tools_OS_turbostat.md) |
| 性能  | P-state（频率/电压）                            | CPU 频率调节，见 [cpufreq 与性能](0303_Linux_Perf_Baseline.md)         |
| 设备  | D0 全开；D3hot/D3cold                        | 设备电源，驱动的 `runtime_suspend`                                    |

``` bash
cat /sys/power/state                   # freeze mem disk
cat /sys/power/mem_sleep               # s2idle [deep]
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/name      # C 状态名
```

## 在系统中观察

``` bash
ls /sys/firmware/acpi/tables/                   # 原始表 DSDT SSDT*  FACP APIC MCFG ...
ls /sys/bus/acpi/devices/                       # ACPI 设备（HID:实例）
cat /sys/bus/acpi/devices/PNP0C0A:00/status     # 设备状态位
ls /proc/acpi/ 2>/dev/null                      # 旧接口
sudo dmesg | grep -i acpi                        # 启动日志，见 dmesg 文章

# 取出并反汇编表（acpica-tools）
sudo apt install acpica-tools
sudo acpidump > acpi.dump && acpixtract -a acpi.dump && iasl -d dsdt.dat    # 得到 dsdt.dsl 可读源码
```

`dmidecode`（见 [dmidecode](0283_Tools_OS_dmidecode.md)）读的是 **SMBIOS**，与
ACPI 不同：SMBIOS 是硬件资产信息（型号、内存条），ACPI 是配置与电源。

## 常见问题与调试

| 现象                                                                             | 可能原因/处理                                                                                                    |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| dmesg 出现 `ACPI BIOS Error (bug): AE_NOT_FOUND` / `ACPI Error: Aborting method` | 固件 AML 缺陷；升级 BIOS；内核参数 `acpi_osi=` 修正系统自报                                                                  |
| 笔记本合盖后无法唤醒、电池显示异常、风扇全速                                                         | 多为固件 AML 与内核不兼容；升级 BIOS/内核                                                                                 |
| 某设备在 Linux 下不出现                                                                | 固件仅为 Windows 提供（`_OSI("Windows 2020")`）；试 `acpi_osi="!Windows 2015"` 等                                     |
| 中断风暴 `irq 9: nobody cared`                                                     | ACPI GPE（通用事件）风暴；`acpi_mask_gpe=0xNN`                                                                      |
| 想完全关闭 ACPI                                                                     | 启动参数 `acpi=off`（调试用，多数机器会因此无法启动 SMP/PCI 路由）                                                                |
| 覆盖固件错误的表                                                                       | 把修正的 SSDT/DSDT 打包进 initramfs（`/kernel/firmware/acpi/`），内核启动时覆盖，见 [initramfs](0361_Linux_Boot_initramfs.md) |

常用启动参数：`acpi=off`、`acpi=noirq`、`acpi_osi=Linux`、`pci=noacpi`，写入
`GRUB_CMDLINE_LINUX`，见
[GRUB](0360_Linux_Boot_GRUB.md)、[内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## 与驱动开发

  - 驱动一般**不直接调用 ACPI**，用 `device_property_*` 与 `devm_*` 通用 API；需要 ACPI
    专有行为时用 `ACPI_COMPANION(dev)`、`acpi_evaluate_integer(handle,
    "_TMP", ...)`。
  - ACPI 的 `_DSD`（Device Specific Data）可提供设备树风格的属性，使驱动在两种固件下通用。
  - 电源管理回调（`.pm = &my_pm_ops`）由 ACPI 的 D 状态与系统睡眠状态驱动，见
    [电源管理](0448_Driver_Hardware_PowerManagement.md)。

## 常见问题

1.  **ACPI 与 UEFI 的关系**：UEFI 负责启动与运行时服务，ACPI 负责硬件描述与电源；UEFI 把 ACPI
    表地址交给内核。
2.  **x86 上还有设备树吗**：基本没有，ACPI 是标准。
3.  **能否修改 ACPI 表**：可以用 initramfs 覆盖或 `acpi_override`，但优先升级固件。
4.  **ARM 上用 ACPI 还是设备树**：服务器遵循 SBSA/SBBR 用 ACPI；嵌入式用设备树。
5.  **`acpidump` 要 root**：表在 `/sys/firmware/acpi/tables/` 里只有 root 可读。

## 相关文章

  - [设备树](0439_Driver_Model_DeviceTree.md)
  - [platform 驱动](0437_Driver_Model_Platform.md)
  - [电源管理](0448_Driver_Hardware_PowerManagement.md)
  - [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)
