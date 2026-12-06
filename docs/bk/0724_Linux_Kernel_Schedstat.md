-----

| Title     | Linux Kernel Schedstat                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:37Z`                               |
| Updated @ | `2026-12-06T03:44:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/724) |

-----

# 调度统计 schedstat

内核可导出**调度器统计**：任务运行时间、等待运行队列时间、时间片数、均衡次数。用于定量分析**调度延迟、CPU 争抢**。启用要
`CONFIG_SCHEDSTATS=y`，并 `sysctl kernel.sched_schedstats=1` 或启动参数
`schedstats=enable`（有轻微开销）。

## 文件

``` bash
sudo sysctl kernel.sched_schedstats=1
cat /proc/schedstat                       # 每 CPU 一行 + 每调度域
cat /proc/<PID>/schedstat                 # 三列：运行时间(ns) 等待时间(ns) 时间片数
cat /proc/<PID>/sched                     # 详细：nr_switches、wait_sum、sum_exec_runtime ...
```

`/proc/<PID>/schedstat` 例：

``` text
12345678900  987654321  4321
```

| 列 | 含义                    |
| - | --------------------- |
| 1 | 在 CPU 上**运行**的总时间（ns） |
| 2 | 在运行队列中**等待**的总时间（ns）  |
| 3 | 运行的时间片次数（被调度次数）       |

**平均调度延迟 ≈ 第 2 列 ÷ 第 3 列**；等待时间占比 = 等待 /（运行 + 等待）。

## /proc/schedstat（每 CPU）

``` text
cpu0 0 0 0 0 0 0 18012345678 9012345678 123456
```

后三列：运行时间、等待时间、时间片数（与每进程相同的含义，汇总于 CPU）。另有 `domainN`
行记录各均衡类型的次数（`lb_count`、`lb_failed`、`alb_pushed`
等），见 [调度域与负载均衡](0721_Linux_Kernel_SchedDomain.md)。

## 用法

``` bash
# 某进程的平均调度延迟
awk '{printf "avg wait %.3f ms, run %.1f%%\n", $2/$3/1e6, $1/($1+$2)*100}' /proc/$(pgrep -x nginx | head -1)/schedstat
# 观察 10 秒内每进程等待增量
for p in $(pgrep java); do cat /proc/$p/schedstat; done > a; sleep 10; for p in $(pgrep java); do cat /proc/$p/schedstat; done > b
paste a b | awk '{print ($5-$2)/1e6 " ms 等待"}'
perf sched record -- sleep 5 ; perf sched latency --sort max      # 每任务最大/平均调度延迟
perf sched timehist -V | head                                       # 时间线：wait time、sch delay、run time
sudo runqlat 5 1                                                     # BCC：运行队列延迟直方图（eBPF）
```

## 判读

``` mermaid
flowchart TD
    A["应用延迟高"] --> B["schedstat 等待时间占比"]
    B -->|等待占比高| C["CPU 争抢 运行队列长 见 USE 方法"]
    B -->|等待低 运行高| D["CPU 密集 找热点"]
    B -->|两者都低| E["在阻塞 IO 锁 睡眠 见 off-CPU"]
    C --> F["降低负载 绑核 调整 cgroup cpu.weight 或 扩容"]
```

图中：**等待时间**是"想运行却没拿到 CPU"，直接对应 CPU 饱和；若等待也低而延迟高，则瓶颈不在 CPU，转向 [off-CPU
分析](0341_Tools_Perf_OffCPU.md)。

## 与其他工具

| 工具                                       | 关系                                                                                                |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `pidstat -w`                             | 自愿/非自愿上下文切换，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)                                           |
| `/proc/pressure/cpu`                     | PSI，全局视角，见 [PSI 压力指标](0643_Linux_Perf_PSI.md)                                                     |
| `runqlat`、`runqslower`                   | 分布与超阈值事件                                                                                          |
| `cgroup cpu.stat`                        | `nr_throttled`、`throttled_usec`（CFS 限额节流），见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md) |
| [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md) | 指标解释                                                                                              |

## Reference

  - [内核文档
    sched-stats](https://docs.kernel.org/scheduler/sched-stats.html)
