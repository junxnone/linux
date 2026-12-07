-----

| Title     | Linux Driver libata                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:58Z`                               |
| Updated @ | `2026-12-07T03:48:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/887) |

-----

# libata 与 SATA

**libata** 是 Linux 的 **ATA/SATA/PATA 设备库**：把 **ATA 命令集**（IDENTIFY、READ
DMA、FLUSH CACHE、SMART、TRIM）与**主机控制器**（AHCI、Intel PIIX、各 SoC SATA）接入
**SCSI 层**，所以 SATA 盘显示为 `/dev/sdX`。关系见 [SCSI
子系统](0885_Linux_Driver_SCSI.md)。

## 结构

``` mermaid
flowchart TD
    A["块层 blk-mq"] --> B["SCSI 层 sd 驱动 命令 CDB"]
    B --> C["libata SCSI 翻译 SCSI to ATA 命令 ata_scsi_queuecmd 状态机 EH 错误处理"]
    C --> D["ata_port ata_link ata_device 对象 PMP 端口倍增器"]
    C --> E["控制器驱动 ahci libahci ahci_platform sata_nv sata_mv pata_*"]
    E --> F["SATA 链路 NCQ 32 命令深度 到 SATA 磁盘 SSD"]
```

图中：libata 把 `sd` 发来的 SCSI 命令**翻译成 ATA 命令**；**AHCI**
是通用主机控制器规范（PCI、memory-mapped，支持
NCQ、热插拔、端口倍增器），大多数 SATA 控制器使用 `ahci` 驱动。

## 查看

``` bash
dmesg | grep -iE 'ata[0-9]+|ahci|SATA link|NCQ'
# ata1: SATA link up 6.0 Gbps (SStatus 133 SControl 300)
# ata1.00: ATA-11: Samsung SSD 860 EVO 500GB, RVT04B6Q, max UDMA/133
# ata1.00: 976773168 sectors, multi 1: LBA48 NCQ (depth 32), AA
ls /sys/class/ata_port/ /sys/class/ata_link/ /sys/class/ata_device/ ; ls -l /sys/class/ata_port/ata1/device
cat /sys/class/ata_link/link1/sata_spd /sys/class/ata_port/ata1/*
sudo hdparm -I /dev/sda | head -60 ; sudo hdparm -tT /dev/sda ; sudo smartctl -a /dev/sda        # 见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md)
cat /sys/block/sda/device/queue_depth ; cat /sys/class/scsi_host/host0/{link_power_management_policy,ahci_port_cmd,proc_name}
```

## 关键特性

| 特性                              | 说明                                                                                                                                                                     |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NCQ（Native Command Queuing）** | 最多 32 条命令并发，磁盘重排以减少寻道（SSD 提高并行）                                                                                                                                        |
| **DMA/UDMA/FPDMA**              | `READ FPDMA QUEUED`（NCQ 命令）                                                                                                                                            |
| **LBA48**                       | 48 位 LBA，\> 128 PiB                                                                                                                                                    |
| **TRIM/DISCARD**                | SCSI `UNMAP` ↔ ATA `DATA SET MANAGEMENT`；`fstrim`，见 [分区对齐与 4K 扇区](0573_FileSystem_Alignment.md)                                                                        |
| **热插拔**                         | AHCI 热插拔（`hotplug` 位）；`echo 1 > /sys/block/sdb/device/delete`，见 [SCSI 子系统](0885_Linux_Driver_SCSI.md)                                                                  |
| **端口倍增器（PMP）/ eSATA**           | 一个端口多盘                                                                                                                                                                 |
| **链路电源管理 LPM**                  | `link_power_management_policy`：`max_performance`/`medium_power`/`min_power`/`med_power_with_dipm`；省电但可能增加延迟（DIPM/HIPM），笔记本省电常用，见 [powertop](0841_Tools_OS_powertop.md) |
| **Staggered spin-up**           | 多盘错峰启动，降低浪涌                                                                                                                                                            |
| **SMART**                       | `SMART RETURN STATUS`，用户态 `smartctl` 经 `SG_IO` 透传 ATA 命令                                                                                                               |
| **ATA Security / Secure Erase** | `hdparm --security-erase`、冻结状态（frozen）问题                                                                                                                               |
| **Write cache / FUA**           | `hdparm -W`、flush 命令保证持久，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)                                                                                                    |

