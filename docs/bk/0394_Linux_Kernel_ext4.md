-----

| Title     | Linux Kernel ext4                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:17Z`                               |
| Updated @ | `2026-11-30T02:31:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/394) |

-----

# ext4 实现

ext4 是 Linux 最通用的日志文件系统，从 ext2/ext3
演进而来，兼顾稳定、性能与兼容。本文介绍它的**磁盘布局、extent、日志（jbd2）、延迟分配**等实现要点，帮助理解
`mkfs.ext4`/`tune2fs`/`e2fsck` 背后发生了什么。选型对比见 [ext4 xfs
btrfs](0261_FileSystem_Types.md)，VFS 接口见
[VFS](0391_Linux_Kernel_VFS.md)。

## 磁盘布局：块组

ext4 把整个分区划分成固定大小的**块（block，默认 4 KiB）**，再把块分成若干**块组（block group，默认 128
MiB，即 32768 个 4 KiB 块）**。

``` mermaid
flowchart LR
    SB["引导区 1024B"] --> G0["块组 0：超级块 + 组描述符表 + 保留 GDT + 块位图 + inode 位图 + inode 表 + 数据块"]
    G0 --> G1["块组 1：超级块备份？ + 块位图 + inode 位图 + inode 表 + 数据块"]
    G1 --> GN["块组 N ..."]
```

图中：

  - 每个块组包含：**块位图**（哪些数据块已用，1 位/块）、**inode 位图**、**inode 表**（该组所有
    inode）、**数据块**；块组 0（及稀疏备份组）还含**超级块**与**组描述符表**。
  - 分组的目的是**局部性**：同一目录的文件与其 inode 尽量放在同一组，磁头/FTL 访问更集中，碎片更少；`flex_bg`
    特性还把多个组的位图与 inode 表**聚集在一起**，加快 fsck 与元数据访问。
  - **超级块**记录全局参数（块大小、inode 总数、特性标志、UUID、日志位置），有多份备份，主块损坏时 `e2fsck -b`
    使用备份恢复。

<!-- end list -->

``` bash
sudo dumpe2fs -h /dev/sda2 | head -50        # 超级块信息：Block count、Inode count、Block size、Features、Journal
sudo dumpe2fs /dev/sda2 | sed -n '/^Group 0/,/^Group 1/p'     # 块组 0 布局
sudo tune2fs -l /dev/sda2 | grep -E 'features|Inode size|Block size|mount count'
```

## inode 与 extent

ext4 inode 默认 256 字节，除通用字段（见 [inode 与
dentry](0392_Linux_Kernel_InodeDentry.md)）外，含 60 字节的**数据映射区**。ext4 用
**extent** 描述数据位置：

| 对比   | ext2/ext3（块指针）                | ext4（extent）                                          |
| ---- | ----------------------------- | ----------------------------------------------------- |
| 描述方式 | 12 个直接指针 + 一/二/三级间接块，**逐块**记录 | 一个 extent = **（逻辑起始块，长度，物理起始块）**，描述一段**连续**区域         |
| 大文件  | 元数据多（每 4 KiB 一个指针），删除/读取慢     | 一个 extent 最多 128 MiB（32768 块），大文件元数据少                 |
| 结构   | 指针树                           | **extent 树**：inode 内最多存 4 个 extent，更多则建 B 树（深度通常 ≤ 5） |

示例：连续 1 GiB 文件只需约 8 个 extent；碎片严重的文件需要很多 extent。`filefrag` 查看：

``` bash
filefrag -v bigfile | head                     # 显示 extent 列表：logical physical length
sudo debugfs -R 'stat /path/file' /dev/sda2    # 看 inode 与 EXTENTS 行
e4defrag -c /data                              # 碎片评估
```

## 日志（jbd2）：崩溃一致性

断电或崩溃时，一次文件操作（如创建文件需修改目录、inode
位图、inode、块位图）可能只完成一部分，造成元数据不一致。日志文件系统先把**将要做的修改记录到日志**，崩溃后重放即可恢复一致。

``` mermaid
flowchart TD
    A["文件操作产生元数据修改"] --> B["jbd2 把修改打包成事务 写入日志区 journal"]
    B --> C["写入提交记录 commit 事务已持久"]
    C --> D["之后异步把修改写到真正位置 checkpoint"]
    D --> E["日志空间回收"]
    X["崩溃"] --> Y["重启挂载：重放日志中已提交的事务 丢弃未提交的 文件系统一致"]
```

图中：

  - 每隔 `commit` 间隔（默认 5 秒）或日志空间紧张时，jbd2 线程把累积的事务**提交**：先写日志内容，再写提交块（并
    flush 设备缓存），保证事务**要么完整要么无效**。
  - 提交之后元数据才**异步 checkpoint**到实际位置；崩溃后只需**重放日志**，几秒内完成，不必全盘 `fsck`。
  - 日志默认放在文件系统内部（隐藏的 inode 8），也可以放到独立设备（`-J device=`），提升性能。

三种日志模式（挂载选项 `data=`）：

| 模式                     | 日志记录什么                       | 特点                          |
| ---------------------- | ---------------------------- | --------------------------- |
| `data=ordered`（**默认**） | 只记**元数据**；但保证**先写数据、后提交元数据** | 不会出现"元数据指向未写入的垃圾数据"，性能与安全折中 |
| `data=writeback`       | 只记元数据，数据与日志**无顺序保证**         | 最快；崩溃后文件可能含旧/垃圾内容           |
| `data=journal`         | **数据与元数据**都进日志               | 最安全但写两次，最慢                  |

