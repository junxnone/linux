-----

| Title     | Tools OS lshw                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:29:23Z`                               |
| Updated @ | `2026-12-06T04:29:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/838) |

-----

# lshw

`lshw`（hardware lister）汇总**整机硬件配置**：CPU、内存条、主板、固件、PCI/USB
设备、存储、网卡、显卡及驱动绑定。数据来自
DMI（SMBIOS）、`/proc`、`/sys`、PCI/USB 枚举，信息比 `lscpu`/`lspci`
更全面，适合**资产盘点、故障报修、环境记录**。其他硬件工具见
[硬件信息](0068_Tools_OS_HardwareInfo.md)。

``` bash
sudo apt install lshw lshw-gtk
sudo lshw                                   # 完整树（需 root 才有完整信息，如内存条序列号）
sudo lshw -short                            # 一行一个设备：路径、类别、描述
sudo lshw -class network -class disk -class memory
sudo lshw -class processor
sudo lshw -businfo                          # 总线地址：pci@0000:03:00.0  scsi@2:0.0.0
sudo lshw -json > hw.json ; sudo lshw -xml > hw.xml ; sudo lshw -html > hw.html
sudo lshw -sanitize                         # 去掉序列号/IP/MAC 等敏感信息再分享
sudo lshw -disable dmi -class display       # 禁用某些数据源（调试）
```

| 常用类别（`-class`）                  | 说明                                   |
| ------------------------------- | ------------------------------------ |
| `system`、`bus`（主板）              | 厂商、型号、固件                             |
| `memory`                        | 总内存、**每根内存条**（容量、速度、插槽 `DIMM A1`、厂商） |
| `processor`                     | 型号、核数、频率、缓存                          |
| `disk`、`storage`、`volume`       | 磁盘/NVMe/分区、控制器                       |
| `network`                       | 网卡、驱动、固件、速率、`logical name`（`eth0`）   |
| `display`                       | GPU、驱动                               |
| `bridge`、`multimedia`、`generic` | 桥、声卡、其他                              |

## 解读要点

``` text
*-network
     description: Ethernet interface
     product: I210 Gigabit Network Connection
     vendor: Intel Corporation
     bus info: pci@0000:03:00.0
     logical name: enp3s0
     configuration: autonegotiation=on driver=igb driverversion=6.5.0 duplex=full firmware=3.25 link=yes speed=1Gbit/s
```

`configuration:` 一行含**驱动、固件、速率**，排查"驱动是否加载"最直接；`UNCLAIMED`
表示设备**没有驱动绑定**（缺驱动/固件，见
[固件加载](0449_Driver_Hardware_Firmware.md)）。

## 数据来源与相关工具

``` mermaid
flowchart LR
    A["DMI SMBIOS dmidecode"] --> L["lshw 汇总 并关联"]
    B["/sys PCI USB SCSI 枚举 驱动绑定"] --> L
    C["/proc cpuinfo meminfo"] --> L
    D["设备树 ARM 平台"] --> L
    L --> E["树状 报告 JSON XML HTML"]
```

图中：lshw 把多个来源**按拓扑合并**成一棵树，因此既有物理信息（内存条槽位），也有软件信息（驱动、逻辑名）。

| 需求       | 工具                                                                                              |
| -------- | ----------------------------------------------------------------------------------------------- |
| 仅 CPU    | `lscpu`、`/proc/cpuinfo`                                                                         |
| PCI 设备   | `lspci -nnk`（含驱动 `Kernel driver in use`）                                                        |
| USB      | `lsusb -t`                                                                                      |
| 内存条、BIOS | `sudo dmidecode -t memory`，见 [dmidecode](https://junxnone.github.io/xwiki/#/0400_Hardware_Info) |
| 块设备      | `lsblk -f`，见 [lscpu lsmem lsblk](https://junxnone.github.io/xwiki/#/0401_Hardware_Info_Lscpu)   |
| 综合报告（脚本） | `inxi -Fxz`、`hwinfo --short`                                                                    |
| 虚拟机内     | 看到虚拟设备；`systemd-detect-virt`                                                                    |

## 使用建议

  - 报修/提单时附上 `sudo lshw -short -sanitize` 与 `-class` 的详细输出。
  - 批量盘点：`lshw -json` 配合 `jq` 汇总（见 [jq](0232_Tools_Text_jq.md)）：

<!-- end list -->

``` bash
sudo lshw -json -class memory | jq -r '.. | objects | select(.id? | test("bank")) | "\(.slot) \(.size/1073741824)GB \(.vendor) \(.clock/1000000)MHz"'
```

  - 检查内存是否插满通道（性能），结合 [MLC 内存延迟](0672_Linux_Perf_MLC.md)。
  - 普通用户运行会提示 "WARNING: you should run this program as super-user"，信息缺失。

## Reference

  - [lshw](https://www.ezix.org/project/wiki/HardwareLiSter)
