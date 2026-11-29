-----

| Title     | Linux Backup Snapshot                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:59:49Z`                               |
| Updated @ | `2026-11-29T16:59:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/293) |

-----

# 快照

快照（snapshot）是文件系统或存储卷在**某个时间点的只读（或可写）视图**，创建几乎瞬间完成，而且初始几乎不占空间。用快照可以在系统升级、配置变更前打一个"存档点"，出问题时秒级回滚；也可以作为一致性备份的数据源。快照**不等于备份**：它与原数据在同一存储上，磁盘损坏时一起丢失。

## 快照的原理

两种主流实现：

``` mermaid
flowchart TD
    subgraph "COW 写时复制 Btrfs ZFS"
      A1["原数据块 A B C"] --> S1["快照指向同样的块 A B C"]
      A1 --> N1["修改 B：写入新块 B' 原数据指向 B' 快照仍指向 B"]
    end
    subgraph "COW 复制旧数据 LVM 传统快照"
      A2["原卷 A B C"] --> S2["快照卷：保存被修改前的旧块"]
      A2 --> N2["修改 B：先把旧 B 拷到快照卷 再写原卷"]
    end
```

图中：

  - 上方（Btrfs/ZFS
    的写时复制）：快照只记录"指向哪些块"，修改数据时**新数据写到新位置**，快照仍引用旧块，因此创建快照几乎零成本，修改多少就多占多少空间。
  - 下方（LVM
    的传统快照）：修改前把**旧块复制**到快照卷，快照卷必须预留足够空间，写满则快照失效；每次首次修改一个块多一次写，会有性能损耗。
  - 关键结论：快照占用空间随**之后的改动量**增长，不是数据总量。

## 方案对比

| 方案                  | 层级   | 特点                                                                             |
| ------------------- | ---- | ------------------------------------------------------------------------------ |
| Btrfs 快照            | 文件系统 | 子卷级，瞬间创建，可写，可 `send/receive` 增量复制，见 [ext4 xfs btrfs](0261_FileSystem_Types.md) |
| ZFS 快照              | 文件系统 | 功能强大，`zfs send` 增量复制                                                           |
| LVM 快照              | 块设备  | 任意文件系统（ext4/xfs）可用，需预留 COW 空间，见 [LVM](0131_Linux_LVM.md)                       |
| XFS / ext4          | 文件系统 | 本身无快照，借助 LVM                                                                   |
| 虚拟机/云快照             | 虚拟化层 | `virsh snapshot-create`、云盘快照，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)  |
| Timeshift / Snapper | 工具   | 针对**系统**的定时快照与回滚（Btrfs 或 rsync 模式）                                             |

## LVM 快照

``` bash
sudo lvs                                       # 查看逻辑卷
sudo lvcreate -L 5G -s -n data_snap /dev/vg0/data       # 创建快照，预留 5G 存放变化
sudo mkdir /mnt/snap && sudo mount -o ro /dev/vg0/data_snap /mnt/snap     # 挂载快照读取
# 用快照做备份（一致的时间点视图）
tar -czpf /backup/data-snap.tar.gz -C /mnt/snap .
sudo umount /mnt/snap
sudo lvremove /dev/vg0/data_snap               # 用完删除（避免长期保留）

# 回滚：把原卷恢复到快照时的状态（先卸载原卷）
sudo umount /data
sudo lvconvert --merge /dev/vg0/data_snap
```

其中：

  - `-L 5G`：快照的 COW 空间大小，只需覆盖快照存在期间的**变化量**，不需要等于原卷。
  - `-s`：创建快照；`-n`：名字。
  - `lvconvert --merge`：把快照合并回原卷（原卷回到快照时刻，之后的改动丢失）。
  - 用 `lvs` 观察 `Data%`，接近 100% 时快照会失效，要及时删除或扩容。

## Btrfs 快照

``` bash
sudo btrfs subvolume snapshot -r /data /data/.snapshots/data-$(date +%F)      # 只读快照
sudo btrfs subvolume snapshot /data /data/.snapshots/data-writable             # 可写快照
sudo btrfs subvolume list /data
sudo btrfs subvolume delete /data/.snapshots/data-2026-11-01

# 增量复制到另一块盘/另一台机器（备份）
sudo btrfs send -p /data/.snapshots/prev /data/.snapshots/now | ssh host 'btrfs receive /backup'
```

