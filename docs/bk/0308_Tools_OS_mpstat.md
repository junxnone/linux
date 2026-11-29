-----

| Title     | Tools OS mpstat                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:37Z`                               |
| Updated @ | `2026-11-29T17:06:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/308) |

-----

# mpstat

`mpstat`（multiprocessor statistics，属于 sysstat 包）显示**每个
CPU（每个逻辑核）**的使用率细分。`top`、`vmstat` 展示的是所有 CPU
的**平均值**，而 mpstat 能暴露"总体看起来只有 12%，实际 1 个核已经 100%"这类被平均掩盖的问题。

## 基本用法

``` bash
sudo apt install sysstat           # 提供 mpstat、pidstat、iostat、sar
mpstat                             # 开机以来的平均
mpstat 1                           # 每秒一次（所有 CPU 汇总）
mpstat -P ALL 1                    # 每秒显示每个 CPU 以及汇总
mpstat -P 0,2 1                    # 只看 CPU 0 和 2
mpstat -P ALL 1 5                  # 每秒一次共 5 次，后面会输出平均值
mpstat -I SUM 1                    # 中断统计汇总
mpstat -I CPU 1                    # 各 CPU 的中断统计
mpstat -N ALL 1                    # 各 NUMA 节点的使用情况
```

## 输出解读

``` text
10:30:01 CPU  %usr %nice  %sys %iowait  %irq %soft %steal %guest %gnice %idle
10:30:02 all  12.5  0.00  3.10    0.25  0.00  0.50   0.00   0.00   0.00 83.65
10:30:02   0  99.0  0.00  1.00    0.00  0.00  0.00   0.00   0.00   0.00  0.00
10:30:02   1   0.5  0.00  0.50    0.00  0.00  0.00   0.00   0.00   0.00 99.00
```

| 列                   | 含义                                                                  |
| ------------------- | ------------------------------------------------------------------- |
| `CPU`               | `all` 为所有 CPU 平均，数字为各逻辑 CPU 编号                                      |
| `%usr`              | 用户态（不含 nice 的进程）时间                                                  |
| `%nice`             | 调整过优先级（nice 值大于 0）的用户进程，见 [nice renice](0248_Tools_Process_nice.md) |
| `%sys`              | 内核态（系统调用、内核线程），不含中断处理                                               |
| `%iowait`           | CPU 空闲且有进程在等待 I/O 的时间                                               |
| `%irq`              | 处理硬件中断的时间                                                           |
| `%soft`             | 处理软中断的时间（网络收包、定时器等），见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)           |
| `%steal`            | 虚拟化环境中被宿主机其他虚拟机占用的时间                                                |
| `%guest` / `%gnice` | 运行虚拟客户机（该机作为宿主）的时间                                                  |
| `%idle`             | 空闲                                                                  |

各列之和为 100%。上例：`all` 行 `%idle` 为 83.65%，看起来很空闲，但 CPU 0 的 `%usr` 达到
99%，说明有一个**单线程任务打满了一个核**——这是汇总数据看不出来的。

## 典型发现

``` mermaid
flowchart TD
    A["mpstat -P ALL 1"] --> B{"各核使用率是否均衡"}
    B -->|"一个核 100% 其他空闲"| C["单线程瓶颈：找出该核上的进程 pidstat 或 top 的 P 列 考虑并行化"]
    B -->|"个别核 %soft 或 %irq 高"| D["中断集中在某个核：网卡中断亲和 RSS irqbalance"]
    B -->|"%iowait 高"| E["I/O 等待：iostat 磁盘"]
    B -->|"%steal 高"| F["虚拟机被宿主挤占"]
    B -->|"全部均衡且很高"| G["整体 CPU 饱和：负载或剖析"]
```

图中：

  - 先看**分布**是否均衡；不均衡是 mpstat 独有的价值。
  - 单核满载常见于单线程程序（脚本、旧应用、单队列网卡中断）；个别核的 `%soft`
    高说明网络中断集中，需要调整中断亲和或开启多队列（RSS/RPS）。
  - 全部核都高才是真正的 CPU 饱和，再转向 [perf record 与
    report](0338_Tools_Perf_perfrecord.md) 剖析。

## 中断分布

``` bash
mpstat -I SUM -P ALL 1          # 每个 CPU 的总中断数/秒
mpstat -I CPU -P ALL 1          # 每个中断源在各 CPU 上的次数（列很多，配合 less）
cat /proc/interrupts            # 各中断源在各 CPU 的累计次数
cat /proc/softirqs              # 软中断分布：NET_RX、TIMER、RCU 等
```

某块网卡的中断全落在一个 CPU 上时，该核 `%soft` 会很高，成为吞吐瓶颈。调整方法：

``` bash
sudo systemctl enable --now irqbalance                    # 自动均衡中断
echo 2 | sudo tee /proc/irq/45/smp_affinity_list          # 手动把 IRQ 45 绑到 CPU 2
```

内核中断机制见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)，绑核见
[taskset](0034_Tools_Process_taskset.md)、[CPU 亲和与 NUMA
调度](0375_Linux_Kernel_Sched_Affinity.md)。

## 超线程与 NUMA

  - 开启超线程后，一个物理核对应两个逻辑 CPU，**两个逻辑 CPU 共享执行单元**：一个逻辑核满载时，它的兄弟核即使显示 50%
    也未必有真实余量。对应关系见 [lscpu lsmem
    lsblk](0281_Tools_OS_lscpu.md)（`lscpu -e` 的 CORE 列）。
  - 在 NUMA 机器上用 `mpstat -N ALL` 观察各节点负载，进程是否被调度在远端节点，见
    [NUMA](0388_Linux_Kernel_Memory_NUMA.md)。

## 配合其他命令

``` bash
mpstat -P ALL 1 3 && pidstat 1 3           # 先看哪个核高，再看哪个进程用（pidstat 文章）
top -d1  # 按 1 进入每核视图；按 P 按 CPU 排序，见 top 文章
ps -eo pid,psr,pcpu,comm --sort=-pcpu | head      # psr 列是进程当前所在的 CPU
taskset -pc 1234                                    # 查看某进程的 CPU 亲和性
```

`ps` 的 `psr` 列告诉你进程运行在哪个核，与 mpstat 中高负载的核对应，即可定位"是谁占满了 CPU 0"。

## 常见问题

1.  **汇总 `all` 很低但应用仍慢**：看是否有核被单线程占满，或 `%steal`、`%iowait`。
2.  **`%iowait` 高是否说明 CPU 忙**：不是，它是 CPU **空闲**但有进程在等 I/O；说明瓶颈在存储，见
    [iostat 详解](0323_Tools_OS_iostat_Detail.md)。
3.  **使用 `-P ALL` 看不到全部 CPU**：容器/cgroup 限制了可见 CPU，见 [cgroup CPU
    控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。
4.  **第一份输出是平均值**：与 vmstat 一样，是开机以来的平均；要看后续各行。
5.  **与 `top` 数据略有差异**：采样时刻、口径略有不同，趋势一致即可。
6.  **CPU 编号对不上物理核**：用 `lscpu -e` 查看逻辑 CPU 与核、插槽、NUMA 的映射。

## 相关文章

  - [vmstat](0307_Tools_OS_vmstat.md)
  - [pidstat](0309_Tools_OS_pidstat.md)
  - [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)
  - [top](0009_Tools_Process_top.md)
