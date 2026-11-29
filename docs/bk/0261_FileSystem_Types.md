-----

| Title     | FileSystem Types                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:35:12Z`                               |
| Updated @ | `2026-11-29T16:35:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/261) |

-----

# ext4 xfs btrfs

Linux 支持多种本地文件系统，最常用的三个是 **ext4**、**XFS** 和 **Btrfs**。选哪个取决于工作负载：稳妥通用选
ext4，大文件和高并发选 XFS，需要快照、校验和压缩选 Btrfs。更概念性的介绍见 [File
System](0064_FileSystem.md)，格式化命令见
[格式化与文件系统类型](0081_FileSystem_Format.md)。

## 对比

| 特性      | ext4               | XFS                  | Btrfs                         |
| ------- | ------------------ | -------------------- | ----------------------------- |
| 成熟度     | 非常成熟，Linux 事实标准    | 成熟，RHEL 默认           | 较新，SUSE/Fedora 默认，持续演进        |
| 最大文件系统  | 1 EiB（常用 16 TiB 内） | 8 EiB                | 16 EiB                        |
| 最大文件    | 16 TiB             | 8 EiB                | 16 EiB                        |
| 日志      | 元数据日志（可选数据日志）      | 元数据日志                | 写时复制（COW），无传统日志               |
| 在线扩容    | 支持                 | 支持                   | 支持                            |
| 缩小      | 支持（需卸载）            | **不支持**              | 支持（在线）                        |
| 快照      | 否（依赖 LVM）          | 否（依赖 LVM；reflink 复制） | **原生支持**，子卷 + 快照              |
| 数据校验和   | 否（仅元数据校验）          | 元数据校验                | **数据与元数据校验和**，可发现静默损坏         |
| 压缩      | 否                  | 否                    | 支持（zstd、lzo）                  |
| 内置 RAID | 否                  | 否                    | 支持（RAID 0/1/10；RAID5/6 不稳定）   |
| 小文件性能   | 好                  | 一般                   | 一般                            |
| 大文件/并发写 | 好                  | **很好**               | 好                             |
| 碎片整理    | `e4defrag`         | `xfs_fsr`            | `btrfs filesystem defragment` |

表后说明：ext4 缩小需先卸载并 `resize2fs`；XFS 只能扩不能缩；Btrfs 的 RAID5/6
模式官方仍提示有风险，生产数据不建议使用。

## 选型指南

``` mermaid
flowchart TD
    A[选择文件系统] --> B{需要快照 校验和 压缩}
    B -->|是| C[Btrfs]
    B -->|否| D{大文件 高并发 超大容量}
    D -->|是| E[XFS]
    D -->|否| F[ext4]
    C --> G{需要最稳的数据安全}
    G -->|是| H[ext4 或 XFS + LVM 快照 + 备份]
```

图中：

  - 默认答案是 ext4：兼容性最好、工具齐全、行为可预测。
  - 数据库、视频、对象存储等大文件工作负载常选 XFS；它的缩小限制要在规划容量时考虑。
  - 需要整盘快照、回滚（如系统升级前）、去重和压缩时选 Btrfs；若追求极致稳妥，选 ext4/XFS 并配合
    [LVM](0131_Linux_LVM.md) 快照与备份。

## ext4

``` bash
sudo mkfs.ext4 -L data /dev/sdb1
sudo tune2fs -l /dev/sdb1                 # 查看超级块信息
sudo tune2fs -m 1 /dev/sdb1               # 保留块比例改为 1%（数据盘可降低，默认 5%）
sudo e2fsck -f /dev/sdb1                  # 检查修复（需卸载）
sudo resize2fs /dev/sdb1                  # 扩展；缩小需 resize2fs /dev/sdb1 100G 并先卸载
sudo e4defrag /data                       # 碎片整理（很少需要）
```

特点：基于 ext3 演进，使用 extent 提高大文件效率，延迟分配，日志保证崩溃后元数据一致。inode
数量在**格式化时确定**（`-i`/`-N` 参数），小文件特别多的场景要预留足够的 inode，见
[du df](0226_Tools_File_DiskUsage.md)。

