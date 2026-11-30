-----

| Title     | Linux Kernel Sched Affinity                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:14:50Z`                               |
| Updated @ | `2026-11-30T02:14:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/375) |

-----

# CPU 亲和与 NUMA 调度

多核机器上，**任务在哪个 CPU
上运行**、**数据放在哪块内存**，会显著影响性能：任务在核之间迁移要重新预热缓存；在多路（多插槽）服务器上，访问**远端节点的内存**比本地慢得多。\*\*CPU
亲和性（affinity）\*\*与 **NUMA 策略**让你控制或引导这些放置决策。调度器基础见 [CFS 与
EEVDF](0372_Linux_Kernel_Sched_CFS.md)。

## CPU 亲和性

每个任务有一个**允许运行的 CPU 集合**（`cpus_mask`，见
[task\_struct](0367_Linux_Kernel_TaskStruct.md)）；调度器只会把它放到集合内的 CPU 上。

``` bash
taskset -p <pid>                       # 查看亲和性掩码，如 pid 1234's current affinity mask: ff
taskset -cp <pid>                      # 以列表形式：0-7
taskset -c 0,2,4-7 ./myprog            # 限制在这些 CPU 上启动
taskset -cp 2-3 <pid>                  # 修改已运行进程（的主线程；-a 修改所有线程）
taskset -c 0-3 -a -p <pid>
```

taskset 的基础见 [taskset](0034_Tools_Process_taskset.md)；代码中用
`sched_setaffinity()`/`pthread_setaffinity_np()`。

### 为什么要绑核

| 好处           | 说明                                                                              |
| ------------ | ------------------------------------------------------------------------------- |
| **缓存局部性**    | 任务固定在某核，L1/L2 缓存保持"热"，不因迁移而失效，见 [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md) |
| **NUMA 局部性** | 绑定到某节点的核，配合本地内存，避免远端访问                                                          |
| **隔离干扰**     | 把关键任务独占若干核，其他任务/中断不去干扰，减少抖动（实时/低延迟）                                             |
| **避免迁移开销**   | `perf stat` 的 `cpu-migrations` 高时，见 [perf stat](0337_Tools_Perf_perfstat.md)    |

风险：绑核**会降低调度灵活性**，目标核忙而其他核空闲时任务也只能等；绑核不当可能比不绑更慢。一般先观察、测试，再决定。

### 超线程的考虑

一个物理核有两个（SMT）逻辑 CPU，**共享执行单元和 L1/L2 缓存**。把两个重要任务绑到同一物理核的两个逻辑核上会互相抢资源。用
`lscpu -e` 看哪些逻辑核是兄弟，见 [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)：

``` text
CPU CORE
  0    0          ← CPU 0 与 CPU 8 属于同一个物理核 0
  8    0
```

重要任务：绑到**每个物理核的一个逻辑核**，或关闭 SMT（`echo off >
/sys/devices/system/cpu/smt/control`）。

## cpuset 与隔离

| 机制                       | 说明                                                                                                                                                         |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **cpuset cgroup**        | 给一组任务限定可用的 CPU 与内存节点：`cpuset.cpus`、`cpuset.mems`；systemd 的 `AllowedCPUs=`，Docker 的 `--cpuset-cpus`，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md) |
| **`isolcpus=2-7`**（启动参数） | 把这些核从通用调度中**排除**，普通任务不会被调度上去，只有显式绑定的任务才会运行；常用于实时/DPDK                                                                                                      |
| **`nohz_full=2-7`**      | 这些核上只有一个可运行任务时停止时钟节拍                                                                                                                                       |
| **`rcu_nocbs=2-7`**      | 把 RCU 回调移走，减少对这些核的干扰，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)                                                                                                |
| **IRQ 亲和**               | 把中断绑到非隔离核：`/proc/irq/<n>/smp_affinity_list`，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)                                                                          |

``` bash
cat /sys/devices/system/cpu/isolated                    # 已隔离的 CPU
echo 0-1 | sudo tee /proc/irq/default_smp_affinity       # 新中断默认只用 CPU 0-1
sudo systemctl set-property --runtime myapp.service AllowedCPUs=4-7
```

