-----

| Title     | Tools OS dmidecode                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:11Z`                               |
| Updated @ | `2026-11-29T16:53:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/283) |

-----

# dmidecode

dmidecode 读取 **DMI/SMBIOS** 表，以人类可读的格式显示主板、BIOS、CPU
插槽、**内存条**、机箱、序列号等**固件层面的硬件信息**。想知道服务器的型号、序列号、内存插了几条、什么频率、哪个插槽空着，用它最直接。**需要
root 权限**。

## SMBIOS 是什么

SMBIOS（System Management
BIOS）是固件在内存中提供的一组描述硬件的数据结构表，每个"条目"（type）描述一类硬件。dmidecode
读取并解析这些表。

``` mermaid
flowchart LR
    F["固件 BIOS/UEFI 填充 SMBIOS 表"] --> M["物理内存中的 DMI 表 /sys/firmware/dmi/tables"]
    M --> D[dmidecode 解析]
    D --> O["可读输出：BIOS 主板 CPU 内存 机箱 序列号"]
```

图中：

  - 数据由厂商固件写入，dmidecode 只是读取和解析，不会去探测硬件。
  - 关键结论：显示的内容**取决于厂商填写得是否准确**；虚拟机、组装机、小厂主板上这些字段可能为空或为占位符（如 `To Be
    Filled By O.E.M.`）。

## 基本用法

``` bash
sudo dmidecode                          # 全部，内容很多
sudo dmidecode -t 17                    # 按类型号显示（17 = 内存设备）
sudo dmidecode -t memory                # 按关键字：bios、system、baseboard、chassis、processor、memory、cache、connector、slot
sudo dmidecode -s system-serial-number  # 只输出某个字符串，便于脚本
sudo dmidecode -t system -t baseboard   # 同时多个类型
sudo dmidecode -q                       # 安静模式，去掉未知项
sudo dmidecode --dump-file dmi.bin      # 导出原始数据以便离线分析
dmidecode --from-dump dmi.bin -t 17     # 读取导出的文件（无需 root）
```

## 常用类型

| 关键字         | 类型号   | 内容                   |
| ----------- | ----- | -------------------- |
| `bios`      | 0     | BIOS 厂商、版本、发布日期      |
| `system`    | 1     | 整机的厂商、型号、序列号、UUID    |
| `baseboard` | 2     | 主板厂商、型号、序列号          |
| `chassis`   | 3     | 机箱类型、序列号             |
| `processor` | 4     | CPU 插槽、型号、最大/当前频率、核数 |
| `memory`    | 16、17 | 内存阵列（最大容量、插槽数）与每个内存条 |
| `cache`     | 7     | 缓存                   |
| `slot`      | 9     | PCIe 等扩展槽及占用情况       |

## 常用查询

``` bash
sudo dmidecode -s system-manufacturer        # 品牌，如 Dell Inc.
sudo dmidecode -s system-product-name        # 机型，如 PowerEdge R750
sudo dmidecode -s system-serial-number       # 序列号（查保修）
sudo dmidecode -s system-uuid                # UUID
sudo dmidecode -s bios-version               # BIOS 版本
sudo dmidecode -s bios-release-date
sudo dmidecode -s baseboard-product-name
sudo dmidecode -s processor-version
```

## 内存信息

``` bash
sudo dmidecode -t memory
```

``` text
Physical Memory Array
        Maximum Capacity: 128 GB
        Number Of Devices: 4

Memory Device
        Size: 16 GB
        Form Factor: DIMM
        Locator: DIMM_A1
        Type: DDR4
        Speed: 3200 MT/s
        Configured Memory Speed: 3200 MT/s
        Manufacturer: Samsung
        Part Number: M378A2K43EB1-CWE
        Serial Number: 12345678

Memory Device
        Size: No Module Installed
        Locator: DIMM_B1
```

| 字段                                   | 含义                                                   |
| ------------------------------------ | ---------------------------------------------------- |
| Maximum Capacity / Number Of Devices | 主板支持的最大内存与插槽总数                                       |
| Size                                 | 该内存条容量；`No Module Installed` 表示空槽                    |
| Locator                              | 插槽位置（对应主板上的丝印，如 DIMM\_A1）                            |
| Type                                 | 类型，DDR4/DDR5 等                                       |
| Speed                                | 内存条标称速率；`Configured Memory Speed` 是**实际运行速率**（可能被降频） |
| Manufacturer / Part Number           | 厂商与型号，用于采购同型号扩容                                      |

快速汇总：

``` bash
sudo dmidecode -t 17 | grep -E 'Size:|Locator:|Speed:|Type:' | grep -v 'No Module'
sudo dmidecode -t 17 | awk '/Size: [0-9]/ {s+=$2} END {print s " GB total"}'
```

文本处理见
[awk](0052_Tools_Text_awk.md)、[grep](0025_Tools_Text_grep.md)。**运行速率低于标称**常见原因：混插不同速率、插满导致降频、BIOS
未开启 XMP/EXPO 配置。

## 与其他工具的关系

| 需求              | 工具                                                           |
| --------------- | ------------------------------------------------------------ |
| 内存**条**的物理信息、插槽 | `dmidecode -t memory`                                        |
| 内存**使用量**       | `free -h`，见 [free 与 available](0316_Tools_OS_free.md)        |
| 系统识别到的内存总量      | `lsmem`，见 [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)        |
| CPU 型号/拓扑       | `lscpu`                                                      |
| PCI/USB 设备      | [lspci lsusb](0282_Tools_OS_lspci.md)                        |
| 汇总              | `sudo lshw -short`、`inxi -F`                                 |
| 磁盘序列号           | `sudo smartctl -i`，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md) |

不需要 root 的简单版本：`/sys/class/dmi/id/`：

``` bash
cat /sys/class/dmi/id/product_name
cat /sys/class/dmi/id/board_vendor
cat /sys/class/dmi/id/bios_version
# 序列号、UUID 需要 root
```

## 虚拟机与云主机

在虚拟机中 dmidecode 显示的是虚拟硬件的描述，常用来识别运行环境：

``` bash
sudo dmidecode -s system-product-name        # 例如 KVM、VMware Virtual Platform、Google Compute Engine
systemd-detect-virt                          # 更直接地检测虚拟化类型
```

见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)。

## 常见问题

1.  **`/dev/mem: Permission denied`**：需要 sudo；部分内核启用了
    `CONFIG_STRICT_DEVMEM`，dmidecode 会改用
    `/sys/firmware/dmi/tables`，通常仍可读。
2.  **信息显示 `Not Specified`/`To Be Filled By O.E.M.`**：厂商没填写，无法获取。
3.  **内存条型号读不全**：部分固件不提供，用 `decode-dimms`（需 SPD 驱动）直接读取内存条的 SPD 芯片。
4.  **修改 DMI 信息**：dmidecode 是只读的，修改需要厂商工具或刷 BIOS，不建议随意操作。
5.  **序列号用于资产管理**：脚本中批量采集再汇总，注意信息保密。

## 相关文章

  - [硬件信息](0068_Tools_OS_HardwareInfo.md)
  - [OS 工具总览](0122_Tools_OS.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [sensors 温度](0284_Tools_OS_sensors.md)
