-----

| Title     | FileSystem ZFS                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:16Z`                               |
| Updated @ | `2026-12-06T03:08:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/568) |

-----

# ZFS 基础

ZFS
是融合了**卷管理与文件系统**的存储系统：存储池（zpool）、数据集（dataset）、校验和自愈、快照克隆、压缩去重、RAID-Z、send/receive。源自
Sun，现为 OpenZFS，在 FreeBSD、Ubuntu、Proxmox 上使用广泛。

## 核心概念

``` mermaid
flowchart TD
    A["物理磁盘 vdev"] --> B["zpool 存储池 镜像 RAID-Z"]
    B --> C["dataset 文件系统 自动挂载"]
    B --> D["zvol 块设备"]
    C --> E["快照 克隆"]
```

图中：磁盘组成 vdev，vdev 组成 zpool；在池内动态创建
dataset，不需要预分配大小，彼此共享池空间，并可单独设置压缩、配额、快照策略。

| 概念                      | 说明                        |
| ----------------------- | ------------------------- |
| vdev                    | 虚拟设备：单盘、mirror、raidz1/2/3 |
| zpool                   | 由 vdev 组成的池               |
| dataset                 | 文件系统（有挂载点、属性）             |
| zvol                    | 池中的块设备，可给虚拟机用             |
| ARC / L2ARC / ZIL(SLOG) | 内存读缓存 / SSD 读缓存 / 同步写日志   |
| scrub                   | 周期性校验并自愈                  |

## 常用命令

``` bash
sudo apt install zfsutils-linux
sudo zpool create tank mirror /dev/sdb /dev/sdc          # 镜像池
sudo zpool create tank raidz2 /dev/sd{b,c,d,e,f}         # RAID-Z2（容许坏 2 块）
zpool status
zpool list
sudo zfs create tank/home
sudo zfs set compression=zstd tank/home
sudo zfs set quota=100G tank/home
zfs list -o name,used,avail,compressratio
sudo zfs snapshot tank/home@2025-01-01
zfs list -t snapshot
sudo zfs rollback tank/home@2025-01-01
sudo zfs clone tank/home@2025-01-01 tank/home_test
sudo zfs send tank/home@s1 | ssh host zfs receive backup/home
sudo zpool scrub tank
```

## RAID-Z 与传统 RAID

| 项目             | 传统 RAID5/6         | RAID-Z            |
| -------------- | ------------------ | ----------------- |
| 写洞（write hole） | 存在                 | 因 COW 与可变条带宽度而消除  |
| 数据校验           | 无端到端校验             | 每块有校验和，读时校验并用冗余自愈 |
| 重建             | 重建整盘               | 只重建已用数据（resilver） |
| 管理             | mdadm + LVM + 文件系统 | 一套工具              |

传统 RAID 见 [RAID 与 mdadm](0262_FileSystem_RAID.md)，卷管理见
[LVM](0131_Linux_LVM.md)。

## 内存与注意

  - ARC 默认使用最多一半内存，可在 `/etc/modprobe.d/zfs.conf` 设置 `options zfs
    zfs_arc_max=...`。
  - \*\*去重（dedup）\*\*非常耗内存，一般不建议开启；压缩（lz4/zstd）几乎总是有益。
  - 池创建后 vdev 类型不能改变（可以扩容，加 vdev）。
  - ECC 内存可进一步保护数据完整性。
  - 许可证（CDDL）与 GPL 不兼容，所以 ZFS 不在主线内核，以 DKMS 模块方式提供，见
    [DKMS](0428_Driver_Module_DKMS.md)。

## Reference

  - [OpenZFS 文档](https://openzfs.github.io/openzfs-docs/)
