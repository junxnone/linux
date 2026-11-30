-----

| Title     | Linux Embedded Buildroot                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:39:04Z`                               |
| Updated @ | `2026-11-30T03:39:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/471) |

-----

# Buildroot

**Buildroot** 是一个用 **Makefile + Kconfig** 构建**嵌入式 Linux
系统**的工具：给它一份配置（目标板、内核版本、需要哪些软件包），它会**下载源码、交叉编译、打包成可烧写的镜像**（bootloader
+ 内核 + 设备树 + 根文件系统）。它简单、快速、产出小，是嵌入式开发、教学和测试虚拟机的首选，与更重量级的 Yocto 相对。内核配置见
[内核配置](0354_Linux_Kernel_Config.md)，启动器见
[U-Boot](0472_Linux_Embedded_UBoot.md)。

## 产出与流程

``` mermaid
flowchart TD
    A["make menuconfig 选择 架构 内核 软件包 文件系统"] --> B["make 下载 源码 dl"]
    B --> C["构建 交叉工具链 toolchain 或 使用外部工具链"]
    C --> D["构建 host 工具 与 target 软件包 busybox openssh 等"]
    D --> E["构建 Linux 内核 与 设备树 dtb"]
    D --> F["构建 bootloader U-Boot"]
    D --> G["生成 rootfs 根文件系统 ext4 squashfs cpio"]
    E --> H["output images 目录 Image dtb rootfs sdcard.img"]
    F --> H
    G --> H
    H --> I["烧写 SD 卡 eMMC 或 QEMU 运行"]
```

图中：Buildroot 先构建（或接入）**交叉工具链**，然后按配置依次构建目标软件包、内核、bootloader、根文件系统，最终在
**`output/images/`** 得到可直接写入 SD 卡/eMMC 的镜像（如 `sdcard.img`），或在 QEMU
中运行。所有源码下载缓存在 `dl/`，构建产物在 `output/`，不污染主机系统。

## 快速上手（QEMU）

``` bash
sudo apt install build-essential git wget cpio unzip rsync bc libncurses-dev file
git clone https://gitlab.com/buildroot.org/buildroot.git ; cd buildroot
git checkout 2025.02.x                          # 使用稳定/LTS 分支（每年 02 月为 LTS）
make list-defconfigs | grep -iE 'qemu|raspberry|beagle'
make qemu_aarch64_virt_defconfig                # 载入预置配置（ARM64 QEMU virt 板）
make menuconfig                                 # 可选：调整
make -j$(nproc)                                 # 第一次完整构建需 10–60 分钟
ls output/images/
#   Image  rootfs.ext2  start-qemu.sh
./output/images/start-qemu.sh                   # 启动虚拟机（账号 root，无密码；可见 QEMU 调试内核）
```

常见板级配置：`raspberrypi4_64_defconfig`、`beaglebone_defconfig`、`pc_x86_64_bios_defconfig`、`rockpro64_defconfig`、`qemu_x86_64_defconfig`。实机：构建完成后
`dd if=output/images/sdcard.img of=/dev/sdX bs=4M conv=fsync
status=progress`（**确认设备名**）。

## 目录结构

| 目录                | 内容                                                     |
| ----------------- | ------------------------------------------------------ |
| `configs/`        | 各板预置 `*_defconfig`                                     |
| `package/`        | 软件包定义（每个包一个目录：`Config.in`、`<pkg>.mk`、`<pkg>.hash`）     |
| `board/<厂商>/<板>/` | 板级文件：内核配置片段、设备树、overlay、启动脚本、`genimage.cfg`            |
| `boot/`           | bootloader 包（U-Boot、GRUB、syslinux）                     |
| `linux/`          | 内核包定义                                                  |
| `fs/`             | 文件系统镜像生成（ext4、squashfs、cpio、ubifs）                     |
| `system/`         | 系统选项（init 系统：BusyBox init/systemd，设备管理 devtmpfs/eudev） |
| `dl/`             | 下载缓存（可跨项目共用 `BR2_DL_DIR`）                              |
| `output/build/`   | 每个包的构建目录                                               |
| `output/host/`    | 主机侧工具与交叉工具链                                            |
| `output/target/`  | 目标 rootfs 的暂存目录（`make` 打包前）                            |
| `output/images/`  | **最终镜像**                                               |
| `output/staging/` | 目标头文件与库（用于交叉编译链接）                                      |

## 常用配置项

`make menuconfig` 的主要菜单：

| 菜单                   | 说明                                                                                        |
| -------------------- | ----------------------------------------------------------------------------------------- |
| Target options       | 架构（ARM、AArch64、x86\_64、RISC-V、MIPS）、ABI、CPU 变种                                            |
| Toolchain            | 内置（Buildroot 构建）、外部（Arm/Linaro/Bootlin 预编译）、C 库（glibc/musl/uClibc-ng）                     |
| System configuration | 主机名、root 密码、init 系统（BusyBox/systemd/OpenRC）、`/dev` 管理、**根文件系统 overlay**、**post-build 脚本** |
| Kernel               | 内核版本、defconfig、配置片段、设备树 `.dts` 名称、是否构建模块                                                  |
| Target packages      | 选择软件包（BusyBox、dropbear/openssh、python3、nginx、docker…）                                     |
| Filesystem images    | ext2/4、squashfs、cpio（initramfs）、ubi，见 [initramfs](0361_Linux_Boot_initramfs.md)           |
| Bootloaders          | U-Boot、GRUB2、barebox，见 [U-Boot](0472_Linux_Embedded_UBoot.md)                             |
| Host utilities       | `genimage`、`dosfstools` 等镜像制作工具                                                           |