启动参数见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)，实时系统的整体做法见 [实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## NUMA：非一致内存访问

多插槽服务器中，每个 CPU 插槽（或每个裸片/子 NUMA 簇）有自己**直连的内存**，称为一个 **NUMA
节点**。访问本地内存快，访问其他节点的内存要经过**互联总线**（UPI/Infinity
Fabric），延迟更高、带宽更低。

``` mermaid
flowchart LR
    subgraph 节点0
      C0["CPU 插槽 0：核 0-15"] --- M0["本地内存 128G"]
    end
    subgraph 节点1
      C1["CPU 插槽 1：核 16-31"] --- M1["本地内存 128G"]
    end
    C0 <-->|"互联总线 延迟高 带宽低"| C1
```

图中：

  - 访问自己节点的内存（本地）延迟约 80–100 ns；访问另一节点（远端）约 150–200 ns
    甚至更高，带宽也明显下降，通常**远端访问慢 1.5–2 倍**。
  - 因此理想状态：**任务及其数据在同一节点**。内核默认在首次访问时（first-touch）把页分配在**访问者所在节点**，所以任务如果之后被迁移到其他节点，数据就变成"远端"。

<!-- end list -->

``` bash
numactl --hardware                         # 节点数、各节点 CPU 与内存、节点距离矩阵
lscpu | grep -i numa
cat /sys/devices/system/node/node0/cpulist
cat /sys/devices/system/node/node0/meminfo | head
numastat                                   # 各节点内存分配的命中/未命中统计：numa_hit numa_miss numa_foreign other_node
numastat -p <pid>                          # 某进程在各节点上的内存分布
```

`numactl --hardware` 的 **distances** 矩阵：

``` text
node distances:
node   0   1
  0:  10  21
  1:  21  10
```

10 表示本地，21 表示远端（相对值，约 2.1 倍代价）。更多 NUMA 内存方面的内容见
[NUMA](0388_Linux_Kernel_Memory_NUMA.md)、[内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md)。

## numactl：控制放置策略

``` bash
numactl --cpunodebind=0 --membind=0 ./myprog          # 在节点 0 的 CPU 上运行，内存只从节点 0 分配（严格）
numactl --cpunodebind=0 --preferred=0 ./myprog        # 优先节点 0，不足再用别的
numactl --interleave=all ./myprog                     # 内存在所有节点间交错分配（适合大内存、带宽型负载，如数据库缓冲池）
numactl --physcpubind=2,3 ./myprog                    # 绑定具体物理 CPU
numactl --localalloc ./myprog                         # 总是本地分配（默认行为）
```

| 内存策略         | 说明                       | 适用                         |
| ------------ | ------------------------ | -------------------------- |
| `membind`    | 仅在指定节点分配，分配不足时**失败/OOM** | 严格控制、小心容量                  |
| `preferred`  | 优先该节点，不足则其他节点            | 通用                         |
| `interleave` | 各节点轮流分配页                 | 一个进程使用大量内存、多线程分布在各节点，最大化带宽 |
| `localalloc` | 本地节点（默认）                 | 通常最佳                       |

编程接口：`set_mempolicy`、`mbind`、`libnuma`。

## 内核的自动 NUMA 平衡（AutoNUMA）

``` bash
cat /proc/sys/kernel/numa_balancing         # 1 = 启用（多数发行版默认）
sudo sysctl kernel.numa_balancing=0         # 关闭
grep numa /proc/vmstat | head -20           # numa_pte_updates numa_hint_faults numa_pages_migrated 等
```

工作方式：周期性地**取消部分页的映射**，下次访问触发**NUMA hinting
fault**，内核据此得知"哪个任务在哪个节点访问了这页"，然后：

  - 把**页迁移**到访问最多的节点（跟着任务走），或
  - 把**任务迁移**到数据所在节点（跟着数据走）。

好处是无需手动调优；代价是额外的缺页与迁移开销，对于已经手动绑定良好的负载（数据库、HPC）常**关闭**自动平衡以免干扰，见
[缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## 调度域与负载均衡

内核按硬件拓扑建立**调度域层次**，负载均衡在各层有不同的频率与阈值：

``` mermaid
flowchart TD
    N["NUMA 域：跨节点 最慢 最少迁移"] --> S["插槽 / LLC 域：共享 L3 缓存"]
    S --> M["多核域 MC：同插槽核之间"]
    M --> T["SMT 域：同一物理核的超线程兄弟 最优先 最便宜"]
```

图中：

  - 负载均衡**优先在近的层次内**迁移（SMT → 核 → 插槽 → NUMA），因为越远迁移代价越高（缓存与内存局部性损失越大）。
  - `/sys/kernel/debug/sched/domains/cpu*/domain*` 可查看域的层次与参数（需
    debugfs）；`sched_migration_cost`、`imbalance_pct` 等决定迁移倾向。
  - 关键结论：调度器已经偏向局部性，**手动绑核/NUMA 的价值在于消除不确定性**（尤其是长期运行的服务、延迟敏感负载）。

## 实践建议

| 场景                | 建议                                                                                                                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 通用服务器             | 保持默认，由调度器与 AutoNUMA 处理                                                                                                                                                                  |
| 数据库（大缓冲池、多线程）     | `numactl --interleave=all` 或按节点分实例；关注 `numastat` 的 `numa_miss`                                                                                                                          |
| 延迟敏感/实时服务         | 隔离核 + 绑定 + 中断亲和 + 本地内存；固定 CPU 频率，见 [turbostat](0314_Tools_OS_turbostat.md)                                                                                                              |
| 高性能计算（MPI/OpenMP） | 每个进程/线程绑定到核并使用本地内存（`OMP_PROC_BIND`、`mpirun --bind-to core`）                                                                                                                             |
| 虚拟机/容器            | 让 vCPU 与内存在同一节点（libvirt `<numatune>`、`<cputune>`；Docker `--cpuset-cpus/--cpuset-mems`），见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)、[libvirt](0299_Linux_Virtualization_libvirt.md) |
| 单插槽机器             | NUMA 影响很小（除某些多裸片 CPU 的子 NUMA 模式）                                                                                                                                                        |

## 观察迁移与局部性

``` bash
perf stat -e cpu-migrations,context-switches -p <pid> -- sleep 10
pidstat -t -p <pid> 1 | awk '{print $NF, $(NF-1)}' | head      # 各线程所在 CPU，见 pidstat 文章
ps -L -o pid,tid,psr,comm -p <pid>                             # psr 列：当前所在 CPU，见 ps 文章
numastat -p <pid>                                              # 内存是否集中在本地节点
sudo perf mem record ./myprog && sudo perf mem report          # 远端内存访问比例（支持的 CPU）
```

## 常见问题

1.  **绑核后性能反而下降**：目标核被其他任务/中断占用，或绑到了超线程兄弟；用 `mpstat -P ALL` 观察，见
    [mpstat](0308_Tools_OS_mpstat.md)。
2.  **容器里 `taskset` 失败**：被 cgroup `cpuset` 限制，只能在允许的集合内。
3.  **`numa_miss` 很高**：内存被分配在非本地节点（本地内存不足、任务迁移）；调整放置或增加本地内存。
4.  **关闭 AutoNUMA 还是开启**：未经调优的通用负载建议保持开启；已手动绑定的低延迟负载建议关闭并验证。
5.  **`isolcpus` 后任务不跑在这些核上**：隔离的核**不参与负载均衡**，只有显式 `taskset`/`cpuset`
    绑定的任务才会运行。
6.  **虚拟机内的 NUMA**：虚拟 NUMA 拓扑需要宿主机配置对应，否则客户机的 NUMA 优化无意义。

## 相关文章

  - [taskset](0034_Tools_Process_taskset.md)
  - [NUMA](0388_Linux_Kernel_Memory_NUMA.md)
  - [内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md)
  - [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)
