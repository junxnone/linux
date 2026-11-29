-----

| Title     | Linux Backup tar                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:59:44Z`                               |
| Updated @ | `2026-11-29T16:59:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/292) |

-----

# tar 备份

用 tar 配合压缩、`find`、`cron` 或 systemd timer，就能做出简单可靠的备份方案：全量备份 + 增量备份 +
定期清理 + 校验。对个人电脑、小型服务器和配置文件备份足够使用。打包工具本身见
[tar](0189_Tools_File_tar.md)，大量文件的增量同步更适合
[rsync](0044_Tools_Remote_rsync.md)。

## 备份策略

| 概念                 | 含义                                            |
| ------------------ | --------------------------------------------- |
| 全量备份（Full）         | 备份全部数据，恢复最简单，占用空间和时间多                         |
| 增量备份（Incremental）  | 只备份**上次备份（任意类型）之后**变化的数据，省空间，恢复需要按顺序应用全量和各次增量 |
| 差异备份（Differential） | 备份**上次全量之后**变化的数据，恢复只需全量 + 最近一次差异             |
| 3-2-1 原则           | 至少 3 份副本、2 种存储介质、1 份异地保存                      |

``` mermaid
flowchart LR
    F["周日 全量"] --> I1["周一 增量"] --> I2["周二 增量"] --> I3["周三 增量"]
    F --> D1["周一 差异 对比全量"]
    F --> D2["周二 差异 对比全量"]
```

图中：

  - 上行为增量链：每次只记录与前一次备份的差别，恢复周三要依次应用 全量 → 周一 → 周二 → 周三。
  - 下行为差异备份：每次都与周日全量对比，恢复周二只需要 全量 + 周二差异，但体积会逐日增长。
  - 关键结论：增量省空间但恢复链长；差异恢复简单但体积大；选择取决于数据量与对恢复速度的要求。

## 基础全量备份

``` bash
# 备份家目录，排除缓存与临时文件，带日期的文件名
tar --xattrs --acls -czpf /backup/home-$(date +%F).tar.gz \
    --exclude='*/.cache' --exclude='*/node_modules' --exclude='*.tmp' \
    -C / home

tar -tzf /backup/home-2026-11-30.tar.gz | head       # 验证可读，列出内容
tar -xzpf /backup/home-2026-11-30.tar.gz -C /restore # 恢复到某个目录
```

要点：

  - `-p` 保留权限，`--xattrs --acls` 保留扩展属性与 [ACL](0287_Security_ACL.md)；以
    root 恢复时再使用 `--numeric-owner` 避免用户名映射问题。
  - `-C / home` 让归档内路径是相对的 `home/...`，恢复位置更灵活。
  - **必须定期演练恢复**：从未恢复过的备份只是"希望是备份"。

## 增量备份（GNU tar）

``` bash
# 第 0 级：全量，建立快照文件 snar
tar --listed-incremental=/backup/data.snar -czpf /backup/data-full.tar.gz -C / data

# 之后：增量，只含变化
tar --listed-incremental=/backup/data.snar -czpf /backup/data-inc-$(date +%F).tar.gz -C / data

# 恢复：按顺序解包，先全量后各增量（-G 处理删除的文件）
tar --listed-incremental=/dev/null -xzpf data-full.tar.gz -C /restore
tar --listed-incremental=/dev/null -xzpf data-inc-2026-11-30.tar.gz -C /restore
```

`snar` 文件记录了每个文件的状态，下一次据此判断哪些改动过。想重做全量，删除或换一个 snar 文件。

## 备份脚本示例

``` bash
#!/usr/bin/env bash
set -euo pipefail
SRC=/data
DEST=/backup
KEEP_DAYS=30
STAMP=$(date +%F-%H%M)
LOG=$DEST/backup.log

mkdir -p "$DEST"
tmp=$(mktemp -p "$DEST" .tmp-XXXXXX)
trap 'rm -f "$tmp"' EXIT

tar --xattrs --acls -czpf "$tmp" -C / "${SRC#/}"
sha256sum "$tmp" | sed "s#$tmp#data-$STAMP.tar.gz#" > "$DEST/data-$STAMP.tar.gz.sha256"
mv "$tmp" "$DEST/data-$STAMP.tar.gz"
find "$DEST" -name 'data-*.tar.gz*' -mtime +"$KEEP_DAYS" -delete
echo "$(date -Is) backup ok: data-$STAMP.tar.gz" >> "$LOG"
```

