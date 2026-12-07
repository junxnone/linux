-----

| Title     | Linux Backup Database                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:15:45Z`                               |
| Updated @ | `2026-12-07T03:39:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/610) |

-----

# 数据库备份与恢复

直接拷贝正在运行的数据库文件会得到**不一致**的备份。正确做法：**逻辑备份**（导出 SQL）或**物理备份 +
日志**（一致性快照、WAL/binlog 归档），并支持**时间点恢复（PITR）**。总体策略见
[3-2-1 备份策略](0609_Linux_Backup_321Rule.md)。

## 备份类型

| 类型   | 说明                                   | 优缺点          |
| ---- | ------------------------------------ | ------------ |
| 逻辑备份 | 导出 SQL/数据（`mysqldump`、`pg_dump`）     | 可移植、可跨版本；大库慢 |
| 物理备份 | 复制数据文件（`xtrabackup`、`pg_basebackup`） | 快；需同版本       |
| 日志归档 | binlog、WAL                           | 支持 PITR      |
| 存储快照 | LVM/云盘快照                             | 瞬间；需保证一致     |

## MySQL / MariaDB

``` bash
mysqldump -u root -p --single-transaction --routines --triggers --events --all-databases | gzip > all-$(date +%F).sql.gz
mysqldump --single-transaction mydb > mydb.sql         # InnoDB 一致性快照，不锁表
gunzip -c all.sql.gz | mysql -u root -p                 # 恢复
mysql -u root -p mydb < mydb.sql
# 物理热备
xtrabackup --backup --target-dir=/backup/full
xtrabackup --prepare --target-dir=/backup/full
# 时间点恢复：全量恢复后重放 binlog
mysqlbinlog --start-datetime="2025-01-01 10:00:00" --stop-datetime="2025-01-01 10:30:00" binlog.000123 | mysql -u root -p
```

## PostgreSQL

``` bash
pg_dump -Fc mydb > mydb.dump                  # 自定义格式，支持并行恢复
pg_dumpall > all.sql                          # 含角色
pg_restore -d mydb -j 4 mydb.dump
pg_basebackup -D /backup/base -Ft -z -P -X stream      # 物理基础备份
```

WAL 归档（PITR）：

``` text
# postgresql.conf
archive_mode = on
archive_command = 'test ! -f /archive/%f && cp %p /archive/%f'
```

恢复时放入 `recovery.signal` 并设置 `restore_command`、`recovery_target_time`。

## Redis / MongoDB

``` bash
redis-cli BGSAVE && cp /var/lib/redis/dump.rdb /backup/        # RDB 快照；AOF 更实时
mongodump --out /backup/mongo-$(date +%F) ; mongorestore /backup/mongo-...
```

## 时间点恢复

``` mermaid
flowchart LR
    A["每日全量备份"] --> B["恢复全量到测试库"]
    C["持续归档 binlog 或 WAL"] --> D["重放日志到目标时间点"]
    B --> D
    D --> E["数据恢复到误操作前一刻"]
```

图中：全量备份提供起点，持续归档的日志把数据推进到任意时刻，可恢复到 `DROP TABLE` 之前。

## 自动化脚本示例

``` bash
#!/bin/bash
set -euo pipefail
DIR=/backup/db; mkdir -p "$DIR"
mysqldump --single-transaction --all-databases | gzip > "$DIR/all-$(date +%F).sql.gz"
find "$DIR" -name 'all-*.sql.gz' -mtime +14 -delete
restic backup "$DIR"                          # 再推送到异地，见 [restic](0606_Linux_Backup_restic.md)
```

## 要点

  - **恢复演练**：定期把备份恢复到测试库并校验行数/校验和。
  - 备份文件加密、异地保存；凭据放 `~/.my.cnf`（权限 600）而非命令行。
  - 大库在从库上做备份，避免影响主库。
  - 数据库运维见 [PostgreSQL 运维](0620_Linux_Deploy_PostgreSQL.md)、[MySQL 与
    MariaDB](0621_Linux_Deploy_MySQL.md)。

## Reference

  - [MySQL
    备份](https://dev.mysql.com/doc/refman/8.0/en/backup-and-recovery.html)
  - [PostgreSQL 备份](https://www.postgresql.org/docs/current/backup.html)
