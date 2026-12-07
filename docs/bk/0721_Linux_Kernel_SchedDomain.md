-----

| Title     | Linux Kernel SchedDomain                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:15Z`                               |
| Updated @ | `2026-12-07T03:54:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/721) |

-----

# 调度域与负载均衡

多核机器需要把任务均匀分布到各 CPU，同时尊重**硬件拓扑**：同一物理核的超线程共享执行单元、同一 LLC 共享缓存、同一 NUMA
节点共享内存。内核用**调度域（sched domain）**层次表达拓扑，在每层做**负载均衡**。

## 层次

``` mermaid
flowchart TD
    A["NUMA 域 跨节点 迁移代价最高 均衡最保守"] --> B["PKG 或 MC 域 同一封装 共享 L3"]
    B --> C["CLS 域 簇 共享 L2"]
    C --> D["SMT 域 同一物理核 超线程"]
```

图中：越往下迁移代价越小，均衡越频繁；任务优先在低层域内（同核、同 L3）移动，跨 NUMA 迁移最后才考虑。

``` bash
cat /proc/sys/kernel/sched_domain/cpu0/domain*/name     # SMT MC PKG NUMA（需 SCHED_DEBUG）
ls /sys/kernel/debug/sched/domains/cpu0/
lscpu -e ; lstopo                                       # 拓扑
```

## 负载均衡类型

| 类型                 | 触发                                                                       |
| ------------------ | ------------------------------------------------------------------------ |
| 周期均衡               | 定时（tick），间隔随域大小增长                                                        |
| 空闲均衡（idle balance） | CPU 即将空闲时主动**拉取**任务                                                      |
| 新建/唤醒均衡            | `fork`、`exec`、唤醒时选择较空闲的 CPU（wake affine）                                 |
| NOHZ 空闲均衡          | 空闲 CPU 关闭 tick 时由一个代理 CPU 代为均衡，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md) |

均衡依据 [PELT 负载跟踪](0720_Linux_Kernel_PELT.md) 的负载，比较各 group 的
`avg_load`，从最忙 CPU 迁移任务到最闲 CPU，同时检查**亲和性、cache
hot**（刚运行过的任务迁移成本高）、迁移失败计数。

## 调优与观察

``` bash
taskset -c 0-7 ./app                                     # 亲和性限制迁移，见 [taskset](0034_Tools_Process_taskset.md)
perf stat -e cpu-migrations,context-switches ./app       # 迁移次数
perf sched record -- sleep 5 ; perf sched latency        # 调度延迟
cat /proc/schedstat                                       # 各域均衡统计，见 [调度统计 schedstat](0724_Linux_Kernel_Schedstat.md)
sudo bpftrace -e 'tracepoint:sched:sched_migrate_task { @[args->comm] = count(); }'
```

| 现象           | 原因/做法                                              |
| ------------ | -------------------------------------------------- |
| 任务频繁迁移，缓存命中差 | 绑核；`sched_migration_cost`（旧内核）；调整 cache-hot 判定     |
| 某核满载别核空闲     | 亲和性/cgroup cpuset 限制、cache-hot 保护、均衡间隔长            |
| NUMA 远端访问    | 配合 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md) |
| 低延迟场景想避免迁移   | [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md)   |

## 与 cgroup、SMT

cgroup `cpu.weight`/`cpuset` 影响均衡范围，见 [cgroup CPU
控制](0376_Linux_Kernel_Sched_cgroupCPU.md)；SMT 兄弟线程的利用见 [SMT
超线程影响](0644_Linux_Perf_SMT.md)（调度器优先填满不同物理核）。

## Reference

  - [内核文档
    sched-domains](https://docs.kernel.org/scheduler/sched-domains.html)
