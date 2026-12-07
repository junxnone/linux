-----

| Title     | Linux Deploy PostgreSQL                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:45Z`                               |
| Updated @ | `2026-12-07T03:44:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/620) |

-----

# PostgreSQL 运维

PostgreSQL
是功能强大的开源关系数据库。运维重点：**安装与配置、认证（pg\_hba.conf）、备份恢复、复制、VACUUM、监控、慢查询优化**。

## 安装与基本操作

``` bash
sudo apt install postgresql
sudo systemctl enable --now postgresql
sudo -u postgres psql
```

``` sql
CREATE ROLE app LOGIN PASSWORD 'secret';
CREATE DATABASE appdb OWNER app;
\l  \du  \c appdb  \dt  \d+ tablename  \x
SELECT version();
```

配置文件（`SHOW
config_file;`）：`postgresql.conf`、`pg_hba.conf`、`pg_ident.conf`。

## 关键配置

``` text
# postgresql.conf（4 核 16G 示例）
listen_addresses = '*'
max_connections = 200
shared_buffers = 4GB             # 约内存 25%
effective_cache_size = 12GB      # 约内存 75%
work_mem = 16MB
maintenance_work_mem = 1GB
wal_level = replica
max_wal_size = 8GB
checkpoint_completion_target = 0.9
log_min_duration_statement = 500 # 记录 >500ms 的慢查询
```

``` text
# pg_hba.conf：类型 数据库 用户 地址 认证方法
local   all   postgres                peer
host    appdb app     10.0.0.0/24     scram-sha-256
```

``` bash
sudo systemctl reload postgresql       # 改 pg_hba.conf 后
psql -c "SELECT pg_reload_conf();"
```

## 监控与维护

``` sql
SELECT * FROM pg_stat_activity WHERE state <> 'idle';           -- 当前会话
SELECT pg_size_pretty(pg_database_size('appdb'));
SELECT relname, n_dead_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;
SELECT query, calls, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;  -- 需扩展
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
SELECT pg_terminate_backend(pid);                               -- 结束会话
VACUUM (VERBOSE, ANALYZE) tablename;
REINDEX TABLE tablename;
```

**VACUUM**：MVCC 会产生死元组，autovacuum 自动清理；监控 `n_dead_tup` 与表膨胀。

## 复制与高可用

``` mermaid
flowchart LR
    A["主库 Primary 写入 WAL"] -->|流复制| B["从库 Standby 只读"]
    A -->|WAL 归档| C["归档存储 PITR"]
    D["Patroni 或 repmgr 自动故障切换"] --> A
    D --> B
    E["PgBouncer 连接池"] --> A
```

图中：WAL（预写日志）通过流复制发给从库；归档用于时间点恢复；Patroni/repmgr 负责故障转移；PgBouncer
缓解连接数过多。备份见 [数据库备份与恢复](0610_Linux_Backup_Database.md)。

## 排错

| 问题                            | 方向                                         |
| ----------------------------- | ------------------------------------------ |
| 连接数耗尽                         | `pg_stat_activity`，连接池，调 `max_connections` |
| 慢查询                           | `pg_stat_statements`、`EXPLAIN ANALYZE`、索引  |
| 磁盘增长                          | WAL 堆积（复制槽未消费）、表膨胀                         |
| `FATAL: no pg_hba.conf entry` | 补 `pg_hba.conf` 并 reload                   |
| 复制延迟                          | `pg_stat_replication` 的 lag                |

监控指标可通过 `postgres_exporter` 接入 [Prometheus 与
Grafana](0630_Linux_Ops_Prometheus.md)。性能调优见
[慢查询与调优](0908_Linux_Cloud_SlowQuery.md)。

## Reference

  - [PostgreSQL 文档](https://www.postgresql.org/docs/current/)
