-----

| Title     | Linux Cloud SlowQuery                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:53Z`                               |
| Updated @ | `2026-12-06T04:56:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/908) |

-----

# 慢查询与调优

数据库性能问题多数来自**少数慢查询**：缺索引、全表扫描、不合理的 JOIN、锁等待、统计信息过期。方法：**发现（慢日志/统计）→
分析（EXPLAIN）→ 优化（索引/SQL/配置）→ 验证**。数据库运维见 [MySQL 与
MariaDB](0621_Linux_Deploy_MySQL.md)、[PostgreSQL
运维](0620_Linux_Deploy_PostgreSQL.md)。

## 1 发现慢查询

MySQL：

``` sql
SET GLOBAL slow_query_log = 1; SET GLOBAL long_query_time = 0.5; SET GLOBAL log_queries_not_using_indexes = 1;
SHOW FULL PROCESSLIST;                                              -- 当前运行的查询与状态
SELECT * FROM sys.statement_analysis ORDER BY total_latency DESC LIMIT 10;      -- performance_schema 汇总
SELECT * FROM sys.schema_unused_indexes;
```

``` bash
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log
pt-query-digest /var/log/mysql/slow.log | head -80                  # Percona Toolkit：按指纹聚合，总耗时/次数/平均/95 分位
```

PostgreSQL：

``` sql
ALTER SYSTEM SET log_min_duration_statement = '500ms'; SELECT pg_reload_conf();
CREATE EXTENSION pg_stat_statements;
SELECT query, calls, round(total_exec_time) total_ms, round(mean_exec_time::numeric,2) mean_ms, rows
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
SELECT pid, now()-query_start AS dur, state, wait_event_type, wait_event, query FROM pg_stat_activity WHERE state <> 'idle' ORDER BY dur DESC;
```

**按总耗时（调用次数 × 平均）排序**，而不是单看最慢的一条：高频中等耗时的查询往往消耗最多资源。

## 2 分析执行计划

``` sql
EXPLAIN ANALYZE SELECT ...;                      -- PostgreSQL：真实执行，带实际行数/时间/缓冲命中 (BUFFERS)
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;
EXPLAIN ANALYZE SELECT ...;                      -- MySQL 8.0.18+：同样返回实际耗时（树形）
EXPLAIN FORMAT=JSON SELECT ...;
```

| 关注点                                       | 含义与对策                                                          |
| ----------------------------------------- | -------------------------------------------------------------- |
| **Seq Scan / type=ALL**（全表扫描）             | 缺索引或索引不可用；大表需加索引                                               |
| 估算行数 vs 实际行数差异大                           | 统计信息过期：`ANALYZE`/`ANALYZE TABLE`；`default_statistics_target`   |
| **Index Scan vs Index Only Scan（覆盖索引）**   | 覆盖索引避免回表                                                       |
| Nested Loop 大表 × 大表                       | 缺 JOIN 列索引，或应改 Hash/Merge Join                                 |
| Sort / `Using filesort`、`Using temporary` | 缺排序索引，`work_mem`/`tmp_table_size` 不足                           |
| `rows` 巨大、`filtered` 低                    | 条件选择性差                                                         |
| `Buffers: shared read` 多                  | 缓存未命中，物理读（IO 瓶颈，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)） |

## 3 常见优化

