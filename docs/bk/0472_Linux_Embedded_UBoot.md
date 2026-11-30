-----

| Title     | Linux Embedded UBoot                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:39:09Z`                               |
| Updated @ | `2026-11-30T03:39:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/472) |

-----

# U-Boot

**U-Boot（Das U-Boot，通用引导加载程序）**是嵌入式 Linux（ARM、RISC-V、MIPS 以及部分 x86）事实标准的
**bootloader**：上电后由它**初始化内存与外设**，然后从存储（SD 卡、eMMC、SPI
Flash）或网络（TFTP、PXE）**加载内核、设备树、initramfs
并跳转启动**。它还提供命令行，可在板子上交互调试。PC 上对应的是
UEFI/GRUB，见 [UEFI 与
BIOS](0359_Linux_Boot_UEFI.md)、[GRUB](0360_Linux_Boot_GRUB.md)；常配合
[Buildroot](0471_Linux_Embedded_Buildroot.md) 构建。

## 启动链

``` mermaid
flowchart TD
    A["上电 芯片内置 BootROM"] --> B["从 SD eMMC SPI 读取 第一阶段 SPL TPL"]
    B --> C["SPL 初始化 DRAM 与基础时钟 加载 U-Boot 主体"]
    C --> D["U-Boot proper 初始化存储 网络 显示 USB"]
    D --> E["执行 bootcmd 或 boot 脚本 或 distro boot extlinux"]
    E --> F["加载 Image 内核 dtb 设备树 initramfs 到内存"]
    F --> G["booti bootm bootz 跳转 传入 dtb 地址"]
    G --> H["Linux 内核 启动 见 启动流程"]
```

图中：

  - **BootROM**（芯片内固化）按**引导引脚/熔丝**选择启动介质，读出一小段程序（受 SRAM 大小限制）。
  - **SPL（Secondary Program Loader）**是裁剪版 U-Boot，唯一任务是**初始化 DRAM**（片上
    SRAM 太小放不下完整 U-Boot），然后加载 **U-Boot proper** 到 DRAM；有的平台还有 **TPL**
    第三阶段。
  - U-Boot proper 提供完整功能，最终通过 `booti`（ARM64 Image）/ `bootz`（ARM zImage）/
    `bootm`（uImage/FIT）把控制权交给内核，并传入**设备树地址**，见
    [设备树](0439_Driver_Model_DeviceTree.md)、[启动流程](0362_Linux_Boot_Init.md)。

## 编译与烧写

``` bash
sudo apt install gcc-aarch64-linux-gnu device-tree-compiler bison flex libssl-dev swig python3-dev
git clone https://source.denx.de/u-boot/u-boot.git ; cd u-boot ; git checkout v2025.01
make CROSS_COMPILE=aarch64-linux-gnu- rpi_4_defconfig          # 板级配置；查看 configs/ 目录
make CROSS_COMPILE=aarch64-linux-gnu- menuconfig                # 同 Kconfig，见 内核配置
make CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
ls u-boot.bin u-boot.img spl/u-boot-spl.bin                      # 产物依板而异
# 烧写位置依 SoC 而定（例：i.MX 在 SD 卡偏移 33 KiB；Rockchip 偏移 32 KiB 与 8 MiB 等）
sudo dd if=u-boot-sunxi-with-spl.bin of=/dev/sdX bs=1024 seek=8 conv=fsync     # 全志 Allwinner 例子，务必查官方文档
```

多数现代板使用 **Buildroot/Yocto 一键生成**含 U-Boot 的镜像；手工烧写要查 SoC
的**启动镜像偏移**，写错位置会让板子不启动（但通常可通过 USB/UART
恢复模式救回）。

## U-Boot 命令行

连接串口（常见 115200 8N1）：

``` bash
sudo apt install picocom
picocom -b 115200 /dev/ttyUSB0                     # 退出 Ctrl-A Ctrl-X
# 上电时按任意键中断自动启动，进入提示符 =>
```

``` text
=> help                              # 命令列表
=> printenv                          # 查看环境变量
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait'      # 内核命令行，见 内核启动参数
=> saveenv                           # 保存到存储
=> mmc list ; mmc dev 0 ; mmc part   # 存储设备
=> ls mmc 0:1 /                      # 列目录（fatls 旧）
=> load mmc 0:1 ${kernel_addr_r} Image
=> load mmc 0:1 ${fdt_addr_r} board.dtb
=> booti ${kernel_addr_r} - ${fdt_addr_r}      # ARM64：内核 - initrd(无) dtb
=> dhcp ; setenv serverip 192.168.1.10 ; tftpboot ${kernel_addr_r} Image     # 网络启动，便于开发
=> md.l 0x10000000 4                 # 内存显示
=> mw.l 0x10000000 0xdeadbeef        # 内存写
=> i2c probe ; i2c md 0x48 0 8       # 访问外设，见 I2C
=> gpio set 7 ; fdt print /          # 设备树查看/修改
=> run bootcmd ; reset ; boot
```

| 环境变量                                              | 作用                                                |
| ------------------------------------------------- | ------------------------------------------------- |
| `bootcmd`                                         | 自动启动时执行的命令序列（延时 `bootdelay` 秒后）                   |
| `bootargs`                                        | 传给内核的命令行，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md) |
| `kernel_addr_r` / `fdt_addr_r` / `ramdisk_addr_r` | 加载内核/设备树/initramfs 的内存地址                          |
| `serverip` / `ipaddr`                             | TFTP 服务器/本机地址                                     |
| `fdtfile`                                         | 设备树文件名                                            |
| `boot_targets`                                    | distro boot 依次尝试的介质顺序（mmc0 usb0 pxe dhcp）         |

