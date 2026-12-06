-----

| Title     | Linux Perf pgbench                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:23Z`                               |
| Updated @ | `2026-12-06T03:29:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/669) |

-----

# pgbench

`pgbench` 是 PostgreSQL 自带的基准测试工具，模拟类 TPC-B
的银行事务，测量**TPS（每秒事务数）与延迟**，用于评估硬件、配置、版本升级的数据库性能。PostgreSQL
运维见 [PostgreSQL 运维](0620_Linux_Deploy_PostgreSQL.md)。

## 流程

``` bash
createdb bench
pgbench -i -s 100 bench                  # 初始化：scale=100 约 1.5GB（1 scale ≈ 10 万行 accounts）
pgbench -c 32 -j 4 -T 60 -P 5 bench      # 32 客户端、4 线程、60 秒、每 5 秒报告进度
pgbench -c 32 -j 4 -T 60 -S bench        # 只读（SELECT only）
pgbench -c 32 -j 4 -T 60 -N bench        # 不更新 branches/tellers（减少热点）
pgbench -c 8 -T 60 -f custom.sql bench   # 自定义脚本
pgbench -c 32 -T 60 -M prepared -r bench # 预编译语句；-r 打印每条语句平均延迟
```

输出：

``` text
tps = 3250.4 (without initial connection time)
latency average = 9.8 ms
latency stddev = 4.1 ms
```

| 参数                     | 含义                              |
| ---------------------- | ------------------------------- |
| `-s`                   | 数据规模（初始化）                       |
| `-c`                   | 并发客户端数                          |
| `-j`                   | 工作线程数（客户端多时才加）                  |
| `-T` / `-t`            | 运行时长 / 每客户端事务数                  |
| `-S` / `-N`            | 只读 / 简化写                        |
| `-M`                   | 协议：simple / extended / prepared |
| `-R`                   | 限速（目标 TPS），测延迟用                 |
| `--progress-timestamp` | 带时间戳进度                          |

## 设计测试

| 目的       | 方法                                                                               |
| -------- | -------------------------------------------------------------------------------- |
| 数据能否放进内存 | `-s` 使数据 \< `shared_buffers`（内存型）或 \>\> 内存（磁盘型）                                  |
| 找最佳并发    | 逐步增加 `-c`（8、16、32…128），观察 TPS 拐点；见 [Little 定律与排队论](0636_Linux_Perf_LittleLaw.md) |
| 对比配置     | 每次只改一个参数，重复 3 次取中位数                                                              |
| 延迟特性     | `-R` 固定速率，看 p95/p99（用 `--log` 日志计算）                                              |
| 写持久性影响   | 对比 `synchronous_commit` on/off，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)        |

## 测试过程中观测

``` mermaid
flowchart LR
    A["pgbench 客户端"] --> B["PostgreSQL"]
    B --> C["CPU mpstat pidstat"]
    B --> D["磁盘 iostat WAL 写"]
    B --> E["锁与等待 pg_stat_activity wait_event"]
    B --> F["检查点 pg_stat_bgwriter"]
```

图中：压测时同时看数据库内部的等待事件与系统资源，才能判断瓶颈在 CPU、WAL 刷盘还是锁争用，工具见 [iostat
详解](0323_Tools_OS_iostat_Detail.md)。

``` sql
SELECT wait_event_type, wait_event, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY 1,2 ORDER BY 3 DESC;
```

## 注意

  - **在与生产相同配置的独立环境**测试，不要打到线上库。
  - 压测机与数据库机分离，避免互相抢资源；客户端本身也可能成为瓶颈（`-j`）。
  - 预热后再取数据（先跑一轮）。
  - 默认负载是小事务，不代表你的业务；更真实的用 `sysbench`（MySQL 也适用）、HammerDB、自定义脚本，见
    [sysbench](0333_Tools_Benchmark_sysbench.md)、[基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## Reference

  - [pgbench 文档](https://www.postgresql.org/docs/current/pgbench.html)
