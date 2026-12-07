-----

| Title     | Linux Kernel PELT                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:08Z`                               |
| Updated @ | `2026-12-07T03:53:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/720) |

-----

# PELT 负载跟踪

**PELT（Per-Entity Load Tracking）**
是调度器对每个调度实体（任务、任务组）和每个运行队列跟踪**负载与利用率**的机制，使用**几何衰减**的滑动平均。负载均衡、CPU
频率调节（schedutil）、能效调度（EAS）都依赖它。调度基础见 [CFS 与
EEVDF](0372_Linux_Kernel_Sched_CFS.md)。

## 原理

时间被切成约 1024 µs 的周期，每个周期的贡献按几何级数衰减：

$$L = \\sum\_{i=0}^{\\infty} u\_i \\cdot y^i,\\qquad y^{32} = 0.5$$

其中：

  - $u\_i$ 为第 $i$ 个周期之前那个周期内任务处于可运行（或运行）的比例；
  - $y$ 为衰减因子，约 0.9786，即**32 个周期（约 32ms）前的历史权重减半**；
  - $L$ 为得到的负载估计，越近的行为权重越大。

## 三个指标

| 指标             | 含义                              | 用途              |
| -------------- | ------------------------------- | --------------- |
| `load_avg`     | 可运行时间占比 × 权重（nice）              | 负载均衡决定迁移谁       |
| `runnable_avg` | 处于可运行状态（含等待）的占比                 | 判断 CPU 是否过载     |
| `util_avg`     | **实际运行**时间占比，按 CPU 容量归一（0–1024） | **频率调节、EAS 选核** |

``` mermaid
flowchart LR
    A["任务运行或等待 每 1ms 周期累加"] --> B["几何衰减 32ms 半衰期"]
    B --> C["任务 util_avg load_avg"]
    C --> D["汇总到 CPU 运行队列 cfs_rq"]
    D --> E["schedutil 选频率 负载均衡 EAS 选核"]
```

图中：每个任务有自己的 PELT 信号，累加到所在运行队列；任务**迁移时信号随之迁移**，避免新 CPU 上"从零开始"。

## 观察

``` bash
cat /proc/sched_debug | head -50              # 需 CONFIG_SCHED_DEBUG，新内核在 /sys/kernel/debug/sched/
sudo cat /proc/<PID>/sched | grep -E 'util_avg|load_avg|runnable'
sudo bpftrace -e 'tracepoint:sched:sched_pelt_cfs { printf("cpu %d load %d util %d\n", args->cpu, args->load_avg, args->util_avg); }'
cat /sys/devices/system/cpu/cpu0/cpu_capacity   # CPU 容量（大小核异构）
```

## 影响与调参

  - **半衰期**固定 32ms（5.x 增加编译选项可改 8/16/32ms，Android 常用较短）：新任务/突发负载需要几十毫秒才让
    `util_avg` 升上去，这是 schedutil 升频**滞后**的原因，见 [CPU governor
    调优](0646_Linux_Perf_Governor.md)。
  - `util_est`（利用率估计）在任务唤醒时使用上次运行的估计，加快响应。
  - uclamp（`sched_setattr` 的 util clamp）可为任务设置最小/最大利用率提示。

## 相关

负载均衡使用 `load_avg` 比较 CPU，见
[调度域与负载均衡](0721_Linux_Kernel_SchedDomain.md)；能效选核见
[能效调度 EAS](0723_Linux_Kernel_EAS.md)；统计见 [调度统计
schedstat](0724_Linux_Kernel_Schedstat.md)。

## Reference

  - [内核文档 sched-pelt](https://docs.kernel.org/scheduler/sched-pelt.html)
