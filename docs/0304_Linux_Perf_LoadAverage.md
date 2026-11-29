---
Title | Linux Perf LoadAverage
-- | --
Created @ | `2026-11-29T17:06:16Z`
Updated @| `2026-11-29T17:06:16Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/linux/issues/304)

---
# 负载

`uptime`、`top` 开头那三个数字 —— **load average（平均负载）** —— 是最常被引用也最常被误解的指标。它**不是 CPU 使用率**，而是对系统"有多少任务在竞争资源"的估计。理解它的含义，才能正确判断"负载 10 严不严重"。

## 查看

```bash
uptime
# 10:30:00 up 5 days, 2:11, 3 users, load average: 2.15, 1.80, 1.20
cat /proc/loadavg
# 2.15 1.80 1.20 3/512 28345
nproc                                   # CPU 核数（逻辑）
```

三个数字依次是**最近 1 分钟、5 分钟、15 分钟**的平均负载。`/proc/loadavg` 后面的 `3/512` 是"当前可运行任务数/总任务数"，最后是最近创建的进程 PID。

## 含义

Linux 的平均负载是**处于可运行（R）或不可中断睡眠（D）状态的任务数**的指数滑动平均：

| 计入负载的任务 | 说明 |
| -- | -- |
| 运行中 / 在运行队列等待 CPU（R） | CPU 需求 |
| 不可中断睡眠（D，通常在等磁盘/NFS I/O） | I/O 等待，也计入！这是与其他系统不同的 Linux 特性 |

因此，负载高可能是 **CPU 不够**，也可能是 **I/O 太慢**（大量任务卡在 D 状态），需要进一步区分，见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)、[vmstat](0307_Tools_OS_vmstat.md)。

```mermaid
flowchart LR
    R["可运行 R：正在 CPU 上或排队等 CPU"] --> L[平均负载]
    D["不可中断睡眠 D：等磁盘 NFS 等 I/O"] --> L
    S["普通睡眠 S 等网络 定时器"] -.->|不计入| L
```

图中：

- 只有 R 和 D 状态计入负载，普通睡眠（等待网络、定时器、用户输入）不计入。
- 所以"负载高 + CPU 使用率低"常常是 D 状态任务多 —— I/O 瓶颈（磁盘或网络文件系统）。
- 关键结论：**负载是需求（排队长度），不是 CPU 利用率**。

## 如何判断负载是否过高

把负载与 **CPU 核数** 对比：

$$
\text{负载比} = \frac{\text{load average}}{N_{\text{CPU}}}
$$

其中：

- $\text{load average}$：uptime 显示的 1/5/15 分钟平均负载。
- $N_{\text{CPU}}$：逻辑 CPU 数（`nproc`），超线程算作 2 个，见 [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)。

| 负载比 | 解读 |
| -- | -- |
| 小于 0.7 | 轻松，有余量 |
| 约 1.0 | CPU 恰好满载，没有排队余量 |
| 大于 1.0 | 任务开始排队等待，延迟上升（若主要是 R 状态） |
| 大于 2–3 | 严重过载，用户会明显感到卡顿 |

例子：4 核机器上负载 4.0 ≈ 满载；负载 12 意味着平均有 8 个任务在等待。但 8 核机器上负载 12 只有 1.5。**同一个数字在不同机器上含义不同。**

## 看趋势：1、5、15 分钟

| 形态 | 示例 | 含义 |
| -- | -- | -- |
| 1 > 5 > 15 | `8.0, 5.0, 2.0` | 负载**正在上升**（刚发生的突发） |
| 1 < 5 < 15 | `1.0, 3.0, 6.0` | 负载**正在下降**（问题可能已经缓解） |
| 三者接近 | `4.1, 4.0, 4.2` | 持续稳定的负载 |

先看 15 分钟的长期水平，再看 1 分钟的近期变化；告警时参考这个趋势判断是否仍在恶化。

## 负载高时的排查

```mermaid
flowchart TD
    A[负载高] --> B["vmstat 1：看 r 与 b 列 us sy wa"]
    B --> C{r 大于核数 且 us sy 高}
    C -->|是| D["CPU 饱和：top pidstat 找进程 perf 分析"]
    C -->|否| E{b 大 wa 高}
    E -->|是| F["I/O 等待：iostat -x iotop，检查磁盘或 NFS"]
    E -->|否| G["ps 查看 D 状态 进程 与 内存换页 swap si so"]
```

图中：

- `vmstat` 的 `r` 是运行队列长度（CPU 需求），`b` 是被阻塞（D 状态）的进程数；对应负载的两个来源。
- 先用这一步分清是 **CPU 问题还是 I/O 问题**，再进入对应的工具。排查全流程见 [排错流程](0302_Linux_Perf_Troubleshooting.md)。

```bash
vmstat 1 5
ps -eo state,pid,cmd | awk '$1 ~ /^(R|D)/' | sort | head -20      # 看哪些进程处于 R 或 D
top -b -n1 | head -15
iostat -xz 1 3
```

`ps` 状态见 [ps 与 pstree](0246_Tools_Process_ps.md)，磁盘见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)。

## 负载是怎么算出来的

内核每 5 秒采样一次当前的 R+D 任务数 $n$，并用指数衰减更新平均值：

$$
L_{t} = L_{t-1} \cdot e^{-5/T} + n \cdot \left(1 - e^{-5/T}\right)
$$

其中：

- $L_{t}$：新的平均负载；$L_{t-1}$：上一次的值。
- $n$：当前采样到的可运行和不可中断任务数。
- $T$：时间常数，分别取 60、300、900 秒，对应 1、5、15 分钟平均。
- $e^{-5/T}$：衰减因子，$T$ 越大衰减越慢，曲线越平滑。

因此 1 分钟负载对变化敏感，15 分钟负载变化平缓。"1 分钟平均"并不是严格的最近 60 秒平均，而是权重指数衰减的结果。

## 在容器和多核环境中

- 容器内看到的 `loadavg` 是**宿主机**的（`/proc/loadavg` 未被命名空间隔离），不能用来评估单个容器，应结合 cgroup 的 CPU 统计，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。
- NUMA、超线程环境中"核数"的含义要谨慎，见 [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)、[NUMA](0388_Linux_Kernel_Memory_NUMA.md)。

## 常见问题

1. **负载高但 CPU 很空闲**：D 状态任务多（磁盘或 NFS 卡住），或线程在等锁；用 `ps`、`vmstat` 的 `b` 列确认。
2. **CPU 100% 但负载不高**：单线程程序占满一个核，在多核机器上负载只有 1。
3. **负载突然飙升后回落**：短时突发（备份、批处理、cron），看 1 与 15 分钟的差异，历史见 [基线与对比](0303_Linux_Perf_Baseline.md)。
4. **负载与 `top` 的 CPU% 对不上**：二者本来就是不同量。
5. **想要更精确的 CPU 饱和度**：看运行队列长度与调度延迟，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)。

## 相关文章

- [uptime](0306_Tools_OS_uptime.md)
- [top](0009_Tools_Process_top.md)
- [USE 方法](0300_Linux_Perf_USE.md)
- [排错流程](0302_Linux_Perf_Troubleshooting.md)