``` bash
make savedefconfig BR2_DEFCONFIG=configs/myboard_defconfig     # 把当前配置保存为精简 defconfig（只含非默认项）
make linux-menuconfig                                          # 配置内核（保存后用 linux-update-defconfig 写回）
make linux-update-defconfig
make busybox-menuconfig                                        # BusyBox 配置
make uboot-menuconfig
make <pkg>-rebuild                                             # 重新构建单个包（如 make mydrv-rebuild all）
make <pkg>-dirclean                                            # 清理某包
make graph-depends                                             # 包依赖图
make show-info | head ; make legal-info                         # 许可证合规信息，见 开源许可证
```

## 添加自己的软件包

`package/myapp/Config.in`：

``` text
config BR2_PACKAGE_MYAPP
    bool "myapp"
    help
      My application.
```

`package/myapp/myapp.mk`：

``` make
MYAPP_VERSION = 1.0
MYAPP_SITE = $(call github,me,myapp,v$(MYAPP_VERSION))      # 或 local：MYAPP_SITE_METHOD = local ; MYAPP_SITE = $(TOPDIR)/../myapp
MYAPP_LICENSE = GPL-2.0
MYAPP_DEPENDENCIES = libfoo

define MYAPP_BUILD_CMDS
    $(MAKE) $(TARGET_CONFIGURE_OPTS) -C $(@D)
endef
define MYAPP_INSTALL_TARGET_CMDS
    $(INSTALL) -D -m 0755 $(@D)/myapp $(TARGET_DIR)/usr/bin/myapp
endef

$(eval $(generic-package))            # autotools-package / cmake-package / meson-package / kernel-module 等
```

在 `package/Config.in` 里 `source
"package/myapp/Config.in"`。\*\*外部树（BR2\_EXTERNAL）\*\*可把板级与自定义软件包放在
Buildroot 之外，便于版本管理：`make BR2_EXTERNAL=../my_external
myboard_defconfig`。内核模块包使用 `$(eval $(kernel-module))` 与 `$(eval
$(generic-package))`，对应 [最小内核模块](0424_Driver_Module_Hello.md) 的外部模块构建方式。

## 定制根文件系统

| 方法                             | 说明                                                                                       |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| **rootfs overlay**             | 一个目录，内容在构建末尾**叠加**到 target（放 `/etc/inittab`、`/etc/fstab`、`/etc/network/interfaces`、服务脚本） |
| **post-build 脚本**              | 打包前执行（改配置文件、删多余文件）                                                                       |
| **post-image 脚本**              | 镜像生成后（调用 `genimage` 生成 sdcard.img）                                                       |
| 用户表（`BR2_ROOTFS_USERS_TABLES`） | 声明用户与组                                                                                   |
| 设备表                            | 静态设备节点（用 devtmpfs/udev 时不需要），见 [udev 规则](0438_Driver_Model_udev.md)                      |

## 与 Yocto、发行版对比

| 项目   | Buildroot          | Yocto/OpenEmbedded                  | Debian/Ubuntu                          |
| ---- | ------------------ | ----------------------------------- | -------------------------------------- |
| 理念   | 简单，每次**完整重建**根文件系统 | 层（layer）+ 配方（recipe）、**增量**、可生成包管理器 | 运行时包管理，见 [dpkg](0206_Tools_OS_dpkg.md) |
| 学习曲线 | **低**              | 高                                   | 低                                      |
| 构建速度 | 快（小系统分钟到半小时）       | 较慢（首次数小时，之后缓存）                      | ——                                     |
| 软件升级 | 整体镜像更新（OTA）        | 支持包升级                               | 包升级                                    |
| 灵活性  | 中                  | **极高**（商业 BSP 常用）                   | 无需构建                                   |
| 适用   | 小型/单一产品、教学、原型      | 复杂产品线、长期维护                          | 通用                                     |

表中 Buildroot 的优势是**简单、可预测**，适合从 [BSP](0473_Linux_Embedded_BSP.md)
起步；产品复杂到需要多产品共用、包管理时再考虑 Yocto。

## 常见问题

1.  **构建失败找不到某个主机工具**：安装
    `build-essential`、`cpio`、`unzip`、`rsync`、`bc`、`libncurses-dev`、`file`；Buildroot
    会在启动时检查。
2.  **修改配置后不生效**：改了 `.config` 后，包 `make <pkg>-reconfigure`；改内核配置 `make
    linux-rebuild`；大改动 `make clean all`。
3.  **下载失败/网络受限**：设置 `BR2_DL_DIR`、使用镜像（`BR2_PRIMARY_SITE`），内网用代理，见
    [wget](0241_Ubuntu_Download_wget.md)。
4.  **镜像里缺文件**：未选包、overlay 路径错；检查 `output/target/`。
5.  **root 登录不上**：`System configuration` 中设置 root 密码、启用 getty、串口
    `console=ttyS0`。
6.  **增量构建**：Buildroot 不跟踪包的源码改动（除 `local` 方式 + `OVERRIDE_SRCDIR`），修改后手动
    `make <pkg>-rebuild`。

## 相关文章

  - [U-Boot](0472_Linux_Embedded_UBoot.md)
  - [BSP](0473_Linux_Embedded_BSP.md)
  - [QEMU 调试内核](0464_Driver_Debug_QEMU.md)
  - [编译与安装内核](0355_Linux_Kernel_Build.md)
