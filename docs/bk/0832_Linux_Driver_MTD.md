-----

| Title     | Linux Driver MTD                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:37Z`                               |
| Updated @ | `2026-12-07T03:46:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/832) |

-----

# MTD 与 Flash

**MTD（Memory Technology Device）** 是 Linux 面向**裸
Flash**（NOR、NAND、SPI-NOR、SPI-NAND）的子系统。与块设备不同，Flash 有**擦除块（erase
block）**、**写前必须擦除**、**位翻转与坏块**、\*\*寿命有限（擦写次数）\*\*的特性，需要专门的抽象与文件系统。

## 特性对比

| 项目    | NOR                  | NAND             |
| ----- | -------------------- | ---------------- |
| 读     | 随机访问快，可**直接执行（XIP）** | 页（2–16KB）读取      |
| 写/擦   | 慢，块 64–256KB         | 页写、块擦（128KB–4MB） |
| 容量/成本 | 小（MB–GB），贵           | 大（GB–TB），便宜      |
| 可靠性   | 高，少坏块                | **需要 ECC 与坏块管理** |
| 用途    | 启动代码、固件              | 数据存储、rootfs      |

## 分区与设备节点

``` bash
cat /proc/mtd                                        # mtd0: 00400000 00020000 "u-boot" ...
ls -l /dev/mtd* /dev/mtdblock*                       # mtdN 字符设备（原始访问）；mtdblockN 块设备（只读/缓存，不推荐写）
mtd_debug info /dev/mtd0 ; sudo mtdinfo -a
flash_erase /dev/mtd3 0 0 ; flashcp -v rootfs.img /dev/mtd3     # mtd-utils：擦除/烧写
nanddump -f dump.bin /dev/mtd3 ; nandwrite -p /dev/mtd3 data.bin
flash_erase --jffs2 /dev/mtd4 0 0
```

分区在设备树中描述：

``` dts
&qspi { flash@0 { compatible = "jedec,spi-nor"; reg = <0>; spi-max-frequency = <50000000>;
  partitions { compatible = "fixed-partitions"; #address-cells = <1>; #size-cells = <1>;
    partition@0 { label = "u-boot"; reg = <0x0 0x100000>; read-only; };
    partition@100000 { label = "kernel"; reg = <0x100000 0x500000>; };
    partition@600000 { label = "rootfs"; reg = <0x600000 0>; }; }; }; };
```

## 软件栈

``` mermaid
flowchart TD
    A["Flash 专用文件系统 UBIFS JFFS2 YAFFS2 SquashFS 只读"] --> B["UBI 卷管理 磨损均衡 坏块管理 逻辑卷"]
    B --> C["MTD 子系统 抽象 擦除 读写 oob ECC"]
    C --> D["驱动 spi-nor nand 控制器 驱动 nor 并行"]
    D --> E["Flash 芯片"]
    F["FTL 闪存转换层 eMMC SD SSD 内置 对外呈现块设备"] -.不走 MTD.-> E2["eMMC SD 卡 见 SD 与 MMC"]
```

图中：**裸 Flash** 走 MTD → UBI → UBIFS 路线，由软件做磨损均衡与坏块管理；而 **eMMC/SD/SSD 内置了
FTL 控制器**，对外就是块设备，用普通文件系统，见 [SD 与 MMC](0833_Linux_Driver_SDMMC.md)。

## UBI / UBIFS

``` bash
sudo modprobe ubi ; sudo ubiattach -m 4 -d 0 /dev/ubi_ctrl         # 附加 mtd4
ubinfo -a ; ls /dev/ubi0*
sudo ubimkvol /dev/ubi0 -N rootfs -s 100MiB                         # 创建卷
sudo mount -t ubifs ubi0:rootfs /mnt
# 制作镜像（离线）：mkfs.ubifs -r rootdir -m 2048 -e 126976 -c 800 -o rootfs.ubifs ; ubinize -o ubi.img -m 2048 -p 128KiB ubinize.cfg
```

| 层                  | 功能                                                                 |
| ------------------ | ------------------------------------------------------------------ |
| **UBI**            | 磨损均衡（wear leveling）、坏块管理、逻辑卷、位翻转迁移                                 |
| **UBIFS**          | 日志式文件系统，压缩，崩溃安全，比 JFFS2 扩展性好                                       |
| JFFS2              | 老，小容量 NOR 可用，挂载慢                                                   |
| SquashFS + overlay | 只读根 + 可写层，见 [squashfs 与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md) |

## ECC 与坏块

NAND 需要硬件/软件 **ECC**（BCH、Hamming）纠正位翻转；每页有 **OOB（spare）区** 存 ECC
与坏块标记（出厂坏块标记在第一页）。`nandwrite`/`nanddump` 对 OOB 处理有
`-o/-n/--oob` 选项；**不要对 NAND 用 `dd` 直写**（会破坏坏块与 ECC）。

``` bash
sudo nandtest /dev/mtd3 ; sudo mtd_debug erase /dev/mtd3 0 0x20000 ; cat /sys/class/mtd/mtd3/{erasesize,writesize,oobsize,numeraseregions,flags,ecc_strength,bitflip_threshold}
dmesg | grep -iE 'nand|mtd|ubi|bad block'
```

## SPI-NOR 驱动要点

`drivers/mtd/spi-nor/`：通过 SFDP（Serial Flash Discoverable
Parameters）自动识别参数；支持 **QSPI/DSPI** 高速读；**XIP**（启动时直接从 NOR
执行）；写保护（`BP` 位）；4 字节地址（\>16MB）。控制器驱动用 `spi-mem` 框架。接口见
[I2C](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)（SPI
部分）。

## 注意

  - **擦写寿命**（NOR 约 10 万次，NAND SLC 10 万、MLC
    3000–10000）：日志/频繁写应放内存或带均衡的方案，避免烧坏。
  - **断电安全**：UBIFS/JFFS2 保证一致；原始 `mtd` 写入要自己保证。
  - OTA 升级使用 A/B 分区，见 [OTA 升级 RAUC 与
    SWUpdate](0874_Linux_Embedded_OTA.md)。
  - 启动参数：`mtdparts=`（旧）、`ubi.mtd=`、`root=ubi0:rootfs rootfstype=ubifs`。
  - U-Boot 也能读写 NAND/SPI-NOR，见 [U-Boot](0472_Linux_Embedded_UBoot.md)。

## Reference

  - [MTD 文档](http://www.linux-mtd.infradead.org/)
  - [内核文档 mtd](https://docs.kernel.org/driver-api/mtd/index.html)
