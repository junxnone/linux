-----

| Title     | Linux Perf Baseline                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:11Z`                               |
| Updated @ | `2026-11-29T17:06:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/303) |

-----

# 基线与对比

性能数字**本身没有好坏**，只有和参照物比较才有意义。"CPU 使用率 60%"、"磁盘 await 8
ms"是正常还是异常？取决于这台机器**平时**什么样。\*\*基线（baseline）\*\*就是系统在正常状态下的性能指标记录，是判断"变慢了没有""改动有没有效果"的依据。

## 为什么需要基线

| 场景          | 没有基线          | 有基线            |
| ----------- | ------------- | -------------- |
| 接到"系统变慢"的报告 | 无法确认是否真的变慢    | 对比当前与基线，立即看出偏差 |
| 内核/软件升级     | 凭感觉说"好像更快/更慢" | 同一负载下前后对比，量化变化 |
| 容量规划        | 不知道还能承受多少增长   | 观察指标随业务量的增长趋势  |
| 故障排查        | 不知道哪个指标"不正常"  | 与基线偏差最大的指标就是线索 |
| 优化          | 不知道优化是否有效     | 优化前后对比，防止负优化   |

## 基线包含什么

``` mermaid
flowchart TD
    B[基线] --> A["资源指标：CPU 内存 磁盘 网络 的利用率 饱和度 错误"]
    B --> S["服务指标：请求量 延迟 p50 p95 p99 错误率"]
    B --> E["环境信息：硬件 内核版本 配置 软件版本"]
    B --> W["负载特征：时间段 并发 请求类型 数据量"]
```

图中：

  - 基线不只是几个数字，还要记录**条件**：硬件配置、软件版本、负载情况。条件变了，数字就不能直接比较。
  - 资源指标对应 [USE 方法](0300_Linux_Perf_USE.md)，服务指标反映用户感受，见
    [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)。
  - 关键结论：**没有记录条件的基线无法比较**。

## 如何建立基线

### 1\. 持续采集（推荐）

用 `sar`（sysstat）自动记录历史，几乎零成本：

``` bash
sudo apt install sysstat
sudo sed -i 's/ENABLED="false"/ENABLED="true"/' /etc/default/sysstat
sudo systemctl enable --now sysstat           # 默认每 10 分钟采集，保留约 7 天
sar -u -f /var/log/sysstat/sa$(date +%d)      # 查看当天的 CPU 历史
sar -r                                         # 内存历史
sar -d -p                                      # 磁盘历史
sar -n DEV                                     # 网络历史
sar -q                                         # 运行队列与负载
sar -u -s 09:00:00 -e 11:00:00                 # 某时间段
```

详见 [sar](0048_Tools_Networks_sar.md)、[sar
网络指标](0329_Tools_Networks_sar_Network.md)。要看更长的历史或更精细的粒度，使用监控系统（Prometheus
+ Grafana、[netdata](0108_Tools_OS_netdata.md)、Zabbix 等）。

### 2\. 在已知良好状态下做基准测试

新机器上线、系统升级前后，运行固定的测试并保存结果：

``` bash
# 记录环境
(date; uname -a; lscpu; free -h; lsblk; cat /etc/os-release) > env.txt
# 固定的测试：CPU、内存、磁盘、网络
sysbench cpu --threads=4 run | tee sysbench-cpu.txt           # 见 sysbench 文章
fio --name=rr --rw=randread --bs=4k --iodepth=32 --direct=1 --runtime=30 --time_based --output=fio-rr.txt   # 见 fio 文章
iperf3 -c peer -t 30 | tee iperf.txt                           # 见 iperf 文章
```

结果与环境一起归档（用日期和版本命名），见
[sysbench](0333_Tools_Benchmark_sysbench.md)、[fio](0327_Tools_Benchmark_fio.md)、[iperf](0330_Tools_Networks_iperf.md)、[Benchmark](0129_Tools_Benchmark.md)。

## 如何比较

### 同条件、同方法

对比时要保证：

