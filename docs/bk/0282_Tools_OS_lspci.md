-----

| Title     | Tools OS lspci                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:06Z`                               |
| Updated @ | `2026-11-29T16:53:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/282) |

-----

# lspci lsusb

`lspci` 列出 PCI/PCIe 总线上的设备（显卡、网卡、NVMe 硬盘、声卡、芯片组等），`lsusb` 列出 USB
总线上的设备（键鼠、U
盘、摄像头、蓝牙适配器等）。排查"设备识别了吗？用了哪个驱动？速度对不对？"这些问题时必用。两者属于
pciutils / usbutils 软件包。

## lspci

``` bash
sudo apt install pciutils usbutils        # 通常已预装
lspci                                     # 简洁列表
lspci -nn                                 # 同时显示厂商/设备 ID（[8086:1234]）
lspci -k                                  # 显示每个设备使用的内核驱动与可用模块
lspci -v / -vv / -vvv                     # 详细程度（-vv 含链路速度，通常需要 sudo）
lspci -s 00:02.0                          # 指定设备（总线:设备.功能）
lspci -t                                  # 树形显示拓扑
lspci -d 8086:                            # 按厂商 ID 过滤（8086 = Intel）
sudo lspci -vv -s 01:00.0 | grep -E 'LnkCap|LnkSta'    # PCIe 链路速度
```

输出示例：

``` text
00:02.0 VGA compatible controller [0300]: Intel Corporation Alder Lake-S GT1 [8086:4690] (rev 0c)
        Kernel driver in use: i915
        Kernel modules: i915, xe
01:00.0 Ethernet controller [0200]: Realtek RTL8111 [10ec:8168]
        Kernel driver in use: r8169
```

| 部分                                  | 含义                                          |
| ----------------------------------- | ------------------------------------------- |
| `00:02.0`                           | 总线地址 `总线:设备.功能`（bus:device.function，简称 BDF） |
| `VGA compatible controller`         | 设备类别（后面的 `[0300]` 是类代码）                     |
| `Intel Corporation ... [8086:4690]` | 厂商名与型号，`[厂商ID:设备ID]`                        |
| `Kernel driver in use`              | **当前正在使用的驱动**；没有这一行说明没有驱动绑定                 |
| `Kernel modules`                    | 能够驱动该设备的内核模块                                |

### 常见用途

``` mermaid
flowchart TD
    A[设备不工作] --> B["lspci -nn 设备是否被识别"]
    B -->|"没有出现"| C["硬件未插好 BIOS 禁用 供电问题"]
    B -->|"出现"| D["lspci -k 是否有 Kernel driver in use"]
    D -->|"没有"| E["缺驱动或固件 安装 linux-firmware 驱动包 DKMS"]
    D -->|"有"| F["dmesg 查驱动报错 lspci -vv 看链路状态"]
```

图中：

  - 先确认**硬件是否被看到**，再确认**驱动是否绑定**，最后看**驱动是否报错**。
  - 设备出现在 `lspci` 但没有驱动，通常安装对应驱动或固件即可，见 [NVIDIA
    驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)。
  - 设备都不出现，问题在硬件或 BIOS，不是软件。内核报错查 [dmesg](0277_Tools_OS_dmesg.md)。

### PCIe 链路速度

``` bash
sudo lspci -vv -s 01:00.0 | grep -E 'LnkCap:|LnkSta:'
# LnkCap: Port #0, Speed 16GT/s, Width x16     ← 设备能力
# LnkSta: Speed 8GT/s (downgraded), Width x8 (downgraded)   ← 当前实际
```

  - `LnkCap` 是设备与插槽支持的最大速率/宽度，`LnkSta` 是当前协商出的状态。
  - 出现 `downgraded` 说明链路降速或降宽，常见于插槽/线缆问题、BIOS
    设置、省电模式（空闲时降速是正常的），会明显影响显卡、NVMe
    的带宽。

## lsusb

``` bash
lsusb                           # 列出 USB 设备
lsusb -t                        # 树形显示拓扑，含驱动与速度
lsusb -v -d 046d:c52b           # 某设备的详细描述（厂商ID:产品ID）
lsusb -s 001:003                # 指定总线:设备号
```

