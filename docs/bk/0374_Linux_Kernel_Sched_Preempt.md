-----

| Title     | Linux Kernel Sched Preempt                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:14:45Z`                               |
| Updated @ | `2026-11-30T02:14:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/374) |

-----

# 抢占模型

**抢占（preemption）**指内核在一个任务还没有主动让出 CPU
时，**强行把它换下**，让更高优先级或更该运行的任务先跑。用户态代码总是可以被抢占（时钟中断、唤醒更高优先级任务）；但任务**在内核态执行**时能否被抢占，取决于**内核的抢占模型**。这直接决定**吞吐量与响应延迟的取舍**。调度器本身见
[CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)、[实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 为什么内核态要特别考虑

内核态代码在操作共享数据结构时，可能持有锁或处于不能被打断的临界区。如果这时随意换出，可能造成数据破坏或死锁。传统内核**非抢占**：进入内核后一直运行到系统调用结束或主动让出；这样简单、吞吐高，但**响应延迟**取决于最长的内核路径——若某个内核路径运行
50 ms，期间高优先级任务就得等 50 ms。

``` mermaid
flowchart TD
    A["任务在内核态执行"] --> B{"此刻是否允许抢占"}
    B -->|"持有自旋锁 关抢占区 中断上下文"| C["不允许：必须等待离开这些区域"]
    B -->|"可抢占点"| D["need_resched 被置位则切换到更高优先级任务"]
    E["高优先级任务被唤醒 或 时间片耗尽"] --> F["设置 TIF_NEED_RESCHED 标志 请求重新调度"]
    F --> B
```

图中：

  - 唤醒高优先级任务或时间片用尽时，内核只是**设置 `TIF_NEED_RESCHED`
    标志**，请求重新调度；真正的切换发生在**下一个允许抢占的时刻**（返回用户态时、或内核中的抢占点）。
  - 内核用 `preempt_count`（每任务计数）记录当前是否禁止抢占：持有自旋锁、`preempt_disable()`
    区间、软/硬中断上下文都会使计数非零。
  - 抢占模型的差异，就是**内核态有多少代码路径允许被抢占**。

## 四种抢占模型

内核配置（见 [内核配置 menuconfig](0354_Linux_Kernel_Config.md)）中 `Preemption
Model`：

| 模型                                           | 配置                  | 内核态抢占                                               | 特点                      | 适用            |
| -------------------------------------------- | ------------------- | --------------------------------------------------- | ----------------------- | ------------- |
| **No Forced Preemption**                     | `PREEMPT_NONE`      | 仅在显式让出点（`cond_resched()`）、返回用户态时                    | **吞吐量最高**，延迟最大（可能几十 ms） | 服务器、批处理、HPC   |
| **Voluntary Kernel Preemption**              | `PREEMPT_VOLUNTARY` | 增加更多显式抢占点（`might_sleep()` 处）                        | 吞吐略低，延迟较低               | 传统桌面默认        |
| **Preemptible Kernel (Low-Latency Desktop)** | `PREEMPT`           | **几乎任何内核代码**都可被抢占，除非在禁抢占区（自旋锁、`preempt_disable`、中断） | 延迟低（毫秒以内），吞吐略低          | 桌面、多媒体、低延迟服务  |
| **Fully Preemptible Kernel (Real-Time)**     | `PREEMPT_RT`        | **基本全部**可抢占：自旋锁变睡眠锁（rt\_mutex）、中断线程化、软中断线程化         | **最坏延迟可预测（几十微秒）**，吞吐有损失 | 硬/软实时、工业控制、音频 |

要点：

  - 自 **Linux 5.12** 起支持**动态抢占**（`PREEMPT_DYNAMIC`）：编译时包含多种模型，**启动时用
    `preempt=` 参数选择** `none`/`voluntary`/`full`，不必重编内核；Ubuntu 等发行版采用。
  - **PREEMPT\_RT 在 6.12 合入主线**（此前是独立补丁集），之后可选 `PREEMPT_RT` 配置得到完整实时抢占。
  - Ubuntu 桌面内核默认 `PREEMPT_DYNAMIC`（默认 voluntary），low-latency 内核默认
    full；服务器版默认 voluntary 或 none，以吞吐为主。

<!-- end list -->

``` bash
uname -v                                       # 内核版本字符串中含 PREEMPT / PREEMPT_DYNAMIC / PREEMPT_RT
grep -E 'CONFIG_PREEMPT' /boot/config-$(uname -r)
# CONFIG_PREEMPT_DYNAMIC=y ; CONFIG_PREEMPT_VOLUNTARY=y ...
cat /sys/kernel/debug/sched/preempt            # 动态抢占当前模式（需 root，debugfs），如 (none) voluntary full
cat /proc/cmdline | grep -o 'preempt=[a-z]*'   # 启动参数指定的模式
```

修改动态抢占：启动参数 `preempt=full`（见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)），或运行期
`echo full | sudo tee /sys/kernel/debug/sched/preempt`。

## 内核里的抢占控制接口

驱动与内核代码中使用：

``` c
preempt_disable();                 // 禁止当前 CPU 抢占（preempt_count++）
/* 临界区：访问 per-CPU 数据等，不能睡眠 */
preempt_enable();                  // 恢复（若 need_resched 则立即调度）

cond_resched();                    // 显式抢占点：如有更该运行的任务就让出（长循环中使用）
might_sleep();                     // 声明此处可能睡眠（调试检查：在原子上下文使用会告警）
```

