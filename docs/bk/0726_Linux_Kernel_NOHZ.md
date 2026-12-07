-----

| Title     | Linux Kernel NOHZ                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:51Z`                               |
| Updated @ | `2026-12-07T03:53:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/726) |

-----

# NO\_HZ 无滴答

传统内核以固定频率（`CONFIG_HZ`，如 250Hz）产生**周期性 tick 中断**，用于调度时间片、计时、统计。空闲或单任务运行时
tick 纯属浪费：唤醒 CPU 耗电，也打扰实时/HPC 任务。**NO\_HZ** 在不需要时**停掉 tick**。时间子系统背景见
[clocksource 与 clockevent](0725_Linux_Kernel_Clocksource.md)。

## 三种模式

| 模式                           | 配置                   | 行为                                           |
| ---------------------------- | -------------------- | -------------------------------------------- |
| 周期 tick                      | `CONFIG_HZ_PERIODIC` | 始终定时，最简单                                     |
| **NO\_HZ\_IDLE**（动态 tick，默认） | `CONFIG_NO_HZ_IDLE`  | **空闲 CPU** 停 tick，省电                         |
| **NO\_HZ\_FULL**（全无滴答）       | `CONFIG_NO_HZ_FULL`  | **只有一个可运行任务**的 CPU 也停 tick，降低干扰（HPC、实时、DPDK） |

``` bash
grep -E 'CONFIG_HZ=|CONFIG_NO_HZ|CONFIG_HZ_[0-9]' /boot/config-$(uname -r)
cat /sys/devices/system/cpu/nohz_full               # 当前 nohz_full CPU 列表
cat /proc/interrupts | grep -E 'LOC|Local timer'    # 本地定时器中断计数（每 CPU）
```

## NO\_HZ\_IDLE 流程

``` mermaid
flowchart LR
    A["CPU 进入 idle"] --> B{"近期是否有 定时器到期"}
    B -->|无| C["停止周期 tick 重编程 clockevent 到下一次定时器"]
    C --> D["CPU 进入深度 C-state 省电"]
    D --> E["中断 或 定时器到期 唤醒 恢复 tick"]
```

图中：空闲时只在**下一个真正的定时器事件**才唤醒，大幅减少无谓唤醒，延长电池/降低功耗；代价是退出深睡眠的延迟。

## NO\_HZ\_FULL 使用

内核参数（见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)）：

``` text
isolcpus=domain,managed_irq,2-7 nohz_full=2-7 rcu_nocbs=2-7 rcu_nocb_poll
```

  - `nohz_full=2-7`：这些 CPU 在**仅 1 个可运行任务**时停 tick。
  - 至少保留 CPU 0 或 1 作为**时间保持（housekeeping）CPU**，处理全局 tick、RCU、定时器。
  - 同时把**中断、RCU 回调、kworker** 移出，见 [isolcpus 与 CPU
    隔离](0645_Linux_Perf_isolcpus.md)、[IRQ
    亲和性](0728_Linux_Kernel_IRQAffinity.md)。

<!-- end list -->

``` bash
taskset -c 3 ./busy_loop &
sleep 10
grep LOC /proc/interrupts | awk '{print $2,$3,$4,$5}'   # CPU3 的 LOC 增长应非常缓慢（约 1Hz）
perf stat -e irq_vectors:local_timer_entry -C 3 sleep 10
```

## tick 为什么仍有残留（1Hz）

即使 `nohz_full`，也保留约 **1 Hz 的残余 tick**（`skew_tick`/`tick_nohz_full`
的保守设计，用于更新调度统计）。新内核有 `CONFIG_NO_HZ_FULL` 的 `nohz_full_...`
优化与"offload"机制。

## 影响与权衡

| 项目        | 说明                                                                                     |
| --------- | -------------------------------------------------------------------------------------- |
| 省电        | NO\_HZ\_IDLE 对笔记本、服务器空闲功耗显著                                                            |
| 延迟        | 深度 C-state 退出延迟（几十–几百 µs），实时场景需限制 C-state，见 [cpuidle 框架](0796_Linux_Kernel_cpuidle.md) |
| 内核态/用户态切换 | NO\_HZ\_FULL 在用户态/内核态切换时要做**上下文跟踪**（`context_tracking`），系统调用开销稍大                       |
| 调度公平性     | 单任务无需抢占，不受影响；多任务时 tick 自动恢复                                                            |
| 依赖        | 高精度定时器（hrtimer），见 [hrtimer](0380_Linux_Kernel_hrtimer.md)                              |

## 常见问题

  - `nohz_full` CPU 上 tick 仍很频繁：该 CPU
    上有**多个可运行任务**，或有未迁移的**定时器、工作队列、RCU、perf
    事件**；用 `trace-cmd`/`bpftrace` 看 `tick_nohz_stop_tick`、`tick_stop`
    原因：

<!-- end list -->

``` bash
sudo bpftrace -e 'tracepoint:timer:tick_stop { printf("cpu %d: %s\n", cpu, str(args->msg)); }'
```

常见原因：`more than 1 task in runqueue`、`perf events running`、`posix timers
running`、`unstable sched clock`。

  - 虚拟机里 NO\_HZ\_FULL 效果有限（宿主调度）。

## Reference

  - [内核文档 NO\_HZ](https://docs.kernel.org/timers/no_hz.html)