要点：

  - 先写临时文件再 `mv`，避免备份中途失败留下不完整的文件。
  - 保存 SHA256 校验和，恢复前用 `sha256sum -c` 验证完整性。
  - 用 `find ... -mtime +N -delete` 清理过期备份，见
    [find](0043_Tools_File_find.md)。
  - 脚本写法见 [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)（`set -euo
    pipefail`、`trap` 清理）。

## 定时执行

``` bash
sudo crontab -e
# 每天 02:30 备份
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.cron.log 2>&1
```

或使用 [systemd
timer](0253_Tools_TaskSchedule_SystemdTimer.md)，`Persistent=true`
可在机器关机错过时补做，日志也进入 journal。cron 见
[crontab](0071_Tools_TaskSchedule_crontab.md)。

## 通过网络备份

``` bash
# 打包并直接传到远程，不在本地落盘（节省空间）
tar -czpf - -C / data | ssh backup@host 'cat > /backup/data-$(date +%F).tar.gz'
# 加密备份
tar -czpf - -C / data | gpg --symmetric --cipher-algo AES256 -o /backup/data.tar.gz.gpg
# 带宽限制与优先级，避免影响业务
nice -n 19 ionice -c 3 tar -czpf ... 
```

管道与 ssh 见 [管道](0185_Tools_Shell_Pipe.md)、[ssh
密钥](0188_Tools_Remote_ssh_Key.md)；降低对业务影响见 [nice
renice](0248_Tools_Process_nice.md)。加密使用 `gpg` 或
`age`，加密后**密钥/口令必须单独妥善保管**，否则备份无法恢复。

## 数据库与一致性

直接 tar 正在写入的文件（尤其数据库）可能得到**不一致**的备份。做法：

| 对象            | 推荐做法                                         |
| ------------- | -------------------------------------------- |
| MySQL/MariaDB | `mysqldump --single-transaction`，或停写后拷贝      |
| PostgreSQL    | `pg_dump`、`pg_basebackup`                    |
| 虚拟机/大文件       | 先做 [快照](0293_Linux_Backup_Snapshot.md)，再备份快照 |
| 应用目录          | 暂停服务或使用文件系统快照后再 tar                          |

## 备份什么

| 优先   | 内容                                                                 |
| ---- | ------------------------------------------------------------------ |
| 必备   | 用户数据（`/home`）、业务数据、数据库导出                                           |
| 配置   | `/etc`、crontab、自定义 systemd unit、软件源配置                              |
| 软件列表 | `dpkg --get-selections > pkgs.txt`，见 [dpkg](0206_Tools_OS_dpkg.md) |
| 可不备份 | `/proc /sys /dev /run /tmp`、缓存、能重新下载安装的软件                          |

## tar 与其他备份工具对比

| 工具                | 特点               | 适合                                          |
| ----------------- | ---------------- | ------------------------------------------- |
| tar + cron        | 简单透明，无额外依赖       | 少量数据、配置文件                                   |
| rsync             | 增量同步，可镜像         | 同步到另一块盘/主机                                  |
| restic / borg     | 去重、加密、快照式保留策略、校验 | 长期、多版本备份（推荐）                                |
| 文件系统/LVM 快照       | 瞬时一致性点           | 与上面配合，见 [快照](0293_Linux_Backup_Snapshot.md) |
| `dd` / Clonezilla | 整盘镜像             | 系统迁移、裸机恢复                                   |

## 常见问题

1.  **恢复后权限/属主不对**：备份时缺少 `-p`；以 root 恢复并加 `--numeric-owner`。
2.  **备份很大/很慢**：用增量；排除缓存；选择 zstd 压缩（`tar --zstd`）。
3.  **备份盘空间耗尽**：清理策略与监控，见 [du df](0226_Tools_File_DiskUsage.md)。
4.  **tar 提示 `file changed as we read it`**：文件在备份时被修改，数据库/日志常见；用快照。
5.  **符号链接与硬链接**：tar 默认保存链接本身与硬链接关系；恢复时在同一文件系统效果最好。
6.  **以为 RAID 就是备份**：RAID 不防误删、勒索、控制器故障，见
    [RAID](0262_FileSystem_RAID.md)。

## 相关文章

  - [tar](0189_Tools_File_tar.md)
  - [rsync](0044_Tools_Remote_rsync.md)
  - [压缩归档](0020_Tools_File_Archiver.md)
  - [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)
