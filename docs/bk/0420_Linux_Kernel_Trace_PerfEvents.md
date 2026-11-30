-----

| Title     | Linux Kernel Trace PerfEvents                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:29Z`                               |
| Updated @ | `2026-11-30T02:49:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/420) |

-----

# perf events

[perf stat](0337_Tools_Perf_perfstat.md)、[perf record 与
report](0338_Tools_Perf_perfrecord.md) 是用户态工具；它们背后依赖内核的 **perf\_events
子系统**——通过 **`perf_event_open()`**
系统调用向用户态提供统一的**性能事件计数与采样**接口，覆盖**硬件
PMU 计数器、内核软件事件、tracepoint、kprobe/uprobe** 等。理解它，才知道 perf
能看什么、开销来自哪里、为什么虚拟机里有些事件不可用。

## 统一的事件抽象

``` mermaid
flowchart TD
    U["用户态：perf stat record top trace bpftrace 自己的程序"] --> S["perf_event_open 系统调用 返回事件文件描述符"]
    S --> E["内核 perf_events 核心：struct perf_event 调度 计数 采样 ring buffer"]
    E --> P1["硬件 PMU：cycles instructions cache-misses 分支 uncore 等"]
    E --> P2["软件事件：context-switches page-faults cpu-clock task-clock"]
    E --> P3["tracepoint 事件：sched:* syscalls:*"]
    E --> P4["kprobe uprobe 动态事件"]
    E --> P5["其他 PMU：功耗 RAPL 内存控制器 uncore 网卡 GPU AUX 跟踪 Intel PT"]
```

图中：

  - 所有事件源都被抽象为 **PMU（Performance Monitoring Unit）**，每种 PMU
    实现一组回调；用户通过同一个系统调用、同一种 `perf_event_attr`
    配置结构使用它们。
  - 因此"用 perf 看 tracepoint""用 perf 看 CPU 周期""用 perf 采样
    kprobe"在内核里走的是同一条路径；**eBPF 也能读取 perf
    事件**（`BPF_PROG_TYPE_PERF_EVENT`、perf event array）。
  - 对应 `/sys/bus/event_source/devices/` 下列出所有
    PMU：`cpu`、`software`、`tracepoint`、`kprobe`、`uprobe`、`power`、`uncore_*`、`msr`……

<!-- end list -->

``` bash
ls /sys/bus/event_source/devices/
cat /sys/bus/event_source/devices/cpu/type              # PMU 类型号（perf_event_attr.type）
ls /sys/bus/event_source/devices/cpu/events/            # 厂商别名事件：cycles instructions cache-misses ...
perf list pmu 2>/dev/null | head
```

## 两种工作模式：计数与采样

| 模式               | 做法                                                                                             | 工具                               |
| ---------------- | ---------------------------------------------------------------------------------------------- | -------------------------------- |
| **计数（counting）** | 计数器一直累加，用户**读取总数**                                                                             | `perf stat`；开销极低                 |
| **采样（sampling）** | 设置**溢出周期**：每累计 N 个事件（或按频率）触发一次**中断（PMI/NMI）**，内核记录一个**样本**（IP、栈、时间、CPU、PID、寄存器…）写入 ring buffer | `perf record`、`perf top`；开销取决于频率 |

采样的核心：**硬件计数器溢出 → 触发（不可屏蔽）中断 → 在中断处理里记录当前状态**，所以采样结果反映"计数器溢出那一刻 CPU
在执行什么"。`perf record -F 99` 是按**频率**自动调整周期使每秒约 99
个样本；`-c 100000` 是固定每 100000 个事件一个样本，见
[采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)。

## perf\_event\_open 与配置

``` c
#include <linux/perf_event.h>
#include <sys/syscall.h>

struct perf_event_attr attr = {
    .type           = PERF_TYPE_HARDWARE,          // 类型：HARDWARE/SOFTWARE/TRACEPOINT/HW_CACHE/RAW/PMU 动态类型
    .size           = sizeof(attr),
    .config         = PERF_COUNT_HW_INSTRUCTIONS,  // 具体事件
    .disabled       = 1,                            // 创建时先禁用，之后 ioctl 启用
    .exclude_kernel = 1, .exclude_hv = 1,           // 只统计用户态
    // 采样时再设置：.sample_period / .sample_freq、.sample_type（IP|TID|TIME|CALLCHAIN|REGS...）、.wakeup_events
};
int fd = syscall(SYS_perf_event_open, &attr, /*pid*/0, /*cpu*/-1, /*group_fd*/-1, /*flags*/0);

ioctl(fd, PERF_EVENT_IOC_RESET, 0);
ioctl(fd, PERF_EVENT_IOC_ENABLE, 0);
/* ... 被测代码 ... */
ioctl(fd, PERF_EVENT_IOC_DISABLE, 0);
uint64_t count; read(fd, &count, sizeof count);    // 计数模式：读取
```

