-----

| Title     | Linux Kernel Watchdog                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:58Z`                               |
| Updated @ | `2026-12-07T03:55:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/727) |

-----

# watchdog 与软死锁检测

内核有多套机制检测"系统卡死"：**软死锁（soft lockup）**、**硬死锁（hard lockup）**、**RCU
stall**、**hung task**，以及硬件**看门狗（watchdog
timer）**。它们把"静默的卡死"变成可见日志，甚至自动
panic/重启。

## 对比

| 机制              | 检测什么                                    | 机制                                               | 日志特征                                                     |
| --------------- | --------------------------------------- | ------------------------------------------------ | -------------------------------------------------------- |
| **soft lockup** | CPU 在**内核态**连续运行 \> 约 20s 不调度（抢占被禁、死循环） | 每 CPU 的 watchdog 线程由 hrtimer 喂狗                  | `BUG: soft lockup - CPU#2 stuck for 22s! [kworker:1234]` |
| **hard lockup** | CPU **关中断**卡死，连 hrtimer 都不触发            | **NMI** watchdog（perf 事件或 buddy 检测）检查 hrtimer 计数 | `Watchdog detected hard LOCKUP on cpu 3`                 |
| **RCU stall**   | RCU 宽限期太久未完成（某 CPU 一直不经过静止态）            | RCU 自检                                           | `rcu: INFO: rcu_sched self-detected stall on CPU`        |
| **hung task**   | 任务处于 D 状态 \> 120s                       | `khungtaskd` 线程扫描                                | `INFO: task xxx blocked for more than 120 seconds`       |
| **硬件 watchdog** | 整个系统（含内核）不再喂狗                           | 硬件定时器到期 **复位**                                   | 无日志，直接重启                                                 |

``` mermaid
flowchart TD
    A["内核卡死 现象"] --> B{"中断还能响应"}
    B -->|能| C["hrtimer 触发 watchdog 线程 未被调度 软死锁 soft lockup"]
    B -->|不能 关中断| D["NMI 仍可触发 硬死锁 hard lockup"]
    B -->|NMI 也没了| E["硬件看门狗 超时复位"]
    A --> F["任务长期 D 状态 hung task"]
    A --> G["RCU 宽限期不结束 RCU stall"]
```

图中：从浅到深分层检测——软死锁依赖定时器中断，硬死锁依赖 NMI，最后一道防线是**硬件看门狗**。

## 配置

``` bash
cat /proc/sys/kernel/{watchdog,nmi_watchdog,watchdog_thresh,soft_watchdog,hung_task_timeout_secs}
sudo sysctl kernel.watchdog_thresh=10                  # 默认 10s：hard 10s，soft 为 2×
sudo sysctl kernel.softlockup_panic=1                  # 软死锁时 panic（配合 kdump）
sudo sysctl kernel.hardlockup_panic=1
sudo sysctl kernel.hung_task_panic=1 kernel.hung_task_timeout_secs=300
sudo sysctl kernel.panic=10                            # panic 后 10s 重启
sudo sysctl kernel.panic_on_rcu_stall=1
# 启动参数：nmi_watchdog=0 关闭（虚拟机常因无 PMU 而关闭）；softlockup_panic=1
```

## 软死锁排查

日志给出 CPU、任务名与**调用栈**，找到卡住的函数：

``` bash
sudo dmesg | grep -A25 'soft lockup'
echo l | sudo tee /proc/sysrq-trigger                  # 打印所有 CPU 栈，见 [Magic SysRq](0686_Linux_Debug_SysRq.md)
```

常见原因：驱动死循环、长时间持有自旋锁（`spin_lock` 内做耗时操作）、大量 `printk` 到慢串口、虚拟机宿主停顿（vCPU
被挂起，计时失真）、内存/IO 硬件故障、`kprobe`/调试开销。参考
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[oops 与 panic
分析](0462_Driver_Debug_Oops.md)。

## 硬件 watchdog（/dev/watchdog）

``` bash
ls /dev/watchdog* ; cat /sys/class/watchdog/watchdog0/{identity,timeout,status}
sudo apt install watchdog
# /etc/watchdog.conf: watchdog-device=/dev/watchdog, interval=10, max-load-1=24, ping=10.0.0.1, file=/var/log/syslog
# systemd：/etc/systemd/system.conf  RuntimeWatchdogSec=30  RebootWatchdogSec=10min
```

systemd 以 `RuntimeWatchdogSec` 定期喂狗；服务级看门狗：`WatchdogSec=30`，服务需
`sd_notify("WATCHDOG=1")`。硬件驱动在
[watchdog](0828_Linux_Driver_Watchdog.md) 子系统。

## 与监控配合

  - 把 `softlockup_panic`、`hung_task_panic` 与 **kdump** 结合，保留现场，见 [kdump
    与 crash](0351_Linux_Debug_kdump.md)。
  - 日志告警：匹配 `soft lockup`、`blocked for more than`，见
    [dmesg](0277_Tools_OS_dmesg.md)。
  - 云主机重启策略 + 外部健康检查。

## Reference

  - [内核文档
    lockup-watchdogs](https://docs.kernel.org/admin-guide/lockup-watchdogs.html)
