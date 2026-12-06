-----

| Title     | Linux Driver UFSeMMC                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:45:05Z`                               |
| Updated @ | `2026-12-06T04:45:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/888) |

-----

# UFS 与 eMMC

**eMMC** 与 **UFS（Universal Flash Storage）** 是嵌入式**Flash
存储芯片**（手机、平板、车载、IoT、笔记本），均**内置 FTL
控制器**，对外是块设备。**eMMC** 是并行 MMC 接口（最高
HS400，400MB/s，半双工）；**UFS** 是串行高速接口（**MIPI M-PHY +
UniPro**，**全双工**，UFS 3.1 约 2 GB/s，UFS 4.0 约 4 GB/s，使用 **SCSI 命令集**）。

## 对比

| 项目   | eMMC                    | UFS                                                                      |
| ---- | ----------------------- | ------------------------------------------------------------------------ |
| 接口   | 并行 8 位（CLK/CMD/DAT0-7）  | **串行差分（M-PHY lane 1–2）**                                                 |
| 双工   | 半双工                     | **全双工**（读写同时）                                                            |
| 带宽   | HS400 ≈ 400MB/s         | 3.1 ≈ 2.9GB/s（2 lane），4.0 ≈ 5.8GB/s                                      |
| 命令队列 | CMDQ（32 深度，较晚）          | **多命令队列（MCQ，UFS 4.0）**，原生队列 32+                                          |
| 命令集  | MMC                     | **SCSI（SBC）**                                                            |
| 内核栈  | `mmc` 子系统（块驱动 `mmcblk`） | **UFS 驱动 + SCSI 中层**（`/dev/sdX`），见 [SCSI 子系统](0885_Linux_Driver_SCSI.md) |
| 功耗   | 较低                      | 有高速省电状态（Hibern8）                                                         |
| 用途   | 中低端、嵌入式                 | 旗舰手机、车载、高性能嵌入式                                                           |

eMMC 细节见 [SD 与 MMC](0833_Linux_Driver_SDMMC.md)；NVMe 对比见 [NVMe
驱动](0886_Linux_Driver_NVMeDrv.md)。

## UFS 栈

``` mermaid
flowchart TD
    A["文件系统 F2FS ext4"] --> B["块层 blk-mq sd 磁盘驱动 SCSI 命令"]
    B --> C["SCSI 中层"]
    C --> D["UFS HCI 主机控制器驱动 ufshcd UTRD 命令描述符 队列 UIC 命令"]
    D --> E["UniPro 链路层 与 MIPI M-PHY 物理层 驱动 PHY"]
    E --> F["UFS 设备 多个 LUN Boot A B RPMB Well-known LU"]
```

图中：UFS 主机控制器驱动 `ufshcd` 把 SCSI 命令封装成 **UTRD（UTP Transfer Request
Descriptor）** 提交；**UniPro/M-PHY** 链路负责高速串行传输，并需要 **PHY 驱动**与**链路训练（gear
切换：HS-G1…G4、Series A/B）**。

## 查看

``` bash
ls /sys/bus/platform/drivers/ufshcd* /sys/class/ufs* 2>/dev/null ; lsscsi
cat /sys/devices/platform/*ufs*/{rev,gear,lanes,speed_mode...} 2>/dev/null
ls /sys/devices/platform/*ufs*/*/ ; cat /sys/devices/platform/*ufs*/*/{power_info/*,health_descriptor/*} 2>/dev/null
cat /sys/devices/platform/*ufs*/health_descriptor/life_time_estimation_a 2>/dev/null     # 寿命估算
cat /sys/devices/platform/*ufs*/{device_descriptor/manufacturer_name,flags/*,attributes/*} 2>/dev/null
dmesg | grep -iE 'ufs|ufshcd|ufs-qcom|link startup'
```

UFS 有多个**逻辑单元（LUN）**：**用户数据 LU**（`/dev/sda`…）、**Boot LU
A/B**（引导）、**RPMB**（重放保护存储）、**Well-known LU**（设备管理）。手机里常见
`/dev/block/sda`\~`sdg` 对应不同分区组（boot、system 等）。

## 电源与速度管理