| 要素    | 要求                        |
| ----- | ------------------------- |
| 硬件与配置 | 一致，或明确记录差异                |
| 工作负载  | 同一测试、同样的数据量与并发            |
| 测量方法  | 同样的工具、参数、统计口径             |
| 时间窗口  | 对比相似的业务时段（工作日 vs 周末不可直接比） |
| 系统状态  | 缓存冷热、温度、是否有其他任务在跑         |

### 看分布而非单个数字

``` bash
# 多次运行取统计量，而不是只跑一次
for i in $(seq 10); do ./bench | grep 'ops/s'; done | awk '{s+=$2; ss+=$2*$2; n++} END{m=s/n; print "mean", m, "stddev", sqrt(ss/n-m*m)}'
```

对延迟用百分位（p50/p95/p99）；差异要大于**运行间的自然波动**才有意义，参见
[基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

### 判断"偏差"是否显著

一个简单可靠的做法：基线时期各指标取**均值 $\\mu$ 和标准差 $\\sigma$**，当前值超出 $\\mu \\pm
3\\sigma$，就认为"异常"：

$$ z = \\frac{x - \\mu}{\\sigma}, \\qquad |z| \> 3 \\Rightarrow
\\text{异常} $$

其中：

  - $x$：当前观察值。
  - $\\mu$：基线期间该指标的平均值。
  - $\\sigma$：基线期间的标准差，反映正常波动幅度。
  - $z$：偏离了几个标准差；对近似正态分布的指标，$|z|\>3$ 出现的概率很低，值得关注。

对有周期性的指标（白天高、夜里低），应与**同一时段**的基线比较，而不是全天平均。

## 用基线加速排查

``` mermaid
flowchart TD
    A[收到异常告警] --> B["取当前值 与 同时段基线 对比"]
    B --> C["列出偏离最大的指标"]
    C --> D["偏离的资源就是最先排查的对象"]
    D --> E["结合变更记录 看偏离从何时开始"]
```

图中：

  - 按"偏离基线的程度"给指标排序，比盲目查看所有指标快得多。
  - 偏离开始的时间点与变更记录（发布、配置、流量）对照，常能直接锁定原因。

## 变更前后的对比（A/B）

``` bash
# 变更前：记录
./collect.sh before     # 保存 sar/iostat/应用指标/基准测试结果
# 变更（升级内核、调整 sysctl、换调度器……）
# 变更后：在相同条件下再次记录
./collect.sh after
diff -u before/summary.txt after/summary.txt     # 对比，见 diff 与 patch 文章
```

一次只做一个变更，保留回滚方案，见 [diff 与 patch](0231_Tools_Text_diff.md)。

## 基线管理

  - 记录**时间、版本、配置、负载描述**，写进文档或仓库，见 [git](0244_Tools_git.md)。
  - 系统发生重大变化（硬件、内核、业务）后**重建基线**。
  - 为关键指标设置告警阈值时，参考基线的分位数，而不是拍脑袋。
  - 保留足够长的历史以覆盖周期（日、周、月、季度峰值）。

## 常见问题

1.  **没有历史数据怎么办**：先在"正常"时段采集；也可找一台同配置健康机器做横向对比。
2.  **测试结果波动很大**：缓存、频率调节（turbo/省电）、后台任务、虚拟机邻居噪声；固定 CPU 频率、预热、多次取均值。
3.  **升级后指标变了但不知好坏**：结合服务指标（延迟、错误率）判断，资源指标变化未必是坏事。
4.  **不同机器基线能互通吗**：同型号同配置可参考，不同硬件不能直接对比。
5.  **基线应该多精细**：重点是少量高价值指标（USE 各资源 + 服务延迟/错误），而不是全部。

## 相关文章

  - [USE 方法](0300_Linux_Perf_USE.md)
  - [排错流程](0302_Linux_Perf_Troubleshooting.md)
  - [Benchmark](0129_Tools_Benchmark.md)
  - [netdata](0108_Tools_OS_netdata.md)
