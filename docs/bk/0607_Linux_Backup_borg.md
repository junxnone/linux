-----

| Title     | Linux Backup borg                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:15:24Z`                               |
| Updated @ | `2026-12-06T03:15:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/607) |

-----

# borg

**BorgBackup（borg）** 是高效的去重备份工具：**块级去重、压缩、认证加密**、通过 SSH
备份到远端。适合多机房、大量小文件的服务器备份；Python 实现、C
加速。与 [restic](0606_Linux_Backup_restic.md) 思路类似。

## 初始化与备份

``` bash
sudo apt install borgbackup
borg init --encryption=repokey-blake2 ssh://backup@host/./borg-repo     # 或本地路径
export BORG_PASSPHRASE='...'            # 或 BORG_PASSCOMMAND
borg create --stats --progress --compression zstd,3 \
  ssh://backup@host/./borg-repo::'{hostname}-{now:%Y-%m-%d_%H%M}' /home /etc \
  --exclude '/home/*/.cache' --exclude '*.tmp'
borg list ssh://backup@host/./borg-repo
borg info ::<archive>
borg check --verify-data repo
```

| 加密模式                     | 说明          |
| ------------------------ | ----------- |
| `repokey`                | 密钥存仓库内，口令保护 |
| `keyfile`                | 密钥存本地，需另行备份 |
| `none` / `authenticated` | 不加密 / 仅认证   |

## 恢复

``` bash
borg extract repo::archive path/in/archive          # 恢复到当前目录
borg mount repo::archive /mnt/borg                  # FUSE 挂载浏览
borg umount /mnt/borg
borg export-tar repo::archive out.tar.gz
```

## 保留与清理

``` bash
borg prune -v --list --keep-daily=7 --keep-weekly=4 --keep-monthly=6 repo
borg compact repo                                    # 回收空间（1.2+）
```

## 自动化脚本

``` bash
#!/bin/bash
set -euo pipefail
export BORG_REPO=ssh://backup@host/./borg-repo BORG_PASSCOMMAND='cat /root/.borg-pass'
borg create --stats --compression zstd,3 ::'{hostname}-{now}' /etc /home /var/www \
  --exclude-caches --exclude '/home/*/.cache'
borg prune --keep-daily 7 --keep-weekly 4 --keep-monthly 6
borg compact
```

配合 `borgmatic` 用 YAML 管理多个仓库、数据库钩子和监控。

## 服务端限制

在备份服务器的 `~/.ssh/authorized_keys` 里限制客户端只能使用 borg 且为追加模式，防止被攻陷的客户端删除备份：

``` text
command="borg serve --restrict-to-path /srv/borg/client1 --append-only",restrict ssh-ed25519 AAAA... client1
```

## 原理

``` mermaid
flowchart LR
    A["文件流"] --> B["可变块切分 滚动哈希"]
    B --> C["块 ID 去重 对比 chunks 索引"]
    C --> D["压缩 加密 认证"]
    D --> E["写入 segment 文件"]
    E --> F["archive 元数据 引用块"]
```

图中：与 restic 同理使用内容定义分块去重；archive 只保存元数据与块引用，因此每次备份很快、空间占用小。

## 注意

  - 一个仓库同时只允许一个写客户端（有锁）。
  - 备份密钥（`borg key export`）到离线位置，丢失将无法解密。
  - 恢复演练与完整性校验应定期执行。

## Reference

  - [BorgBackup 文档](https://borgbackup.readthedocs.io/)
