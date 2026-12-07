-----

| Title     | Linux Perf numactl                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:32Z`                               |
| Updated @ | `2026-12-07T04:00:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/650) |

-----

# numactl 与 NUMA 调优

多路服务器和多 chiplet CPU 是 **NUMA（非一致内存访问）** 架构：访问**本地节点**内存快，访问**远端节点**慢（延迟高
1.3–2 倍，带宽低）。不当的内存/线程放置会拖慢数据库、HPC、AI 推理。硬件基础见
[NUMA](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)。

## 查看拓扑

``` bash
numactl --hardware
# node 0 cpus: 0-15,32-47    size: 128 GB
# node distances:  0:10 21 / 1:21 10     # 本地 10，远端 21
lscpu | grep -i numa
cat /sys/devices/system/node/node0/{cpulist,meminfo}
numastat                       # 各节点 numa_hit / numa_miss / other_node
numastat -p <PID>              # 进程在各节点的内存分布
numastat -m
```

## numactl 控制放置

``` bash
numactl --cpunodebind=0 --membind=0 ./app          # 线程与内存都放在节点 0（最稳定）
numactl --interleave=all ./app                     # 内存跨节点交错，平衡带宽（如大数据库缓冲池）
numactl --preferred=0 ./app                        # 优先节点 0，不够再用别的
numactl --physcpubind=2,3 ./app
numactl --localalloc ./app                         # 本地分配
```

| 策略                          | 适用                       |
| --------------------------- | ------------------------ |
| `--cpunodebind + --membind` | 单节点能装下，追求最低延迟            |
| `--interleave=all`          | 数据量超过单节点、访问均匀、带宽受限（如数据库） |
| 默认（本地优先）                    | 首次触碰（first-touch）所在节点分配  |

``` mermaid
flowchart LR
    A["节点 0 CPU 0-15"] ---|本地 快| B["节点 0 内存"]
    C["节点 1 CPU 16-31"] ---|本地 快| D["节点 1 内存"]
    A -. 远端 慢 互联 UPI xGMI .-> D
    C -. 远端 慢 .-> B
```

图中：每个节点的 CPU 访问自己的内存（实线）快，跨节点（虚线）要经过互联总线，延迟更高、带宽受限。

## 内核的自动 NUMA 平衡

``` bash
cat /proc/sys/kernel/numa_balancing          # 1 开启
sysctl kernel.numa_balancing=0               # 手动绑定时关闭，避免页迁移开销
grep -E 'numa_(hit|miss|foreign|pages_migrated|pte_updates)' /proc/vmstat
```

自动平衡周期性取消页映射、通过缺页检测访问节点并**迁移页或线程**，对多数负载有益，但对已手动绑定的低延迟负载是干扰。

## 调优步骤

1.  `numactl --hardware` 看拓扑；`numastat -p` 看进程内存是否集中在远端。
2.  **绑定线程与内存**（`numactl`、`taskset`、systemd `NUMAPolicy=` `NUMAMask=`、容器
    `--cpuset-mems`）。
3.  网卡/GPU/NVMe 也属于某个节点：`cat
    /sys/class/net/eth0/device/numa_node`，应用线程放在**同一节点**，见
    [NUMA 与 PCIe 亲和](0930_Linux_AI_NUMAPCIe.md)。
4.  大页与 THP 的节点分配，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)。
5.  对比 `perf stat` 的内存带宽，使用 `mlc`、STREAM 验证，见 [MLC
    内存延迟](0672_Linux_Perf_MLC.md)。

## 虚拟机与容器

``` bash
virsh numatune vm1 --mode strict --nodeset 0
docker run --cpuset-cpus=0-15 --cpuset-mems=0 app
```

systemd：`CPUAffinity=0-15`、`NUMAPolicy=bind`、`NUMAMask=0`，见 [systemd-run
与 scope](0561_Linux_systemd_Run.md)。

## 常见问题

| 现象                         | 原因                                 |
| -------------------------- | ---------------------------------- |
| 某节点内存耗尽而另一节点空闲             | 进程绑定在一个节点；或默认本地优先；用 interleave 或调整 |
| `numa_miss`/`other_node` 高 | 分配落到远端节点                           |
| 单线程初始化大数组导致全部落在节点 0        | first-touch 策略，需并行初始化              |
| 性能随线程数不线性                  | 跨节点内存访问与锁                          |

## Reference

  - `man numactl`、[内核文档
    NUMA](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
