-----

| Title     | Linux Kernel Sched CFS                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:33Z`                               |
| Updated @ | `2026-11-29T17:50:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/372) |

-----

# CFS 与 EEVDF

内核调度器决定**哪个任务在哪个 CPU 上运行多久**。Linux
的普通任务（`SCHED_OTHER`/`SCHED_NORMAL`，绝大多数进程）长期由
**CFS**（Completely Fair Scheduler，完全公平调度器，2.6.23–6.5）调度；自 **6.6** 起，CFS
的核心算法被 **EEVDF**（Earliest Eligible Virtual Deadline
First，最早合格虚拟截止时间优先）取代。二者目标相同：**公平地分配 CPU
时间**，同时给对延迟敏感的任务更好的响应。实时调度见 [实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)，调度延迟观测见
[运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)。

## 调度类的层次

``` mermaid
flowchart TD
    A["调度器入口 schedule"] --> B["按优先级依次询问各调度类"]
    B --> C["stop_sched：迁移 停止类 最高"]
    C --> D["dl_sched：SCHED_DEADLINE"]
    D --> E["rt_sched：SCHED_FIFO SCHED_RR"]
    E --> F["fair_sched：SCHED_NORMAL SCHED_BATCH SCHED_IDLE 即 CFS 或 EEVDF"]
    F --> G["idle_sched：空闲任务"]
```

图中：

  - 内核有多个**调度类**，高优先级的类总是先被询问有没有可运行的任务；**只要实时类有可运行任务，普通类就得不到 CPU**。
  - 绝大多数任务属于 **fair 类**，由 CFS/EEVDF 在它们之间分配 CPU；`nice`、`taskset`
    等工具作用于这一类，见 [nice
    renice](0248_Tools_Process_nice.md)、[taskset](0034_Tools_Process_taskset.md)。
  - 调度策略和优先级可用 `chrt` 查看设置，见 [chrt](0012_Tools_chrt.md)。

## 核心思想：虚拟运行时间 vruntime

CFS 不使用固定的时间片，而是追求**理想的"完全公平"**：如果有 $n$ 个同等任务，每个任务应在任一时刻都获得 $1/n$ 的
CPU。现实中 CPU 一次只能运行一个任务，所以用 **vruntime**（虚拟运行时间）记账：**vruntime 小的说明得到的
CPU 少，应该优先运行**。

每个任务运行时，其 vruntime 按**权重**增长：

$$ \\Delta vruntime = \\Delta t\_{\\text{real}} \\times
\\frac{W\_0}{w\_i} $$

其中：

  - $\\Delta t\_{\\text{real}}$：任务实际在 CPU 上运行的时间（纳秒）。
  - $W\_0$：`nice = 0` 任务的权重基准（1024）。
  - $w\_i$：该任务的权重，由 `nice` 值查表得到（`nice` 每降 1，权重约增 25%，即约 1.25 倍）。
  - **权重大（高优先级/nice 小）的任务，vruntime 增长得慢**，因此更久地保持"最小"，获得更多 CPU 份额。

nice 值到权重的部分对应（`sched_prio_to_weight` 表）：

| nice | \-20  | \-10 | \-5  | 0    | 5   | 10  | 19 |
| ---- | ----- | ---- | ---- | ---- | --- | --- | -- |
| 权重   | 88761 | 9548 | 3121 | 1024 | 335 | 110 | 15 |

因此 `nice 0` 与 `nice 10` 的两个任务竞争时，CPU 份额之比约为 $1024 : 110 \\approx 9.3 :
1$，与 [nice renice](0248_Tools_Process_nice.md) 中所述的约 90%/10% 吻合。

## CFS 的数据结构与选择

``` mermaid
flowchart TD
    RQ["每 CPU 一个运行队列 rq → cfs_rq"] --> RB["红黑树 按 vruntime 排序 键是 vruntime"]
    RB --> L["最左节点：vruntime 最小 即下一个要运行的任务"]
    L --> P["pick_next_task_fair：取出最左节点运行"]
    P --> U["运行中：更新 vruntime 并与树中最左比较 决定是否被抢占"]
```