输出示例：

``` text
Bus 001 Device 003: ID 046d:c52b Logitech, Inc. Unifying Receiver
Bus 002 Device 002: ID 0781:5581 SanDisk Corp. Ultra
```

`lsusb -t`：

``` text
/:  Bus 002.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/4p, 10000M
    |__ Port 2: Dev 2, If 0, Class=Mass Storage, Driver=usb-storage, 5000M
/:  Bus 001.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/16p, 480M
    |__ Port 3: Dev 3, If 0, Class=Human Interface Device, Driver=usbhid, 12M
```

| 字段               | 含义                                                                    |
| ---------------- | --------------------------------------------------------------------- |
| `Bus` / `Device` | 总线号 / 设备号（插拔会变化）                                                      |
| `ID 046d:c52b`   | `厂商ID:产品ID`，稳定标识，用于 udev 规则，见 [udev 规则](0438_Driver_Model_udev.md)    |
| `Class`          | 设备类别（Mass Storage、HID、Video、Hub 等）                                    |
| `Driver`         | 当前驱动                                                                  |
| 速度               | `12M`（USB 1.1）、`480M`（USB 2.0）、`5000M`（USB 3.0）、`10000M`（USB 3.1/3.2） |

**U 盘速度只有 480M**：说明被插在 USB 2.0 口或线缆不支持 USB 3；`lsusb -t` 一目了然。

## 查看设备详细信息

``` bash
lsusb -v -d 0781:5581 2>/dev/null | grep -E 'iProduct|bcdUSB|MaxPower'
udevadm info -a -n /dev/sdb | head -30        # udev 视角下的设备属性
dmesg -T | tail -20                           # 插拔时内核的识别记录，见 dmesg 文章
ls /dev/disk/by-id/                           # 稳定的设备名
```

## 更新 ID 数据库

设备名称来自 `pci.ids` 和 `usb.ids` 数据库，较新的设备可能显示为 `Unknown device`：

``` bash
sudo update-pciids                            # 更新 PCI ID 数据库（需联网）
```

## 其他相关工具

| 命令                  | 用途                                                                    |
| ------------------- | --------------------------------------------------------------------- |
| `lshw -short`       | 汇总全部硬件（需 root）                                                        |
| `lsscsi`            | SCSI/SATA 设备                                                          |
| `lsblk`             | 块设备，见 [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)                     |
| `lsmod` / `modinfo` | 已加载内核模块 / 模块信息，见 [insmod rmmod modprobe](0425_Driver_Module_Tools.md) |
| `dmidecode`         | BIOS/主板/内存条信息，见 [dmidecode](0283_Tools_OS_dmidecode.md)               |
| `inxi -F`           | 友好的汇总（需安装）                                                            |

## 常见问题

1.  **`lspci: command not found`**：安装 `pciutils`。
2.  **`lspci -vv` 信息不全**：需要 `sudo`，普通用户读不到配置空间的扩展部分。
3.  **设备显示 `Unknown device`**：更新 ID 数据库，或设备很新。
4.  **USB 设备反复断开重连**：供电不足、线缆差、USB 节能（autosuspend）；dmesg 会显示
    `disconnect`/`reset`。
5.  **虚拟机里看到的是虚拟设备**：显卡是 `VGA compatible controller: Red Hat
    Virtio`，不是物理设备；直通（passthrough）后才是真实设备，见 [KVM 与
    QEMU](0298_Linux_Virtualization_KVM.md)。
6.  **同时有集显和独显**：`lspci | grep -E 'VGA|3D'` 可看到两张，当前使用哪张见驱动与
    `prime-select`。

## 相关文章

  - [硬件信息](0068_Tools_OS_HardwareInfo.md)
  - [OS 工具总览](0122_Tools_OS.md)
  - [PCIe](0446_Driver_Hardware_PCIe.md)、[USB
    驱动](0447_Driver_Hardware_USB.md)
  - [dmesg](0277_Tools_OS_dmesg.md)
