-----

| Title     | Linux Boot SystemdBoot                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:33Z`                               |
| Updated @ | `2026-12-07T03:40:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/706) |

-----

# systemd-boot

**systemd-boot**（原 gummiboot）是仅支持 **UEFI** 的简单引导管理器：体积小、配置是几个文本文件，直接从
**ESP** 加载内核与 initrd。与功能庞大的 [GRUB](0360_Linux_Boot_GRUB.md)
相比，更简单、更快、更好审计，Arch、Pop\!\_OS、Fedora（可选）等使用。

## 对比 GRUB

| 项目          | systemd-boot                            | GRUB                 |
| ----------- | --------------------------------------- | -------------------- |
| 固件          | 仅 UEFI                                  | BIOS + UEFI          |
| 配置          | `loader.conf` + `entries/*.conf`（BLS）   | `grub.cfg`（脚本，自动生成）  |
| 文件系统支持      | 只读 ESP（FAT）；内核/initrd 需在 ESP 或 XBOOTLDR | 支持 ext4、btrfs、LUKS 等 |
| 功能          | 菜单、编辑参数、倒计时                             | 脚本、网络、多种模块           |
| 复杂度/攻击面     | 小                                       | 大                    |
| Secure Boot | 支持（需签名）                                 | 支持（shim）             |

## 安装与管理

``` bash
bootctl status                                    # 当前引导状态
sudo bootctl install                              # 安装到 ESP（/boot/efi 或 /efi）
sudo bootctl update ; sudo bootctl remove
bootctl list                                      # 启动项
sudo bootctl set-default arch.conf
bootctl set-oneshot linux-fallback.conf           # 只下一次生效
```

ESP 目录：

``` text
/boot/efi/EFI/systemd/systemd-bootx64.efi
/boot/efi/EFI/BOOT/BOOTX64.EFI
/boot/efi/loader/loader.conf
/boot/efi/loader/entries/arch.conf
/boot/efi/vmlinuz-linux  initramfs-linux.img
```

## 配置

``` text
# loader/loader.conf
default  arch.conf
timeout  3
console-mode max
editor   no                  # 禁止在启动菜单修改参数（安全）
```

``` text
# loader/entries/arch.conf
title   Arch Linux
linux   /vmlinuz-linux
initrd  /intel-ucode.img
initrd  /initramfs-linux.img
options root=UUID=xxxx-xxxx rw quiet loglevel=3
```

`options` 即内核参数，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)；微码
`intel-ucode.img` 放在 initrd 之前。

## 内核更新

BLS（Boot Loader Specification）+ `kernel-install`：新内核安装时自动在 `entries/`
创建条目（Fedora、Ubuntu 的 `systemd-boot` 包）。或使用
**UKI（统一内核镜像）**：把内核、initrd、cmdline 打包成单个签名 EFI
文件，放到 `EFI/Linux/`，bootctl 自动发现。

``` bash
ukify build --linux=/boot/vmlinuz --initrd=/boot/initrd.img --cmdline='root=UUID=... quiet' --output=linux.efi
```

UKI 配合 TPM 与 Secure Boot，见 [Secure Boot 与
MOK](0707_Linux_Boot_SecureBoot.md)、[TPM
与度量启动](0777_Linux_Kernel_TPM.md)。

## 启动流程

``` mermaid
flowchart LR
    A["UEFI 固件"] --> B["启动项 指向 systemd-bootx64.efi"]
    B --> C["读 loader.conf 与 entries"]
    C --> D["显示菜单 倒计时"]
    D --> E["加载 内核 initrd 或 UKI 并 EFI stub 启动"]
    E --> F["内核 initramfs"]
```

图中：内核本身是 **EFI stub**，可被 UEFI 直接执行，所以引导管理器只需要把它和 initrd 加载起来，流程比 GRUB
少一层。

## 故障

  - 找不到启动项：`efibootmgr -v` 检查 NVRAM；确认 ESP 已挂载并执行 `bootctl install`。
  - 内核不在 ESP：挂载 ESP 到 `/boot`，或使用 XBOOTLDR 分区。
  - 启动整体问题参见 [启动失败救援案例](0696_Linux_Perf_CaseBootRescue.md)。

## Reference

  - [systemd-boot
    文档](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html)
  - [Boot Loader
    Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
