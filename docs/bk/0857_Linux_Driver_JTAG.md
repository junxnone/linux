-----

| Title     | Linux Driver JTAG                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:40Z`                               |
| Updated @ | `2026-12-06T04:34:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/857) |

-----

# JTAG 与 OpenOCD

**JTAG（IEEE 1149.1）** 是芯片的**边界扫描与片上调试接口**：通过 TCK/TMS/TDI/TDO（可选
TRST）四五根线，访问 CPU 核的**调试模块（ARM CoreSight、RISC-V Debug
Module）**，实现**暂停/单步/断点/读写内存寄存器/烧写 Flash**。**OpenOCD** 是开源调试服务器，对接
GDB。适合**内核早期启动、死机调试、没有串口输出、驱动与固件开发**。

## 架构

``` mermaid
flowchart LR
    A["gdb-multiarch 目标 remote :3333"] --> B["OpenOCD 调试服务器 TCL 脚本 flash 烧写"]
    B --> C["调试适配器 J-Link ST-Link CMSIS-DAP FTDI Olimex"]
    C -->|JTAG TCK TMS TDI TDO 或 SWD SWCLK SWDIO| D["目标芯片 TAP 调试模块 CPU 核"]
```

图中：GDB 通过 TCP 连 OpenOCD，OpenOCD 通过 USB 调试适配器驱动 **JTAG/SWD** 信号，直接控制目标
CPU，**不依赖目标上运行的软件**。

## 使用

``` bash
sudo apt install openocd gdb-multiarch
openocd -f interface/cmsis-dap.cfg -f target/rk3399.cfg            # 接口配置 + 目标配置
# 另一终端
gdb-multiarch vmlinux -ex 'target extended-remote :3333'
(gdb) monitor reset halt ; monitor halt ; monitor resume ; monitor reg ; monitor mdw 0x1000 16
(gdb) hbreak start_kernel ; continue ; bt ; info registers ; x/20i $pc
telnet localhost 4444                                                # OpenOCD 命令行
> halt ; reg pc ; mdw 0x0 8 ; flash write_image erase u-boot.bin 0x0 ; flash probe 0 ; reset run
```

| 常见适配器                                | 说明                                           |
| ------------------------------------ | -------------------------------------------- |
| SEGGER J-Link                        | 性能好，商业（教育版便宜）                                |
| ST-Link（V2/V3）                       | STM32 开发板自带，支持 SWD/JTAG                      |
| CMSIS-DAP（DAPLink）                   | 开源，通用，开发板常内置                                 |
| FTDI FT2232H/FT232H                  | 通用 JTAG 转 USB（Olimex ARM-USB-OCD、Bus Pirate） |
| Raspberry Pi Debug Probe、`picoprobe` | 低成本                                          |

## JTAG 与 SWD

| 项目  | JTAG                          | **SWD（Serial Wire Debug，ARM）** |
| --- | ----------------------------- | ------------------------------ |
| 引脚  | TCK TMS TDI TDO (+TRST) 4–5 根 | **SWCLK + SWDIO 2 根**          |
| 菊花链 | 支持多芯片边界扫描                     | 单点（可用 multi-drop）              |
| 速度  | 高                             | 同级，开销更小                        |
| 用途  | 边界扫描测试、多核 SoC                 | MCU 常用                         |

## 在 Linux 内核/固件调试中的用途

| 场景                               | 做法                                                                   |
| -------------------------------- | -------------------------------------------------------------------- |
| 早期启动崩溃（无 console）                | `hbreak` 在 `start_kernel`、`__primary_switched`；查看寄存器/页表              |
| 死机/挂起                            | 停住 CPU 看 PC/LR 与栈，`bt`（需要 vmlinux 与 KASLR 关闭 `nokaslr`）              |
| **OpenOCD + 内核感知**               | 加载 Linux 线程感知（`-rtos linux`，需要 `Linux.awareness` 与符号偏移）可显示任务列表       |
| 烧写 Flash（SPI-NOR/NAND/eMMC boot） | `flash write_image`，见 [MTD 与 Flash](0832_Linux_Driver_MTD.md)        |
| 恢复"砖"                            | 重新写 bootloader（U-Boot），见 [U-Boot](0472_Linux_Embedded_UBoot.md)      |
| 多核调试                             | `targets`、`SMP` 同步 halt                                              |
| 内存/外设读写                          | `mdw`/`mww`，核对寄存器（对照 [ioremap 与 MMIO](0737_Linux_Kernel_ioremap.md)） |
| 芯片测试                             | 边界扫描（BSDL 文件）测焊接                                                     |

结合 QEMU 的 gdbstub 调试内核见 [QEMU 调试内核](0464_Driver_Debug_QEMU.md)；在线内核调试
[kgdb](0463_Driver_Debug_kgdb.md)；JTAG 优势是**在内核已损坏、没有网络串口时仍能工作**。

## 开发板连接要点

  - 电平匹配（1.8V/3.3V 目标，适配器 `VTref`）。
  - 引脚复用：部分 SoC JTAG 引脚默认被其他功能占用或被**安全熔丝/调试授权**禁用（量产芯片常关闭）。
  - `reset` 线配置：`reset_config srst_only srst_nogate
    connect_assert_srst`。
  - 时钟：JTAG 速度别超过目标时钟的 1/6（`adapter speed 1000` kHz，必要时 RTCK 自适应）。
  - 低功耗/睡眠状态：核断电后 JTAG 失联，调试时关闭 cpuidle/省电，见 [cpuidle
    框架](0796_Linux_Kernel_cpuidle.md)。

## 常见问题

| 现象                                                      | 原因                                                  |
| ------------------------------------------------------- | --------------------------------------------------- |
| `Error: JTAG scan chain interrogation failed: all ones` | 接线/电平/供电/目标未上电、时钟太快                                 |
| `Error: Target not examined yet` / `halt timed out`     | 核在深度睡眠/WFI、调试被禁用、未使能 CoreSight                      |
| 断点不命中                                                   | 软件断点写不到 Flash/只读内存（用 `hbreak` 硬断点）；MMU 未使能时地址是物理的   |
| gdb 栈乱                                                  | 符号与加载地址不一致（KASLR、模块）；设置 `nokaslr`，`add-symbol-file` |
| 速度慢                                                     | 调高 `adapter speed`；使用大块传输                           |
| 安全锁                                                     | eFuse 禁用 JTAG/调试认证，需要厂商流程                           |

## Reference

  - [OpenOCD 文档](https://openocd.org/doc/html/index.html)
  - [ARM
    CoreSight](https://developer.arm.com/documentation/ddi0314/latest)
