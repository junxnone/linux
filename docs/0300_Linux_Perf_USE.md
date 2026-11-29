---
Title | Linux Perf USE
-- | --
Created @ | `2026-11-29T17:00:26Z`
Updated @| `2026-11-29T17:00:26Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/linux/issues/300)

---
# USE 方法

USE 方法是 Brendan Gregg 提出的**系统性能排查清单法**：对每一种资源（CPU、内存、磁盘、网络……），依次检查三项指标 —— **Utilization（利用率）、Saturation（饱和度）、Errors（错误）**。它用最少的步骤覆盖整个系统，避免"凭直觉乱查"。

## 三个指标

| 指标 | 含义 | 举例 |
| -- | -- | -- |
| Utilization 利用率 | 资源**忙碌**的时间比例或已用容量比例 | CPU 使用率 80%、磁盘 `%util` 95%、内存已用 90% |
| Saturation 饱和度 | 资源**过载**，有额外工作在**排队/等待** | CPU 运行队列长度、磁盘 `aqu-sz`、交换（swap）活动 |
| Errors 错误 | 资源报告的**错误事件数** | 磁盘 I/O 错误、网卡丢包/CRC 错误、ECC 内存错误 |

资源的"瓶颈"通常表现为**高利用率伴随饱和**；而饱和度即使在利用率不高时也可能出现（例如突发的短时尖峰）。

```mermaid
flowchart LR
    W["到来的工作"] --> Q["队列 饱和度"]
    Q --> R["资源 利用率：忙闲比例"]
    R --> D["完成的工作"]
    R -.-> E["错误 Errors"]
```

图中：

- 工作先在**队列**中等待，再由**资源**处理；利用率描述资源忙不忙，饱和度描述队列有多长（有多少工作在等），错误则是资源本身出问题的事件。
- 关键结论：利用率 100% 不一定有问题（只要没有队列），**饱和度**才直接对应延迟；而**错误**往往被忽视却最容易给出明确答案。

## 排查流程

```mermaid
flowchart TD
    A[性能问题] --> B["列出所有资源：CPU 内存 磁盘 网络 以及互连、控制器"]
    B --> C["对每个资源检查 U S E"]
    C --> D{"发现异常"}
    D -->|"利用率高 或 饱和 或 有错误"| E["该资源是候选瓶颈，进一步分析"]
    D -->|"全部正常"| F["排除资源层面，转向软件锁 配置 外部依赖"]
    E --> G["用剖析和追踪工具定位到进程或代码"]
