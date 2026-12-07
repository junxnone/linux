-----

| Title     | Linux Perf DAMON                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:25:06Z`                               |
| Updated @ | `2026-12-07T03:57:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/655) |

-----

# DAMON 访问监控

**DAMON（Data Access MONitor，Linux 5.15+）**
以**低开销**监控进程或物理内存的**访问模式**：哪些区域被访问、多频繁、多久没访问（冷热）。基于它的
**DAMOS** 可自动对冷数据执行动作（回收、换出、大页化），实现**数据驱动的内存管理**。

## 为什么需要

传统方式扫描所有页（A-bit）开销与内存大小成正比，在 TB 级内存不可行。DAMON 通过**区域采样**：

  - 把地址空间分成若干**区域**，每个区域**随机采样一个页**检查访问位；
  - 周期性地**按访问相似度合并/拆分区域**；
  - 开销与"区域数量上限"成正比，而不是内存大小，**精度与开销可调**。

<!-- end list -->

``` mermaid
flowchart LR
    A["地址空间 划分为区域"] --> B["每个区域 每采样间隔 检查 1 个页的访问位"]
    B --> C["聚合间隔内 统计 nr_accesses"]
    C --> D["相邻相似区域合并 访问差异大的区域拆分"]
    D --> E["输出 访问热度图 与 DAMOS 动作"]
```

图中：采样-聚合-合并/拆分的自适应区域调整，使监控开销上限固定（`min_nr_regions`\~`max_nr_regions`），同时能分辨冷热边界。

## 使用（sysfs 接口 / damo 工具）

``` bash
sudo apt install linux-tools-common      # 或 pip install damo
sudo damo start $(pidof myapp)           # 开始监控进程
sudo damo report heats --heatmap stdout  # 终端热度图（时间 × 地址）
sudo damo report wss                     # 工作集大小估计 Working Set Size
sudo damo record $(pidof myapp) ; sudo damo report heats --style emoji
sudo damo stop
ls /sys/kernel/mm/damon/admin/kdamonds/  # 原始 sysfs 接口
```

**工作集大小（WSS）** 是 DAMON 最直接的价值：知道应用**真正常用的内存**有多大，用于容量规划与限额设置，见
[容量规划](0637_Linux_Perf_Capacity.md)。

## DAMOS：基于访问模式的动作

``` bash
# 把 5 秒内没被访问的区域交给回收（页换出）
sudo damo start --damos_action pageout --damos_access_rate 0 0 --damos_age 5s max $(pidof myapp)
```

| 动作                             | 作用                                                                 |
| ------------------------------ | ------------------------------------------------------------------ |
| `pageout`                      | 回收冷页（可换出到 swap/zswap）                                              |
| `hugepage` / `nohugepage`      | 热区域用 THP，冷区域取消，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)      |
| `lru_prio` / `lru_deprio`      | 调整 LRU 优先级                                                         |
| `migrate_cold` / `migrate_hot` | 在不同内存层（DRAM / CXL / PMEM）之间迁移，见 [CXL 内存](0739_Linux_Kernel_CXL.md) |
| `stat`                         | 只统计                                                                |

还提供**内核模块**无需用户态：`DAMON_RECLAIM`（主动回收冷页）、`DAMON_LRU_SORT`：

``` bash
echo Y | sudo tee /sys/module/damon_reclaim/parameters/enabled
echo 120000000 | sudo tee /sys/module/damon_reclaim/parameters/min_age     # 120 秒未访问
cat /sys/module/damon_reclaim/parameters/{nr_reclaim_tried_regions,bytes_reclaimed_regions}
```

## 应用场景

| 场景       | 说明                                                                   |
| -------- | -------------------------------------------------------------------- |
| 估算 WSS   | 容器/VM 内存限额与超卖                                                        |
| 主动回收     | 云主机把冷页压缩/换出，提升密度，见 [zswap 与 swappiness 调优](0653_Linux_Perf_zswap.md) |
| 分层内存     | 热页放 DRAM，冷页放 CXL/PMEM                                                |
| 优化应用     | 识别从未被访问的大内存（泄漏、过度预分配）                                                |
| 与 THP 配合 | 只对热点区域使用大页，减少 bloat                                                  |

## 与其它工具对比

| 工具                             | 特点              |
| ------------------------------ | --------------- |
| `/proc/PID/smaps`、`Referenced` | 一次性快照，开销大       |
| idle page tracking             | 精确但开销与内存成正比     |
| `perf mem`                     | 采样访问地址，需要硬件支持   |
| **DAMON**                      | 低开销、可持续运行、可驱动动作 |

## 注意

  - 需要内核 `CONFIG_DAMON*`；监控精度由 `sample_interval`、`aggr_interval`、区域数控制。
  - 对实时负载，`pageout` 过激会引发 swap-in 延迟，应从 `stat` 开始评估。
  - 内存回收与 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md) 机制协同。

## Reference

  - [内核文档 DAMON](https://docs.kernel.org/mm/damon/index.html)
  - [damo](https://github.com/damonitor/damo)
