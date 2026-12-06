-----

| Title     | FileSystem fsck                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:45Z`                               |
| Updated @ | `2026-12-06T03:08:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/572) |

-----

# fsck 文件系统修复

断电、内核崩溃或磁盘故障后，文件系统元数据可能不一致。`fsck`（file system
check）扫描并修复这些问题。**只能对未挂载（或只读挂载）的文件系统运行**，在线运行会造成更严重的损坏。

## 基本用法

``` bash
sudo umount /dev/sdb1
sudo fsck -n /dev/sdb1              # 只检查不修复（dry run）
sudo fsck -f /dev/sdb1              # 强制检查，即使标记为 clean
sudo fsck -fy /dev/sdb1             # 自动回答 yes 修复
sudo fsck -fp /dev/sdb1             # 自动修复"安全"问题（preen）
sudo fsck -A -R -t ext4             # 检查 fstab 里所有 ext4（跳过根）
```

`fsck` 是前端，实际调用 `fsck.ext4`（e2fsck）、`fsck.xfs`、`fsck.vfat`、`btrfs check`
等。

| 文件系统      | 命令                                              |
| --------- | ----------------------------------------------- |
| ext2/3/4  | `e2fsck -f /dev/sdX`                            |
| XFS       | `xfs_repair /dev/sdX`（先 `xfs_repair -n`）        |
| Btrfs     | `btrfs check`（谨慎，`--repair` 最后手段）、`btrfs scrub` |
| FAT/exFAT | `fsck.vfat -a`、`fsck.exfat`                     |
| NTFS      | `ntfsfix`（有限）                                   |

## 检查流程（e2fsck 的五个阶段）

``` mermaid
flowchart TD
    A["Pass 1 检查 inode 块 大小"] --> B["Pass 2 检查目录结构"]
    B --> C["Pass 3 检查目录连通性 lost+found"]
    C --> D["Pass 4 检查引用计数"]
    D --> E["Pass 5 检查块与 inode 位图 汇总"]
```

图中：e2fsck 依次验证 inode、目录、连通性、链接计数、位图；无法归属的文件碎片会放进 `lost+found`。

## 根分区如何检查

根分区无法卸载，方法：

``` bash
sudo touch /forcefsck                      # 旧系统：下次启动强制
sudo tune2fs -c 20 /dev/sda2               # ext4：每挂载 20 次检查一次
# 内核参数：fsck.mode=force fsck.repair=yes
```

或者进入救援模式 / Live USB 后在未挂载状态检查，见
[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。systemd
在启动时调用 `systemd-fsck@.service`，是否检查由 `/etc/fstab` 第六列（pass）决定：根
1、其他 2、不检查 0。

## 日志文件系统

ext4、XFS、Btrfs 有**日志/COW**，断电后只需重放日志，很快完成，不需要整盘扫描。需要完整 `fsck`
的情况是日志也损坏、检测到硬件错误或内核报 `EXT4-fs error`。

## 修复前的安全措施

1.  **先备份或克隆**，修复可能删除受损数据，见 [磁盘克隆与镜像](0571_FileSystem_Clone.md)。
2.  先用 `-n` 看看有多少问题；错误很多往往是硬件问题。
3.  检查 `smartctl -a /dev/sdX`，坏盘修复没意义。
4.  在镜像文件上演练：`e2fsck -fn disk.img`。

<!-- end list -->

``` bash
sudo dmesg | grep -iE 'ext4|xfs|I/O error'
sudo debugfs -R 'stat <12>' /dev/sdb1         # 查看 inode
sudo e2fsck -b 32768 /dev/sdb1                # 使用备份超级块
```

## 恢复被删文件

`fsck` 不是恢复工具，误删可用 `extundelete`、`photorec`、`testdisk`，但越早越好、且不能往该盘写入。

## Reference

  - `man fsck`、`man e2fsck`、`man xfs_repair`
