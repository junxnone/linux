-----

| Title     | Linux Perf Pyroscope                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:30:27Z`                               |
| Updated @ | `2026-12-07T03:58:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/678) |

-----

# Pyroscope 持续剖析

传统剖析是"出问题再手动抓一次"。**持续剖析（Continuous Profiling）** 把
CPU/内存/锁的剖析**长期低开销地采集并存储**，随时回看过去任意时间点、对比两个版本。**Grafana
Pyroscope**（与 Phlare 合并）是主流开源方案；同类有 Parca、Polar Signals。

## 概念

| 概念          | 说明                                                |
| ----------- | ------------------------------------------------- |
| 采集          | 以**低频采样**（如 100Hz）持续收集调用栈，开销通常 1–3%               |
| 存储          | 压缩的 profile 数据，按服务、标签、时间索引                        |
| 查询          | 按时间范围、标签查看火焰图；**差分对比**两个时间段/版本                    |
| 与指标/日志/追踪关联 | 和 Grafana 的 Metrics、Logs、Traces 联动（**可观测性的第四支柱**） |

``` mermaid
flowchart LR
    A["应用 Go Java Python Rust 或 eBPF Agent"] -->|定期推送 profile| B["Pyroscope Server"]
    C["Grafana Alloy eBPF 全系统剖析 无需改代码"] --> B
    B --> D["Grafana Explore Profiles 火焰图 差分"]
    D --> E["与 Prometheus Loki Tempo 关联 Trace to Profile"]
```

图中：既可以应用内集成 SDK 推送，也可用 **eBPF agent** 对整机所有进程无侵入采集；结果在 Grafana
中查看，并与其他观测数据联动。

## 快速体验

``` bash
docker run -d -p 4040:4040 grafana/pyroscope
# 打开 http://localhost:4040
```

Python SDK：

``` python
import pyroscope
pyroscope.configure(
    application_name="my.app",
    server_address="http://pyroscope:4040",
    tags={"region": "cn-east", "version": "1.4.2"},
)
```

Go：`github.com/grafana/pyroscope-go`；Java：Pyroscope Java agent（基于
[async-profiler](0675_Linux_Perf_asyncprofiler.md)）；Python 底层基于
[py-spy](0674_Linux_Perf_pyspy.md)。

## eBPF 全系统采集

``` bash
# Grafana Alloy 的 pyroscope.ebpf 组件，或 Parca agent
# 基于 perf_events + eBPF 采样所有进程栈，无需修改应用或重启
```

需要内核 5.x+、`CAP_BPF/PERFMON`；符号需要帧指针或 DWARF unwinding。eBPF 基础见 [eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)。

## 典型用法

| 场景       | 做法                                                                 |
| -------- | ------------------------------------------------------------------ |
| 发布后变慢    | 用 `version` 标签比较新旧版本，**差分火焰图**看新增热点                                |
| CPU 成本优化 | 按服务聚合找全公司最耗 CPU 的函数                                                |
| 偶发尖刺回溯   | 回看尖刺时间段的火焰图，不用等复现                                                  |
| 内存增长     | alloc/inuse\_space 随时间变化，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md) |
| 容量与成本    | 找出可优化的热点来省机器，见 [容量规划](0637_Linux_Perf_Capacity.md)                 |

## 部署要点

  - **标签基数**：`region`、`version`、`pod` 可以，避免用户 ID。
  - 保留策略：数据量随服务数增长，设置 retention 与对象存储（S3）。
  - 采样频率与开销折中（默认 100Hz）。
  - 安全：profile 里可能含函数名/参数泄漏敏感信息，注意访问控制。
  - 与 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md) 同一套 Grafana
    体系使用。

## 与手动剖析的关系

持续剖析负责**发现与回溯**，精细分析仍用专用工具：[perf](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)、[火焰图](0340_Tools_Perf_FlameGraph.md)、[bpftrace
剖析实战](0679_Linux_Perf_bpftraceCases.md)。

## Reference

  - [Grafana Pyroscope](https://grafana.com/docs/pyroscope/latest/)
  - [Parca](https://www.parca.dev/)