| 机制                                     | 说明                                                                                           |
| -------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Gear/Lane**                          | HS-G4 × 2 lane；按负载**动态缩放**（clock scaling），省电                                                 |
| **Hibern8 / Auto-Hibern8**             | 空闲时链路休眠（μs 级进出）                                                                              |
| **Runtime PM**（`autosuspend_delay_ms`） | 设备电源状态（Active/Sleep/PowerDown/DeepSleep），见 [runtime PM 内核实现](0798_Linux_Kernel_RuntimePM.md) |
| **Clock gating / Clock scaling**       | `clkgate_enable`、`clkscale_enable`，见 [clk 子系统](0818_Linux_Driver_Clk.md)                     |
| **Write Booster**                      | 把写入先放到 SLC 缓存加速（`wb_buf_flush_en`）                                                           |
| **Host Performance Booster（HPB）**      | 借用主机内存缓存 L2P 映射                                                                              |
| 供电                                     | VCC（3.3V）、VCCQ（1.2V）、VCCQ2（1.8V），见 [regulator 子系统](0819_Linux_Driver_Regulator.md)           |

``` bash
echo 1 | sudo tee /sys/devices/platform/*ufs*/clkscale_enable
cat /sys/devices/platform/*ufs*/rpm_lvl /sys/devices/platform/*ufs*/spm_lvl         # 运行时/系统挂起时设备电源等级
```

## 设备树

``` dts
ufshc: ufshc@1d84000 {
    compatible = "qcom,sm8450-ufshc", "qcom,ufshc", "jedec,ufs-2.0";
    reg = <0x1d84000 0x3000>; interrupts = <...>;
    clocks = <&gcc GCC_UFS_PHY_AXI_CLK>, ...; clock-names = "core_clk", "bus_aggr_clk", ...;
    freq-table-hz = <75000000 300000000>, ...;
    phys = <&ufs_mem_phy>; phy-names = "ufsphy";
    vcc-supply = <&vreg_l17b>; vccq-supply = <&vreg_l1d>; vccq2-supply = <&vreg_l9b>;
    resets = <&gcc GCC_UFS_PHY_BCR>; reset-gpios = <&tlmm 238 GPIO_ACTIVE_LOW>;
    lanes-per-direction = <2>; status = "okay";
};
```

多为 SoC 厂商平台驱动（`ufs-qcom`、`ufs-mediatek`、`ufs-exynos`、`ufs-hisi`），封装 PHY
与时钟差异，核心逻辑在通用 **`ufshcd`**。

## 常见问题

| 现象                                         | 原因                                                                                                                                       |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `ufshcd_link_startup: link startup failed` | PHY 时钟/电源/复位、链路训练失败：检查三路供电与参考时钟，见 [reset 控制器](0820_Linux_Driver_Reset.md)                                                                |
| 降 gear（`HS-G1`）                            | 信号完整性（PCB 走线、连接器）、PHY 校准                                                                                                                 |
| 超时/任务中止 `ufshcd_abort`/`device reset`      | 设备卡住、过热、供电；错误恢复链类似 SCSI EH，见 [SCSI 子系统](0885_Linux_Driver_SCSI.md)                                                                       |
| 系统睡眠恢复后失败                                  | `ufshcd_resume`，需正确恢复链路与 PHY                                                                                                             |
| 写入变慢                                       | 空间满（SLC 缓存耗尽）、GC，TRIM（`fstrim`）、F2FS 垃圾回收                                                                                                |
| 启动                                         | UFS **Boot LU**，bootloader（`ABL`/U-Boot）读取，见 [U-Boot](0472_Linux_Embedded_UBoot.md)、[Verified Boot](0875_Linux_Embedded_VerifiedBoot.md) |
| 寿命                                         | `life_time_estimation_a/b`、`eol_info`、`bPreEOLInfo`                                                                                      |

文件系统选择：**F2FS**（Flash 友好、Android 默认）、ext4；调度器 `none`/`mq-deadline`，见
[I/O 调度器选择](0657_Linux_Perf_IOScheduler.md)。

## Reference

  - [内核文档 UFS](https://docs.kernel.org/scsi/ufs.html)
  - [JEDEC
    UFS](https://www.jedec.org/standards-documents/focus/flash/universal-flash-storage-ufs)
