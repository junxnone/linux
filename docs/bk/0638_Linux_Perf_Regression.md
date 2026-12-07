-----

| Title     | Linux Perf Regression                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:08Z`                               |
| Updated @ | `2026-12-07T03:59:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/638) |

-----

# 性能回归测试

每次代码、依赖、内核或配置变更都可能让系统**变慢**。性能回归测试把基准测试自动化，在合并或发布前发现性能下降，而不是等用户反馈。

## 回归检测流程

``` mermaid
flowchart LR
    A["提交代码 或 升级依赖"] --> B["CI 构建"]
    B --> C["在固定环境运行基准测试 多次"]
    C --> D["与基线 主干 对比 统计显著性"]
    D --> E{"退化超过阈值"}
    E -->|是| F["阻断合并 或 告警 并 二分定位"]
    E -->|否| G["更新基线 归档结果"]
```

图中：关键是**固定环境、多次运行、统计比较**；单次测量的噪声会掩盖真实的 5% 回归。

## 稳定的测试环境

| 要点        | 做法                                                                                       |
| --------- | ---------------------------------------------------------------------------------------- |
| 独占机器      | 专用裸机/固定规格实例，避免邻居噪声                                                                       |
| 固定 CPU 频率 | `cpupower frequency-set -g performance`，见 [CPU governor 调优](0646_Linux_Perf_Governor.md) |
| 关闭干扰      | 关 Turbo（视需要）、`isolcpus`/`taskset` 绑核，见 [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md)  |
| 预热        | 先跑几轮丢弃（JIT、缓存、页缓存）                                                                       |
| 控制缓存      | 需要冷缓存时 `echo 3 > /proc/sys/vm/drop_caches`，见 [页缓存](0326_Linux_Perf_PageCache.md)         |
| 固定数据与种子   | 相同输入与随机种子                                                                                |
| 多次重复取统计量  | 至少 10 次，报告中位数、p95 与置信区间                                                                  |

## 工具

``` bash
hyperfine --warmup 3 --runs 20 './build/old' './build/new'        # 命令级对比
perf stat -r 10 ./app                                              # 重复 10 次，输出均值与方差
sysbench cpu --threads=4 run
wrk -t4 -c64 -d30s http://localhost:8080/
```

| 层次      | 工具                                                                              |
| ------- | ------------------------------------------------------------------------------- |
| 微基准     | Google Benchmark（C++）、`pytest-benchmark`、JMH（Java）、Go `testing.B` + `benchstat` |
| 系统/应用基准 | [sysbench](0333_Tools_Benchmark_sysbench.md)、`wrk`、`fio`                        |
| 追踪对比    | 差分火焰图（`difffolded.pl`）对比两个版本的热点                                                 |
| 持续基准平台  | Continuous Benchmarking 服务、`asv`（Python）、Bencher                                |

## 统计比较

``` bash
go test -bench=. -count=10 > old.txt ; go test -bench=. -count=10 > new.txt
benchstat old.txt new.txt        # 输出变化百分比与 p 值，p>0.05 视为噪声
```

判定退化的建议：**变化 \> 阈值（如 5%）且统计显著**。

## 定位退化

1.  **二分法**（`git bisect run ./bench.sh`）找到引入退化的提交。
2.  **差分火焰图**看哪些函数时间增加，见 [火焰图](0340_Tools_Perf_FlameGraph.md)。
3.  `perf stat` 对比 IPC、cache-miss、分支预测，判断是算法还是微架构问题。
4.  内核或系统升级导致的退化需对比 [微码与漏洞缓解的性能影响](0647_Linux_Perf_Mitigations.md) 与
    sysctl 差异。

<!-- end list -->

``` bash
git bisect start HEAD v1.2 && git bisect run sh -c 'make -s && ./bench.sh | awk "{exit \$1 > 120}"'
```

## 注意

  - 云环境噪声大，使用相对比较（A/B 同时跑）。
  - 基线随硬件变化需重建；记录环境信息（内核版本、CPU 型号、配置）。
  - 注意基准测试的陷阱，见 [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## Reference

  - [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)
  - [hyperfine](https://github.com/sharkdp/hyperfine)
