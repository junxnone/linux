-----

| Title     | Linux Boot GRUB                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:39Z`                               |
| Updated @ | `2026-11-29T17:42:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/360) |

-----

# GRUB

GRUB（GRand Unified Bootloader，现为 **GRUB 2**）是 Linux
最常用的**引导加载器**：固件（[UEFI/BIOS](0359_Linux_Boot_UEFI.md)）把控制权交给它，它负责显示启动菜单、让你选择内核/系统、向内核传递[启动参数](0356_Linux_Kernel_Cmdline.md)、加载内核与
[initramfs](0361_Linux_Boot_initramfs.md)，然后跳转到内核。它也能引导 Windows
等其他系统，所以是[双系统](0196_Linux_Install_DualBoot.md)的核心。

## GRUB 的位置与结构

``` mermaid
flowchart TD
    F["固件 UEFI 或 BIOS"] --> S["UEFI：ESP 中的 shimx64.efi 与 grubx64.efi；BIOS：MBR 中的 boot.img 与 core.img"]
    S --> C["读取配置 /boot/grub/grub.cfg"]
    C --> M["显示菜单 menuentry"]
    M --> K["加载 /boot/vmlinuz-... 与 initrd.img-..."]
    K --> L["把控制权交给内核 并传入命令行参数"]
```

图中：

  - 固件找到并执行 GRUB 的 EFI 程序（UEFI）或 MBR 引导代码（BIOS），GRUB 再读取**配置文件**生成菜单。
  - 选中某项后，GRUB 加载内核映像和 initramfs 到内存，设置命令行，跳转到内核入口。
  - 关键结论：GRUB 本身是一个**小型操作系统**，有自己的驱动（读文件系统）、命令行与脚本语言。

| 路径                                                                    | 内容                                                               |
| --------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `/boot/grub/grub.cfg`（Debian/Ubuntu）、`/boot/grub2/grub.cfg`（RedHat 系） | **生成的**最终配置，不要手工编辑                                               |
| `/etc/default/grub`                                                   | 用户可编辑的**全局设置**                                                   |
| `/etc/grub.d/`                                                        | 生成配置的脚本：`10_linux`（内核项）、`30_os-prober`（探测其他系统）、`40_custom`（自定义项） |
| `/boot/efi/EFI/<名>/`                                                  | UEFI 下 GRUB 程序与 `grub.cfg` 引子所在的 ESP                             |
| `/boot/vmlinuz-*`、`/boot/initrd.img-*`                                | 内核与 initramfs                                                    |

## 配置流程

**不要直接编辑 `grub.cfg`**（下次 `update-grub` 或内核更新会被覆盖）。正确做法：修改
`/etc/default/grub` 或 `/etc/grub.d/`，再生成：

``` bash
sudo vim /etc/default/grub
sudo update-grub                    # Debian/Ubuntu：等价 grub-mkconfig -o /boot/grub/grub.cfg
# RedHat 系：
sudo grub2-mkconfig -o /boot/grub2/grub.cfg           # BIOS
sudo grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg  # UEFI（路径视版本）
```

### /etc/default/grub 常用设置

``` text
GRUB_DEFAULT=0                          # 默认启动项：编号、"saved"（记住上次）、或菜单标题
GRUB_SAVEDEFAULT=true                   # 配合 GRUB_DEFAULT=saved，记住上次选择
GRUB_TIMEOUT_STYLE=menu                 # menu 总是显示菜单；hidden 隐藏
GRUB_TIMEOUT=5                          # 菜单等待秒数（0 立即启动，-1 一直等待）
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"      # 普通启动项的内核参数，见 内核启动参数
GRUB_CMDLINE_LINUX=""                          # 所有项（含恢复模式）的内核参数
GRUB_DISABLE_OS_PROBER=false            # 启用 os-prober 探测 Windows 等（较新版本默认禁用）
GRUB_GFXMODE=1920x1080                  # 菜单分辨率
GRUB_TERMINAL=console                   # 终端：console / serial（串口服务器）
GRUB_SERIAL_COMMAND="serial --unit=0 --speed=115200"
GRUB_DISABLE_RECOVERY="true"            # 不生成"恢复模式"项
```

`GRUB_DEFAULT` 例子：

| 写法                                      | 含义                                       |
| --------------------------------------- | ---------------------------------------- |
| `0`                                     | 第一项                                      |
| `"1>2"`                                 | 第 2 个子菜单（Advanced options）的第 3 项（从 0 计数） |
| `saved`                                 | 使用 `grub-set-default`/`grub-reboot` 设置的项 |
| `"Ubuntu, with Linux 6.8.0-45-generic"` | 按菜单标题匹配                                  |

``` bash
sudo grub-set-default 0                 # 永久设置默认项（需 GRUB_DEFAULT=saved）
sudo grub-reboot 2                      # 仅下次启动使用第 3 项，之后恢复，便于测试新内核
sudo grub-mkconfig 2>&1 | head          # 预览生成过程，不写入
grep -E "^menuentry|^submenu" /boot/grub/grub.cfg | cut -d"'" -f2   # 列出菜单项，见 grep 文章
```

