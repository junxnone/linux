-----

| Title     | Linux Cloud RedisCluster                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:45Z`                               |
| Updated @ | `2026-12-06T04:56:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/907) |

-----

# Redis 集群

单实例 [Redis](0622_Linux_Deploy_Redis.md) 有**容量与可用性**上限。扩展方案：**主从复制 +
Sentinel（高可用）**、**Redis Cluster（分片 +
高可用）**。选哪个取决于**数据量是否超过单机内存**与**是否需要水平扩展写入**。

## 对比

| 方案                          | 容量            | 高可用          | 复杂度             |
| --------------------------- | ------------- | ------------ | --------------- |
| 主从复制                        | 单机            | 手动切换         | 低               |
| **Sentinel**                | 单机内存          | **自动故障转移**   | 中（3 个 Sentinel） |
| **Redis Cluster**           | **多主分片，水平扩展** | 每分片主从，自动故障转移 | 较高（客户端需支持，多键限制） |
| 代理分片（Codis、Twemproxy、Envoy） | 多机            | 视实现          | 外部组件            |

## Redis Cluster

``` mermaid
flowchart TD
    K["key CRC16 取模 16384 得到 哈希槽 slot"] --> M1["主节点 A 槽 0 到 5460"]
    K --> M2["主节点 B 槽 5461 到 10922"]
    K --> M3["主节点 C 槽 10923 到 16383"]
    M1 --- S1["从节点 A1"]
    M2 --- S2["从节点 B1"]
    M3 --- S3["从节点 C1"]
```

图中：键通过 `CRC16(key) mod 16384` 映射到 **16384
个哈希槽**，槽分配给各主节点；每个主节点有从节点，主挂掉由从节点**选举接任**（需多数主节点同意）；节点间通过
\*\*gossip（集群总线端口 = 端口 + 10000）\*\*交换状态。

``` bash
# 6 节点（3 主 3 从），redis.conf：cluster-enabled yes  cluster-config-file nodes.conf  cluster-node-timeout 5000  appendonly yes
redis-cli --cluster create 10.0.0.1:6379 10.0.0.2:6379 10.0.0.3:6379 10.0.0.4:6379 10.0.0.5:6379 10.0.0.6:6379 --cluster-replicas 1
redis-cli -c -h 10.0.0.1 -p 6379                      # -c 集群模式：自动跟随 MOVED/ASK 重定向
redis-cli --cluster check 10.0.0.1:6379 ; redis-cli cluster nodes ; redis-cli cluster info ; redis-cli cluster slots
redis-cli --cluster add-node 10.0.0.7:6379 10.0.0.1:6379 ; redis-cli --cluster reshard 10.0.0.1:6379       # 扩容并迁移槽
redis-cli --cluster rebalance 10.0.0.1:6379 ; redis-cli --cluster del-node 10.0.0.1:6379 <node-id>
redis-cli -h 10.0.0.1 cluster failover                # 在从节点上手动故障转移（升级维护）
```

## 使用限制

| 限制              | 说明                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| **多键操作**        | `MGET`、事务、Lua、集合运算要求**所有 key 在同一槽** → 用 **hash tag**：`{user:42}:cart`、`{user:42}:profile`（仅 `{}` 内参与哈希） |
| 只有 DB 0         | 不支持 `SELECT`                                                                                            |
| 客户端必须支持 Cluster | 解析 `MOVED`/`ASK`，缓存槽映射（Jedis Cluster、Lettuce、redis-py-cluster、go-redis）                                 |
| 大 key / 热点 key  | 集中在单槽，无法靠分片摊平，见 [Redis](0622_Linux_Deploy_Redis.md) 的 `--bigkeys`                                       |
| 迁移期间            | `ASK` 重定向，性能略降                                                                                          |

## Sentinel 模式（单分片高可用）

``` text
# sentinel.conf（3 个节点，奇数）
sentinel monitor mymaster 10.0.0.1 6379 2          # 至少 2 个 Sentinel 同意才判定主观下线→客观下线
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

``` bash
redis-cli -p 26379 sentinel get-master-addr-by-name mymaster ; redis-cli -p 26379 sentinel masters ; redis-cli -p 26379 sentinel replicas mymaster
```

客户端通过 Sentinel
获取当前主节点；故障转移期间有**短暂不可写**，且**异步复制可能丢失最近写入**（`min-replicas-to-write`
可缓解）。

## 一致性与故障

| 点                                  | 说明                                                                                                               |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **异步复制**                           | 主确认写入后才异步给从，主崩溃可能**丢数据**；`WAIT n timeout` 可同步等待                                                                  |
| 脑裂                                 | 分区时旧主继续接受写入：`min-replicas-to-write 1`、`min-replicas-max-lag 10`                                                  |
| `cluster-node-timeout`             | 判定节点失败的时间（5–15s），太小易误判                                                                                           |
| `cluster-require-full-coverage no` | 部分槽不可用时仍服务其余槽（默认 yes 整个集群停写）                                                                                     |
| 持久化                                | 每节点 AOF/RDB，见 [Redis](0622_Linux_Deploy_Redis.md)；备份见 [数据库备份与恢复](0610_Linux_Backup_Database.md)                  |
| 全量同步                               | 新从节点 `PSYNC` 触发 RDB fork，可能抖动；`repl-backlog-size` 调大避免频繁全量，THP 关闭，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md) |

## Kubernetes 部署

使用 Redis Operator、Bitnami Helm Chart（`redis-cluster`），**StatefulSet +
稳定网络标识 + PVC**，见 [Helm](0892_Linux_Cloud_Helm.md)、[CSI
存储](0891_Linux_Cloud_CSI.md)；注意 Pod IP 变化需用
`cluster-announce-hostname`/`ip`。

## 排错

| 现象                                                      | 处理                                                                                                          |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `CLUSTERDOWN The cluster is down`                       | 有槽无主节点覆盖，或多数主不可达；`cluster check`、`--cluster fix`                                                            |
| `MOVED` 循环                                              | 客户端不是集群模式（`redis-cli` 少 `-c`）                                                                               |
| `CROSSSLOT Keys in request don't hash to the same slot` | 多键跨槽，用 hash tag                                                                                             |
| 节点反复 fail/ok                                            | 网络抖动、`cluster-node-timeout`、CPU/fork 阻塞、集群总线端口被防火墙拦截                                                        |
| 内存不均                                                    | 槽/大 key 不均，`reshard`/`rebalance`                                                                            |
| 延迟尖刺                                                    | fork/AOF fsync/大 key，见 [Redis](0622_Linux_Deploy_Redis.md)、[redis-benchmark](0671_Linux_Perf_redisbench.md) |

## Reference

  - [Redis Cluster
    规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
  - [Redis
    Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
