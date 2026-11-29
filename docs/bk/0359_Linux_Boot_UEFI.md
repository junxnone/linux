-----

| Title     | Linux Boot UEFI                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:34Z`                               |
| Updated @ | `2026-11-29T17:42:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/359) |

-----

# UEFI 与 BIOS

计算机上电后，操作系统启动之前，是**固件（firmware）**在工作：初始化硬件、自检，然后找到并加载**引导加载器**。这个固件有两代：传统的
**BIOS**（Basic Input/Output System）和现代的 **UEFI**（Unified Extensible
Firmware Interface）。理解两者的差异，是处理"装系统""双系统""引导修复""Secure Boot"问题的基础。

## 启动全过程

``` mermaid
flowchart TD
    A["上电 复位"] --> B["固件 BIOS 或 UEFI：自检 POST 初始化硬件"]
    B --> C["固件找到启动设备 加载引导加载器"]
    C --> D["引导加载器 GRUB 等：选择并加载内核与 initramfs"]
    D --> E["内核启动 挂载根文件系统"]
    E --> F["init 进程 systemd 启动用户空间"]
```

图中：

  - 固件负责最早的硬件初始化并**把控制权交给引导加载器**；之后才是
    [GRUB](0360_Linux_Boot_GRUB.md)、内核、[initramfs](0361_Linux_Boot_initramfs.md)、[init
    与 systemd](0362_Linux_Boot_Init.md)。
  - BIOS 与 UEFI 的区别就在第 B→C 步：**怎么找到并加载引导程序**。
  - 更完整的启动信息见 [启动信息](0061_Tools_OS_ShowBootInfo.md)。

## BIOS 与 UEFI 对比

| 对比    | 传统 BIOS（Legacy）             | UEFI                                                   |
| ----- | --------------------------- | ------------------------------------------------------ |
| 诞生    | 1980 年代                     | 2000 年代，现为主流（2010 年后新机几乎都是）                            |
| 运行模式  | 16 位实模式，功能有限                | 32/64 位，可用大内存，有驱动与应用环境                                 |
| 分区表   | **MBR**（最大 2 TiB 磁盘，4 个主分区） | **GPT**（支持 \> 2 TiB，128+ 分区）                           |
| 引导方式  | 读取磁盘第一个扇区（MBR，512 字节）里的引导代码 | 读取 **ESP**（EFI 系统分区，FAT32）里的 `.efi` 程序，由 NVRAM 中的启动项指定 |
| 启动项管理 | 靠磁盘顺序                       | NVRAM 中保存多个启动项，可用 `efibootmgr` 管理                      |
| 安全启动  | 无                           | **Secure Boot**：只运行签名的引导程序/驱动                          |
| 图形界面  | 文本                          | 图形化设置界面，支持鼠标                                           |
| 网络启动  | PXE（有限）                     | 原生 PXE、HTTP Boot                                       |
| 兼容模式  | —                           | **CSM**（Compatibility Support Module）可模拟 BIOS 以启动旧系统   |

## BIOS 的引导方式

``` mermaid
flowchart LR
    A["BIOS POST 完成"] --> B["读取启动盘第 1 个扇区 MBR 446 字节引导代码 + 64 字节分区表 + 2 字节签名"]
    B --> C["执行 MBR 中的引导代码（GRUB stage1）"]
    C --> D["加载 GRUB 后续部分 core.img 在 MBR 之后的空隙或 /boot"]
    D --> E["GRUB 读取配置 加载内核"]
```

图中：

  - MBR 仅 512 字节，所以引导过程分阶段：stage1 极小，只负责加载后续更大的阶段。
  - BIOS 不理解文件系统，只能读固定扇区，限制很多（磁盘容量、分区数量）。

## UEFI 的引导方式

``` mermaid
flowchart LR
    A["UEFI 初始化"] --> B["读取 NVRAM 中的启动项 BootOrder 与 Boot0001 等"]
    B --> C["在 ESP 分区的指定路径找到 .efi 程序 如 EFI/ubuntu/shimx64.efi"]
    C --> D["执行该 EFI 应用：GRUB 或 systemd-boot"]
    D --> E["加载内核与 initramfs"]
```

图中：

  - UEFI 理解 FAT 文件系统，所以可以直接从 **ESP** 里读取 `.efi`
    可执行文件；每个系统的引导程序放在各自的目录（`EFI/ubuntu`、`EFI/Microsoft`），互不冲突，**双系统在
    UEFI 下更容易共存**，见 [双系统](0196_Linux_Install_DualBoot.md)。
  - 启动项保存在主板的 **NVRAM** 里，而不是磁盘上；重装系统或换盘后启动项丢失，需要重新创建。
  - 兜底路径：`EFI/BOOT/BOOTX64.EFI` 是可移动介质/无启动项时的默认引导文件。

## 如何判断当前是 UEFI 还是 BIOS

``` bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS        # 存在该目录说明以 UEFI 方式启动
ls /sys/firmware/efi/efivars | head                        # UEFI 变量
sudo efibootmgr -v                                         # 查看启动项（仅 UEFI）
lsblk -f                                                   # 看有没有 vfat 的 ESP 分区
sudo fdisk -l /dev/sda | grep -i 'disklabel'               # gpt 或 dos(MBR)，见 fdisk parted 文章
dmesg | grep -i efi                                        # 见 dmesg 文章
```

## efibootmgr：管理 UEFI 启动项

