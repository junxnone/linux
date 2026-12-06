-----

| Title     | Tools File rclone                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:26Z`                               |
| Updated @ | `2026-12-06T02:56:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/523) |

-----

# rclone

rclone 是"云存储的 rsync"：用统一的命令在本地与 **70+ 种存储**（S3、Google
Drive、OneDrive、Backblaze B2、SFTP、WebDAV、阿里云 OSS
等）之间同步、复制、挂载、加密。传统同步见
[rsync](0044_Tools_Remote_rsync.md)。

## 基本概念

| 概念       | 说明                                   |
| -------- | ------------------------------------ |
| remote   | 在 `rclone config` 中配置的存储，如 `gdrive:` |
| `copy`   | 复制源到目标，不删除目标多余文件                     |
| `sync`   | 使目标与源一致，**会删除目标多余文件**                |
| `move`   | 复制后删除源                               |
| `bisync` | 双向同步                                 |
| `mount`  | 把远端挂载为本地目录（FUSE）                     |
| `crypt`  | 加密层，对文件名与内容加密                        |

## 安装与配置

``` bash
curl https://rclone.org/install.sh | sudo bash
rclone config                  # 交互式添加 remote
rclone listremotes
rclone lsd gdrive:             # 列出顶层目录
rclone ls  gdrive:backup
```

配置文件在 `~/.config/rclone/rclone.conf`，含令牌，注意保护权限。

## 常用命令

``` bash
rclone copy /data gdrive:backup -P                      # -P 显示进度
rclone sync /data s3:mybucket/data --dry-run            # 先试运行
rclone sync /data s3:mybucket/data --transfers 16 --checkers 32
rclone copy gdrive:photos /srv/photos --include '*.jpg'
rclone check /data s3:mybucket/data                     # 校验一致性
rclone size s3:mybucket
rclone mount gdrive: /mnt/gdrive --vfs-cache-mode writes &
rclone ncdu gdrive:                                     # 交互式查看空间
rclone serve webdav /srv/data --addr :8080
```

## 同步流程

``` mermaid
flowchart LR
    A["源 本地或远端"] --> B["列出文件 比较大小 修改时间 哈希"]
    B --> C["计算差异"]
    C --> D["并发 transfers 上传下载"]
    D --> E{"命令类型"}
    E -->|sync| F["删除目标多余文件"]
    E -->|copy| G["保留多余文件"]
```

图中：rclone 先比较元数据确定差异，只传输变化的文件；`sync` 与 `copy` 的差别仅在是否清理目标多余文件。

## 定时备份

``` bash
# /etc/cron.d/backup
0 3 * * * root rclone sync /data crypt:backup --log-file /var/log/rclone.log --log-level INFO
```

定时任务见 [crontab](0071_Tools_TaskSchedule_crontab.md)。

## 注意

  - `sync` 前务必 `--dry-run`；加 `--backup-dir` 保留被覆盖文件。
  - 无法比较哈希的存储（部分 WebDAV）用 `--size-only` 或 `--checksum` 视情况选择。
  - Google Drive 有 API 配额，大量小文件请使用自己的 client\_id。

## Reference

  - [rclone 文档](https://rclone.org/docs/)