参数 `pid`/`cpu` 的组合决定**测量对象**：

| `pid`   | `cpu` | 含义                                                  |
| ------- | ----- | --------------------------------------------------- |
| 0 / PID | \-1   | 某进程（跟随它迁移到任意 CPU）——`perf stat ./prog`、`-p PID`      |
| 0 / PID | N     | 某进程且仅在 CPU N 上运行时                                   |
| \-1     | N     | CPU N 上的**所有**进程（系统范围，需更高权限）——`perf record -a -C N` |
| \-1     | \-1   | **非法**                                              |

这对应内核里的两种事件上下文：**每任务（per-task）** 与 **每
CPU（per-cpu）**，调度器在**上下文切换时启用/禁用**该任务的事件（`perf_event_task_sched_in/out`），所以计数只累计该任务运行期间。

## 采样数据通过 mmap 环形缓冲区

采样事件产生的数据量大，内核通过**映射到用户空间的 ring buffer**传递，避免系统调用开销：

``` mermaid
flowchart LR
    A["PMU 计数器溢出 触发 NMI 中断"] --> B["内核：把样本记录 写入 ring buffer 并更新 data_head"]
    B --> C["用户态 perf：mmap 同一块内存 读取 data_head 到 data_tail 之间的记录 处理后更新 data_tail"]
    C --> D["写入 perf.data 或 直接统计 perf top"]
```

图中：

  - `mmap(fd)` 得到 1 页**控制页**（`struct perf_event_mmap_page`，含
    `data_head`/`data_tail` 指针与时间转换参数）+ 2^n 页**数据缓冲**。内核是生产者（推进
    `data_head`），用户是消费者（推进 `data_tail`），无需锁，用内存屏障同步，见
    [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)、[mmap
    与 brk](0389_Linux_Kernel_Memory_mmap.md)。
  - 缓冲满则**丢弃样本**并产生 `PERF_RECORD_LOST` 记录（`perf record` 提示 "lost N
    chunks"）：加大缓冲 `-m`、降低频率、减少 `sample_type`（如关掉调用栈）。
  - 样本内容由 `sample_type`
    决定：`IP`（指令地址）、`TID`、`TIME`、`ADDR`、`CPU`、`CALLCHAIN`（调用栈）、`REGS_USER`/`STACK_USER`（用户态寄存器与栈拷贝，供
    DWARF 回溯）、`BRANCH_STACK`（LBR）、`WEIGHT`、`DATA_SRC` 等。

## 事件分组、继承与复用

| 机制                   | 说明                                                                                                                                                                         |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **事件组（group）**       | 同一组事件**同时调度**到 PMU 上，保证它们统计的是同一时间段（计算 IPC 需要 `cycles` 与 `instructions` 同组），`perf stat -e '{cycles,instructions}'`                                                          |
| **继承（inherit）**      | 新建子进程/线程自动带上父的事件并汇总，`perf stat ./prog` 能统计整个进程树                                                                                                                            |
| **复用（multiplexing）** | 硬件计数器数量有限（常 4–8 个通用+若干固定）；事件多于计数器时，内核**轮流**调度各事件，读数按"启用时间/运行时间"比例**放大估算**（`time_enabled`/`time_running`），perf 显示的 `(66.67%)` 即此，见 [perf stat](0337_Tools_Perf_perfstat.md) |
| **cgroup 事件**        | 只统计属于某 cgroup 的任务（`perf stat -a --cgroup name`），见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)                                                                     |
| **过滤**               | `exclude_user/kernel/hv`、`precise_ip`（精确 IP，PEBS/IBS 减少"skid"）、tracepoint 过滤器                                                                                              |

## 精确采样与"滑移"（skid）

计数器溢出后中断被响应有延迟，记录的 IP 可能不是引起事件的那条指令，而是**之后几条**（skid）。Intel **PEBS**、AMD
**IBS** 等硬件机制可在事件发生时精确记录状态：`perf record -e cycles:pp`（`p` 的个数控制
`precise_ip` 级别）。对 `perf annotate` 定位热点指令很重要，见 [perf record 与
report](0338_Tools_Perf_perfrecord.md)。

## 权限与资源限制

