-----

| Title     | Linux Kernel XFS                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:45Z`                               |
| Updated @ | `2026-12-06T03:50:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/743) |

-----

# XFS 实现

XFS 源自 SGI，是高性能 **64 位日志文件系统**，擅长**大文件、大目录、高并发**，是 RHEL
的默认文件系统。设计关键词：**分配组（AG）并行、B+
树、extent、延迟分配、元数据日志**。使用见 [ext4 xfs
btrfs](0261_FileSystem_Types.md)。

## 磁盘布局

``` mermaid
flowchart TD
    A["XFS 文件系统"] --> B["分配组 AG0 超级块 空闲空间 B+树 inode B+树"]
    A --> C["分配组 AG1 各 AG 独立 并行分配"]
    A --> D["分配组 AGn"]
    A --> E["内部日志 或 外部日志设备"]
    B --> F["数据 extent 与 inode 块"]
```

图中：文件系统被切成若干**分配组（AG）**，每个 AG 有**自己的空闲空间与 inode 索引**和锁，多个线程可在不同 AG
并行分配，因此多核扩展性好。

| 概念          | 说明                                                                            |
| ----------- | ----------------------------------------------------------------------------- |
| AG          | 通常 4 个起，大盘更多，每个最大 1TB                                                         |
| 空闲空间 B+ 树   | 两棵：按位置、按大小，快速找空闲 extent                                                       |
| inode B+ 树  | **按需动态分配 inode**，无 inode 耗尽问题，见 [磁盘满排查 inode 耗尽](0574_FileSystem_DiskFull.md) |
| extent      | 文件数据用 extent 描述（起始块 + 长度），小文件 inode 内联，大文件用 B+ 树                              |
| 目录          | 小目录内联，大目录用 B+ 树（数百万文件仍快）                                                      |
| **日志（log）** | 记录**元数据**变更，写前日志，崩溃重放，见 [日志与崩溃一致性](0741_Linux_Kernel_Journaling.md)           |

## 关键特性

| 特性                       | 说明                                                               |
| ------------------------ | ---------------------------------------------------------------- |
| 延迟分配（delayed allocation） | 数据留在缓存，**回写时才分配块**，倾向于分配大的连续 extent，减少碎片                         |
| 预分配                      | `fallocate`、`allocsize=`                                         |
| 在线扩容                     | `xfs_growfs`（**不支持缩小**）                                          |
| 在线碎片整理                   | `xfs_fsr`                                                        |
| 配额                       | 用户/组/项目配额 `uquota,pquota`，见 [quota 配额](0265_FileSystem_Quota.md) |
| reflink、去重               | 4.16+（`mkfs.xfs -m reflink=1` 默认开启）                              |
| 元数据校验 CRC                | v5 格式默认                                                          |
| 实时子卷                     | 面向流媒体的实时分配                                                       |
| 冻结/快照一致性                 | `xfs_freeze`，配合 LVM 快照                                           |
| 在线 scrub/repair（较新）      | `xfs_scrub`                                                      |

## 工具

``` bash
sudo mkfs.xfs -f -L data -d agcount=16 /dev/sdb1
xfs_info /mnt/data                         # 块大小、AG 数、日志大小、特性
sudo xfs_growfs /mnt/data
sudo xfs_repair -n /dev/sdb1               # 只检查（需卸载）
sudo xfs_db -r -c 'sb 0' -c 'p' /dev/sdb1  # 查看超级块
sudo xfs_bmap -v file                       # 文件 extent 布局
sudo xfs_fsr -v /mnt/data                   # 碎片整理
xfs_quota -x -c 'report -h' /mnt/data
sudo xfs_io -c 'extsize' -c 'stat' file
```

## 性能与调优

| 项目        | 建议                                                                                     |
| --------- | -------------------------------------------------------------------------------------- |
| 日志大小      | 大并发元数据写入时加大（`-l size=1g`）或放 SSD 外部日志                                                   |
| 挂载选项      | `noatime,logbufs=8,logbsize=256k,inode64`，见 [文件系统挂载选项调优](0658_Linux_Perf_MountOpts.md) |
| RAID/条带对齐 | `mkfs.xfs -d su=256k,sw=8` 对齐，减少读改写                                                    |
| 小文件密集     | ext4 通常不比 XFS 差，XFS 优势在大文件与并行                                                          |
| 缩小需求      | XFS 不支持缩小，用 LVM + ext4 或备份重建                                                           |

## 与 ext4 对比

| 项目          | XFS          | ext4     |
| ----------- | ------------ | -------- |
| 并发扩展        | **优**（AG）    | 较好       |
| 大文件/大目录     | **优**        | 良        |
| 缩小文件系统      | 不支持          | 支持       |
| inode       | 动态           | 固定       |
| 小文件/元数据密集删除 | 历史上稍慢（已改善）   | 好        |
| 崩溃修复工具      | `xfs_repair` | `e2fsck` |

源码在
`fs/xfs/`：`xfs_alloc.c`（空闲空间）、`xfs_bmap.c`（extent）、`xfs_log.c`（日志）、`xfs_inode.c`。见
[块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)。

## Reference

  - [XFS 文档](https://docs.kernel.org/filesystems/xfs/index.html)
  - [XFS Algorithms & Data
    Structures](https://mirror.math.princeton.edu/pub/kernel/linux/utils/fs/xfs/docs/xfs_filesystem_structure.pdf)