``` bash
sudo efibootmgr -v                          # 列出启动项与顺序
# BootCurrent: 0001
# BootOrder: 0001,0000,0002
# Boot0001* ubuntu   HD(1,GPT,...)/File(\EFI\ubuntu\shimx64.efi)
sudo efibootmgr -o 0001,0000                # 修改启动顺序
sudo efibootmgr -n 0002                     # 仅下一次从 0002 启动
sudo efibootmgr -b 0003 -B                  # 删除某启动项
sudo efibootmgr -c -d /dev/nvme0n1 -p 1 -L "MyLinux" -l '\EFI\mylinux\grubx64.efi'    # 创建启动项
sudo systemctl reboot --firmware-setup      # 下次重启进入固件设置界面（systemd）
```

用于：Windows 更新后启动项被抢到第一位、系统迁移后恢复启动、多系统调整顺序。

## ESP：EFI 系统分区

| 项目   | 说明                                              |
| ---- | ----------------------------------------------- |
| 文件系统 | FAT32                                           |
| 分区类型 | GPT 类型 `EFI System`（`C12A7328-...`），fdisk 中类型 1 |
| 大小   | 建议 300–512 MiB（多系统可更大）                          |
| 挂载点  | Linux 下通常 `/boot/efi`                           |
| 内容   | `EFI/<厂商>/` 下的各系统引导程序                           |

``` bash
findmnt /boot/efi
ls /boot/efi/EFI
sudo ls /boot/efi/EFI/ubuntu       # grubx64.efi shimx64.efi grub.cfg
```

**不要格式化已有的 ESP**（双系统共用），否则 Windows 等其他系统将无法启动。

## Secure Boot（安全启动）

UEFI 的一项安全特性：固件只允许运行**已签名**、签名被信任的引导程序与驱动，阻止恶意引导程序（bootkit）。

``` mermaid
flowchart TD
    A["UEFI 固件 内置信任的证书 db 与 微软 CA 等"] --> B["验证 shim（由微软签名）"]
    B --> C["shim 验证 GRUB 与内核（由发行版密钥或 MOK 签名）"]
    C --> D["内核验证内核模块签名"]
```

图中：

  - 信任链：固件信任微软（及厂商）证书 → 它签名的 **shim** → shim 信任发行版的密钥（或用户通过 **MOK**
    注册的密钥）→ 签名的 GRUB 与内核 → 内核再验证模块。
  - 主流发行版（Ubuntu、Fedora、Debian）都提供签名的 shim，所以**开启 Secure Boot
    也能正常安装使用**。
  - 第三方内核模块（NVIDIA、VirtualBox、DKMS 构建的模块）、自己编译的内核没有签名，需要**注册 MOK 并签名**，见
    [DKMS](0428_Driver_Module_DKMS.md)、[编译与安装内核](0355_Linux_Kernel_Build.md)。

<!-- end list -->

``` bash
mokutil --sb-state                          # SecureBoot enabled / disabled
mokutil --list-enrolled                      # 已注册的 MOK
sudo mokutil --import mok.der                # 注册新的密钥（重启后在蓝屏界面确认）
sudo apt install sbsigntool                  # 签名工具
```

## 固件相关的常见任务

| 任务             | 做法                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------- |
| 进入固件设置         | 开机按 `Del`/`F2`/`F10`/`Esc`（因厂商而异），或 `systemctl reboot --firmware-setup`                           |
| 选择一次性启动设备      | 开机按 `F12`/`F9`/`Esc` 启动菜单，见 [启动盘制作](0197_Linux_Install_BootUSB.md)                                |
| UEFI 与 BIOS 切换 | 固件设置中启用/关闭 CSM；**切换后已安装的系统可能无法启动**（MBR 与 GPT 的引导方式不同）                                             |
| 更新固件           | `fwupdmgr get-updates && fwupdmgr update`（LVFS，Linux Vendor Firmware Service）                     |
| 恢复丢失的 UEFI 启动项 | 用 Live 盘 `chroot` 后 `grub-install` 或 `efibootmgr -c`，见 [系统恢复与救援模式](0294_Linux_Backup_Recovery.md) |
| MBR ↔ GPT 转换   | `gdisk` 的转换功能或 `sgdisk -g`，**需先备份**，见 [fdisk parted](0259_Tools_OS_fdisk.md)                      |

## 常见问题

1.  **装了 Linux 后 Windows 启动项没了/反之**：启动顺序被改变，进固件设置或用 `efibootmgr -o`
    调整；GRUB 菜单里没有 Windows 见 [双系统](0196_Linux_Install_DualBoot.md)。
2.  **UEFI 机器 U 盘不启动**：选带 "UEFI:" 前缀的启动项；U 盘需是 GPT+ESP 或标准 ISO 混合镜像。
3.  **磁盘 \> 2 TiB 无法使用**：MBR 限制，改用 GPT，见 [大于 2TB
    的磁盘](0099_Ubuntu_Issues_DiskLargerThan2TB.md)。
4.  **Secure Boot 下 NVIDIA 驱动加载失败**：模块未签名，注册 MOK 或关闭 Secure Boot，见
    [NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)。
5.  **`efibootmgr: EFI variables are not supported`**：以 BIOS
    模式启动，或在容器/虚拟机中。
6.  **重装系统后 NVRAM 启动项丢失**：用 `efibootmgr -c` 创建，或把引导程序放到兜底路径
    `EFI/BOOT/BOOTX64.EFI`。

## 相关文章

  - [GRUB](0360_Linux_Boot_GRUB.md)
  - [双系统](0196_Linux_Install_DualBoot.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [initramfs](0361_Linux_Boot_initramfs.md)
