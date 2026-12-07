-----

| Title     | Linux Perf isolcpus                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:57Z`                               |
| Updated @ | `2026-12-07T03:59:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/645) |

-----

# isolcpus 与 CPU 隔离

低延迟、实时、DPDK、高性能计算等场景要让**某些 CPU 只运行指定任务**，避免被其它进程、内核线程、中断打扰。Linux 提供
`isolcpus`、`nohz_full`、`rcu_nocbs`、IRQ 亲和性、cgroup cpuset 等组合手段。

## 干扰来源与对策

| 干扰                         | 对策                                                                      |
| -------------------------- | ----------------------------------------------------------------------- |
| 调度器把其他进程放上来                | `isolcpus=`、cgroup `cpuset`、`taskset`                                   |
| 定时器 tick（周期性中断）            | `nohz_full=`，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md)                  |
| RCU 回调                     | `rcu_nocbs=`                                                            |
| 设备中断                       | 把 IRQ 绑到其他核，见 [IRQ 亲和性](0728_Linux_Kernel_IRQAffinity.md)               |
| 内核线程 `kworker`、`ksoftirqd` | `isolcpus=managed_irq,domain`，`workqueue` 掩码                            |
| 同核兄弟线程                     | 关闭 SMT 或一起隔离，见 [SMT 超线程影响](0644_Linux_Perf_SMT.md)                      |
| 频率变化/节能状态                  | 固定 governor，限制 C-state，见 [CPU governor 调优](0646_Linux_Perf_Governor.md) |
| 页面迁移、THP、定时 watchdog       | `nmi_watchdog=0`、`transparent_hugepage=never`                           |

## 内核启动参数

``` bash
# /etc/default/grub
GRUB_CMDLINE_LINUX="isolcpus=domain,managed_irq,2-7 nohz_full=2-7 rcu_nocbs=2-7 irqaffinity=0-1 nosmt"
sudo update-grub && sudo reboot
cat /proc/cmdline ; cat /sys/devices/system/cpu/isolated ; cat /sys/devices/system/cpu/nohz_full
```

启动参数见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)、[GRUB](0360_Linux_Boot_GRUB.md)。

## 运行任务到隔离核

``` bash
taskset -c 2 ./rt_app                        # 绑核，见 [taskset](0034_Tools_Process_taskset.md)
chrt -f 80 taskset -c 3 ./rt_app             # 实时优先级，见 [chrt](0012_Tools_chrt.md)
sudo systemd-run --scope -p AllowedCPUs=4-7 ./app
```

`isolcpus` 的核默认不会被调度器**自动**放置普通任务，必须显式绑定；DPDK、`SO_BUSY_POLL` 轮询线程常与之配合。

## 现代替代：cpuset cgroup

`isolcpus` 是静态、启动时的；运行时用 cgroup v2 cpuset 更灵活：

``` bash
sudo mkdir /sys/fs/cgroup/rt
echo "+cpuset" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
echo 2-7 | sudo tee /sys/fs/cgroup/rt/cpuset.cpus
echo isolated | sudo tee /sys/fs/cgroup/rt/cpuset.cpus.partition      # 把这些 CPU 独立出调度域
echo $$ | sudo tee /sys/fs/cgroup/rt/cgroup.procs
```

见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)、[cgroup CPU
控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。

## 验证隔离效果

``` bash
sudo cyclictest -t1 -p80 -a2 -n -i1000 -l100000     # 延迟测量，见 [cyclictest 延迟测量](0792_Linux_RT_Cyclictest.md)
perf stat -e context-switches,cpu-migrations -C 2 sleep 10
cat /proc/interrupts | awk '{print $1,$4,$5}' | head       # 隔离核上的中断数应不再增长
sudo perf sched record -C 2 -- sleep 5
```

``` mermaid
flowchart TD
    A["隔离 CPU 2 到 7"] --> B["isolcpus 调度器不放普通任务"]
    A --> C["nohz_full 单任务时 无 tick"]
    A --> D["rcu_nocbs RCU 回调移走"]
    A --> E["IRQ 亲和性 中断绑到 CPU 0 1"]
    B --> F["关键线程 taskset 绑定 独占 CPU"]
    C --> F
    D --> F
    E --> F
```

图中：四个手段分别消除调度、tick、RCU 与中断四类干扰，剩下的就是应用独占 CPU，延迟抖动可降至微秒级；完整实时方案见
[PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md)、[实时系统调优](0793_Linux_RT_Tuning.md)。

## 注意

  - 保留至少 1–2 个核给系统（内核线程、中断、管理进程）。
  - `nohz_full` 只在该 CPU 上**仅有一个可运行任务**时才停 tick。
  - 隔离后注意 NUMA 亲和，内存也应本地，见 [numactl 与 NUMA
    调优](0650_Linux_Perf_numactl.md)。

## Reference

  - [内核文档：kernel-parameters
    isolcpus](https://docs.kernel.org/admin-guide/kernel-parameters.html)
  - [kernel.org: NO\_HZ](https://docs.kernel.org/timers/no_hz.html)
