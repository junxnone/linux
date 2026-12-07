-----

| Title     | Linux Practice NAS                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:36:21Z`                               |
| Updated @ | `2026-12-07T03:36:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/955) |

-----

# 自建 NAS

用 Linux 主机搭建家用 NAS（网络存储）：多块硬盘做冗余，通过 **Samba/NFS**
共享文件，加上备份、照片、媒体和下载服务。成品方案有
TrueNAS、OpenMediaVault、Unraid；自建则用普通发行版 + 下列组件。

## 组件选型

| 需求   | 方案                                                                                    |
| ---- | ------------------------------------------------------------------------------------- |
| 磁盘冗余 | mdadm RAID1/5/6，或 ZFS mirror/RAIDZ，或 Btrfs                                            |
| 文件共享 | Samba（Windows/macOS）、NFS（Linux）                                                       |
| 快照   | ZFS/Btrfs 快照、LVM 快照                                                                   |
| 备份   | restic/borg，见 [restic](0606_Linux_Backup_restic.md)、[borg](0607_Linux_Backup_borg.md) |
| 应用   | Docker：Jellyfin、Immich、Nextcloud、qBittorrent                                          |
| 监控   | smartd、node\_exporter，见 [node\_exporter](0631_Linux_Ops_NodeExporter.md)              |

**RAID 不是备份**：它只防单盘故障，误删、勒索、火灾仍要靠独立备份，见 [3-2-1
备份](0609_Linux_Backup_321Rule.md)。

## 步骤

``` bash
# 软 RAID1 + ext4
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
sudo mkfs.ext4 /dev/md0 && sudo mkdir /srv/nas
echo "UUID=$(sudo blkid -s UUID -o value /dev/md0) /srv/nas ext4 defaults,noatime 0 2" | sudo tee -a /etc/fstab
sudo mount -a
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf && sudo update-initramfs -u
# ZFS 镜像（替代方案）
sudo zpool create -o ashift=12 tank mirror /dev/disk/by-id/ata-A /dev/disk/by-id/ata-B
sudo zfs create tank/media ; sudo zfs set compression=zstd tank
```

``` ini
# /etc/samba/smb.conf 片段
[media]
   path = /srv/nas/media
   valid users = @nas
   read only = no
   create mask = 0664
```

``` bash
sudo smbpasswd -a alice ; sudo systemctl restart smbd
# NFS：/etc/exports
# /srv/nas/media 192.168.1.0/24(rw,sync,no_subtree_check)
sudo exportfs -ra
```

## 运维

  - 磁盘健康：`smartctl -a /dev/sdb`，开启 `smartd` 邮件告警；
  - 定期检查：`mdadm --monitor`、`zpool scrub tank`（每月）；
  - 电源与 UPS，硬盘使用 NAS 级（CMR）盘；
  - 远程访问用 WireGuard，见 [WireGuard](0582_Tools_Networks_WireGuard.md)，不要把
    SMB 暴露到公网。

## Reference

  - OpenMediaVault、TrueNAS、OpenZFS 文档