```

图中：

- 先**枚举资源**，再**逐个检查三项**，保证没有遗漏；每个资源只需要 3 个问题，答案常常是读一个计数器。
- 发现异常的资源是**候选**，再借助 [perf](0338_Tools_Perf_perfrecord.md)、[strace](0343_Tools_Trace_strace.md)、[火焰图](0340_Tools_Perf_FlameGraph.md) 等工具找到具体进程和代码路径。
- 全部正常则说明系统资源不是瓶颈，要看应用层（锁竞争、算法）或外部依赖（数据库、网络对端）。

## 常见资源的 USE 检查表

| 资源 | 利用率 | 饱和度 | 错误 |
| -- | -- | -- | -- |
| CPU | `mpstat -P ALL 1` 的 `%usr+%sys`，见 [mpstat](0308_Tools_OS_mpstat.md)、[CPU 使用率分解](0311_Linux_Perf_CPUUsage.md) | 运行队列长度 `vmstat 1` 的 `r` 列大于 CPU 核数、[load average](0304_Linux_Perf_LoadAverage.md)、调度延迟 | 一般无；MCE 硬件错误（`dmesg`） |
| 内存 | `free -m`，见 [free 与 available](0316_Tools_OS_free.md) | 交换活动 `vmstat` 的 `si/so`、直接回收、[OOM](0320_Linux_Perf_OOM.md) 事件 | `dmesg` 中的 OOM、内存分配失败、ECC 错误 |
| 磁盘 I/O | `iostat -x 1` 的 `%util`，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md) | `aqu-sz`（平均队列长度）、`await` 升高 | `dmesg` 的 I/O error、`smartctl` 的重映射计数，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md) |
| 网络接口 | `sar -n DEV 1` 的吞吐与带宽之比，见 [sar 网络指标](0329_Tools_Networks_sar_Network.md) | 丢包 `ip -s link` 的 dropped、`ss` 的 Recv-Q/Send-Q、重传 | `ip -s link` 的 errors、`ethtool -S` 的 CRC 错误 |
| 存储容量 | `df -h`，见 [du df](0226_Tools_File_DiskUsage.md) | 接近满时的写失败 | 写入报错 |
| 文件描述符 / 进程数 | `lsof`、`ulimit -n` | 达到上限的失败 | `Too many open files`，见 [lsof](0252_Tools_Process_lsof.md)、[ulimit](0041_Tools_OS_ulimit.md) |

可以把这个表格复制成自己的排查清单，每次排查按行打勾。

## 一个例子

现象：Web 服务响应变慢。

1. **CPU**：`mpstat` 显示 `%usr` 40%（不高）；`vmstat` 的 `r`（运行队列）长期为 2（核数 8）→ 无饱和。
2. **内存**：`free` 显示可用内存充足；`vmstat` 的 `si/so` 为 0 → 正常。
3. **磁盘**：`iostat -x 1` 显示 `nvme0n1` 的 `%util` 99%，`aqu-sz` 12，`await` 40 ms → **利用率高且饱和**，是瓶颈候选。
4. **网络**：带宽使用 10%，无丢包 → 正常。
5. 下一步：用 `iotop` / `pidstat -d` 找到是哪个进程在大量读写（见 [iotop](0324_Tools_OS_iotop.md)），再判断是日志、数据库还是备份任务，最后决定优化。

## 局限与扩展

| 局限 | 说明 |
| -- | -- |
| 只关注硬件资源 | 软件资源（锁、线程池、连接池）也有利用率与饱和，需要自己找对应指标 |
| 单一资源的"平均"可能掩盖尖峰 | 1 秒内 100%、其余时间 0% 平均出来仍是 10%；采样间隔要足够短 |
| 利用率统计口径不同 | 磁盘 `%util` 对并行 NVMe 设备意义有限，需要结合 `aqu-sz` 与延迟 |
| 不涉及业务视角 | 还应配合请求延迟和错误率的指标，见 [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md) |

与 USE 配套的还有面向**服务**的 **RED 方法**：**R**ate（请求速率）、**E**rrors（错误数）、**D**uration（耗时），适用于微服务；USE 面向**资源**，RED 面向**请求**，两者搭配覆盖全面。

## 与其他方法的关系

- 排查的整体流程见 [排错流程](0302_Linux_Perf_Troubleshooting.md)。
- 在做对比与回归判断时，参考 [基线与对比](0303_Linux_Perf_Baseline.md)。
- 在确定资源后用 [perf stat](0337_Tools_Perf_perfstat.md)、[perf record 与 report](0338_Tools_Perf_perfrecord.md)、[off-CPU 分析](0341_Tools_Perf_OffCPU.md) 深入。

## 常见问题

1. **CPU 使用率 100% 就是瓶颈吗**：不一定，要看是否饱和（运行队列是否持续大于核数）以及是哪类时间（用户态、内核态、等待）。
2. **磁盘 `%util` 100% 就是满了吗**：对能并行处理请求的设备（NVMe、RAID）并不代表吞吐已达上限，看延迟与队列。
3. **只看平均值**：用百分位（p95/p99）和更短的采样间隔发现尖峰。
4. **漏掉错误指标**：错误计数简单却高价值，每次都顺手检查。
5. **把相关性当因果**：资源异常可能是结果而非原因（例如 CPU 高是因为在重试失败的请求）。

## 相关文章

- [排错流程](0302_Linux_Perf_Troubleshooting.md)
- [全局观测工具：top](0009_Tools_Process_top.md)
- [iostat](0045_Tools_OS_iostat.md)、[sar](0048_Tools_Networks_sar.md)
- [Memory 指标](0125_Tools_OS_Memory.md)