表中 `bootargs` 与加载地址是启动失败最常见的原因：**加载地址互相重叠**会导致内核被覆盖或设备树损坏。

## Distro Boot 与 extlinux

现代 U-Boot 默认使用 **distro boot**：在存储里自动查找
`/boot/extlinux/extlinux.conf`（兼容 syslinux 语法）或 `boot.scr`、EFI
应用，由此决定如何启动：

``` text
# /boot/extlinux/extlinux.conf
default linux
timeout 30
menu title U-Boot menu

label linux
    kernel /boot/Image
    fdt /boot/board.dtb
    initrd /boot/initramfs.cpio.gz
    append console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw
```

这样**更新内核只需修改文件**，不用在 U-Boot 里改环境变量；U-Boot 还能直接启动 **UEFI
应用**（GRUB、systemd-boot），在 ARM 服务器/开发板上与
[GRUB](0360_Linux_Boot_GRUB.md) 衔接。

## FIT 镜像与安全启动

\*\*FIT（Flattened Image Tree）\*\*把内核、多个设备树、initramfs、签名打包在一个 `.itb` 里：

``` text
/dts-v1/;
/ {
    description = "Kernel + DTB";
    images {
        kernel { data = /incbin/("Image.gz"); type = "kernel"; arch = "arm64"; os = "linux";
                 compression = "gzip"; load = <0x80080000>; entry = <0x80080000>;
                 hash-1 { algo = "sha256"; }; };
        fdt-1  { data = /incbin/("board.dtb"); type = "flat_dt"; arch = "arm64"; compression = "none";
                 hash-1 { algo = "sha256"; }; };
    };
    configurations { default = "conf-1"; conf-1 { kernel = "kernel"; fdt = "fdt-1"; signature { algo = "sha256,rsa2048"; key-name-hint = "dev"; sign-images = "kernel", "fdt"; }; }; };
};
```

``` bash
mkimage -f image.its image.itb                    # 生成 FIT（uboot-tools）
mkimage -F -k keys -r image.itb                   # 签名
# U-Boot 里： bootm ${loadaddr}#conf-1   ；验证签名
```

**验证启动（Verified Boot）**：BootROM 验证 SPL → SPL 验证 U-Boot → U-Boot 验证
FIT（内核+设备树）→ 内核验证根文件系统（dm-verity，见
[块设备](0397_Linux_Kernel_DeviceMapper.md)），建立**信任链**，对应 PC 的 Secure
Boot，见 [UEFI 与
BIOS](0359_Linux_Boot_UEFI.md)、[内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## 调试与常见需求

| 需求          | 做法                                                                                    |
| ----------- | ------------------------------------------------------------------------------------- |
| 看启动日志       | 串口 115200；`CONFIG_LOG`，`log level 7`                                                  |
| 板子变砖        | 使用 SoC 的 USB 下载模式（`imx_usb_loader`、`rkdeveloptool`、`sunxi-fel`）或 UART 恢复              |
| 设备树修改不生效    | `fdt addr ${fdt_addr_r}; fdt print` 确认；确认 `fdtfile` 指向了正确文件                           |
| 从网络启动内核（开发） | TFTP 内核/dtb + NFS 根文件系统：`root=/dev/nfs nfsroot=...`，见 [nfs](0238_Tools_Remote_NFS.md) |
| 双系统 A/B 更新  | 环境变量 `boot_slot` + 启动计数 `bootcount`，失败自动回退                                            |
| 动态修改 dtb    | `fdt set /soc/uart@... status "disabled"`（临时），也可用 overlay：`fdt apply`                 |
| 环境存放位置      | 配置里 `CONFIG_ENV_IS_IN_MMC / SPI_FLASH / FAT`，注意与分区布局不冲突                               |

``` bash
# 在已运行的 Linux 中读写 U-Boot 环境（需 fw_printenv 配置 /etc/fw_env.config）
sudo apt install u-boot-tools
fw_printenv bootargs
sudo fw_setenv bootdelay 3
```

## 常见问题

1.  **`Starting kernel ...` 之后没有输出**：串口 `console=`
    参数错误；内核没启用早期控制台（`earlycon`）；dtb
    地址/格式错；内核加载地址与 dtb 重叠。
2.  **`Bad Linux ARM64 Image magic!`**：用 `booti` 启动了
    `zImage`/`uImage`，或文件损坏；匹配命令与镜像格式。
3.  **`ERROR: Did not find a cmdline Flattened Device Tree`**：没有传入 dtb
    地址或 dtb 加载失败。
4.  **环境变量改了又丢失**：忘记 `saveenv`，或环境存储位置/CRC 错误。
5.  **U-Boot 与 UEFI 同时存在**：U-Boot 提供 UEFI 服务，允许在 ARM 板启动标准 EFI 发行版 ISO。
6.  **U-Boot 与 GRUB 的分工**：U-Boot 负责板级初始化与加载，GRUB 负责菜单与多内核管理（UEFI 方式）。

## 相关文章

  - [Buildroot](0471_Linux_Embedded_Buildroot.md)
  - [BSP](0473_Linux_Embedded_BSP.md)
  - [设备树](0439_Driver_Model_DeviceTree.md)
  - [GRUB](0360_Linux_Boot_GRUB.md)
