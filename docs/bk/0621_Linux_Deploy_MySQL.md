-----

| Title     | Linux Deploy MySQL                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:52Z`                               |
| Updated @ | `2026-12-07T03:43:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/621) |

-----

# MySQL 与 MariaDB

MySQL 与其社区分支 **MariaDB** 是最常用的开源关系数据库之一，默认存储引擎
**InnoDB**（事务、行锁、崩溃恢复）。运维关注：安装安全、配置调优、用户权限、备份、主从复制、慢查询。

## 安装与初始化

``` bash
sudo apt install mysql-server            # 或 mariadb-server
sudo mysql_secure_installation
sudo systemctl enable --now mysql
sudo mysql
```

``` sql
CREATE DATABASE appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'app'@'10.0.0.%' IDENTIFIED BY 'strong_pw';
GRANT SELECT,INSERT,UPDATE,DELETE ON appdb.* TO 'app'@'10.0.0.%';
SHOW GRANTS FOR 'app'@'10.0.0.%';
SHOW DATABASES; SHOW PROCESSLIST; SHOW ENGINE INNODB STATUS\G
```

## 关键配置

``` ini
# /etc/mysql/mysql.conf.d/mysqld.cnf（16G 内存示例）
[mysqld]
bind-address = 0.0.0.0
character-set-server = utf8mb4
innodb_buffer_pool_size = 10G        # 约内存 60-70%
innodb_log_file_size = 1G
innodb_flush_log_at_trx_commit = 1   # 1 最安全；2 性能更高但可能丢 1 秒
max_connections = 500
slow_query_log = 1
long_query_time = 1
log_bin = mysql-bin
server_id = 1
```

## 主从复制

``` mermaid
flowchart LR
    A["主库 写入 binlog"] --> B["从库 IO 线程 拉取写入 relay log"]
    B --> C["从库 SQL 线程 重放"]
    C --> D["从库数据 只读 用于读扩展与备份"]
```

图中：主库把变更写入二进制日志（binlog），从库的 IO 线程拉取、SQL 线程重放；延迟看 `SHOW REPLICA STATUS` 的
`Seconds_Behind_Source`。

``` sql
-- 从库
CHANGE REPLICATION SOURCE TO SOURCE_HOST='10.0.0.1', SOURCE_USER='repl', SOURCE_PASSWORD='pw', SOURCE_AUTO_POSITION=1;
START REPLICA;
SHOW REPLICA STATUS\G
```

## 慢查询

``` bash
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log
pt-query-digest /var/log/mysql/slow.log
```

``` sql
EXPLAIN ANALYZE SELECT ...;
SHOW INDEX FROM t;
```

## 备份

``` bash
mysqldump --single-transaction --all-databases | gzip > all.sql.gz
xtrabackup --backup --target-dir=/backup/full
```

详见 [数据库备份与恢复](0610_Linux_Backup_Database.md)。

## 常见问题

| 现象                     | 处理                                                                                     |
| ---------------------- | -------------------------------------------------------------------------------------- |
| `Too many connections` | 连接池、`max_connections`、找出长连接                                                            |
| `Access denied`        | 用户@主机匹配、认证插件（`caching_sha2_password`）                                                  |
| 磁盘满                    | binlog 过期：`binlog_expire_logs_seconds`；见 [磁盘满排查 inode 耗尽](0574_FileSystem_DiskFull.md) |
| 主从延迟                   | 大事务、单线程重放：开启并行复制                                                                       |
| OOM                    | `innodb_buffer_pool_size` 过大，见 [OOM 分析](0320_Linux_Perf_OOM.md)                        |

调优见 [慢查询与调优](0908_Linux_Cloud_SlowQuery.md)。

## Reference

  - [MySQL 文档](https://dev.mysql.com/doc/)
  - [MariaDB Knowledge Base](https://mariadb.com/kb/en/)
