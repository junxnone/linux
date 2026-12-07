-----

| Title     | Linux Deploy Redis                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:59Z`                               |
| Updated @ | `2026-12-07T03:44:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/622) |

-----

# Redis

Redis 是内存键值数据库，支持字符串、哈希、列表、集合、有序集合、Stream
等数据结构，用作**缓存、会话、排行榜、消息队列、分布式锁**。单线程处理命令（I/O
多线程），延迟低。

## 安装与基本操作

``` bash
sudo apt install redis-server
sudo systemctl enable --now redis-server
redis-cli ping                          # PONG
redis-cli
> SET k v EX 60 ; GET k ; DEL k ; TTL k
> HSET user:1 name alice age 30 ; HGETALL user:1
> LPUSH q a b ; RPOP q
> ZADD rank 100 alice ; ZREVRANGE rank 0 9 WITHSCORES
> INFO memory ; INFO stats ; DBSIZE
> SCAN 0 MATCH user:* COUNT 100           # 勿在生产用 KEYS *
```

## 关键配置

``` text
# /etc/redis/redis.conf
bind 127.0.0.1 -::1                      # 不要暴露公网
protected-mode yes
requirepass StrongPassword               # 或 ACL
maxmemory 4gb
maxmemory-policy allkeys-lru             # 淘汰策略
appendonly yes                           # AOF 持久化
appendfsync everysec
save 900 1                               # RDB 快照
```

| 淘汰策略                            | 含义                        |
| ------------------------------- | ------------------------- |
| `noeviction`                    | 满了拒绝写入（默认）                |
| `allkeys-lru` / `allkeys-lfu`   | 对所有 key 做 LRU / LFU（缓存常用） |
| `volatile-lru` / `volatile-ttl` | 只淘汰设置了过期时间的 key           |

## 持久化

| 方式  | 说明              | 取舍                        |
| --- | --------------- | ------------------------- |
| RDB | 定时快照 `dump.rdb` | 恢复快、文件小，可能丢最近数据           |
| AOF | 追加写命令日志         | 更安全（everysec 最多丢 1 秒）、文件大 |
| 混合  | RDB + AOF       | 推荐生产使用                    |

## 高可用与扩展

``` mermaid
flowchart TD
    A["主节点 Master"] -->|异步复制| B["从节点 Replica"]
    A -->|异步复制| C["从节点 Replica"]
    D["Sentinel 哨兵 监控 选主 通知"] --> A
    D --> B
    E["Cluster 16384 个槽位 分片"] --> F["多主多从"]
```

图中：**主从 + Sentinel** 提供自动故障转移；**Cluster** 将数据按哈希槽分片，实现水平扩展。集群见 [Redis
集群](0907_Linux_Cloud_RedisCluster.md)。

## 性能与排错

``` bash
redis-cli --latency                      # 延迟
redis-cli --bigkeys                      # 大 key
redis-cli SLOWLOG GET 10
redis-cli INFO commandstats
redis-benchmark -q -n 100000 -c 50       # 基准测试
```

| 问题         | 方向                                                                               |
| ---------- | -------------------------------------------------------------------------------- |
| 偶发延迟       | 大 key、`KEYS`、持久化 fork（透明大页导致，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)）、慢命令 |
| 内存暴涨       | 未设 `maxmemory`、碎片率高（`mem_fragmentation_ratio`）                                   |
| 被 OOM kill | 见 [OOM 分析](0320_Linux_Perf_OOM.md)；设 `vm.overcommit_memory=1`                    |
| 公网被入侵      | 绑定内网、密码、ACL、防火墙，见 [防火墙](0271_Tools_Networks_Firewall.md)                         |

## Reference

  - [Redis 文档](https://redis.io/docs/)
