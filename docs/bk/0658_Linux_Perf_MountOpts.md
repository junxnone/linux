-----

| Title     | Linux Perf MountOpts                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:06Z`                               |
| Updated @ | `2026-12-07T03:58:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/658) |

-----

# 文件系统挂载选项调优

挂载选项（`/etc/fstab` 或 `mount -o`）会明显影响 IO
行为：元数据更新、日志模式、缓存策略、TRIM、压缩。调优前先测量，调后验证。命令见
[mount 与 fstab](0260_Tools_OS_mount.md)。

## 通用选项

| 选项                    | 作用                 | 建议                            |
| --------------------- | ------------------ | ----------------------------- |
| `noatime`             | 读文件不更新访问时间（减少元数据写） | **推荐**；默认的 `relatime` 已折中     |
| `nodiratime`          | 目录不更新 atime        | `noatime` 已包含                 |
| `nodev,nosuid,noexec` | 安全：禁设备、setuid、执行   | `/tmp`、`/var/tmp`、数据盘         |
| `discard`             | 连续 TRIM            | SSD 可能拖慢，更推荐周期 `fstrim.timer` |
| `ro` / `rw`           | 只读                 |                               |
| `commit=N`            | 日志提交间隔（秒）          | ext4 默认 5，调大提升吞吐但断电丢更多        |
| `x-systemd.automount` | 首次访问才挂载            | 网络盘                           |

## ext4

``` text
UUID=...  /data  ext4  defaults,noatime,commit=30,data=ordered,barrier=1  0 2
```

| 选项                                  | 含义                            |
| ----------------------------------- | ----------------------------- |
| `data=ordered`（默认）                  | 先写数据再写元数据日志，安全与性能均衡           |
| `data=writeback`                    | 元数据日志，数据顺序不保证，性能好但崩溃后可能含旧数据   |
| `data=journal`                      | 数据也写日志，最安全最慢                  |
| `barrier=1`（默认）                     | 保证写序，**不要关闭**除非有带电池缓存的 RAID 卡 |
| `nodelalloc`                        | 关闭延迟分配，降低断电丢数据概率              |
| `journal_checksum`、`dioread_nolock` | 高并发读场景                        |

## XFS

``` text
UUID=...  /data  xfs  defaults,noatime,logbufs=8,logbsize=256k,inode64  0 0
```

`logbufs/logbsize`
增大日志缓冲，`inode64`（默认）、`largeio`、`allocsize=64m`（大文件顺序写预分配）。

## Btrfs

``` text
UUID=...  /data  btrfs  noatime,compress=zstd:3,space_cache=v2,autodefrag,ssd  0 0
```

压缩 `zstd` 常使文本类数据 IO 更小；数据库目录用 `chattr +C` 关 COW，见 [Btrfs
子卷与快照](0567_FileSystem_Btrfs_Snapshot.md)。

## tmpfs / NFS

| 文件系统  | 调优                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------ |
| tmpfs | `size=`、`noexec,nosuid`，见 [tmpfs 与 ramfs](0570_FileSystem_tmpfs.md)                              |
| NFS   | `rsize=1048576,wsize=1048576,hard,noatime,vers=4.2,nconnect=8`，见 [NFS](0238_Tools_Remote_NFS.md) |

## 数据一致性权衡

``` mermaid
flowchart LR
    A["性能优先 noatime commit 大 writeback"] --> B["风险 断电丢数据更多"]
    C["安全优先 ordered journal barrier"] --> D["吞吐与延迟代价"]
    E["依靠应用 fsync 与 UPS 电池缓存"] --> F["折中"]
```

图中：任何降低同步频率的选项都在**用持久性换性能**；关键数据靠应用显式 `fsync`，见 [fsync
与数据持久性](0659_Linux_Perf_fsync.md)。

## 查看与验证

``` bash
findmnt -o TARGET,FSTYPE,OPTIONS /data
mount -o remount,noatime /data               # 在线修改（部分选项可以）
sudo tune2fs -l /dev/sdb1 | grep -iE 'features|mount options'
xfs_info /data
```

用 [fio](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)
对比前后，并考虑 [I/O 调度器选择](0657_Linux_Perf_IOScheduler.md)、对齐 [分区对齐与 4K
扇区](0573_FileSystem_Alignment.md)。

## Reference

  - `man 5 ext4`、`man 5 xfs`、`man 5 btrfs`
