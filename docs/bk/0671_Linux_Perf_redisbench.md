-----

| Title     | Linux Perf redisbench                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:38Z`                               |
| Updated @ | `2026-12-06T03:29:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/671) |

-----

# redis-benchmark

`redis-benchmark` 是 Redis 自带的压测工具：模拟多客户端、多命令，测 **QPS 与延迟**，可测
pipeline、不同数据大小。用于评估硬件、配置（持久化、网络）、Redis 版本升级。服务见
[Redis](0622_Linux_Deploy_Redis.md)。

## 基本用法

``` bash
redis-benchmark -h 127.0.0.1 -p 6379 -q                         # 默认：50 客户端，10 万请求，所有命令
redis-benchmark -t set,get -n 1000000 -c 100 -d 256 -q          # 只测 SET/GET，100 并发，value 256B
redis-benchmark -t set -P 16 -n 1000000 -q                      # pipeline 16 条命令一批
redis-benchmark -t get -r 1000000 -n 1000000 -q                 # 随机 key 空间 100 万
redis-benchmark --threads 4 -t get -n 2000000 -q                # 多线程（6.0+）
redis-benchmark -a password -h host -t ping,set,get --csv       # 认证并输出 CSV
redis-benchmark -n 100000 eval "return redis.call('incr',KEYS[1])" 1 counter   # 自定义命令
```

| 参数             | 含义           |
| -------------- | ------------ |
| `-c`           | 并发连接数        |
| `-n`           | 总请求数         |
| `-d`           | value 大小（字节） |
| `-P`           | pipeline 深度  |
| `-t`           | 测试命令列表       |
| `-r`           | 随机 key 范围    |
| `--threads`    | 压测线程         |
| `-q` / `--csv` | 简洁 / CSV 输出  |
| `--cluster`    | 集群模式         |

## 解读

``` text
SET: 138888.89 requests per second, p50=0.183 msec
GET: 152439.02 requests per second, p50=0.167 msec
```

典型单机：无 pipeline 约 10 万–20 万 QPS（受网络往返限制），pipeline 后可到百万级。

## 影响因素

``` mermaid
flowchart TD
    A["Redis 吞吐"] --> B["网络往返 RTT 无 pipeline 时主要瓶颈"]
    A --> C["单线程命令执行 CPU"]
    A --> D["持久化 AOF fsync RDB fork"]
    A --> E["value 大小 与 网络带宽"]
    A --> F["连接数 与 客户端线程"]
```

图中：Redis 命令执行是单线程（I/O 可多线程），压测时常先受限于**客户端与网络**；开启 AOF `always` 会把吞吐降到磁盘
fsync 速度，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)。

## 对比实验建议

| 目的          | 做法                                           |
| ----------- | -------------------------------------------- |
| 持久化开销       | 分别 `appendonly no / everysec / always` 测 SET |
| 网络影响        | 本机回环 vs 跨主机（RTT）                             |
| 最佳 pipeline | `-P 1,8,16,64,256`                           |
| 内存与大 value  | `-d 100 / 1024 / 10240`                      |
| 淘汰策略        | `maxmemory` + `allkeys-lru` 下的 SET 性能        |
| I/O 线程      | `io-threads 4`（`redis.conf`），配合 `--threads`  |

## 监控与注意

``` bash
redis-cli --latency-history ; redis-cli INFO commandstats ; redis-cli INFO stats | grep instantaneous_ops
mpstat -P ALL 1                       # Redis 主线程是否单核 100%
```

  - 压测前 `FLUSHALL`（测试库），避免已有数据与内存淘汰影响；绝不要在生产执行。
  - 客户端与服务端放在不同机器；绑核与 NUMA，见 [numactl 与 NUMA
    调优](0650_Linux_Perf_numactl.md)。
  - 关闭 THP 避免 fork 延迟，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)。
  - `memtier_benchmark`（Redis 官方另一工具）提供更真实的读写比与分布。

## Reference

  - [redis-benchmark
    文档](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)
