-----

| Title     | Tools OS fdisk                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:35:01Z`                               |
| Updated @ | `2026-11-29T16:35:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/259) |

-----

# fdisk parted

fdisk 和 parted 是 Linux
下对磁盘**分区**的命令行工具。新增硬盘、调整分区或安装系统前后都会用到。**分区操作会破坏数据，操作前确认设备名并备份**。

## 先认识磁盘

``` bash
lsblk                       # 块设备树
lsblk -f                    # 同时显示文件系统、UUID、挂载点
sudo fdisk -l               # 列出所有磁盘的分区表
sudo parted -l              # parted 视角
```

设备命名：

| 名称                    | 含义                                 |
| --------------------- | ---------------------------------- |
| `/dev/sda`、`/dev/sdb` | SATA/USB/SCSI 磁盘；分区是 `sda1`、`sda2` |
| `/dev/nvme0n1`        | NVMe 磁盘；分区是 `nvme0n1p1`            |
| `/dev/vda`            | 虚拟机中的 virtio 磁盘                    |
| `/dev/mmcblk0`        | SD/eMMC；分区是 `mmcblk0p1`            |

## MBR 与 GPT

| 项目     | MBR（msdos）         | GPT                    |
| ------ | ------------------ | ---------------------- |
| 最大磁盘容量 | 2 TiB              | 8 ZiB（实际无限制）           |
| 分区数量   | 4 个主分区（或 3 主 + 扩展） | 默认 128 个               |
| 引导方式   | BIOS               | UEFI（也可与 BIOS 兼容）      |
| 冗余     | 无                  | 头部与尾部各保存一份分区表，带 CRC 校验 |
| 工具     | fdisk、parted       | fdisk（新版）、gdisk、parted |

超过 2 TB 的磁盘必须使用 GPT，见 [大于 2TB
的磁盘](0099_Ubuntu_Issues_DiskLargerThan2TB.md)。

## fdisk：交互式分区

``` bash
sudo fdisk /dev/sdb
```

交互命令：

| 命令  | 作用                                         |
| --- | ------------------------------------------ |
| `m` | 帮助                                         |
| `p` | 打印当前分区表                                    |
| `g` | 创建新的 GPT 分区表                               |
| `o` | 创建新的 MBR 分区表                               |
| `n` | 新建分区                                       |
| `d` | 删除分区                                       |
| `t` | 修改分区类型（如 Linux filesystem、swap、EFI System） |
| `l` | 列出类型                                       |
| `w` | **写入并退出**（此时才真正生效）                         |
| `q` | 不保存退出                                      |

示例：创建一个占满整块盘的 GPT 分区：

``` text
Command (m for help): g
Command (m for help): n
Partition number (1-128, default 1): <回车>
First sector: <回车>
Last sector: <回车>
Command (m for help): p
Command (m for help): w
```

所有修改在 `w` 之前只存在于内存中，随时可以 `q` 放弃。

## parted：脚本化与大磁盘

``` bash
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary ext4 1MiB 100%
sudo parted /dev/sdb --script print
sudo parted /dev/sdb --script resizepart 1 80%
sudo parted -a optimal /dev/sdb mkpart data 0% 50%
```

parted 修改**立即生效**（没有 `w`），所以更要小心。适合写在脚本中批量处理，`--script` 避免交互提示。

## 分区之后的完整流程

``` mermaid
flowchart TD
    A[识别磁盘 lsblk] --> B["创建分区表 GPT 或 MBR"]
    B --> C["创建分区 fdisk / parted"]
    C --> D["让内核重读分区表 partprobe"]
    D --> E["创建文件系统 mkfs.ext4 / mkfs.xfs"]
    E --> F["创建挂载点并挂载 mount"]
    F --> G["写入 /etc/fstab 实现开机自动挂载"]
```

图中：

  - 分区只是划出区域，还不能存文件；必须创建文件系统再挂载。
  - 每一步都有确认命令：`lsblk` 看分区是否出现、`blkid` 看 UUID、`df -h` 看挂载结果。
  - 关键结论：分区 → 格式化 → 挂载 → 写 fstab 是新磁盘上线的固定四步。

<!-- end list -->

``` bash
sudo partprobe /dev/sdb                # 通知内核重读分区表（或 sudo udevadm settle）
sudo mkfs.ext4 -L data /dev/sdb1       # 格式化，见格式化文章
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
sudo blkid /dev/sdb1                   # 获取 UUID，写入 fstab
```

格式化见 [格式化与文件系统类型](0081_FileSystem_Format.md)，挂载与 fstab 见 [mount 与
fstab](0260_Tools_OS_mount.md)、[自动挂载](0097_Ubuntu_AutoMountDisk.md)。

## 对齐

分区起始位置应对齐到 1 MiB（2048 扇区）以获得最佳性能，尤其是 SSD 和 4K 扇区的磁盘。现代 fdisk（默认从 2048
扇区开始）和 `parted -a optimal` 都已处理好，不要手工指定奇怪的起始扇区。

## 备份与恢复分区表

``` bash
sudo sfdisk -d /dev/sda > sda.pt          # 导出分区表
sudo sfdisk /dev/sdb < sda.pt             # 导入到另一块磁盘（克隆分区布局）
sudo sgdisk --backup=gpt.bak /dev/sda     # GPT 备份（gdisk 软件包）
```

## 调整分区大小

扩大分区：先扩分区，再扩文件系统：

``` bash
sudo growpart /dev/sda 1                  # cloud-utils 提供，扩展分区到磁盘末尾
sudo resize2fs /dev/sda1                  # ext4 扩展文件系统（在线可行）
sudo xfs_growfs /                         # xfs 扩展（针对挂载点）
```

缩小分区要先缩小文件系统（ext4 需卸载），风险较高，务必先备份。更灵活的容量管理请使用 [LVM](0131_Linux_LVM.md)。

## 常见问题

1.  **新分区不出现在 `lsblk`**：执行 `partprobe`；仍不出现则重启，或磁盘有分区正在被使用。
2.  **`Partition #1 contains a ... signature` 提示**：磁盘上有旧签名，选择 `Y` 擦除，或先
    `sudo wipefs -a /dev/sdb`。
3.  **选错了设备**：写入前反复核对 `lsblk` 的容量和型号；对可移动设备尤其谨慎。
4.  **分区表损坏**：用 `gdisk` 的恢复功能或 `testdisk`。
5.  **UEFI 机器需要 ESP**：EFI 系统分区（FAT32，约 512 MB，类型 EFI System），见
    [双系统](0196_Linux_Install_DualBoot.md)。
6.  **SSD 与 HDD 的差异**：对分区本身无影响，对齐与 TRIM 设置（`fstrim`）才有区别。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [LVM](0131_Linux_LVM.md)
  - [大于 2TB 的磁盘](0099_Ubuntu_Issues_DiskLargerThan2TB.md)
