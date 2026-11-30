-----

| Title     | Linux Kernel Memory NUMA                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:22:02Z`                               |
| Updated @ | `2026-11-30T02:22:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/388) |

-----

# NUMA

NUMA（Non-Uniform Memory Access，**非一致内存访问**）指：多处理器系统中，**不同 CPU
访问不同内存的速度不同**——访问"自己节点"的内存快，访问"其他节点"的内存慢。多路服务器、多芯粒（chiplet）CPU、甚至部分单路高核数
CPU 都是 NUMA。从调度角度的绑核见 [CPU 亲和与 NUMA
调度](0375_Linux_Kernel_Sched_Affinity.md)，本文聚焦**内核内存管理如何感知并利用 NUMA**。

## 拓扑

``` mermaid
flowchart LR
    subgraph 节点0
      C0["CPU 核 0-15 + 本地内存控制器"] --- M0["本地内存 DRAM"]
    end
    subgraph 节点1
      C1["CPU 核 16-31 + 本地内存控制器"] --- M1["本地内存 DRAM"]
    end
    C0 <-->|"互联 UPI Infinity Fabric 延迟高 带宽有限"| C1
```

图中：

  - 每个节点有自己的 CPU
    和**直连内存**。访问**本地**内存直接走内存控制器；访问**远端**内存要穿过**互联总线**到对方的控制器，延迟约高
    1.5–2 倍，带宽也受互联限制。
  - **一致性**仍然保证（所有 CPU 看到统一的地址空间），只是**性能不一致**。
  - 内核把每个节点抽象成 `pg_data_t`，各自有自己的 zone、空闲链表、LRU、`kswapd` 线程，见 [伙伴系统与
    slab](0383_Linux_Kernel_Memory_BuddySlab.md)、[内存回收与
    kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。

<!-- end list -->

``` bash
numactl --hardware                         # 节点、CPU 列表、各节点内存大小与空闲、距离矩阵
cat /sys/devices/system/node/online
ls /sys/devices/system/node/node0/         # cpulist meminfo numastat distance
cat /sys/devices/system/node/node0/distance          # 到各节点的相对距离，如 "10 21"
lscpu | grep -i numa                       # 见 lscpu 文章
dmesg | grep -iE 'numa|node ' | head
```

BIOS 里的 **SNC（Sub-NUMA Clustering）/NPS** 等设置可以把一个插槽再分成多个 NUMA
节点，以更好的局部性换取更碎片化的内存池。

## 内存分配策略

页分配时选择哪个节点，由\*\*内存策略（memory policy）\*\*决定：

| 策略                          | 行为                                          |
| --------------------------- | ------------------------------------------- |
| **local（默认，first touch）**   | 在**发起分配（首次访问）的 CPU 所在节点**分配；本地不足才用其他节点（按距离） |
| `preferred`                 | 优先指定节点，不足时回退                                |
| `bind`                      | 只能在指定节点集合分配，失败则 OOM/ENOMEM                  |
| `interleave`                | 在节点集合间**轮流**分配页，均衡带宽                        |
| `weighted interleave`（6.9+） | 按权重交错（配合内存分层、CXL）                           |

``` bash
numactl --membind=0 --cpunodebind=0 ./app          # 见 CPU 亲和与 NUMA 调度
numactl --interleave=all ./app                     # 大内存、多线程带宽型应用
```

编程接口：`set_mempolicy()`、`mbind()`、`move_pages()`（迁移页）、`libnuma`。进程的策略可以被
fork 子进程继承；cgroup `cpuset.mems` 限定允许的节点。

**first touch 的陷阱**：数据由谁**第一次写**，就放在谁所在的节点。常见反模式——主线程在节点 0
初始化一个大数组，之后各线程在不同节点并行处理，结果大部分访问都是远端。正确做法：**让将要使用数据的线程自己去初始化它**（OpenMP
并行初始化）。

## 自动 NUMA 平衡（AutoNUMA）

``` bash
cat /proc/sys/kernel/numa_balancing           # 1 启用
grep -E 'numa_hint_faults|numa_pages_migrated|numa_pte_updates' /proc/vmstat
```

内核周期性地把部分页的映射暂时置为不可访问（**NUMA hinting fault**），下次访问时缺页，借此统计"哪个节点的 CPU
访问了这页"，然后：把页**迁移**到访问节点，或把任务**迁移**到数据所在节点。优点是无需手工调优；缺点是额外缺页/迁移开销，对已精心绑定的负载可能得不偿失，见
[缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## 观察局部性

``` bash
numastat                                      # 各节点：numa_hit numa_miss numa_foreign interleave_hit local_node other_node
numastat -p <pid>                             # 某进程在各节点的内存分布
numastat -m                                   # 类似 meminfo 的逐节点视图
cat /proc/<pid>/numa_maps | head              # 每个 VMA 的节点分布：N0=1234 N1=56 表示节点 0 有 1234 页
```

`numastat` 字段含义：

| 字段                          | 含义                          |
| --------------------------- | --------------------------- |
| `numa_hit`                  | 在**目标节点**成功分配的页             |
| `numa_miss`                 | 本想在别的节点分配，却在本节点分配了（目标节点没内存） |
| `numa_foreign`              | 目标是本节点，但被分配到了别的节点           |
| `local_node` / `other_node` | 分配时进程在本节点/别节点运行             |

`numa_miss`、`other_node` 占比高，说明**大量远端分配**；结合
[内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md) 量化影响。

## 内存回收与 NUMA

  - 每个节点独立
    `kswapd`，**一个节点内存紧张可能在另一节点空闲时就开始回收**（本地优先），导致"整机还有很多空闲却在换页/回收"。`vm.zone_reclaim_mode`
    控制节点本地内存不足时是**先回收本地**还是**去远端分配**；通用服务器建议 0（优先远端分配而非回收），见 [内存回收与
    kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。
  - 不均衡的内存使用（一个节点被占满、另一个空闲）是常见问题，用 `numastat -m` 观察，用 `interleave`
    或绑定缓解。
  - 页缓存也按节点分布，大文件读入的缓存会落在读者所在节点。

## 内存分层与 CXL（新）

新硬件出现**无 CPU 的内存节点**（CXL 内存扩展、持久内存 PMEM）：速度更慢但容量大。内核把它们作为**低层级内存（memory
tiering）**：热页放在快速 DRAM
节点，冷页被**降级（demote）**到慢速节点，需要时再**晋升（promote）**；相关参数
`numa_balancing=2`（内存分层模式）、`/sys/devices/virtual/memory_tiering/`。这是
NUMA 机制的延伸，应用无感知。

## 实践建议

| 场景                 | 建议                                                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| 单节点系统              | 无需关注                                                                                                                           |
| 通用多路服务器            | 默认 + AutoNUMA；监控 `numastat`                                                                                                    |
| 大内存数据库（单进程占满多节点内存） | `interleave=all` 或每节点一个实例并绑定                                                                                                   |
| 延迟敏感服务             | 绑核+`membind` 同节点，关闭 AutoNUMA，固定频率，见 [turbostat](0314_Tools_OS_turbostat.md)                                                    |
| 虚拟机                | vCPU、内存同节点（`numatune`），宿主用大页，见 [libvirt](0299_Linux_Virtualization_libvirt.md)、[大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md) |
| 容器                 | `--cpuset-cpus` + `--cpuset-mems`，见 [Docker 基础](0295_Linux_Container_Docker.md)                                                |
| 性能排查               | 先确认是否 NUMA：`numactl --hardware`；用 `perf mem`/`perf c2c` 看远端访问，见 [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)                |

## 常见问题

1.  **`numactl: command not found`/只有一个节点**：`apt install numactl`；单节点则无
    NUMA 效应。
2.  **进程性能比预期差很多**：内存在远端节点；`numastat -p` 确认，用 `numactl`/迁移页修正。
3.  **一个节点 OOM 而整机内存充足**：`membind`/cpuset 限制了节点，或 `zone_reclaim_mode`
    过严，见 [OOM 分析](0320_Linux_Perf_OOM.md)。
4.  **关闭 AutoNUMA 是否一定更好**：未调优的通用负载常受益于它；已手工绑定的低延迟负载建议关闭并对比，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。
5.  **BIOS 的 NUMA 开关**：节点交错（Node Interleaving）打开会把 NUMA 变成
    UMA（所有内存按页交错），对多数应用不如开启 NUMA 感知。

## 相关文章

  - [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md)
  - [内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md)
  - [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)
  - [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)