| 场景                   | 抢占状态                               | 说明                                                   |
| -------------------- | ---------------------------------- | ---------------------------------------------------- |
| 持有自旋锁 `spin_lock()`  | **禁止**（非 RT 内核）                    | 自旋锁内不能睡眠，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md) |
| 持有互斥锁 `mutex_lock()` | **允许**（可被抢占，可睡眠）                   |                                                      |
| 硬中断/软中断处理            | 禁止（中断上下文）                          | 见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)                |
| 访问 per-CPU 变量        | 需要 `get_cpu()`/`preempt_disable()` | 防止切换到别的 CPU                                          |
| RCU 读侧（经典）           | 非抢占内核里等价于禁抢占；可抢占 RCU 允许            | 见 [RCU](0408_Linux_Kernel_Sync_RCU.md)               |

**PREEMPT\_RT** 的关键改动：`spinlock_t` 变成可睡眠、支持优先级继承的
`rt_mutex`（因此临界区可被抢占）；中断处理函数变成**内核线程**（可调度、可设置优先级）；真正不可抢占的
`raw_spinlock_t` 只保留极少数。这样最坏延迟取决于很少的不可抢占区间，见 [实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 吞吐量与延迟的权衡

``` mermaid
flowchart LR
    A["PREEMPT_NONE"] -->|"更低延迟 更多切换开销"| B["VOLUNTARY"]
    B --> C["PREEMPT 全抢占"]
    C --> D["PREEMPT_RT"]
    A -.->|"吞吐最高 延迟最大"| A
    D -.->|"延迟最小且有界 吞吐最低"| D
```

图中：

  - 从左到右，抢占点越来越多：**响应延迟越来越低**，但抢占带来额外的上下文切换、锁保护开销，**吞吐量略有下降**（一般几个百分点以内，PREEMPT\_RT
    在某些负载更明显）。
  - 选择原则：**吞吐优先**（数据库批处理、计算集群）→ NONE/VOLUNTARY；**交互与低延迟**（桌面、音视频、游戏）→
    PREEMPT；**确定性延迟**（工控、软 PLC、音频）→ PREEMPT\_RT。

延迟的度量与定位：

``` bash
sudo cyclictest -p 80 -t -n -i 200 -D 60              # 唤醒延迟，见 实时调度 文章
sudo trace-cmd record -p preemptoff -p irqsoff ...     # 哪段代码关抢占/关中断最久，见 ftrace 与 trace-cmd
sudo perf sched record -- sleep 10 && sudo perf sched latency      # 调度延迟，见 运行队列与调度延迟
# ftrace tracer：irqsoff、preemptoff、preemptirqsoff、wakeup、wakeup_rt
```

`preemptoff`/`irqsoff` tracer
会记录**禁用抢占/中断的最长时间**及其调用栈，是找"哪个内核路径造成延迟"的标准做法，见
[ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)。

## 用户态抢占（所有模型都有）

不论内核抢占模型如何，**用户态**代码总是可抢占的：

  - 时钟中断到来，调度器发现当前任务用完了时间片/有更该运行的任务 → 设置 `need_resched` →
    从中断返回**用户态**时发生切换。
  - 任务被唤醒且优先级/资格更高 → 唤醒路径设置标志，返回用户态时切换。

所以普通应用感受到的"抢占"主要是用户态抢占；内核抢占模型主要影响**在内核里花较长时间的路径**（大量系统调用、驱动处理、文件系统操作、内存回收）的响应。

## 与时钟节拍（HZ）的关系

| 配置                         | 说明                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| `CONFIG_HZ`                | 时钟中断频率：100、250（常见）、300、1000；越高，调度粒度越细、抢占更及时，但中断开销更高，见 [时钟与定时器](0379_Linux_Kernel_Clock.md) |
| `NO_HZ_IDLE`（默认）           | 空闲时停止周期时钟（tickless），省电                                                                     |
| `NO_HZ_FULL`（`nohz_full=`） | 只有一个可运行任务的 CPU 也停止时钟节拍，减少干扰（实时/HPC）                                                        |

## 常见问题

1.  **服务器该选哪种**：默认（voluntary/none）通常最佳；除非有低延迟需求才选 full 或 RT。
2.  **`dmesg` 里 `BUG: scheduling while
    atomic`**：在原子上下文（持自旋锁/关抢占/中断）里调用了可能睡眠的函数，驱动
    bug，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[oops 与 panic
    分析](0462_Driver_Debug_Oops.md)。
3.  **`BUG: sleeping function called from invalid
    context`**：同上，`might_sleep()` 检测到。
4.  **长时间内核循环让系统卡顿**：缺少
    `cond_resched()`；新内核（动态抢占/`PREEMPT_LAZY`）趋向于减少显式让出点的需求。
5.  **改成 PREEMPT 后性能下降**：预期内的小幅吞吐损失；对比测试决定，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。
6.  **想不重启切换**：仅 `PREEMPT_DYNAMIC` 内核支持运行期切换。

## 相关文章

  - [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)
  - [实时调度 FIFO RR DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)
  - [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)
  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