## XFS

``` bash
sudo mkfs.xfs -L data /dev/sdb1
sudo xfs_info /data                       # 查看信息（参数是挂载点）
sudo xfs_growfs /data                     # 在线扩展
sudo xfs_repair /dev/sdb1                 # 修复（需卸载）
sudo xfs_fsr /data                        # 碎片整理
xfs_quota -x -c 'report' /data            # 配额，见 quota 文章
```

特点：分配组（allocation group）设计使并行 I/O 扩展性好；inode
动态分配，几乎不会耗尽；**无法缩小**；发生严重损坏时
`xfs_repair` 通常比 `e2fsck` 更严格，备份仍然重要。

## Btrfs

``` bash
sudo mkfs.btrfs -L data /dev/sdb1
sudo mount -o compress=zstd,noatime /dev/sdb1 /data
sudo btrfs subvolume create /data/@home           # 子卷
sudo btrfs subvolume snapshot /data/@home /data/@home-snap-$(date +%F)   # 快照
sudo btrfs subvolume list /data
sudo btrfs filesystem usage /data                 # 用量（df 对 Btrfs 不准确）
sudo btrfs scrub start /data                      # 全盘校验，发现并修复静默损坏
sudo btrfs balance start -dusage=50 /data         # 重新平衡数据块
```

特点：写时复制（COW）意味着快照几乎瞬间完成且占用极小；校验和能发现数据损坏；多设备直接组
RAID。代价：数据库等大量随机覆盖写的负载会产生碎片（可对这类目录关闭
COW：`chattr +C`）；`df` 显示的容量需要用 btrfs 自己的命令理解。

Ubuntu、Fedora 等发行版用 Btrfs 子卷布局配合 Timeshift/snapper 实现系统回滚，见
[快照](0293_Linux_Backup_Snapshot.md)。

## 其他文件系统

| 文件系统                  | 说明                                                            |
| --------------------- | ------------------------------------------------------------- |
| ZFS                   | 功能丰富的 COW 文件系统，许可证与内核不兼容，作为模块使用（OpenZFS）                      |
| F2FS                  | 为闪存（手机、SSD）设计                                                 |
| vfat / exFAT          | 跨平台 U 盘，无 Unix 权限，exFAT 支持大文件                                 |
| NTFS（ntfs-3g / ntfs3） | 读写 Windows 分区                                                 |
| tmpfs                 | 内存文件系统，见 [mount 与 fstab](0260_Tools_OS_mount.md)              |
| overlayfs             | 分层文件系统，容器镜像使用，见 [镜像与容器](0296_Linux_Container_Docker_Image.md) |

## 查看当前文件系统

``` bash
df -hT
lsblk -f
findmnt -no FSTYPE /
sudo blkid /dev/sda1
```

## 常见问题

1.  **文件系统用到 100% 前就性能下降**：碎片和空间分配紧张，保留 10–20% 余量。
2.  **XFS 想缩小**：只能备份 → 重新格式化 → 恢复，规划时留好余量；若可能缩小，用 ext4 或 LVM。
3.  **Btrfs 显示"满了"但 `df` 还有空间**：元数据块耗尽，执行 `btrfs balance`，见 `btrfs
    filesystem usage`。
4.  **ext4 inode 耗尽**：`df -i` 查看，重新格式化时用 `mkfs.ext4 -i 8192` 增加 inode 数。
5.  **转换文件系统**：ext4 → Btrfs 可用 `btrfs-convert`，但风险高；更稳妥的是新建并迁移数据。
6.  **想要快照又选了 ext4/XFS**：用 [LVM](0131_Linux_LVM.md) 快照。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [格式化与文件系统类型](0081_FileSystem_Format.md)
  - [fdisk parted](0259_Tools_OS_fdisk.md)
  - [ext4 实现](0394_Linux_Kernel_ext4.md)
