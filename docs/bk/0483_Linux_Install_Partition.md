-----

| Title     | Linux Install Partition                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:46:55Z`                               |
| Updated @ | `2026-12-06T02:46:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/483) |

-----

# 磁盘分区方案

安装 Linux
时需要决定如何划分磁盘。好的分区方案兼顾**启动方式（UEFI/BIOS）**、**可维护性**与**数据隔离**。文件系统类型见
[ext4 xfs btrfs](0261_FileSystem_Types.md)，分区命令见 [fdisk
parted](0259_Tools_OS_fdisk.md)。

## 分区表类型

| 类型  | 最大容量    | 分区数          | 启动方式                       |
| --- | ------- | ------------ | -------------------------- |
| MBR | 2 TB    | 4 主分区（可扩展分区） | BIOS（Legacy）               |
| GPT | 远超 2 TB | 默认 128       | UEFI（BIOS 需 bios\_grub 分区） |

新机器优先 GPT + UEFI；大于 2 TB 的磁盘必须用 GPT，见 [大于 2TB
的磁盘](0099_Ubuntu_Issues_DiskLargerThan2TB.md)。

## 常见方案

| 挂载点         | 建议大小                  | 说明                                                |
| ----------- | --------------------- | ------------------------------------------------- |
| `/boot/efi` | 512 MB，FAT32          | UEFI 的 ESP 分区                                     |
| `/boot`     | 1 GB，ext4             | 内核与 initramfs，可选                                  |
| `/`         | 30–100 GB             | 系统与软件                                             |
| `/home`     | 剩余空间                  | 用户数据，重装系统时可保留                                     |
| swap        | 内存的 0.5–1 倍，或 swap 文件 | 休眠需 ≥ 内存，见 [增加 Swap](0083_Ubuntu_IncreaseSwap.md) |
| `/var`      | 服务器单独分                | 日志、数据库，避免写满拖垮根分区                                  |

表中大小是常见经验值，不是硬性要求。

## 方案选择

``` mermaid
flowchart TD
    A["新装机"] --> B{"桌面还是服务器"}
    B -->|桌面| C["ESP + / + /home 单分区简单"]
    B -->|服务器| D["ESP + /boot + LVM"]
    D --> E["LVM 内再分 / /var /data 便于在线扩容"]
    B -->|多系统| F["保留 Windows 分区 单独 Linux 分区"]
```

图中：服务器使用 [LVM](0131_Linux_LVM.md) 可在线扩容；多系统见
[双系统](0196_Linux_Install_DualBoot.md)。

## 对齐与实践

  - 分区起点按 1 MiB 对齐（现代工具默认），SSD 与 4K 扇区磁盘才不会性能下降。
  - 使用 `lsblk -f` 检查结果，`blkid` 查看 UUID，`/etc/fstab` 用 UUID 挂载。
  - 加密可选 LUKS，见 [LUKS](0264_FileSystem_LUKS.md)。

<!-- end list -->

``` bash
lsblk -f
sudo parted /dev/sdb mklabel gpt
sudo parted /dev/sdb mkpart data ext4 1MiB 100%
sudo mkfs.ext4 /dev/sdb1
```

## Reference

  - [Ubuntu 安装文档 - 分区](https://ubuntu.com/server/docs/install/storage)
  - [ArchWiki
    Partitioning](https://wiki.archlinux.org/title/Partitioning)
