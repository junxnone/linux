-----

| Title     | Linux Backup rsnapshot                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:15:31Z`                               |
| Updated @ | `2026-12-07T03:39:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/608) |

-----

# rsnapshot

**rsnapshot** 是基于 `rsync`
与**硬链接**的快照式备份工具：每次备份看起来都是**完整目录**，但未改变的文件通过硬链接共享，因此占用空间接近增量备份。简单、无守护进程、纯文件格式，恢复就是
`cp`。硬链接原理见 [硬链接与软链接](0521_Tools_File_Links.md)。

## 工作原理

``` mermaid
flowchart LR
    A["daily.0 最新快照 完整目录"] --> B["rsync --link-dest 对比 daily.1"]
    B --> C["未变文件 硬链接 同一 inode"]
    B --> D["变化文件 复制新版本"]
    E["轮转 hourly daily weekly monthly"] --> A
```

图中：每次备份时先把旧快照目录轮转，再用 `rsync --link-dest` 让没变化的文件指向上一份的同一
inode；因此十个快照不会占十倍空间。

## 安装与配置

``` bash
sudo apt install rsnapshot
```

`/etc/rsnapshot.conf`（**字段间必须用 Tab**）：

``` text
config_version  1.2
snapshot_root   /backup/rsnapshot/
no_create_root  1
cmd_rsync   /usr/bin/rsync
cmd_ssh /usr/bin/ssh
retain  daily   7
retain  weekly  4
retain  monthly 6
verbose 2
lockfile    /var/run/rsnapshot.pid
rsync_long_args --delete --numeric-ids --relative --delete-excluded
exclude /home/*/.cache/
backup  /etc/   localhost/
backup  /home/  localhost/
backup  root@web01:/var/www/    web01/
backup_script   /usr/local/bin/dump-db.sh   localhost/db/
```

``` bash
sudo rsnapshot configtest
sudo rsnapshot -t daily          # 试运行，打印命令
sudo rsnapshot daily
```

## 定时

``` text
# /etc/cron.d/rsnapshot
30 3 * * *   root  /usr/bin/rsnapshot daily
0  4 * * 1   root  /usr/bin/rsnapshot weekly
30 4 1 * *   root  /usr/bin/rsnapshot monthly
```

见 [crontab](0071_Tools_TaskSchedule_crontab.md)。远程主机备份需配置无口令 ssh 密钥，见
[ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md)。

## 目录结构与恢复

``` text
/backup/rsnapshot/
├── daily.0/localhost/home/alice/...
├── daily.1/...
├── weekly.0/...
└── monthly.0/...
```

``` bash
cp -a /backup/rsnapshot/daily.2/localhost/home/alice/doc.txt ~/    # 恢复文件，就是普通拷贝
du -sh /backup/rsnapshot/*                                        # 注意：du 会重复计算硬链接
du -shc /backup/rsnapshot/daily.*                                 # 一次统计才能去重
```

## 对比

| 项目   | rsnapshot  | restic / borg |
| ---- | ---------- | ------------- |
| 存储格式 | 普通文件 + 硬链接 | 专有仓库          |
| 去重粒度 | **文件级**    | 块级            |
| 加密   | 无（需 LUKS）  | 内置            |
| 恢复   | 直接浏览复制     | 需工具（可 mount）  |
| 复杂度  | 极低         | 中             |

见
[restic](0606_Linux_Backup_restic.md)、[borg](0607_Linux_Backup_borg.md)。

## 注意

  - 备份盘用 ext4/xfs 等支持硬链接的文件系统。
  - 大文件（虚拟机镜像、数据库）微小改动也会整文件复制，空间效率差。
  - 数据库先转储再备份，见 [数据库备份与恢复](0610_Linux_Backup_Database.md)。

## Reference

  - [rsnapshot](https://rsnapshot.org/)