设置默认内核见 [设置默认内核](0114_Ubuntu_SetDefaultKernel.md)。

## 启动时手动编辑与命令行

在 GRUB 菜单上：

| 按键    | 作用                                                                                          |
| ----- | ------------------------------------------------------------------------------------------- |
| `e`   | 编辑当前项（临时修改，如添加 `nomodeset`、`init=/bin/bash`、`systemd.unit=rescue.target`），`Ctrl+X`/`F10` 启动 |
| `c`   | 进入 **GRUB 命令行**，可手动引导                                                                       |
| `Esc` | 取消编辑，返回菜单                                                                                   |

### GRUB 命令行手动引导（救命技巧）

菜单丢失、`grub.cfg` 损坏时，进入 `grub>` 命令行：

``` text
grub> ls                                   # 列出磁盘分区 (hd0) (hd0,gpt1) (hd0,gpt2)
grub> ls (hd0,gpt2)/                       # 查看分区内容，找到 /boot 或 vmlinuz
grub> set root=(hd0,gpt2)
grub> linux /boot/vmlinuz-6.8.0-45-generic root=/dev/nvme0n1p2 ro
grub> initrd /boot/initrd.img-6.8.0-45-generic
grub> boot
```

如果只是 `grub rescue>` 提示（找不到 `normal.mod`），则：

``` text
grub rescue> set prefix=(hd0,gpt2)/boot/grub
grub rescue> set root=(hd0,gpt2)
grub rescue> insmod normal
grub rescue> normal
```

启动进入系统后，运行 `sudo update-grub && sudo grub-install` 修复，见
[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 安装与修复

``` bash
# UEFI
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
# BIOS（传统）
sudo grub-install /dev/sda                       # 安装到整个磁盘（MBR），不是分区
sudo update-grub
```

在 Live U 盘救援时需要 `chroot` 到原系统再执行，步骤见
[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 多系统与 os-prober

``` bash
sudo apt install os-prober
sudo vim /etc/default/grub                       # 设置 GRUB_DISABLE_OS_PROBER=false
sudo os-prober                                   # 探测其他系统
sudo update-grub                                 # 菜单中出现 "Windows Boot Manager"
```

不同系统用各自的引导程序（Windows 在 ESP 的 `EFI/Microsoft/`），GRUB
菜单项的作用是\*\*链式加载（chainload）\*\*它。详见
[双系统](0196_Linux_Install_DualBoot.md)。

## 自定义菜单项

在 `/etc/grub.d/40_custom` 中添加（该文件不会被覆盖）：

``` text
menuentry "Ubuntu (自定义启动参数)" {
    insmod part_gpt
    insmod ext2
    search --no-floppy --fs-uuid --set=root 1a2b3c4d-...
    linux /boot/vmlinuz-6.8.0-45-generic root=UUID=1a2b3c4d-... ro quiet nomodeset
    initrd /boot/initrd.img-6.8.0-45-generic
}
```

然后 `sudo update-grub`。

## 密码保护

防止他人在启动时修改参数（如 `init=/bin/bash`）：

``` bash
grub-mkpasswd-pbkdf2                              # 生成哈希
# 在 /etc/grub.d/40_custom 末尾：
#   set superusers="admin"
#   password_pbkdf2 admin grub.pbkdf2.sha512.10000.XXXX
sudo update-grub
```

这与 [LUKS 磁盘加密](0264_FileSystem_LUKS.md) 等配合才能真正防止物理访问下的篡改，见
[系统加固](0290_Security_Hardening.md)。

## GRUB 与 systemd-boot

| 对比 | GRUB                 | systemd-boot                  |
| -- | -------------------- | ----------------------------- |
| 范围 | BIOS 与 UEFI          | 仅 UEFI                        |
| 功能 | 强大：脚本、多文件系统驱动、命令行、主题 | 极简：读取 ESP 上的配置条目              |
| 配置 | 脚本生成 `grub.cfg`      | `loader/entries/*.conf` 简单文本  |
| 适合 | 通用、多系统、复杂场景          | 简洁快速的 UEFI 系统（Fedora、Arch 可选） |

## 常见问题

1.  **改了 `/etc/default/grub` 不生效**：忘记 `update-grub`；被
    `/etc/default/grub.d/*.cfg` 覆盖。
2.  **菜单不显示直接启动**：`GRUB_TIMEOUT_STYLE=hidden`，改成 `menu`，或启动时按住
    `Shift`/`Esc`。
3.  **进入 `grub rescue>`**：找不到 `/boot/grub`（分区变化/磁盘被改动），按上文手动引导并修复。
4.  **更新内核后启动项太多**：卸载旧内核，见 [编译与安装内核](0355_Linux_Kernel_Build.md)。
5.  **UEFI 下 `grub-install` 报 `EFI variables are not supported`**：以 BIOS
    模式启动 Live 盘了，需用 UEFI 模式启动，见 [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)。
6.  **Secure Boot 下自定义内核无法启动**：需要签名，见 UEFI 文章。

## 相关文章

  - [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
  - [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)
  - [设置默认内核](0114_Ubuntu_SetDefaultKernel.md)