| 问题                     | 解决                                                                                                                     |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 无索引                    | `CREATE INDEX idx ON t(col1, col2)`（**联合索引遵循最左前缀**；等值列在前，范围列在后）                                                        |
| 索引失效                   | 对列用函数/运算 `WHERE DATE(created)=...`、`LIKE '%abc'`、隐式类型转换（字符串列用数字比较）、`OR` 跨列                                             |
| `SELECT *`             | 只取需要的列，利于覆盖索引                                                                                                          |
| **N+1 查询**             | 应用循环里逐条查询：改 JOIN/`IN` 批量，见 [Jaeger 链路追踪](0895_Linux_Cloud_Jaeger.md) 中重复 span                                          |
| 深分页 `LIMIT 100000, 20` | 用**游标/Keyset 分页**：`WHERE id > last_id ORDER BY id LIMIT 20`                                                            |
| 大事务/长事务                | 拆小，避免锁与 MVCC 膨胀（PG `idle in transaction`）                                                                              |
| 锁等待                    | `SHOW ENGINE INNODB STATUS`；PG `pg_locks` + `pg_blocking_pids()`；统一加锁顺序                                                |
| COUNT(\*) 慢            | 估算（PG `reltuples`）、汇总表/缓存                                                                                              |
| 写入慢                    | 批量 INSERT/`COPY`、减少索引、`innodb_flush_log_at_trx_commit`、`synchronous_commit`，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md) |
| 碎片/膨胀                  | PG `VACUUM (ANALYZE)`/`pg_repack`；MySQL `OPTIMIZE TABLE`                                                               |
| 表太大                    | 分区（范围/哈希）、归档历史数据、读写分离                                                                                                  |

``` sql
-- 示例：优化前后
EXPLAIN SELECT * FROM orders WHERE user_id = 42 AND status = 'paid' ORDER BY created_at DESC LIMIT 20;   -- type=ALL Using filesort
CREATE INDEX idx_orders_user_status_created ON orders (user_id, status, created_at DESC);                  -- 过滤 + 排序一次完成
```

## 4 配置与资源

| 引擎         | 关键参数                                                                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| MySQL      | `innodb_buffer_pool_size`（内存的 60–70%）、`innodb_log_file_size`、`max_connections`、`tmp_table_size`/`max_heap_table_size`、`sort_buffer_size`（别过大） |
| PostgreSQL | `shared_buffers`（25%）、`effective_cache_size`（75%）、`work_mem`（每个排序/哈希节点，注意乘并发）、`maintenance_work_mem`、`random_page_cost`（SSD 设 1.1）            |
| 通用         | 连接池（PgBouncer/ProxySQL）避免连接风暴；NUMA/THP 设置，见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md)、[THP 与 HugePages 调优](0652_Linux_Perf_THP.md)      |

## 5 验证与持续

``` mermaid
flowchart LR
    A["监控 慢日志 pg_stat_statements 告警"] --> B["pt-query-digest 找 Top 查询"]
    B --> C["EXPLAIN ANALYZE 定位 扫描 排序 JOIN"]
    C --> D["加索引 改 SQL 调参数 在测试库验证"]
    D --> E["上线后 对比 耗时 与 IO CPU"]
    E --> A
```

图中：**数据驱动闭环**：只优化真实 Top 查询；每次只改一个变量；改前后用相同负载对比（`pgbench`、`sysbench`，见
[pgbench](0669_Linux_Perf_pgbench.md)、[sysbench](0333_Tools_Benchmark_sysbench.md)）。

系统层配合：`iostat`/`vmstat` 判断是 CPU、IO 还是锁，见
[服务器卡顿排查案例](0691_Linux_Perf_CaseSlow.md)、[磁盘 IO
打满案例](0694_Linux_Perf_CaseDiskIO.md)；监控接入 [Prometheus 与
Grafana](0630_Linux_Ops_Prometheus.md)（`mysqld_exporter`/`postgres_exporter`）。

## 工具

`pt-query-digest`、`pg_stat_statements`、`pgBadger`（PG
日志报告）、`EXPLAIN`/`dalibo explain`（可视化）、`pev2`、`sys
schema`、`performance_schema`、`auto_explain`（记录慢查询的计划）、Percona
Monitoring and Management（PMM）。

## Reference

  - [MySQL
    优化](https://dev.mysql.com/doc/refman/8.0/en/optimization.html)
  - [PostgreSQL
    性能提示](https://www.postgresql.org/docs/current/performance-tips.html)