**日志保证的是文件系统结构一致，不保证应用数据持久**——应用要保证数据落盘仍需 `fsync`，见
[页缓存与写回](0393_Linux_Kernel_Writeback.md)。`fast_commit`（5.10+）进一步优化
`fsync` 延迟。

## 延迟分配与多块分配

  - **延迟分配（delayed allocation）**：`write`
    时只在页缓存里预留空间，**不立即决定磁盘块**；直到写回时才一次性分配，这样能为大块数据分配**连续的**物理块，大幅减少碎片，也避免短命文件（创建后很快删除）占用磁盘。
  - **多块分配器（mballoc）**：一次请求多个块，按**伙伴**风格的位图扫描寻找连续空闲区，并有**预分配**（per-inode/per-CPU）机制让顺序写保持连续。
  - 代价：崩溃时已 `write` 但未分配/写回的数据会丢失（因此更需要 `fsync`）。

## 目录

  - 小目录：**线性**存储（`dir_entry` 序列：inode 号、记录长度、名字长度、类型、名字）。
  - 大目录：**HTree**（`dir_index` 特性）——按文件名**哈希**组织的两级/三级 B 树，查找近似
    O(1)，数十万文件的目录仍然很快。
  - `ls -f`（不排序）、`find` 遍历大目录比 `ls` 快。

## 特性标志

``` bash
sudo tune2fs -l /dev/sda2 | grep -i features
# Filesystem features: has_journal ext_attr resize_inode dir_index filetype extent 64bit flex_bg sparse_super large_file huge_file dir_nlink extra_isize metadata_csum
```

| 特性                            | 含义                                            |
| ----------------------------- | --------------------------------------------- |
| `has_journal`                 | 有日志                                           |
| `extent`                      | 使用 extent 映射                                  |
| `64bit`                       | 支持超过 16 TiB（块号 64 位）                          |
| `flex_bg`                     | 灵活块组（元数据聚集）                                   |
| `dir_index`                   | HTree 目录                                      |
| `metadata_csum`               | 元数据校验和（检测元数据损坏）                               |
| `huge_file` / `large_file`    | 大文件支持（单文件最大 16 TiB，4 KiB 块）                   |
| `inline_data`                 | 极小文件内联存于 inode                                |
| `project` / `quota`           | 项目配额/内置配额，见 [quota](0265_FileSystem_Quota.md) |
| `casefold`、`encrypt`（fscrypt） | 大小写不敏感、目录级加密                                  |
| `bigalloc`                    | 簇分配，适合超大文件                                    |

## 常用管理命令

``` bash
sudo mkfs.ext4 -L data -m 1 -i 16384 /dev/sdb1     # -m 保留块百分比；-i 每个 inode 对应的字节数（越小 inode 越多）
sudo tune2fs -m 1 /dev/sdb1                          # 调保留块（默认 5%，大数据盘可降低）
sudo tune2fs -O ^has_journal /dev/sdb1               # 关闭日志（需先卸载，不推荐）
sudo e2fsck -f /dev/sdb1                             # 强制检查（需卸载）；-p 自动修复
sudo resize2fs /dev/sdb1                             # 扩展（在线可）；缩小需卸载
sudo debugfs -w /dev/sdb1                            # 低层调试（危险）
cat /proc/fs/ext4/sda2/options                       # 当前挂载选项
cat /proc/fs/jbd2/sda2-8/info                        # 日志统计：commit 次数、平均提交时间
```

常用挂载选项：`noatime`（减少元数据写）、`commit=60`（延长日志提交间隔）、`discard`（在线 TRIM，或用
`fstrim` 定期）、`errors=remount-ro`（出错转只读）、`barrier=1`（写屏障，默认）。

## 一致性与检查

  - 日志重放保证结构一致，但**不能**修复硬件错误或软件 bug 造成的损坏；`metadata_csum` 能发现元数据位翻转。
  - 文件系统因错误进入只读后，需卸载后 `e2fsck`；根分区在救援模式处理，见
    [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。
  - 周期性检查的 `max-mount-counts`/`checkinterval` 现代系统默认关闭。

## 限制（4 KiB 块）

| 项      | 限制                                 |
| ------ | ---------------------------------- |
| 单文件最大  | 16 TiB                             |
| 文件系统最大 | 1 EiB（实际由工具与 64bit 特性决定，常用到数十 TiB） |
| 文件名长度  | 255 字节                             |
| 子目录数   | 约 64000（`dir_nlink` 特性后突破）         |
| 时间戳    | 纳秒精度，范围到 2446 年（扩展时间戳）             |

## 常见问题

1.  **`No space left on device` 但还有空间**：inode 耗尽（`df -i`）或保留块（root 保留
    5%）。
2.  **断电后文件长度为 0**：delayed allocation + 未 `fsync`；用"临时文件+fsync+rename"，见
    [页缓存与写回](0393_Linux_Kernel_Writeback.md)。
3.  **碎片会影响吗**：ext4 抗碎片较好，机械盘上才明显；`e4defrag`。
4.  **想转换 ext3→ext4**：`tune2fs -O
    extent,uninit_bg,dir_index`，新特性仅作用于新文件。
5.  **大目录 `ls` 很慢**：`ls -f`，或 `find`；HTree 保证单个查找快。
6.  **ext4 与 Btrfs/XFS 的选择**：见 [ext4 xfs
    btrfs](0261_FileSystem_Types.md)。

## 相关文章

  - [ext4 xfs btrfs](0261_FileSystem_Types.md)
  - [页缓存与写回](0393_Linux_Kernel_Writeback.md)
  - [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md)
  - [格式化与文件系统类型](0081_FileSystem_Format.md)
