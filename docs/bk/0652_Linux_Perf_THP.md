-----

| Title     | Linux Perf THP                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:46Z`                               |
| Updated @ | `2026-12-07T03:59:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/652) |

-----

# THP 与 HugePages 调优

默认页大小 4 KB。**大页（2 MB / 1 GB）** 减少页表项与 **TLB
miss**，对大内存应用（数据库、JVM、虚拟机、DPDK、AI
推理）有明显收益。Linux 有两种：**HugeTLB（显式预留）** 与 **THP（透明大页，自动）**。原理见
[大页与透明大页](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)。

## 对比

| 项目   | HugeTLB                                          | THP                           |
| ---- | ------------------------------------------------ | ----------------------------- |
| 使用方式 | 预留，应用显式 `mmap(MAP_HUGETLB)`/`hugetlbfs`/`shmget` | 内核自动合并或分配，应用无感（`madvise` 可建议） |
| 大小   | 2MB、1GB                                          | 2MB（部分支持更大）                   |
| 可换出  | 不可                                               | 可被拆分后换出                       |
| 延迟抖动 | 小（预分配）                                           | 可能因整理/拆分、`khugepaged` 出现抖动    |
| 适用   | 数据库 SGA、DPDK、KVM 客户机、Redis（建议关 THP）              | 通用，带来无需改动的收益                  |

## 查看

``` bash
grep -i huge /proc/meminfo
# AnonHugePages / HugePages_Total / HugePages_Free / Hugepagesize
cat /sys/kernel/mm/transparent_hugepage/enabled        # [always] madvise never
cat /sys/kernel/mm/transparent_hugepage/defrag
grep thp /proc/vmstat                                  # thp_fault_alloc / thp_fault_fallback / thp_split_page
grep -i AnonHugePages /proc/<PID>/smaps_rollup
```

## HugeTLB 预留

``` bash
sudo sysctl vm.nr_hugepages=2048                        # 预留 2048 × 2MB = 4GB
echo 4 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages    # 1GB 页
# 启动参数更可靠（避免碎片，见 [内存碎片分析](0651_Linux_Perf_Fragmentation.md)）：
# default_hugepagesz=1G hugepagesz=1G hugepages=16
sudo mount -t hugetlbfs none /dev/hugepages
```

应用使用：PostgreSQL `huge_pages=on`、MySQL `large-pages`、JVM
`-XX:+UseLargePages`、QEMU `-mem-path /dev/hugepages`、DPDK。

## THP 配置

``` bash
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled     # 仅对 madvise 的区域启用
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/defrag
# 永久：启动参数 transparent_hugepage=madvise
```

| 值         | 含义                              |
| --------- | ------------------------------- |
| `always`  | 所有匿名内存尝试 THP                    |
| `madvise` | 只对 `madvise(MADV_HUGEPAGE)` 的区域 |
| `never`   | 禁用                              |

## 该用还是关

``` mermaid
flowchart TD
    A["应用类型"] --> B{"大内存 顺序访问 吞吐型"}
    B -->|是| C["THP always 或 madvise 或 HugeTLB 提升 TLB 命中"]
    B -->|否| D{"延迟敏感 稀疏访问 内存碎片"}
    D -->|是| E["THP madvise 或 never 使用预留 HugeTLB"]
    E --> F["Redis MongoDB 官方建议关闭 THP"]
```

图中：吞吐型大内存负载受益于大页；延迟敏感或稀疏访问的负载会因 THP 的**整理与拆分**产生尖刺，通常关闭 THP 并预留 HugeTLB。

## 常见问题

| 现象                                         | 原因与处理                                                    |
| ------------------------------------------ | -------------------------------------------------------- |
| Redis fork 延迟高、"Transparent huge pages" 警告 | `never` 或 `madvise`                                      |
| `khugepaged` CPU 占用、周期性卡顿                  | 调 `khugepaged/scan_sleep_millisecs`，或关闭                  |
| 内存占用暴增（bloat）                              | THP 使稀疏访问的小对象占满 2MB；`madvise`                            |
| 预留失败（`nr_hugepages` 达不到）                   | 碎片，改用启动参数预留，见 [内存碎片分析](0651_Linux_Perf_Fragmentation.md) |
| OOM 时仍有大量预留 HugePages                      | 预留页不可被普通分配使用，计入已用，见 [OOM 分析](0320_Linux_Perf_OOM.md)     |

## 与 NUMA 配合

HugeTLB
可以按节点预留：`/sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages`，见
[numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md)。大模型部署中的使用见
[大模型部署](0935_Linux_AI_LLMServing.md)。

## Reference

  - [内核文档
    hugetlbpage](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
  - [内核文档 THP](https://docs.kernel.org/admin-guide/mm/transhuge.html)
