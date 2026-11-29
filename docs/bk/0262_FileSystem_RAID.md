-----

| Title     | FileSystem RAID                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:17Z`                               |
| Updated @ | `2026-11-29T16:40:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/262) |

-----

# RAID

RAID（Redundant Array of Independent
Disks，独立磁盘冗余阵列）把多块磁盘组合成一个逻辑设备，用来提升**性能**、**容量**或**可靠性**。Linux
提供软件 RAID（`md`，用 `mdadm` 管理），无需专用硬件阵列卡。

**重要观念：RAID 不是备份。** RAID 防的是磁盘损坏，防不了误删、勒索软件、控制器故障和火灾，重要数据仍要做
[备份](0292_Linux_Backup_tar.md)。

## 常见级别

| 级别      | 最少盘数 | 可用容量（N 块、单盘容量 S） | 容错         | 特点                     |
| ------- | ---- | ---------------- | ---------- | ---------------------- |
| RAID 0  | 2    | N × S            | 无          | 条带化，读写都快，任一盘坏则全部丢失     |
| RAID 1  | 2    | S                | N−1 块      | 镜像，读快写慢，可靠，利用率低        |
| RAID 5  | 3    | (N−1) × S        | 1 块        | 单校验，兼顾容量与冗余，写入有校验开销    |
| RAID 6  | 4    | (N−2) × S        | 2 块        | 双校验，大容量盘推荐             |
| RAID 10 | 4    | N/2 × S          | 每个镜像对各 1 块 | 先镜像再条带，性能与可靠性好，利用率 50% |

表后说明：容量列的 N 为磁盘数量，S 为单块磁盘容量（取最小的那块）；RAID 5/6
重建期间性能显著下降，大容量机械盘重建时间很长，有二次故障风险。

## 条带与校验示意

``` mermaid
flowchart LR
    D[写入数据 A B C D] --> R0["RAID 0：A→盘1 B→盘2 C→盘1 D→盘2"]
    D --> R1["RAID 1：每块数据同时写到盘1和盘2"]
    D --> R5["RAID 5：数据条带 + 校验 P 轮流存放在 3 块盘"]
```

图中：

  - RAID 0 把数据切成条带（stripe）分散到多块盘并行读写，没有冗余。
  - RAID 1 每份数据写两份，任意一块盘都有完整副本。
  - RAID 5 把校验块 P 轮流分布在各盘上；任何一块盘损坏，可由其余盘的数据与校验通过异或（XOR）算出丢失内容。关键结论：校验让"N
    块盘只损失 1 块盘容量"就能容忍 1 块盘故障。

校验原理：$P = D\_1 \\oplus D\_2 \\oplus \\cdots \\oplus D\_{n-1}$

其中：

  - $P$：校验块。
  - $D\_i$：同一条带上的各数据块。
  - $\\oplus$：按位异或。任一块丢失时，把其余块与 $P$ 再异或一次即可还原，如 $D\_1 = P \\oplus D\_2
    \\oplus \\cdots \\oplus D\_{n-1}$。

## mdadm：创建阵列

``` bash
sudo apt install mdadm
lsblk                                              # 确认磁盘名，先别搞错

# RAID 1（两块盘）
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# RAID 5（三块盘 + 一块热备）
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 --spare-devices=1 /dev/sd[bcde]

# RAID 10
sudo mdadm --create /dev/md0 --level=10 --raid-devices=4 /dev/sd[bcde]
```

创建之后：

``` bash
cat /proc/mdstat                                   # 状态与同步进度
sudo mdadm --detail /dev/md0                       # 详细信息
sudo mkfs.ext4 /dev/md0                            # 创建文件系统，见格式化文章
sudo mount /dev/md0 /data

# 保存配置，保证开机自动组装
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u                           # Debian 系；RedHat 系用 dracut -f
```

挂载并写入 fstab 见 [mount 与 fstab](0260_Tools_OS_mount.md)，文件系统选择见 [ext4 xfs
btrfs](0261_FileSystem_Types.md)。

## 日常监控

``` bash
cat /proc/mdstat
# md0 : active raid1 sdc[1] sdb[0]
#       976630464 blocks super 1.2 [2/2] [UU]
```

`[UU]` 表示两块盘都正常；`[U_]` 表示有一块盘失效（降级运行）。

``` bash
sudo mdadm --monitor --scan --daemonize --mail=admin@example.com   # 邮件告警
sudo smartctl -a /dev/sdb                                          # 磁盘健康，见 SMART 文章
```

## 更换故障磁盘

``` mermaid
flowchart TD
    A["发现 [U_] 降级"] --> B["确认故障盘 mdadm --detail"]
    B --> C["标记失效并移除：--fail --remove"]
    C --> D[物理更换新盘]
    D --> E["分区表与原盘一致"]
    E --> F["--add 新盘 开始重建"]
    F --> G["观察 /proc/mdstat 重建进度"]
```

图中：

  - 重建期间阵列仍可用，但性能下降，且此时若再坏一块盘（RAID 5）数据将丢失。
  - 因此要**及时更换**，并在重建前确认备份可用。

<!-- end list -->

``` bash
sudo mdadm /dev/md0 --fail /dev/sdb --remove /dev/sdb
# 更换新盘后
sudo mdadm /dev/md0 --add /dev/sdb
watch cat /proc/mdstat                           # 观察重建进度，见 watch 文章
```

`watch` 用法见 [watch](0098_Tools_OS_watch.md)。

## 扩容与停止

``` bash
sudo mdadm --grow /dev/md0 --raid-devices=4 --add /dev/sdf     # 增加一块盘（RAID5 需要 reshape）
sudo resize2fs /dev/md0                                         # 扩展文件系统
sudo umount /data
sudo mdadm --stop /dev/md0                                      # 停止阵列
sudo mdadm --zero-superblock /dev/sdb /dev/sdc                  # 清除成员盘的 RAID 元数据
```

## 与其他方案对比

| 方案               | 说明                                                       |
| ---------------- | -------------------------------------------------------- |
| mdadm（md）        | 通用软件 RAID，Linux 内核原生                                     |
| 硬件 RAID 卡        | 专用控制器和缓存，卡坏了需要同型号卡才能读盘                                   |
| LVM 镜像/条带        | 在 LVM 层实现，见 [LVM](0131_Linux_LVM.md)                     |
| Btrfs / ZFS RAID | 文件系统内置，带校验和，见 [ext4 xfs btrfs](0261_FileSystem_Types.md) |
| 不用 RAID，用多副本     | 分布式存储（Ceph 等）在应用层复制                                      |

## 常见问题

1.  **重启后阵列名变成 `md127`**：未保存到 `mdadm.conf` 或 initramfs 未更新。
2.  **RAID 5 重建失败**：另一块盘有坏扇区，大容量机械盘更常见；改用 RAID 6/10，并定期 `echo check >
    /sys/block/md0/md/sync_action` 做巡检。
3.  **启动时阵列降级但系统卡住**：在 fstab 中给该挂载点加 `nofail`。
4.  **混用不同容量的盘**：每块盘只能使用最小盘的容量。
5.  **写入洞（write hole）**：RAID 5 断电可能导致校验不一致；使用
    UPS，或写意图位图（`--bitmap=internal`）与日志。
6.  **想把 RAID 当备份**：它不是备份。

## 相关文章

  - [LVM](0131_Linux_LVM.md)
  - [File System](0064_FileSystem.md)
  - [SMART 磁盘健康](0263_Tools_OS_smartctl.md)
  - [fdisk parted](0259_Tools_OS_fdisk.md)
