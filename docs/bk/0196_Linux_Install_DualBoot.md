-----

| Title     | Linux Install DualBoot                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:25Z`                               |
| Updated @ | `2026-11-29T16:04:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/196) |

-----

# 双系统

双系统指在同一台电脑的物理硬盘上并存 Windows 和
Linux，开机时通过引导程序选择进入哪一个。性能无损，但涉及分区和引导，有数据风险，**操作前先备份**。

## 前置知识

| 概念          | 说明                                                  |
| ----------- | --------------------------------------------------- |
| BIOS / UEFI | 固件。新机器基本是 UEFI，从 EFI 系统分区（ESP）读取引导程序                |
| MBR / GPT   | 分区表格式。UEFI 配 GPT；传统 BIOS 配 MBR                      |
| ESP         | EFI System Partition，FAT32，通常 100–500 MB，存放各系统的引导文件 |
| GRUB        | 常用的 Linux 引导管理器，可列出多个系统供选择，见后续 GRUB 文章              |
| Secure Boot | 只允许签名的引导程序，主流发行版的 shim 已支持                          |

## 安装流程

下图展示典型的双系统安装步骤。

``` mermaid
flowchart TD
    A[备份重要数据] --> B[在 Windows 中压缩出空闲空间]
    B --> C[关闭快速启动与 BitLocker 或保存恢复密钥]
    C --> D[制作启动盘并从 U 盘启动]
    D --> E[安装程序选择与 Windows 共存]
    E --> F[分区：根分区 / swap / 复用 ESP]
    F --> G[安装 GRUB 到 ESP]
    G --> H[重启，在 GRUB 菜单选择系统]
```

图中：

  - 步骤 B：在 Windows"磁盘管理"中对 C 盘"压缩卷"，腾出 50 GB 以上的"未分配"空间，不要创建新分区。
  - 步骤 C：Windows 的"快速启动"会让 NTFS 处于休眠状态，Linux 挂载时会被只读或损坏，需要先关闭；BitLocker
    开启的机器要先备份恢复密钥，因为引导变化可能触发恢复。
  - 步骤 F：UEFI 系统**复用已有 ESP**，挂载点 `/boot/efi`，不要格式化它，否则 Windows 无法启动。
  - 步骤 D 参见 [启动盘制作](0197_Linux_Install_BootUSB.md)。

## 分区建议

| 分区       | 大小            | 文件系统  | 挂载点           |
| -------- | ------------- | ----- | ------------- |
| ESP（复用）  | 已有            | FAT32 | `/boot/efi`   |
| 根分区      | ≥ 30 GB       | ext4  | `/`           |
| 家目录（可选）  | 剩余            | ext4  | `/home`       |
| swap（可选） | 与内存相当或 2–8 GB | swap  | 无，也可用 swap 文件 |

文件系统选择见 [格式化与文件系统类型](0081_FileSystem_Format.md)；swap 参见 [增加
Swap](0083_Ubuntu_IncreaseSwap.md)。

## 安装后检查

``` bash
efibootmgr -v          # 查看 UEFI 启动项
lsblk -f               # 分区与文件系统
sudo os-prober         # 探测其他系统
sudo update-grub       # 重新生成 GRUB 菜单（Debian 系）
```

## 常见问题

1.  **GRUB 菜单里没有 Windows**：运行 `sudo os-prober` 并 `sudo
    update-grub`；较新发行版默认禁用 os-prober，需在 `/etc/default/grub`
    设置 `GRUB_DISABLE_OS_PROBER=false`。
2.  **更新 Windows 后直接进了 Windows**：Windows 把自己的启动项排到最前。进入 BIOS 把 ubuntu /
    GRUB 调到第一位，或用 `efibootmgr -o` 调整顺序。
3.  **两个系统时间不一致**：Windows 把硬件时钟当本地时间，Linux 当 UTC。可让 Linux
    使用本地时间：`timedatectl set-local-rtc 1`。
4.  **完全进不了系统**：用启动盘进入 Live 环境，挂载分区后用 chroot 修复 GRUB（见
    [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)）。
5.  **Linux 访问 Windows 分区**：NTFS 可读写挂载（`ntfs-3g`），但 Windows
    休眠或快速启动时不要写入。

## 替代方案

如果不想动分区，可选 [虚拟机安装](0194_Linux_Install_VM.md) 或
[WSL](0195_Linux_Install_WSL.md)。

## 相关文章

  - [安装桌面](0094_Ubuntu_InstallDesktop.md)
  - [大于 2TB 的磁盘](0099_Ubuntu_Issues_DiskLargerThan2TB.md)
  - [File System](0064_FileSystem.md)