图中：

  - 每个 CPU 有一个运行队列，其中可运行的普通任务按 **vruntime
    存放在红黑树**里；调度器每次选择\*\*最左（vruntime
    最小）\*\*的任务运行，查找为 $O(1)$（缓存最左指针），插入删除为 $O(\\log n)$。
  - 任务运行时 vruntime 增加；当它不再是最小，或运行超过其应得时间片，会被抢占，换成新的最左任务，见
    [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。
  - 新唤醒（睡眠后醒来）的任务 vruntime 会被设置为不低于队列最小值（略作补偿，避免长时间睡眠后"独占 CPU
    追赶"），睡眠任务因此**唤醒时通常很快获得 CPU**，交互任务响应好。

CFS 用 **目标延迟（`sched_latency_ns`，约 6 ms）** 与
**最小粒度（`sched_min_granularity_ns`，约 0.75 ms）**
控制时间片：任务数少时，所有任务在一个目标延迟内各运行一次；任务很多时，每个任务的片不低于最小粒度，避免切换过于频繁。每个任务的理想片为：

$$ \\text{slice}\_i = \\max\\left(\\text{latency} \\times
\\frac{w\_i}{\\sum\_j w\_j},\\ \\text{min\_granularity}\\right) $$

其中：

  - $\\text{latency}$：目标调度延迟（所有可运行任务各轮一次的周期）。
  - $w\_i / \\sum\_j w\_j$：该任务权重占队列总权重的比例。
  - $\\text{min\_granularity}$：时间片下限，避免过度切换。

## 多核：负载均衡

每个 CPU 一个运行队列，**负载均衡**周期性（及在 CPU 空闲时）把任务从繁忙 CPU 迁移到空闲 CPU：

  - 按\*\*调度域（sched domain）\*\*层次进行：SMT（超线程兄弟）→ 核心 → 插槽 → NUMA
    节点，越靠近越频繁、迁移代价越小，见 [CPU 亲和与 NUMA
    调度](0375_Linux_Kernel_Sched_Affinity.md)。
  - 迁移会损失缓存局部性，所以调度器权衡"均衡"与"亲和"；`perf stat` 的 `cpu-migrations` 可观察，见
    [perf stat](0337_Tools_Perf_perfstat.md)。
  - **cgroup 的 cpu 控制器**把任务分组，组与组之间按权重分配 CPU（组调度），见 [cgroup CPU
    控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。

## EEVDF：6.6 之后的新算法

CFS 的"唤醒补偿、vruntime 启发式、`sched_latency`"等启发式规则很多、难以精确保证延迟。EEVDF（源自 1990s
的论文）用**更严格的数学模型**解决：

**核心概念：**

| 概念                       | 含义                                                                           |
| ------------------------ | ---------------------------------------------------------------------------- |
| lag（落后量）                 | 任务**应得的 CPU 份额**与**实际得到的**之差：lag \> 0 表示"亏欠"（应得更多），lag \< 0 表示"超额"           |
| eligible（合格）             | lag ≥ 0（应得份额不少于实际）的任务才有资格被调度；超额的任务要等                                         |
| slice（时间片请求）             | 任务每次希望连续运行多长时间（可通过 `sched_setattr` 的 `sched_runtime` 设置，**延迟敏感任务请求短 slice**） |
| virtual deadline（虚拟截止时间） | 合格任务 **eligible 时间 + slice/权重** 折算的截止时刻                                      |

调度规则：**在所有"合格"的任务中，选择虚拟截止时间最早的那个运行。**

$$ d\_i = v\_{e,i} + \\frac{r\_i}{w\_i} $$

其中：

  - $d\_i$：任务 $i$ 的虚拟截止时间。
  - $v\_{e,i}$：该任务开始其当前时间片请求时的虚拟时间（eligible 时间）。
  - $r\_i$：任务请求的时间片长度（slice）。
  - $w\_i$：权重。因此**权重大**或**请求的 slice 短**的任务截止时间更早，会被优先运行。

<!-- end list -->

``` mermaid
flowchart TD
    A["可运行任务集合"] --> B["筛选 eligible：lag 大于等于 0 的任务"]
    B --> C["在合格任务中 选虚拟截止时间 d 最早的"]
    C --> D["运行该任务 其 slice 用完后 重新计算 deadline"]
    D --> A
```

图中：

  - 先**过滤**出"没吃超额"的合格任务，再从中选**截止时间最早**的，二者合起来既保证长期公平（lag
    约束），又保证**延迟敏感任务**（短 slice → 早截止）能更快被调度。
  - 关键结论：EEVDF 用"请求 slice 长短"直接表达延迟需求，替代了 CFS
    里难调的启发式（如唤醒抢占的粒度参数），延迟行为更可预测。

## CFS 与 EEVDF 对比

| 对比     | CFS（≤ 6.5）                                         | EEVDF（≥ 6.6）                                        |
| ------ | -------------------------------------------------- | --------------------------------------------------- |
| 选择依据   | 最小 vruntime                                        | 合格任务中最早虚拟截止时间                                       |
| 延迟控制   | 全局参数 `sched_latency_ns`/`min_granularity`、唤醒补偿等启发式 | 每任务的 slice 与 lag，理论更严谨                              |
| 睡眠任务唤醒 | 给 vruntime 补偿                                      | 通过保留 lag 处理（睡眠不"丢"也不"白赚"）                           |
| 调参     | 较多 `sysctl`/debugfs 参数                             | 参数更少，`sched_setattr` 可设置每任务 slice                   |
| 数据结构   | vruntime 红黑树                                       | 按 deadline 的**增强红黑树**（带子树最小 deadline，用于快速找合格且最早的节点） |
| 对用户    | 无感知（`nice` 等不变）                                    | 无感知，延迟特性改善；`nice` 仍影响权重                             |

## 查看与调优

``` bash
uname -r                                         # 6.6+ 是 EEVDF
cat /proc/<pid>/sched | head -30                 # 任务调度统计：se.vruntime、nr_switches、nr_voluntary_switches、wait_sum
cat /proc/sched_debug 2>/dev/null | head         # 各 CPU 运行队列（较旧内核；新内核在 /sys/kernel/debug/sched/）
sudo ls /sys/kernel/debug/sched/                 # debugfs：base_slice_ns、features、domains 等
chrt -p <pid>                                    # 调度策略与优先级，见 chrt 文章
nice -n 10 cmd                                   # 降低权重，见 nice renice
cat /sys/kernel/debug/sched/base_slice_ns        # EEVDF 默认基础 slice（约 3 ms，随 CPU 数缩放）
ps -eo pid,cls,ni,pri,psr,comm | head            # cls：TS=SCHED_OTHER FF=FIFO RR=RR；psr=所在 CPU，见 ps 文章
```

调优原则：普通服务器**保持默认**；对延迟敏感的应用，优先考虑 **绑核 + 提高权重（nice 值更低）+
减少竞争**，或使用实时调度类；批处理任务用
`SCHED_BATCH`/`SCHED_IDLE` 或较高 nice。

``` bash
chrt -b 0 ./batch_job              # SCHED_BATCH：更少打断交互任务
chrt -i 0 ./background             # SCHED_IDLE：只在系统空闲时运行
```

## 与相关概念的关系

| 概念        | 关系                                                                                        |
| --------- | ----------------------------------------------------------------------------------------- |
| 上下文切换     | 调度器决定何时切换，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)                                     |
| 抢占        | 内核何时允许打断当前任务，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                                 |
| 实时任务      | 在更高优先级的调度类，不受 CFS/EEVDF 约束，见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md) |
| cgroup    | 分组 CPU 份额 `cpu.weight`/`cpu.max`，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)  |
| NUMA、亲和性  | 决定任务可/应在哪些 CPU 上，见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md)                 |
| CPU 使用率分解 | 调度的结果表现为 `us`/`sy`/`wait`，见 [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)                      |

