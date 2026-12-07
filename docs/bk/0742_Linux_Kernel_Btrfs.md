-----

| Title     | Linux Kernel Btrfs                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:38Z`                               |
| Updated @ | `2026-12-07T01:32:23Z`                               |
| Labels    | `documentation`                                      |
| Edit @    | [here](https://github.com/junxnone/linux/issues/742) |

-----

# Btrfs 实现

Btrfs 以 **COW B 树**为核心：所有元数据与数据都组织在多棵 **B-tree**
中，**修改永远写到新位置**，通过原子更新根指针完成事务。由此得到快照、子卷、校验和、多设备
RAID 等能力。使用见 [Btrfs 子卷与快照](0567_FileSystem_Btrfs_Snapshot.md)。

## 数据结构

``` mermaid
flowchart TD
    A["超级块 指向 根树根 tree of tree roots"] --> B["FS tree 每个子卷一棵 文件 目录项 inode"]
    A --> C["extent tree 空间分配 引用计数"]
    A --> D["chunk tree 逻辑地址到物理设备映射 RAID"]
    A --> E["checksum tree 数据块 crc32c xxhash"]
    A --> F["device tree 与 root tree 子卷元数据"]
```

图中：超级块指向"树的树"，里面记录各 B-tree 的根；FS tree 存放文件系统内容（以 `(objectid, type,
offset)` 为键）；extent tree 管理空间与引用；chunk tree 将逻辑地址映射到物理设备（实现多设备/RAID）。

| 概念                  | 说明                                                 |
| ------------------- | -------------------------------------------------- |
| key                 | `(objectid, type, offset)` 三元组，所有 B-tree 统一        |
| item                | 键对应的数据（inode\_item、dir\_item、extent\_data…）        |
| extent              | 文件数据的连续区间，文件通过 `EXTENT_DATA` 项引用 extent            |
| chunk / block group | 存储分配单位（data / metadata / system），可有不同 RAID profile |
| 逻辑地址空间              | btrfs 看到的统一地址，经 chunk tree 映射到各设备                  |

## COW 与事务

``` mermaid
flowchart LR
    A["修改叶子节点"] --> B["复制该叶子 写到新位置"]
    B --> C["父节点也 COW 指向新叶子 一路复制到根"]
    C --> D["事务提交 原子更新 超级块 中的 根指针"]
    D --> E["旧节点 若被快照引用 则保留 否则释放"]
```

图中：从叶到根整条路径被复制；提交时**一次写超级块**即切换到新一致版本。崩溃时要么看到旧根、要么新根，不需要日志，也无写洞。

## 快照与引用计数

  - **快照**：新建一个子卷，其 FS tree 根**共享**原子卷的根节点（只增加根节点引用计数）→ O(1) 创建。
  - 之后写入各自 COW，**共享的 extent 通过 extent tree 的反向引用（backref）计数**，计数为 0 才释放。
  - `reflink`（`cp --reflink`）：文件级共享 extent；去重（`duperemove`）也依赖它。

<!-- end list -->

``` bash
sudo btrfs inspect-internal dump-tree -t 5 /dev/sdb1 | head -50      # FS tree（子卷 5）
sudo btrfs inspect-internal dump-super /dev/sdb1
sudo btrfs inspect-internal logical-resolve 123456789 /mnt          # 逻辑地址对应文件
sudo btrfs filesystem du -s /mnt ; sudo btrfs filesystem usage /mnt
```

## 校验和与自愈

  - 每个数据块与元数据块都有校验（默认 crc32c，可选 xxhash/sha256/blake2）。
  - 读时校验，失败且有冗余（RAID1/10、DUP 元数据）时**自动从另一副本修复**；`btrfs scrub` 全盘校验。
  - 对比 ext4：仅元数据 `metadata_csum`，数据无校验。

## 空间管理与碎片

| 问题                | 原因与处理                                                                            |
| ----------------- | -------------------------------------------------------------------------------- |
| ENOSPC 但 `df` 有空间 | **元数据块组满**，需要 `btrfs balance`（重整），见 `btrfs filesystem usage`                     |
| 碎片                | COW 使随机写导致碎片；数据库用 `chattr +C` 关 COW（同时失去校验），`btrfs filesystem defragment`（会破坏共享） |
| 写放大               | 路径 COW + 校验和更新                                                                   |
| 事务提交周期            | `commit=30`（默认 30s）                                                              |

## 与 ext4/XFS 对比

| 项目       | Btrfs            | ext4        | XFS         |
| -------- | ---------------- | ----------- | ----------- |
| 一致性      | COW 事务           | 日志          | 日志          |
| 快照/子卷    | **原生**           | 无（LVM 快照）   | 无           |
| 数据校验     | **有**            | 无           | 无（元数据 CRC）  |
| 压缩       | **透明（zstd/lzo）** | 无           | 无           |
| 多设备/RAID | **内置**           | 需 mdadm/LVM | 需 mdadm/LVM |
| 在线缩小     | 支持               | 支持          | **不支持**     |
| 成熟度      | RAID5/6 仍有问题     | 极成熟         | 极成熟         |

## 源码入口

`fs/btrfs/`：`ctree.c`（B-tree 操作与
COW）、`disk-io.c`（事务与超级块）、`extent-tree.c`、`inode.c`、`volumes.c`（chunk/RAID）、`scrub.c`。结合
[VFS](0391_Linux_Kernel_VFS.md) 与 [inode 与
dentry](0392_Linux_Kernel_InodeDentry.md) 阅读。

## Reference

  - [Btrfs
    文档](https://btrfs.readthedocs.io/en/latest/dev/On-disk-format.html)
  - [Btrfs Design (Rodeh et
    al.)](https://dl.acm.org/doi/10.1145/2501620.2501623)
