-----

| Title     | FileSystem Btrfs Snapshot                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:09Z`                               |
| Updated @ | `2026-12-06T03:08:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/567) |

-----

# Btrfs 子卷与快照

Btrfs
是写时复制（COW）文件系统，内置**子卷（subvolume）、快照（snapshot）、校验和、压缩、RAID、send/receive**。其中子卷与快照使"回滚系统、秒级备份"成为可能。文件系统比较见
[ext4 xfs btrfs](0261_FileSystem_Types.md)。

## 概念

| 概念            | 说明                          |
| ------------- | --------------------------- |
| 子卷            | 可单独挂载的文件树，看起来像目录            |
| 快照            | 某一时刻的子卷副本，**瞬间完成，初始不占额外空间** |
| 只读快照          | `-r` 创建，适合备份与 send          |
| COW           | 修改数据时写新块，旧块被快照继续引用          |
| `@` / `@home` | 常见布局：根与家目录分别为子卷             |

## 基本命令

``` bash
sudo mkfs.btrfs -L data /dev/sdb1
sudo mount /dev/sdb1 /mnt
sudo btrfs subvolume create /mnt/@data
sudo btrfs subvolume list /mnt
sudo btrfs subvolume snapshot /mnt/@data /mnt/@data_snap_$(date +%F)       # 可写快照
sudo btrfs subvolume snapshot -r /mnt/@data /mnt/snap_ro                    # 只读快照
sudo btrfs subvolume delete /mnt/snap_ro
sudo mount -o subvol=@data /dev/sdb1 /srv/data                              # 挂载子卷
```

`/etc/fstab`：

``` text
UUID=xxxx  /srv/data  btrfs  subvol=@data,compress=zstd:3,noatime  0 0
```

## 回滚根文件系统

``` mermaid
flowchart TD
    A["系统布局 @ 作为根 @home"] --> B["升级前 创建只读快照 @snap-before"]
    B --> C["升级出现问题"]
    C --> D["把 @snap-before 快照为新的 @ 并设为默认子卷"]
    D --> E["重启 回到升级前状态"]
```

图中：快照是子卷，所以回滚就是"换一个子卷当根"；Snapper、Timeshift 把这个过程自动化，并与 [apt 钩子或
zypper](0500_Linux_Software_zypper.md) 联动。

## send / receive：增量备份

``` bash
sudo btrfs subvolume snapshot -r /data /data/.snap/1
sudo btrfs send /data/.snap/1 | ssh backup 'btrfs receive /backup'
sudo btrfs subvolume snapshot -r /data /data/.snap/2
sudo btrfs send -p /data/.snap/1 /data/.snap/2 | ssh backup 'btrfs receive /backup'   # 只发送差异
```

## 维护

``` bash
sudo btrfs filesystem usage /mnt            # 真实空间使用
sudo btrfs scrub start /mnt                 # 校验数据
sudo btrfs balance start -dusage=50 /mnt    # 重平衡
sudo btrfs filesystem defragment -r -czstd /data
btrfs filesystem du -s /data                # 考虑共享块的占用
```

## 注意

  - `df` 在 Btrfs 上不准，用 `btrfs filesystem usage`。
  - 数据库、虚拟机镜像建议关闭 COW：`chattr +C dir`（见
    [chattr](0491_Linux_Permission_chattr.md)）。
  - 快照不是备份：与原数据在同一块磁盘，需配合 send/receive 到其它设备，见
    [快照](0293_Linux_Backup_Snapshot.md)。
  - RAID5/6 模式至今仍不推荐用于生产。

## Reference

  - [Btrfs 文档](https://btrfs.readthedocs.io/)
