-----

| Title     | Linux Embedded BSP                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:39:14Z`                               |
| Updated @ | `2026-11-30T03:39:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/473) |

-----

# BSP

**BSP（Board Support
Package，板级支持包）**是让操作系统在**某块特定硬件板**上跑起来所需的**全部软件集合**：bootloader、内核（含该板的设备树与驱动）、根文件系统、固件、工具链和烧写工具。芯片厂商（NXP、TI、Qualcomm、Rockchip、Intel）提供**SoC
的 BSP**，板厂/方案商在其基础上做**板级适配**。理解 BSP 的构成，是做嵌入式 Linux 产品移植与长期维护的起点。

## BSP 的组成

``` mermaid
flowchart TD
    A["BSP"] --> B["Bootloader U-Boot SPL 与 板级初始化 DRAM 时序 引脚复用"]
    A --> C["Linux 内核 厂商分支 或 主线 板级设备树 dts 与 驱动"]
    A --> D["根文件系统 Buildroot 或 Yocto 或 Debian 包与服务"]
    A --> E["固件 与 闭源二进制 GPU 视频 无线 DSP"]
    A --> F["工具链 交叉编译器 SDK"]
    A --> G["烧写 与 调试工具 镜像制作 OTA 串口 JTAG"]
    C --> H["外设驱动 I2C SPI GPIO PCIe USB 显示 相机 音频"]
```

图中：BSP 是**一整条软件栈**——最底层 bootloader
负责**硬件初始化**，内核的**设备树与驱动**让每个外设工作，根文件系统提供应用环境；图中右下角的外设驱动是移植工作量最大的部分，对应本系列的
[I2C](0443_Driver_Hardware_I2C.md)、[SPI](0444_Driver_Hardware_SPI.md)、[GPIO](0445_Driver_Hardware_GPIO.md)、[PCIe](0446_Driver_Hardware_PCIe.md)、[USB
驱动](0447_Driver_Hardware_USB.md)、[DRM 与
KMS](0453_Driver_Media_DRM.md)、[V4L2
相机驱动](0451_Driver_Media_Camera.md)、[ALSA
音频](0454_Driver_Media_ALSA.md) 各篇。

## 厂商 BSP 与主线

| 类型                                    | 说明                                                                                       | 优缺点                                                                       |
| ------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **厂商 BSP 内核**（vendor kernel）          | SoC 厂商维护的内核分支（如 NXP `linux-imx`、TI `ti-linux-kernel`、Rockchip `linux-rockchip`），带私有驱动与补丁 | 功能全、能用上全部外设（GPU、ISP、NPU）；**版本旧**（长期停留 5.10/5.15/6.1）、难升级、安全补丁需自己 backport |
| **主线（upstream）内核**                    | 向 kernel.org 主线提交驱动，直接使用最新内核                                                             | **可长期维护、安全更新、社区支持**；部分外设（GPU/视频/相机）支持滞后                                   |
| **LTS + 补丁集**                         | 在 LTS 内核上叠加少量厂商补丁                                                                        | 折中                                                                        |
| 发行版（Debian/Ubuntu/Armbian/Fedora ARM） | 提供预编译镜像与包管理                                                                              | 方便，但对硬件的深度定制较少                                                            |

**主线化（upstreaming）**是嵌入式行业的方向：Mainline 支持的 SoC（i.MX8、Rockchip
RK3568/RK3588 部分、TI AM62、Raspberry Pi、Allwinner、Qualcomm
新平台）越来越多。产品设计时**优先选主线支持好的芯片**，可以避免被厂商旧内核锁定，参见
[编译与安装内核](0355_Linux_Kernel_Build.md) 与 [git
与补丁](0467_Driver_Dev_Patch.md)。

## 板级移植的典型工作

``` mermaid
flowchart LR
    A["拿到 新板 与 原理图"] --> B["确认 BootROM 启动方式 串口 U-Boot 能出日志"]
    B --> C["修改 U-Boot 板级配置 DRAM 时序 引脚"]
    C --> D["写 板级设备树 dts 启用 外设 节点"]
    D --> E["内核启动 看串口日志 修正 驱动 与 引脚复用"]
    E --> F["逐个 外设 联调 以太网 USB 显示 音频 相机"]
    F --> G["根文件系统 与 应用集成 Buildroot Yocto"]
    G --> H["验证 稳定性 功耗 EMC 量产烧录 OTA"]
```

图中：移植遵循**自底向上**：先让串口出 U-Boot 日志（最先要通的是**调试通道**），再 U-Boot
能加载内核，然后内核能启动，最后逐个外设联调。其中最常见的工作是：

1.  **DRAM 初始化参数**（新内存颗粒的时序）——需要厂商工具或 DDR 校准；
2.  **设备树**：复制最接近的参考板 dts 修改：时钟、电源（regulator）、引脚复用（pinctrl）、中断、外设地址，见
    [设备树](0439_Driver_Model_DeviceTree.md)、[GPIO](0445_Driver_Hardware_GPIO.md)；