## 常见问题

1.  **`nice` 值 19 的任务会被饿死吗**：不会（权重 15 仍有份额），但在 CPU
    繁忙时拿到的份额很小；真正的"饿死"只可能由实时任务造成，见
    [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。
2.  **升级内核后调度行为变了**：6.6 起换成 EEVDF，个别对延迟/负载敏感的工作负载需重新验证，用
    [基线与对比](0303_Linux_Perf_Baseline.md) 方法评估。
3.  **容器里 `nice` 是否有效**：仅在同一 cgroup 内相对有效；跨 cgroup 按 cgroup 权重分配，见
    [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。
4.  **想让某个任务更快被调度**：降低 nice、缩短它的 slice（EEVDF）、绑核、减少负载，或改用实时类。
5.  **桌面卡顿**：桌面会话的
    autogroup（`kernel.sched_autogroup_enabled`）把同一会话任务分成一组，防止编译等后台任务影响交互；可观察
    `/proc/<pid>/autogroup`。
6.  **`SCHED_NORMAL` 和 `SCHED_OTHER` 的区别**：同一个策略的两个名称，内核叫 NORMAL，POSIX 叫
    OTHER。

## 相关文章

  - [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)
  - [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)
  - [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)
  - [nice renice](0248_Tools_Process_nice.md)
