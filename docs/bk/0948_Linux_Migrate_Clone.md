-----

| Title     | Linux Migrate Clone                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:31Z`                               |
| Updated @ | `2026-12-07T03:35:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/948) |

-----

# 系统迁移与克隆

把一台 Linux 的系统迁移到新硬盘或新机器，有**块级克隆**与**文件级迁移**两类做法。

## 方案对比

| 方案    | 工具                         | 特点                   |
| ----- | -------------------------- | -------------------- |
| 整盘块克隆 | `dd`、`ddrescue`、Clonezilla | 完整一致，包含分区表；目标盘需不小于源盘 |
| 文件级迁移 | `rsync -aHAXx`             | 可缩小、换文件系统，需要重装引导     |
| 云/虚拟机 | 快照、镜像导出                    | 最快                   |
| LVM   | `pvmove`                   | 在线迁移到新盘              |

## 文件级迁移步骤

``` bash
# 1. 新盘分区、格式化并挂载到 /mnt/new
sudo rsync -aHAXx --numeric-ids --info=progress2 / /mnt/new/    # -x 不跨文件系统
# 2. 修改 /mnt/new/etc/fstab 中的 UUID（blkid 查看）
# 3. chroot 重装引导
for d in dev proc sys run; do sudo mount --bind /$d /mnt/new/$d; done
sudo chroot /mnt/new
grub-install /dev/sdX && update-grub                 # UEFI 则安装到 ESP
update-initramfs -u                                   # 重新生成，包含新硬件驱动
```

## 块克隆

``` bash
sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress conv=fsync
sudo ddrescue -f /dev/sda /dev/sdb map.log          # 坏盘优先用 ddrescue
sudo sgdisk -G /dev/sdb                             # 克隆后改 GUID，避免冲突
sudo tune2fs -U random /dev/sdb2                    # 改文件系统 UUID
```

## 迁移后检查

  - `fstab`/`crypttab`/`grub` 是否仍引用旧 UUID；
  - 网卡名变化（`/etc/netplan`、`udev` 规则），MAC 相关配置；
  - 主机名、SSH host key（克隆多台需重新生成 `ssh-keygen
    -A`）、machine-id（`systemd-machine-id-setup`）；
  - 备份策略见 [3-2-1 备份](0609_Linux_Backup_321Rule.md)。

## Reference

  - Clonezilla、rsync 手册
