-----

| Title     | FileSystem DiskFull                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:09:00Z`                               |
| Updated @ | `2026-12-06T03:09:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/574) |

-----

# 磁盘满排查 inode 耗尽

"No space left on device"有两种完全不同的原因：**块空间用完**，或者 **inode
用完**（磁盘还有空间但无法创建新文件）。还有一种"明明删了文件空间不释放"的情况。按流程排查。

## 排查流程

``` mermaid
flowchart TD
    A["No space left on device"] --> B["df -h 看块使用率"]
    B --> C{"使用率 100%"}
    C -->|是| D["du 找大目录 / 大文件"]
    C -->|否| E["df -i 看 inode 使用率"]
    E --> F{"IUse 100%"}
    F -->|是| G["找小文件极多的目录"]
    F -->|否| H["检查 配额 quota 保留块 挂载点 容器层"]
    D --> I{"du 总和远小于 df"}
    I -->|是| J["lsof +L1 找已删除但仍被占用的文件"]
```

图中：先分清块还是 inode，再分别定位；`df` 与 `du` 不一致几乎都是被进程占用的已删除文件。

## 1 块空间

``` bash
df -h                                   # 各文件系统使用率
sudo du -xh / --max-depth=1 | sort -rh | head       # -x 不跨文件系统
sudo ncdu -x /                          # 交互式，见 ncdu
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
sudo journalctl --disk-usage ; sudo journalctl --vacuum-size=200M
sudo apt clean ; docker system df ; docker system prune
```

磁盘分析工具见 [ncdu](0137_Tools_OS_Disk_ncdu.md)、[du
df](0226_Tools_File_DiskUsage.md)。

## 2 inode 耗尽

``` bash
df -i                                   # IUse% 100% 即 inode 耗尽
# 找出文件数最多的目录
sudo find / -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -rn | head
for d in /var/*; do echo "$(sudo find "$d" -xdev | wc -l) $d"; done | sort -rn | head
```

常见元凶：**PHP session、邮件队列 `/var/spool`、缓存目录、日志切片、容器层小文件**。清理：

``` bash
sudo find /var/lib/php/sessions -type f -mtime +1 -delete
sudo find /tmp -xdev -type f -mtime +7 -delete
```

对百万级文件目录使用 `rm -rf` 很慢，可以用 `rsync -a --delete empty/ dir/` 或 `find dir
-delete`。

ext4 的 inode 总数在 **mkfs 时固定**，需要更多就必须重建（`mkfs.ext4 -i 8192` 每 8K 一个
inode，小文件多的场景）；XFS 与 Btrfs 动态分配 inode，一般不会耗尽。

## 3 已删除但被占用

``` bash
sudo lsof +L1                           # 链接数为 0 但仍被打开的文件
sudo lsof -nP | grep '(deleted)' | sort -k7 -rn | head
# 释放：重启占用进程，或截断
sudo truncate -s 0 /proc/PID/fd/N
```

典型例子：对日志文件 `rm` 后进程仍持有句柄，空间不释放；应使用 `logrotate` 的
`copytruncate`/`postrotate` 通知进程重新打开，见
[logrotate](0276_Tools_OS_logrotate.md)。

## 4 其他原因

| 原因                     | 检查                                                                   |
| ---------------------- | -------------------------------------------------------------------- |
| ext4 保留块（默认 5% 给 root） | `tune2fs -l /dev/sdX \| grep Reserved`；`tune2fs -m 1 /dev/sdX`       |
| 用户配额                   | `quota -u user`、`repquota -a`，见 [quota 配额](0265_FileSystem_Quota.md) |
| 挂载点被覆盖                 | 数据写进了挂载点下的原目录，卸载后查看：`umount /data; du -sh /data`                     |
| Btrfs 元数据块满            | `btrfs filesystem usage`，`btrfs balance`                             |
| 容器可写层/overlay          | `docker system df`，见 [OverlayFS](0569_FileSystem_OverlayFS.md)       |
| tmpfs 占满               | `df -h /tmp /dev/shm`，见 [tmpfs 与 ramfs](0570_FileSystem_tmpfs.md)    |

## 预防

  - 监控 `df` 与 `df -i`，阈值 80% 告警。
  - 日志轮转、定期清理、日志目录独立分区（避免拖垮根分区）。
  - 容器限制日志大小：`--log-opt max-size=100m`。

## Reference

  - [Red Hat: No space left on
    device](https://access.redhat.com/solutions/1239333)
