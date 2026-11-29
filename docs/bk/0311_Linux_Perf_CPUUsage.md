-----

| Title     | Linux Perf CPUUsage                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:53Z`                               |
| Updated @ | `2026-11-29T17:06:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/311) |

-----

# CPU 使用率分解

"CPU 使用率 80%"这句话信息量很少：这 80%
是在运行**用户程序**，还是在内核里处理**系统调用**，还是在**等磁盘**？不同的构成指向完全不同的问题和优化方向。Linux
把 CPU 时间划分为若干类别，学会读懂 `us`、`sy`、`wa` 等是 CPU 性能分析的基础。

## CPU 时间的分类

内核对每个 CPU 的时间做了**记账**，累计在 `/proc/stat` 里（单位是 jiffies，即时钟节拍）：

``` bash
head -1 /proc/stat
# cpu  4705 150 1120 16250 200 0 30 0 0 0
#      user nice system idle iowait irq softirq steal guest guest_nice
```

| 类别                  | `top`/`vmstat` 简称 | 含义                                                                   |
| ------------------- | ----------------- | -------------------------------------------------------------------- |
| user                | `us`              | 用户态执行普通进程的时间（不含 nice 进程）                                             |
| nice                | `ni`              | 被调低优先级（nice \> 0）的用户进程时间，见 [nice renice](0248_Tools_Process_nice.md) |
| system              | `sy`              | 内核态代表进程执行的时间：系统调用、内核线程                                               |
| idle                | `id`              | 空闲且**没有**进程在等待 I/O                                                   |
| iowait              | `wa`              | 空闲但**有进程在等待 I/O 完成**                                                 |
| irq                 | `hi`              | 处理硬件中断的时间                                                            |
| softirq             | `si`              | 处理软中断的时间（网络收发、定时器、RCU 等）                                             |
| steal               | `st`              | 虚拟机被宿主机调度走的时间                                                        |
| guest / guest\_nice | `guest`           | 运行虚拟客户机的时间（对宿主而言）                                                    |

所有类别之和就是总时间，各项百分比总和为 100%。

## 如何计算百分比

`/proc/stat` 中的值是**累计量**，要得到某段时间的使用率，需要取两次采样的**差值**：

$$ \\text{usage}*{k} = \\frac{\\Delta T*{k}}{\\sum\_{j} \\Delta T\_{j}}
\\times 100% $$

其中：

  - $k$：某一类别（如 user、system、iowait）。
  - $\\Delta T\_{k}$：该类别在两次采样之间增加的时间（jiffies）。
  - $\\sum\_{j}\\Delta T\_{j}$：所有类别在同一区间内增加的时间之和，即这段区间内的 CPU 总时间。
  - 因此 `top`、`vmstat`、`mpstat` 都是对差值的比例，而不是整个开机时间的平均值；这也是为何 `vmstat`
    的第一行（开机以来平均）没有意义。

总的"使用率"通常是 $100% - \\text{idle} - \\text{iowait}$（有些工具把 iowait 算入空闲，因为这时
CPU 没有在执行指令）。

## 各类别的诊断含义

``` mermaid
flowchart TD
    A["CPU 使用率高"] --> B{"哪一类高"}
    B -->|"us 高"| C["应用代码在计算：perf 火焰图找热点函数 优化算法或并行"]
    B -->|"sy 高"| D["系统调用多 或 内核处理：strace -c 统计 perf 内核栈 网络与锁"]
    B -->|"wa 高"| E["在等 I/O：iostat 磁盘 NFS 慢 找出等 I/O 的进程"]
    B -->|"si 或 hi 高"| F["中断处理：网络收包 软中断 查 /proc/interrupts softirqs 中断亲和"]
    B -->|"st 高"| G["虚拟机被挤占：换宿主 或 调整资源"]
    B -->|"ni 高"| H["低优先级后台任务在跑：通常无碍"]
```

图中：

  - 先看哪一类占比最大，再选择对应的下一步工具，而不是一律用 `top` 看进程。
  - `us` 与 `sy` 的区分最关键：`us` 说明是**应用本身**忙；`sy` 高则说明程序在**频繁进出内核**（大量小
    I/O、频繁的系统调用、锁、网络）。

| 类别偏高 | 常见原因                         | 下一步                                                                                                                  |
| ---- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `us` | 计算密集、算法低效、死循环、加解密/压缩         | [perf record 与 report](0338_Tools_Perf_perfrecord.md)、[火焰图](0340_Tools_Perf_FlameGraph.md)                           |
| `sy` | 大量系统调用、小块读写、上下文切换、网络、内存分配/缺页 | [strace](0343_Tools_Trace_strace.md)（`-c` 统计）、perf 内核栈                                                               |
| `wa` | 磁盘慢/饱和、NFS 延迟、大量同步写          | [iostat 详解](0323_Tools_OS_iostat_Detail.md)、[iotop](0324_Tools_OS_iotop.md)、[pidstat](0309_Tools_OS_pidstat.md) `-d` |
| `si` | 高包率网络收发、定时器                  | `/proc/softirqs`、[mpstat](0308_Tools_OS_mpstat.md)（中断集中在单核？）、[tcpdump](0273_Tools_Networks_tcpdump.md)               |
| `hi` | 硬件中断频繁（网卡、磁盘控制器）             | `/proc/interrupts`、中断亲和                                                                                              |
| `st` | 虚拟机超卖                        | 联系云平台，迁移，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)                                                            |

