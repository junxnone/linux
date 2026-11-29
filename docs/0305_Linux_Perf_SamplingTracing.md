---
Title | Linux Perf SamplingTracing
-- | --
Created @ | `2026-11-29T17:06:22Z`
Updated @| `2026-11-29T17:06:22Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/linux/issues/305)

---
# 采样与追踪的区别

观测一个运行中的系统，有两种基本思路：**采样（sampling）**——每隔一段时间"拍一张快照"，推断整体；**追踪（tracing）**——对**每一个**感兴趣的事件都记录一条数据。两者的开销、精度和适用场景不同，选对方法是性能分析的第一步。

## 核心区别

| 对比 | 采样 Sampling | 追踪 Tracing |
| -- | -- | -- |
| 记录什么 | 周期性地看"此刻在做什么"（如调用栈） | 每次事件发生都记录（每个系统调用、函数调用、网络包） |
| 数据量 | 小，与采样频率成正比 | 大，与事件发生率成正比 |
| 开销 | 低且**可控**（调采样频率） | 事件频繁时高，可能显著拖慢系统 |
| 精度 | 统计性：得到"大致比例"，会漏掉短事件 | 精确：不遗漏事件，有准确时间与顺序 |
| 适合回答 | "时间花在哪里？"（热点、占比） | "具体发生了什么？"（事件序列、每次耗时、异常） |
| 典型工具 | `perf record`、`perf top`、火焰图、`top` | `strace`、`ltrace`、`ftrace`、`bpftrace`、`tcpdump`、`blktrace` |

## 直观类比

```mermaid
flowchart LR
    subgraph 采样
      A1["每 10 毫秒看一眼 CPU 在执行哪个函数"] --> A2["统计各函数出现的次数 占比"]
    end
    subgraph 追踪
      B1["每次函数被调用都记一笔 时间戳"] --> B2["得到完整时间线 与 每次耗时"]
    end
```

图中：

- 采样像**监控摄像头定时截图**：用很小的代价看清"大部分时间在做什么"，但漏掉两张截图之间的短暂事件。
- 追踪像**行车记录仪**：每一刻都录，信息完整，但数据量大，长期开启成本高。
- 关键结论：**先用采样找到热点（低开销），再用追踪看细节（高精度）**。

## 采样的原理与统计含义

以 `perf record -F 99` 为例：每秒触发 99 次（一般选质数避免与周期性任务同步），每次记录 CPU 正在执行的**指令地址和调用栈**。若 1000 次采样中，函数 `foo` 出现了 300 次，则可估计 `foo` 占用约 30% 的 CPU 时间。

采样结果的置信度：样本数 $n$ 越多、占比 $p$ 越大，估计越准，标准误差近似为：

$$
\sigma_p \approx \sqrt{\frac{p(1-p)}{n}}
$$

其中：

- $p$：某函数在样本中的占比（如 0.30）。
- $n$：总采样数（如 1000）。
- $\sigma_p$：占比估计的标准误差；此例约为 $\sqrt{0.3 \times 0.7 / 1000} \approx 0.0145$，即 30% ± 1.5% 左右。

因此**占比很小的函数（如 1%）需要大量样本才可靠**；采样时间太短，结果就不稳定。采样的盲点：**极短且稀少的事件几乎不会被采到**；采样只看到"正在 CPU 上"的时间，**等待（睡眠、锁、I/O）不会出现**，见下文的 off-CPU。

## 追踪的原理

追踪通过在代码路径上挂**探针**，事件发生时触发记录：

| 来源 | 说明 | 工具 |
| -- | -- | -- |
| 系统调用 | 进程进出内核的边界 | `strace`（ptrace，开销大）、`perf trace`、bpftrace |
| 内核静态探针 | 内核预置的 tracepoint | `ftrace`、`perf`、bpftrace，见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) |
| 动态探针 | 在任意内核/用户函数入口挂钩 | `kprobe`/`uprobe`，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md) |
| 网络包 | 抓取经过网卡的包 | [tcpdump](0273_Tools_Networks_tcpdump.md) |
| 块 I/O | 每个磁盘请求的生命周期 | [blktrace](0325_Tools_Perf_blktrace.md) |
| 库函数 | 动态库调用 | [ltrace](0344_Tools_Trace_ltrace.md) |

追踪的开销主要来自**每个事件都要处理**：如果事件每秒几十万次，哪怕每次只需微秒，也会影响业务。eBPF 通过在内核里**聚合**（只输出直方图/计数），极大降低了追踪的数据量与开销，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)。

## 如何选择

```mermaid
flowchart TD
    Q["要回答什么问题"] --> A{"CPU 时间花在哪里"}
    A -->|"是"| S["采样：perf record + 火焰图"]
    Q --> B{"进程为什么在等 / 卡住 睡眠 锁 I/O"}
    B -->|"是"| O["追踪调度与阻塞事件：off-CPU 分析 offcputime"]
    Q --> C{"每次请求的具体耗时 异常序列"}
    C -->|"是"| T["追踪：strace ftrace bpftrace"]
    Q --> D{"事件很频繁 系统不能被拖慢"}
    D -->|"是"| E["采样 或 eBPF 内核内聚合"]