## 错误处理（libata EH）

libata 有自己的**错误处理线程**（`ata_eh`）：命令超时/错误 → **重试** → **降速**（SATA
6G→3G→1.5G，`SATA link up 3.0 Gbps` 说明发生了降速）→ **硬复位/软复位** → **断开设备**。

``` bash
dmesg | grep -E 'ata[0-9]\.[0-9]+: (exception|failed command|cmd|status|error|hard resetting|COMRESET|link is slow|limiting speed)'
# 典型：
# ata3.00: exception Emask 0x0 SAct 0x1000 SErr 0x0 action 0x6 frozen
# ata3.00: failed command: READ FPDMA QUEUED
# ata3: hard resetting link ; ata3: SATA link up 3.0 Gbps (SStatus 123 SControl 320)    ← 降到 3G
# ata3.00: configured for UDMA/133 ; end_request: I/O error, dev sdc, sector 12345678
```

| 现象                                                         | 原因                                                                                                        |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 频繁 `hard resetting link` / `COMRESET`                      | **SATA 线缆/接口接触不良**、电源供电、磁盘故障；换线、换口、换电源                                                                    |
| 降速到 1.5/3 Gbps                                             | 链路错误累积（线缆/信号），libata 自动降速                                                                                 |
| `failed command: READ FPDMA QUEUED` + `UncorrectableError` | 磁盘坏道，查 `smartctl -A`（`Reallocated_Sector_Ct`、`Current_Pending_Sector`、`UDMA_CRC_Error_Count`——CRC 错误多为线缆） |
| 休眠唤醒后磁盘丢失                                                  | LPM/控制器 resume 问题：`ahci.mobile_lpm_policy=1`、`libata.force=noncq`                                         |
| 某盘有 NCQ bug                                                | `libata.force=3.00:noncq`                                                                                 |
| 启动慢                                                        | 探测有问题磁盘，`libata.force=3:disable` 屏蔽该端口                                                                    |
| 超时处理长（30–60s 卡死）                                           | SCSI EH，缩短 `timeout`，见 [SCSI 子系统](0885_Linux_Driver_SCSI.md)                                              |

内核参数
`libata.force=`（调试/规避）：`noncq`、`1.5Gbps/3.0Gbps`、`nolpm`、`disable`、`nodma`、`pio0`；`libata.noacpi=1`、`libata.dma=...`。

## 驱动实现（简）

控制器驱动提供 `struct
ata_port_operations`（`qc_prep`、`qc_issue`、`freeze`、`thaw`、`hardreset`、`softreset`、`error_handler`、`sff_*`），注册
`ata_host_alloc` / `ata_host_register`；**AHCI** 是通用实现（`libahci.c`），厂商只需
probe 与少量 quirk（`ahci_platform`、`ahci_brcm`、`ahci_imx`）。设备树 SoC 版本：

``` dts
sata@2200000 { compatible = "generic-ahci"; reg = <...>; interrupts = <...>; clocks = <&clk_sata>; resets = <&rst_sata>; phys = <&sata_phy>; ports-implemented = <0x1>; };
```

PHY/时钟/复位见 [clk 子系统](0818_Linux_Driver_Clk.md)、[reset
控制器](0820_Linux_Driver_Reset.md)。

## 选型与现状

SATA 带宽上限 **6 Gbps（约 550 MB/s）**、队列 32；高性能场景用 [NVMe
驱动](0886_Linux_Driver_NVMeDrv.md)。SATA 仍广泛用于大容量机械盘与阵列（RAID 见 [RAID 与
dm 驱动](0889_Linux_Driver_DMRAID.md)、[RAID 与
mdadm](0262_FileSystem_RAID.md)）。

## Reference

  - [libata 文档](https://docs.kernel.org/driver-api/libata.html)
  - [Serial ATA 规范](https://sata-io.org/)