## 看懂 iowait

`wa`（iowait）是最容易误解的一项：

  - 它表示**CPU 空闲，同时至少有一个进程在等待 I/O 完成**；这时 CPU 本身没有在工作，只是"本可以做事却没有可运行的任务"。
  - iowait 高 **不代表 CPU 忙**，也不一定表示磁盘繁忙；它只是说明有进程阻塞在 I/O 上。
  - 如果同一时刻有其他可运行进程，CPU 会去执行它们，此时 iowait 会被"挤掉"变小——所以 iowait 低不代表没有 I/O
    问题。判断 I/O 瓶颈要结合 `iostat` 的 `await`、`%util`、`aqu-sz`。
  - 多核机器上，单个线程在等 I/O 时只有它所在的那个核累计 iowait，整体 `wa` 会被平均稀释。

## 工具与读法

``` bash
top                              # 按 1 展示每个 CPU；第三行是 us sy ni id wa hi si st
vmstat 1                         # us sy id wa st 五列，见 vmstat 文章
mpstat -P ALL 1                  # 每个 CPU 的完整分解，见 mpstat 文章
pidstat -u 1                     # 每个进程的 %usr %system %wait
sar -u 1 5                       # 历史/实时，见 sar 文章
```

建议习惯：**先用 `mpstat -P ALL 1` 看分布与构成，再用 `pidstat` 找进程**，因为平均数会隐藏单核满载。

## 一个具体的例子

某台 4 核服务器上 `vmstat 1` 的输出：

``` text
r b swpd free  si so  bi  bo   in   cs us sy id wa st
6 0    0 500M   0  0  10  20 4000 9000 20 70  8  2  0
```

解读：

  - `r=6` 大于核数 4，运行队列已饱和。
  - `us=20`、`sy=70`：**绝大部分 CPU 时间花在内核态**，这不正常，说明程序在大量系统调用/内核处理中。
  - `cs=9000`、`in=4000` 较高，也在提示内核活动繁忙。
  - 下一步：`strace -c -f -p <pid>` 或 `perf top` 看内核函数，可能是大量小包网络收发、频繁的
    `futex` 锁竞争或 `read/write` 小块 I/O。

## 常见的"伪问题"

| 现象                 | 实际情况                                                                       |
| ------------------ | -------------------------------------------------------------------------- |
| CPU 100% 就是性能问题    | 如果是批处理且没有排队，100% 是**好事**（资源被充分利用）；要看饱和度，见 [USE 方法](0300_Linux_Perf_USE.md) |
| `%idle` 低就是 CPU 不够 | 要结合运行队列与延迟，看是否有任务在排队                                                       |
| `us` 很低却很慢         | 瓶颈不在 CPU：在 I/O、锁、网络或外部依赖，见 [off-CPU 分析](0341_Tools_Perf_OffCPU.md)         |
| 总和 100% 才正常        | 各类别之和恒为 100%（四舍五入）                                                         |
| 单线程 12.5%（8 核）     | 正好占满 1 个核，用 `mpstat -P ALL` 验证                                             |

## 常见问题

1.  **`top` 的 CPU% 为什么有时 \> 100%**：多线程进程占用多个核，上限是 100% × 核数。
2.  **`sy` 与 `us` 怎么区分**：用户代码直接执行算 `us`；通过系统调用进入内核后由内核代表进程执行算 `sy`。
3.  **容器里看到的 CPU 使用率**：`/proc/stat` 是宿主机的，容器自身的需通过 cgroup 的 `cpu.stat`
    获得，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。
4.  **虚拟机的 `us` 不准**：`st` 与时间虚拟化会影响读数，与物理机对比需谨慎。
5.  **CPU 频率变化是否影响使用率**：使用率是时间比例，不反映频率；降频时同样 100% 的计算能力更低，见
    [turbostat](0314_Tools_OS_turbostat.md)。

## 相关文章

  - [vmstat](0307_Tools_OS_vmstat.md)、[mpstat](0308_Tools_OS_mpstat.md)、[pidstat](0309_Tools_OS_pidstat.md)
  - [负载与 load average](0304_Linux_Perf_LoadAverage.md)
  - [top](0009_Tools_Process_top.md)
  - [上下文切换](0312_Linux_Perf_ContextSwitch.md)