```

图中：

- "时间花在哪"——采样，成本低且直观，是性能优化的起点。
- "为什么没在跑"——需要 off-CPU 分析：采样只能看到 on-CPU，等待要靠追踪调度器事件，见 [off-CPU 分析](0341_Tools_Perf_OffCPU.md)。
- "每次具体发生了什么"——追踪，但要控制范围（按进程、按事件、按时间段）。

## 示例对比

同一个问题"这个进程为什么慢"：

```bash
# 采样：CPU 热点（开销约 1–3%）
sudo perf record -F 99 -g -p 1234 -- sleep 30
sudo perf report --stdio | head -40           # 见 perf record 与 report 文章

# 追踪：看它做了哪些系统调用及每个耗时（开销可能是 2–10 倍减速！）
sudo strace -f -T -tt -p 1234 -o trace.txt    # 见 strace 文章
sudo strace -c -p 1234                        # 只做统计汇总（计数/耗时），开销仍较大

# eBPF：低开销地追踪并聚合，只输出直方图
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_read /pid==1234/ { @[comm] = count(); }'
```

`strace` 基于 `ptrace`，每次系统调用都会让被追踪进程停下与调试器交互，开销大，**不要在生产高负载进程上长时间使用**；用 eBPF 或 `perf trace` 代替。

## 其他分类维度

| 维度 | 类型 | 说明 |
| -- | -- | -- |
| 范围 | 全系统 / 进程级 | `perf record -a` vs `-p PID` |
| 目标 | CPU 采样（on-CPU） / 阻塞追踪（off-CPU） | 两者合起来才是完整的时间去向 |
| 方式 | 计数（counters） / 事件日志 | `perf stat` 的计数器 vs `trace` 逐事件日志，见 [perf stat](0337_Tools_Perf_perfstat.md) |
| 实现 | 内核 / 用户态 | 各有取舍，见 [追踪基础设施](0421_Linux_Kernel_Trace_eBPF.md) |
| 观测影响 | 被动 / 主动 | 采样、追踪都是被动读取；注入故障、压测是主动 |

计数器（counters）是第三种常见手段：用硬件/软件计数器累计事件总数（如缓存未命中、上下文切换次数），开销极低，见 [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)。

## 实践原则

1. **先便宜后昂贵**：计数器 → 采样 → 精确追踪；先看整体，再放大细节。
2. **限定范围**：追踪时按 PID、事件类型、时间窗口过滤，避免全量。
3. **了解观测开销**：评估后再在生产使用；先在测试环境演练。
4. **采样要足够长**：占比小的热点需要足够样本，30–60 秒较常见。
5. **交叉验证**：采样与追踪、不同工具的结果互相印证，见 [排错流程](0302_Linux_Perf_Troubleshooting.md)。

## 常见问题

1. **火焰图里看不到我关心的等待时间**：采样只看 on-CPU，用 off-CPU 分析补全。
2. **`strace` 让程序慢了很多**：这是 ptrace 的固有开销，改用 `perf trace` 或 eBPF。
3. **采样结果每次不一样**：样本数不足或负载变化，延长采样时间；对比时保持一致的负载。
4. **想知道一个函数被调用了几次**：采样做不到，需要追踪（uprobe + 计数）。
5. **开启追踪后系统变慢甚至卡死**：事件速率太高，缩小范围、使用聚合，不要把全部事件写入文件。

## 相关文章

- [USE 方法](0300_Linux_Perf_USE.md)
- [perf record 与 report](0338_Tools_Perf_perfrecord.md)
- [strace](0343_Tools_Trace_strace.md)
- [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)

