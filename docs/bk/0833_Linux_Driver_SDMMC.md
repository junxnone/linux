-----

| Title     | Linux Driver SDMMC                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:44Z`                               |
| Updated @ | `2026-12-07T03:47:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/833) |

-----

# SD 与 MMC

**MMC 子系统**支持 **SD 卡、SDIO、eMMC**（嵌入式 MMC）。与裸 Flash（[MTD 与
Flash](0832_Linux_Driver_MTD.md)）不同，这些设备**内置 Flash
转换层（FTL）控制器**，对外呈现**块设备**（`/dev/mmcblk0`），可用普通文件系统。

## 栈结构

``` mermaid
flowchart TD
    A["文件系统 ext4 f2fs"] --> B["块层 mmc_block /dev/mmcblk0 分区 boot RPMB"]
    B --> C["MMC core 协议 初始化 CMD 总线宽度 速率模式 tuning"]
    C --> D["host 控制器驱动 sdhci-pci sdhci-esdhc dw_mmc"]
    D --> E["卡 SD eMMC SDIO Wi-Fi"]
```

图中：块层之下是 **MMC core**（实现 SD/MMC/SDIO 协议与初始化），再往下是**主机控制器驱动**（SDHCI
标准或厂商）。

## 查看

``` bash
ls /dev/mmcblk* ; lsblk /dev/mmcblk0 ; cat /sys/class/mmc_host/mmc0/mmc0:*/{type,name,manfid,oemid,serial,date,cid,csd,ocr,rca}
cat /sys/kernel/debug/mmc0/ios                      # 时钟、总线宽度、时序模式（需 debugfs）
sudo mmc extcsd read /dev/mmcblk0 | head -30 ; sudo mmc extcsd read /dev/mmcblk0 | grep -iE 'life|eol|ext_csd rev'   # mmc-utils：寿命估算
sudo mmc bootpart enable 1 1 /dev/mmcblk0 ; ls /dev/mmcblk0boot0 /dev/mmcblk0boot1 /dev/mmcblk0rpmb
dmesg | grep -iE 'mmc|sdhci|sd card'
```

## 设备类型与模式

| 类型               | 说明                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------- |
| **SD/SDHC/SDXC** | 可移动存储卡；速度等级 UHS-I（SDR50/SDR104/DDR50），UHS-II/III、SD Express（PCIe/NVMe）                   |
| **eMMC**         | 焊接在板上的存储，分区：**user、boot0/boot1、RPMB（重放保护存储）**；模式 HS200、**HS400**（高速，需 tuning）            |
| **SDIO**         | 通过 SD 接口的外设：Wi-Fi/蓝牙（如 Broadcom、Marvell 模块）                                              |
| 电压               | 3.3V / 1.8V（UHS 需要信号电压切换，通过 regulator），见 [regulator 子系统](0819_Linux_Driver_Regulator.md) |

``` bash
cat /sys/kernel/debug/mmc0/ios                      # timing spec: mmc HS400 enhanced strobe, bus width 8 bits, clock 200000000 Hz
```

## 设备树（主机控制器）

``` dts
&usdhc2 {
    pinctrl-names = "default", "state_100mhz", "state_200mhz";
    pinctrl-0 = <&pinctrl_usdhc2>; pinctrl-1 = <&pinctrl_usdhc2_100mhz>; pinctrl-2 = <&pinctrl_usdhc2_200mhz>;
    cd-gpios = <&gpio2 12 GPIO_ACTIVE_LOW>;              /* 卡检测 */
    vmmc-supply = <&reg_sd_vmmc>; vqmmc-supply = <&reg_sd_vqmmc>;    /* 卡电源与 IO 电压 */
    bus-width = <4>; max-frequency = <208000000>; sd-uhs-sdr104; status = "okay";
};
&usdhc3 {                                                /* eMMC */
    bus-width = <8>; non-removable; mmc-hs400-1_8v; mmc-hs400-enhanced-strobe; no-sd; no-sdio; status = "okay";
};
```

时钟、复位、引脚见 [clk 子系统](0818_Linux_Driver_Clk.md)、[reset
控制器](0820_Linux_Driver_Reset.md)、[pinctrl
子系统](0817_Linux_Driver_Pinctrl.md)。

## 性能与可靠性

| 点           | 说明                                                                                                 |
| ----------- | -------------------------------------------------------------------------------------------------- |
| 速度等级        | 看 `Class`/`UHS`/`A1/A2`（应用性能，随机 IOPS）：随机小 IO 对系统盘更重要                                               |
| **eMMC 寿命** | `mmc extcsd read` 的 `Life Time Estimation A/B`（10% 递增）与 `Pre EOL info`；监控它                         |
| 写放大         | 小写 + 无 TRIM，开 `fstrim`（`discard` 支持情况因卡而异），见 [分区对齐与 4K 扇区](0573_FileSystem_Alignment.md)           |
| 文件系统        | **f2fs/ext4**；SD 卡频繁断电用 ext4 + `commit`、`data=ordered`                                             |
| 假卡/低质量      | 容量虚标，用 `f3` 检测（`f3write`/`f3read`）                                                                 |
| 断电保护        | SD 卡无断电保护，意外断电易损坏 FTL/文件系统，用只读根 + overlay，见 [squashfs 与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md) |
| 高速模式 tuning | HS200/SDR104 需 **采样点调谐**，信号完整性差时会 `CRC error`，降低频率验证                                               |

## 常见错误

| 日志                                             | 含义/处理                                                                                                      |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `mmc0: error -110 whilst initialising SD card` | 超时：卡未插好、供电、时钟、引脚复用                                                                                         |
| `mmc0: tuning execution failed`                | 高速模式调谐失败：降速（去掉 `sd-uhs-sdr104`）、检查线长/IO 电压                                                                 |
| `mmcblk0: error -84 transferring data`         | CRC 错误：信号/卡质量                                                                                              |
| `mmc0: Card stuck in programming state`        | 写入卡死：卡劣化                                                                                                   |
| 卡拔插不识别                                         | `cd-gpios` 极性、`broken-cd`、`cap-sd-highspeed`                                                               |
| 引导                                             | `boot0/boot1` 分区存放引导程序（eMMC boot），U-Boot 用 `mmc dev/mmc partconf`，见 [U-Boot](0472_Linux_Embedded_UBoot.md) |

## Reference

  - [内核文档 MMC](https://docs.kernel.org/driver-api/mmc/index.html)
  - [mmc-utils](https://git.kernel.org/pub/scm/utils/mmc/mmc-utils.git)
