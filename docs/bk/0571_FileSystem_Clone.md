-----

| Title     | FileSystem Clone                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:38Z`                               |
| Updated @ | `2026-12-06T03:08:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/571) |

-----

# 磁盘克隆与镜像

**克隆**是把磁盘或分区原样复制到另一块，**镜像**是把它保存为一个文件，用于系统迁移、批量部署、备份与恢复。关键是选对工具粒度：整盘按块、分区按已用块。

## 工具对比

| 工具           | 粒度                     | 特点                                                 |
| ------------ | ---------------------- | -------------------------------------------------- |
| `dd`         | 整盘/分区，按块               | 简单，不管空闲块，见 [dd](0520_Tools_File_dd.md)             |
| `ddrescue`   | 整盘按块                   | 针对**坏盘**，先抢救好块并记录日志                                |
| `partclone`  | 只复制已用块                 | 速度快、镜像小，支持 ext4 xfs btrfs ntfs                     |
| `Clonezilla` | 整合 partclone 的 live 系统 | 图形/文本向导，适合批量                                       |
| `rsync`      | 文件级                    | 可在线迁移，需重新装引导，见 [rsync](0044_Tools_Remote_rsync.md) |
| `qemu-img`   | 虚拟磁盘                   | 转换 qcow2 raw vmdk                                  |

## 整盘克隆

``` bash
sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress conv=fsync
sudo dd if=/dev/sda bs=4M | gzip -c > sda.img.gz
gunzip -c sda.img.gz | sudo dd of=/dev/sdb bs=4M status=progress
# 通过网络
sudo dd if=/dev/sda bs=4M | ssh host 'dd of=/backup/sda.img'
```

目标盘必须不小于源盘，克隆后更新 UUID（`tune2fs -U random`、`uuidgen`）以避免同机冲突。

## 只复制已用块

``` bash
sudo partclone.ext4 -c -s /dev/sda1 -o sda1.img          # 备份
sudo partclone.ext4 -r -s sda1.img -o /dev/sdb1          # 恢复
sudo partclone.dd -s /dev/sda1 -o x.img                   # 未知文件系统时
```

## 坏盘抢救

``` bash
sudo ddrescue -f -n /dev/sda sda.img sda.log             # 第一轮：跳过坏块
sudo ddrescue -f -r3 /dev/sda sda.img sda.log            # 第二轮：重试坏块 3 次
```

用日志文件可断点续传，先拷好区域再碰坏区，减少对故障盘的伤害，见 [SMART
磁盘健康](0263_Tools_OS_smartctl.md)。

## 迁移系统到新磁盘（不同大小）

``` mermaid
flowchart TD
    A["新盘分区 与 mkfs"] --> B["rsync -aHAXx / 到新盘挂载点"]
    B --> C["bind 挂载 /dev /proc /sys 并 chroot"]
    C --> D["grub-install 与 update-grub 修改 fstab UUID"]
    D --> E["换盘启动验证"]
```

图中：文件级迁移适合换到**容量不同**的磁盘；关键是修正 `/etc/fstab` 的 UUID 与重新安装引导，见
[GRUB](0360_Linux_Boot_GRUB.md)。

## 虚拟磁盘

``` bash
qemu-img convert -f raw -O qcow2 disk.img disk.qcow2
qemu-img info disk.qcow2
qemu-img resize disk.qcow2 +10G
```

## 注意

  - 克隆前卸载或只读挂载源分区，否则文件系统可能不一致。
  - 克隆 LUKS 盘直接按块复制即可，加密不受影响，见 [LUKS](0264_FileSystem_LUKS.md)。
  - 重复的 UUID/标签会让系统启动挂载错盘。

## Reference

  - [Clonezilla](https://clonezilla.org/)
  - [GNU ddrescue](https://www.gnu.org/software/ddrescue/)
