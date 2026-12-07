-----

| Title     | Linux Kernel Journaling                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:31Z`                               |
| Updated @ | `2026-12-07T03:51:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/741) |

-----

# 日志与崩溃一致性

文件系统更新常涉及多个数据结构（数据块、inode、位图、目录项）。若在中途**断电/崩溃**，这些结构可能互相矛盾（崩溃不一致）。**日志（journaling）**、**写时复制（COW）**、**软更新**等技术保证崩溃后文件系统仍可恢复到**一致状态**。应用层持久性见
[fsync 与数据持久性](0659_Linux_Perf_fsync.md)。

## 问题示例

追加写文件需要：写数据块 D、更新 inode I（大小/指针）、更新位图 B。只完成部分时：

| 完成的步骤      | 后果               |
| ---------- | ---------------- |
| 只写了 D      | 数据丢失但结构一致        |
| 只写了 I      | inode 指向**垃圾数据** |
| 只写了 B      | **空间泄漏**         |
| 只写 I+B 缺 D | 指向无效数据           |

## 日志（write-ahead logging）

``` mermaid
flowchart LR
    A["1 把事务内容 元数据 或 数据 写入日志区 Journal Write"] --> B["2 写 提交记录 Commit 刷盘 屏障"]
    B --> C["3 把更新写到 最终位置 Checkpoint"]
    C --> D["4 日志空间可回收"]
    E["崩溃恢复"] --> F["重放 已提交 事务 丢弃 未提交 事务"]
```

图中：先写日志并提交，再改真实位置；崩溃后只需**重放日志**，避免全盘 `fsck`，恢复时间与日志大小成正比而非磁盘大小。

## ext4 的日志模式

| 模式                 | 日志内容                 | 保证                   | 性能     |
| ------------------ | -------------------- | -------------------- | ------ |
| `data=journal`     | 元数据 + 数据都写日志         | 最强，数据也原子             | 最慢（双写） |
| `data=ordered`（默认） | 只记元数据，**先写数据再提交元数据** | 元数据一致，不会指向垃圾数据       | 折中     |
| `data=writeback`   | 只记元数据，数据顺序无保证        | 元数据一致，崩溃后文件可能含旧/垃圾内容 | 最快     |

挂载选项见 [文件系统挂载选项调优](0658_Linux_Perf_MountOpts.md)，ext4 实现见 [ext4
实现](0394_Linux_Kernel_ext4.md)（jbd2）。

## 其他方案

| 方案                | 文件系统               | 思想                                                                             |
| ----------------- | ------------------ | ------------------------------------------------------------------------------ |
| 元数据日志             | ext4、XFS、JFS       | 日志仅记录元数据变更                                                                     |
| **COW（写时复制）**     | Btrfs、ZFS、bcachefs | 从不覆盖原数据，新写位置完整后再**原子切换根指针**；天然一致，快照廉价，见 [Btrfs 实现](0742_Linux_Kernel_Btrfs.md) |
| 软更新（Soft Updates） | FFS（BSD）           | 精心排序写顺序，保证任何时刻一致                                                               |
| 日志结构（LFS）         | F2FS、NILFS2、UBIFS  | 追加式写入日志区，适合闪存                                                                  |

## 保证了什么，没保证什么

  - 日志保证**文件系统元数据一致性**，**不保证应用数据持久**：`write()` 后未 `fsync`，崩溃仍可能丢最近数据，见
    [页缓存与写回](0393_Linux_Kernel_Writeback.md)。
  - 应用要原子替换文件：写临时文件 → `fsync` → `rename` → `fsync` 目录。
  - 写屏障/FLUSH 命令确保磁盘缓存**按序落盘**；关闭 barrier 或磁盘撒谎会让日志失效。
  - 数据库自己用 **WAL** 实现事务（与文件系统日志是不同层次）。

## 观察与测试

``` bash
sudo dumpe2fs -h /dev/sdb1 | grep -i journal           # 日志大小、特性
sudo tune2fs -l /dev/sdb1 | grep -E 'features|Journal'
sudo debugfs -R 'logdump' /dev/sdb1
cat /proc/fs/jbd2/*/info                                # 事务统计：平均提交时间、事务大小
sudo xfs_logprint /dev/sdb1 | head
# 崩溃测试：dm-flakey / dm-log-writes / CrashMonkey / ALICE 模拟掉电，验证应用
```

## 选择

``` mermaid
flowchart TD
    A["要求"] --> B{"强一致 快照 校验 数据完整性"}
    B -->|是| C["COW Btrfs ZFS"]
    B -->|否 通用 稳定| D["ext4 ordered 或 XFS"]
    A --> E{"闪存 嵌入式"}
    E -->|是| F["F2FS UBIFS"]
```

图中：按需求选择；日志文件系统成熟稳定，COW 提供更多特性但写放大/碎片需关注，见 [ext4 xfs
btrfs](0261_FileSystem_Types.md)。

## Reference

  - 《Operating Systems: Three Easy Pieces》Crash Consistency 章
  - [内核文档 ext4
    journal](https://docs.kernel.org/filesystems/ext4/journal.html)
