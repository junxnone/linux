-----

| Title     | Linux Backup restic                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:15:08Z`                               |
| Updated @ | `2026-12-07T03:39:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/606) |

-----

# restic

**restic**
是现代的命令行备份工具：**加密、去重、增量快照、多种后端**（本地、SFTP、S3、B2、Azure、rclone），单个二进制，无需服务端。备份策略原则见
[3-2-1 备份策略](0609_Linux_Backup_321Rule.md)。

## 初始化与备份

``` bash
sudo apt install restic
export RESTIC_REPOSITORY=/mnt/backup/repo            # 或 sftp:user@host:/path  s3:s3.amazonaws.com/bucket
export RESTIC_PASSWORD_FILE=/root/.restic-pass       # 仓库口令，丢失则数据无法恢复
restic init
restic backup /home /etc --exclude-file=excludes.txt --tag daily
restic snapshots
restic check                                         # 校验仓库完整性
restic check --read-data-subset=5%
restic stats
```

## 恢复

``` bash
restic restore latest --target /tmp/restore
restic restore <snapshot-id> --target /tmp/r --include /home/alice/doc
restic mount /mnt/restic                             # FUSE 浏览所有快照，直接复制
restic diff <id1> <id2>                              # 比较快照
restic dump latest /etc/passwd
```

## 保留策略与清理

``` bash
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --keep-yearly 3 --prune
restic prune
```

## 去重原理

``` mermaid
flowchart LR
    A["文件 内容定义分块 CDC"] --> B["每块计算 SHA256"]
    B --> C{"仓库已有该块"}
    C -->|是| D["只记录引用"]
    C -->|否| E["加密压缩 写入仓库"]
    D --> F["快照 = 块列表 元数据 树"]
    E --> F
```

图中：数据被切成块，**块的哈希相同即视为同一块**，所以多次备份、多台机器之间的重复数据只存一份；每块都用仓库密钥加密。

## 自动化

``` ini
# /etc/systemd/system/restic-backup.service
[Service]
Type=oneshot
EnvironmentFile=/etc/restic/env
ExecStart=/usr/bin/restic backup /home /etc --tag daily
ExecStartPost=/usr/bin/restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

``` ini
# restic-backup.timer
[Timer]
OnCalendar=daily
Persistent=true
[Install]
WantedBy=timers.target
```

定时见 [systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md)。

## 与其它工具对比

| 项目      | restic  | borg   | rsync    |
| ------- | ------- | ------ | -------- |
| 加密      | 内置，强制   | 内置     | 无        |
| 去重      | 块级      | 块级     | 无（文件级增量） |
| 后端      | 丰富（云原生） | SSH/本地 | SSH/本地   |
| 并发/多客户端 | 支持多写    | 单写     | —        |
| 速度      | 较快      | 快      | 快        |

见 [borg](0607_Linux_Backup_borg.md)、[rsync](0044_Tools_Remote_rsync.md)。

## 注意

  - **定期做恢复演练**，备份只有能恢复才算数。
  - 口令/密钥单独保管（不要只存在被备份的机器）。
  - 防勒索：后端使用追加模式（`rest-server --append-only`）或对象锁。

## Reference

  - [restic 文档](https://restic.readthedocs.io/)