3.  **电源时序**：PMIC 配置、各路电压上电顺序，错误会导致不启动或不稳定，见
    [电源管理](0448_Driver_Hardware_PowerManagement.md)；
4.  **外设驱动**：多数已有主线驱动，只需写 dts；定制芯片才要写驱动，见 [platform
    驱动](0437_Driver_Model_Platform.md)、[总线 设备
    驱动](0436_Driver_Model_Bus.md)；
5.  **固件**：Wi-Fi/蓝牙/GPU/视频的二进制固件放 `/lib/firmware`，见
    [固件加载](0449_Driver_Hardware_Firmware.md)。

## 构建系统：Buildroot 与 Yocto

| 方式                        | 适合               | 说明                                                                                                 |
| ------------------------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| **Buildroot**             | 单一产品、小系统、快速原型    | 厂商常提供 `*_defconfig`，见 [Buildroot](0471_Linux_Embedded_Buildroot.md)                                |
| **Yocto / OpenEmbedded**  | 复杂产品线、需要包管理与长期维护 | 厂商提供 **meta-xxx layer**（如 `meta-freescale`、`meta-ti`、`meta-rockchip`、`meta-raspberrypi`），组合出完整 BSP |
| **Debian/Ubuntu rootfs**  | 需要丰富软件生态         | `debootstrap`/`mmdebstrap` 生成 rootfs，换内核与 U-Boot，见 [dpkg](0206_Tools_OS_dpkg.md)                   |
| **Android / OpenHarmony** | 手机/平板/车机         | 另一类 BSP 体系                                                                                         |

``` bash
# Yocto 典型步骤
git clone git://git.yoctoproject.org/poky -b scarthgap ; git clone <vendor meta layer>
source poky/oe-init-build-env build
bitbake-layers add-layer ../meta-vendor
echo 'MACHINE = "imx8mp-evk"' >> conf/local.conf
bitbake core-image-minimal              # 生成镜像（首次数小时）
```

## 评估一个 BSP

| 维度      | 问题                                                                             |
| ------- | ------------------------------------------------------------------------------ |
| 内核版本与维护 | 基于哪个 LTS？厂商承诺更新多久？有没有主线路线图                                                     |
| 外设覆盖    | 显示、相机（ISP）、视频编解码、NPU、无线是否有开源/闭源驱动，闭源部分的许可，见 [开源许可证](0193_Linux_License_GPL.md) |
| 文档与社区   | 参考手册、原理图、论坛、邮件列表活跃度                                                            |
| 构建系统    | 是否提供 Buildroot/Yocto/Debian 构建支持                                               |
| 工具      | 烧录工具（USB 下载模式）、调试（JTAG/串口）、量产工具                                                |
| 安全      | 安全启动、OP-TEE、固件更新（OTA）支持，见 [U-Boot](0472_Linux_Embedded_UBoot.md)               |
| 稳定性     | 已知 bug、勘误（errata）、功耗表现                                                         |

## 版本与合规管理

  - **保持内核补丁集可维护**：厂商补丁用 git 分支管理（`git rebase` 到新的 LTS），避免大量散落补丁，见 [git
    与补丁](0467_Driver_Dev_Patch.md)。
  - **许可证合规**：GPL 代码必须提供源码；Buildroot `make legal-info`、Yocto `LICENSE` 与
    `archiver` 生成合规包，见 [开源许可证](0193_Linux_License_GPL.md)。
  - **安全更新**：跟踪 CVE（内核、OpenSSL、BusyBox）；需要 OTA
    机制（RAUC、SWUpdate、Mender）保证可回滚。
  - **构建可复现**：固定工具链与软件包版本，CI 自动构建并运行
    [kselftest](0469_Driver_Dev_kselftest.md)。

## 常见问题

1.  **厂商给的内核是 4.x/5.4 太老**：风险（安全、软件兼容）；评估能否迁移到主线/LTS；至少 backport 关键安全补丁。
2.  **BSP 里闭源
    GPU/视频驱动**：只能在特定内核版本使用，升级内核会失效；选型时注意（Mali/Vivante/Imagination）。
3.  **新板串口没输出**：检查 BootROM 启动模式、串口电平/引脚、U-Boot 的 console
    配置；先用示波器/逻辑分析仪，见
    [dmesg](0277_Tools_OS_dmesg.md)。
4.  **新内存颗粒不稳定**：DDR 时序/训练，使用厂商 DDR 工具与压力测试（`memtester`、stressng，见
    [stress-ng](0334_Tools_Benchmark_stressng.md)）。
5.  **复制参考板 dts 后功能不对**：对照原理图检查每个外设：电源、时钟、复位、引脚复用、中断极性。
6.  **BSP 与发行版（Armbian 等）如何选**：快速原型/个人项目可用发行版；产品化需要自己掌握 BSP 的构建与更新。

## 相关文章

  - [Buildroot](0471_Linux_Embedded_Buildroot.md)
  - [U-Boot](0472_Linux_Embedded_UBoot.md)
  - [设备树](0439_Driver_Model_DeviceTree.md)
  - [platform 驱动](0437_Driver_Model_Platform.md)