回滚根文件系统：把快照设为默认子卷或使用 Snapper/Timeshift 的回滚功能，需要谨慎操作并理解子卷布局（常见
`@`、`@home`）。

## Timeshift / Snapper：系统回滚

``` bash
sudo apt install timeshift
sudo timeshift --create --comments "before upgrade" --tags D
sudo timeshift --list
sudo timeshift --restore --snapshot '2026-11-30_10-00-00'
```

  - Timeshift 有两种模式：**BTRFS**（原生快照，快）和 **RSYNC**（硬链接增量，通用）。
  - 适合恢复**系统文件**（`/etc`、软件、驱动），默认**不包含 `/home` 用户数据**，避免回滚时覆盖个人文件。
  - 在升级发行版、安装驱动、改动关键配置前手动创建一个快照，见 [升级系统](0089_Ubuntu_Upgrade.md)。
  - openSUSE/Fedora 使用 Snapper + Btrfs，与包管理器集成，每次 `zypper`/`dnf`
    操作前后自动快照。

## 快照与备份的关系

| 对比       | 快照                    | 备份         |
| -------- | --------------------- | ---------- |
| 位置       | 与原数据在同一存储             | 独立存储，最好异地  |
| 创建速度     | 瞬间                    | 取决于数据量     |
| 防误删/误改   | 有效                    | 有效         |
| 防磁盘损坏/丢失 | **无效**                | 有效         |
| 防勒索软件    | 只读快照有一定保护（若不被管理员账号删除） | 离线/异地备份才可靠 |
| 典型用途     | 变更前存档、一致性数据源、快速回滚     | 灾难恢复、长期保留  |

推荐组合：**快照提供一致性的数据视图，再把快照内容备份到别处**，见 [tar
备份](0292_Linux_Backup_tar.md)、[rsync](0044_Tools_Remote_rsync.md)。

## 数据库的一致性

快照时数据库可能处于写入中间状态。做法：

1.  对支持的数据库，使用"冻结/快照模式"（如 `FLUSH TABLES WITH READ
    LOCK`、`pg_start_backup`），取快照后再解锁。
2.  或快照后把数据库当作"崩溃恢复"状态启动（现代事务型数据库通常能恢复，但不保证）。
3.  文件系统冻结：`sudo fsfreeze -f /data`，快照，`sudo fsfreeze -u /data`。

## 自动化与清理

``` bash
# 例：每天 3:00 创建快照，保留最近 7 个（LVM 示例，写成脚本交给 timer 或 cron）
sudo lvcreate -L 2G -s -n data-$(date +%F) /dev/vg0/data
sudo lvs --noheadings -o lv_name vg0 | grep '^ *data-' | sort | head -n -7 | xargs -r -I{} sudo lvremove -f vg0/{}
```

定时任务见 [systemd
timer](0253_Tools_TaskSchedule_SystemdTimer.md)、[crontab](0071_Tools_TaskSchedule_crontab.md)。**快照要有保留策略**，否则会无限累积：LVM
快照越多，写入性能越差；Btrfs 快照过多会占用大量空间、拖慢某些操作。

## 常见问题

1.  **LVM 快照写满失效**：预留空间过小，扩容 `lvextend -L +2G /dev/vg0/data_snap`
    或缩短保留时间。
2.  **快照后性能下降**：LVM 传统快照对写入有额外开销；用完即删。
3.  **回滚后丢失了回滚点之后的数据**：回滚是把状态恢复到过去；先备份当前状态。
4.  **根分区回滚后无法启动**：快照与 `/boot`、引导程序状态不一致；使用成熟工具并读文档，保持 `/boot`
    不在回滚范围内或同步。
5.  **磁盘空间看起来没少但快照占用大**：Btrfs 用 `btrfs filesystem usage` 与 `btrfs
    qgroup` 查看，`df` 不准确。
6.  **以为有了快照就不用备份**：磁盘损坏时快照一同消失。

## 相关文章

  - [LVM](0131_Linux_LVM.md)
  - [tar 备份](0292_Linux_Backup_tar.md)
  - [File System](0064_FileSystem.md)
  - [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)
