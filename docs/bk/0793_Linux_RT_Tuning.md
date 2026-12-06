-----

| Title     | Linux RT Tuning                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:42Z`                               |
| Updated @ | `2026-12-06T04:04:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/793) |

-----

# 实时系统调优

在 [PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md)
内核基础上，要达到稳定的微秒级延迟，还需要**硬件/BIOS、内核参数、系统服务、应用编程**四层配合。原则：**测量（[cyclictest
延迟测量](0792_Linux_RT_Cyclictest.md)）→ 找最大延迟来源 → 逐项消除 → 再测量**。

## 1 BIOS/固件

| 项                       | 建议                                                       |
| ----------------------- | -------------------------------------------------------- |
| **关闭 SMI 来源**           | 关闭 ACPI 电源管理中不必要的项、USB legacy、Turbo/深度 C-state 视需求       |
| C-state                 | 限制到 C0/C1（`intel_idle.max_cstate=1`）                     |
| P-state/Turbo           | 固定频率（performance，或关闭 Turbo 获得稳定）                         |
| 超线程                     | 关闭或隔离兄弟线程，见 [SMT 超线程影响](0644_Linux_Perf_SMT.md)          |
| NUMA                    | 保持内存本地，见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md) |
| 虚拟化/IOMMU               | 不需要则关                                                    |
| 用 `hwlatdetect` 验证无固件延迟 |                                                          |

## 2 内核启动参数

``` text
isolcpus=domain,managed_irq,2-7  nohz_full=2-7  rcu_nocbs=2-7  rcu_nocb_poll
irqaffinity=0-1  intel_idle.max_cstate=1  processor.max_cstate=1  idle=poll(慎用)
nosoftlockup  nmi_watchdog=0  tsc=reliable  skew_tick=1
transparent_hugepage=never  mce=ignore_ce  audit=0  nosmt
```

| 参数                                 | 作用                    | 参考                                                                                       |
| ---------------------------------- | --------------------- | ---------------------------------------------------------------------------------------- |
| `isolcpus`、`nohz_full`、`rcu_nocbs` | 核隔离、无 tick、RCU 回调卸载   | [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md)、[NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md) |
| `irqaffinity`                      | 默认中断绑到管理核             | [IRQ 亲和性](0728_Linux_Kernel_IRQAffinity.md)                                              |
| `skew_tick=1`                      | 各核 tick 错开，减少同时唤醒的锁争用 |                                                                                          |
| `nmi_watchdog=0`、`nosoftlockup`    | 去掉周期性 NMI 与检测线程开销     | [watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md)                                         |
| `transparent_hugepage=never`       | 避免 khugepaged 整理造成延迟  | [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)                                             |
| `tsc=reliable`                     | 避免时钟源切换               | [时间戳与 TSC](0729_Linux_Kernel_TSC.md)                                                     |

## 3 运行时配置

``` bash
sudo cpupower frequency-set -g performance
sudo systemctl stop irqbalance ; sudo systemctl disable irqbalance           # 手动绑定
for i in /proc/irq/*/smp_affinity_list; do echo 0-1 | sudo tee $i >/dev/null 2>&1; done
echo 0 | sudo tee /proc/sys/kernel/watchdog
echo -1 | sudo tee /proc/sys/kernel/sched_rt_runtime_us                       # 谨慎：失控 RT 线程会饿死系统
sudo sysctl -w vm.swappiness=0 vm.stat_interval=120 kernel.numa_balancing=0
echo 1000 | sudo tee /proc/sys/vm/stat_interval 2>/dev/null
# 把 kworker/kthread 移到管理核
for p in $(pgrep -f kworker); do sudo taskset -pc 0-1 $p 2>/dev/null; done
sudo tuna --cpus=2-7 --isolate                                                # 或使用 tuned 的 realtime profile
sudo tuned-adm profile realtime
```

关闭或移走会打扰实时核的服务：`irqbalance`、`cron`、监控 agent、`systemd-journald` 压缩、自动更新。

## 4 应用编程规范

``` c
mlockall(MCL_CURRENT | MCL_FUTURE);                           // 锁内存
/* 预分配并"触摸"所有内存与线程栈 */
struct sched_param sp = { .sched_priority = 80 }; pthread_setschedparam(t, SCHED_FIFO, &sp);
cpu_set_t set; CPU_ZERO(&set); CPU_SET(3, &set); pthread_setaffinity_np(t, sizeof set, &set);
pthread_mutexattr_setprotocol(&ma, PTHREAD_PRIO_INHERIT);     // 优先级继承
```

| 规则                                                       | 说明                                                             |
| -------------------------------------------------------- | -------------------------------------------------------------- |
| **实时循环中不要**：`malloc/free`、`printf`、文件 IO、系统调用阻塞、锁与低优先级共享 | 都可能产生不可预期延迟                                                    |
| 使用**预分配内存池**、无锁环形缓冲                                      | 见 [无锁队列](0766_Linux_Kernel_LockFree.md)                        |
| 线程与中断**同核/同 NUMA**                                       |                                                                |
| 避免**优先级反转**：PI mutex                                     |                                                                |
| 定时用 `clock_nanosleep(TIMER_ABSTIME)`，不要 `sleep` 累积误差     |                                                                |
| 周期任务用 `SCHED_DEADLINE` 做可调度性保证                           | 见 [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md) |
| 控制线程栈预提交，禁用栈增长                                           |                                                                |
| RT 线程优先级设计：**中断线程 \> 控制线程 \> 普通**                        | 避免被 `irq/xx` 线程打断关键任务（视需调整 `irq/` 线程优先级）                       |

## 5 验证与迭代

``` mermaid
flowchart LR
    A["配置 BIOS 内核 运行时"] --> B["cyclictest 加压 运行数小时"]
    B --> C{"最大延迟 满足 deadline"}
    C -->|否| D["ftrace 找长延迟 hwlatdetect 查固件 逐项优化"]
    D --> A
    C -->|是| E["固化配置 并 持续监控 回归测试"]
```

图中：这是一个**测量驱动的闭环**；每次改动都要用相同负载重测；长时间（≥ 24h）的**最大值**才有意义。工具与图表见
[KernelShark](0683_Tools_Trace_KernelShark.md)、[ftrace 与
trace-cmd](0345_Tools_Trace_ftrace.md)。

## 常见坑

  - 只在空载下测量；没有覆盖 **IO、网络、内存压力**。
  - 开 `idle=poll` 能降延迟但**功耗/发热高**，且影响超线程兄弟。
  - 容器中实时：cgroup 需要 `cpu.rt_runtime_us`（v1）或 v2 的 RT 支持限制（v2 默认不允许 RT
    进程，需 `CONFIG_RT_GROUP_SCHED`），Docker `--cap-add=SYS_NICE
    --ulimit rtprio=99`。
  - 虚拟机中实时：宿主需 vCPU 绑核、`-overcommit cpu-pm=on`、关闭 KSM/balloon，见 [KVM
    实现原理](0784_Linux_Virt_KVMImpl.md)。

## Reference

  - [Red Hat Real Time Tuning
    Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux_for_real_time/9)
  - [rt-tests](https://wiki.linuxfoundation.org/realtime/start)