``` bash
cat /proc/sys/kernel/perf_event_paranoid
#  -1：几乎无限制     0：允许 CPU 事件与 tracepoint，不限 uncore    1：允许进程内（含内核）事件
#   2：仅用户态事件（默认值常见）    3：完全禁止非特权使用（部分发行版/Debian 补丁）
cat /proc/sys/kernel/perf_event_max_sample_rate          # 采样频率上限（过高会被内核自动降低，dmesg 提示 "perf: interrupt took too long"）
cat /proc/sys/kernel/perf_event_mlock_kb                 # 每用户可 mmap 的缓冲大小（KiB）
cat /proc/sys/kernel/perf_cpu_time_max_percent           # 采样中断最多占 CPU 比例（默认 25%），超出则降低采样率
```

  - 现代内核引入 `CAP_PERFMON`（5.8+）：授予它即可使用 perf，无需 `CAP_SYS_ADMIN`，见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。
  - 参数见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)；安全加固见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)（过宽的 perf
    权限会泄漏内核信息、被用于侧信道）。
  - 虚拟机内**硬件 PMU 通常不可用**（`<not supported>`），需要宿主机虚拟化
    PMU（vPMU）；软件事件、tracepoint、`cpu-clock` 仍可用，见 [KVM 与
    QEMU](0298_Linux_Virtualization_KVM.md)。

## 内核里的采样中断路径

``` text
PMU 计数器溢出 → NMI（不可屏蔽中断，保证即使关中断也能采样）
  → perf_event_nmi_handler → x86_pmu_handle_irq
    → 逐个检查溢出的事件 → perf_event_overflow → perf_output_sample（写 ring buffer）
      → 若 wakeup_events 到达，通过 irq_work 唤醒读取者
```

因为采样在 **NMI 上下文**中进行，处理程序必须极简、不能持锁睡眠；这也是为什么"采样太频繁"会拖慢系统，并被
`perf_cpu_time_max_percent` 限制。

## 与其他机制的关系

| 机制                                                                                              | 关系                                                                                     |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [ftrace](0419_Linux_Kernel_Trace_ftrace.md)/[tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) | perf 可订阅 tracepoint；二者数据路径不同（ftrace ring buffer vs perf ring buffer）                   |
| [eBPF](0421_Linux_Kernel_Trace_eBPF.md)                                                         | 可附加到 perf 事件（采样中断时运行 BPF 程序，如 `profile` 工具）；BPF 也可读取计数器（`bpf_perf_event_read`）         |
| kprobe/uprobe                                                                                   | 通过动态 PMU（`kprobe`/`uprobe`）作为 perf 事件使用，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md) |
| Intel PT / ARM CoreSight                                                                        | **指令级全量跟踪**（AUX 缓冲区），`perf record -e intel_pt//`                                       |
| `perf_event` 与 cgroup、`sched`                                                                   | 在上下文切换路径上启用/禁用，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)                             |

## 调试与观察

``` bash
perf list | head -40                                     # 事件列表，见 perf stat
perf stat -e cycles,instructions -a -- sleep 1
sudo cat /proc/<pid>/fdinfo/<perf_fd>                    # 某进程持有的 perf 事件
sudo bpftool perf list 2>/dev/null                       # BPF 与 perf 事件关联
dmesg -T | grep -i perf                                  # 采样限频、PMU 初始化信息，见 dmesg 文章
ls /sys/kernel/debug/tracing/events/ 2>/dev/null
```

## 常见问题

1.  **`perf_event_open: Permission denied`**：`perf_event_paranoid` 太严或缺
    `CAP_PERFMON`；容器需额外授权。
2.  **`<not supported>`**：虚拟机无 PMU、CPU 不支持该事件、内核未启用对应 PMU 驱动。
3.  **`<not counted>`**：事件数超过硬件计数器且被复用，该事件本次没有被调度到。
4.  **采样数据"lost chunks"**：缓冲区小或频率过高，`-m` 增大、降低 `-F`。
5.  **同一函数样本占比和 `top` 不一致**：采样是统计量，跨度、频率、skid 影响；以趋势为准。
6.  **想在自己的程序里用 perf\_events**：直接系统调用较繁琐，可用 `libperf`、`perf_event_open`
    包装库，或测量单段代码用 `rdpmc`（需 `/sys/devices/cpu/rdpmc`）。

## 相关文章

  - [perf stat](0337_Tools_Perf_perfstat.md)
  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [ftrace 原理](0419_Linux_Kernel_Trace_ftrace.md)
  - [eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)
