-----

| Title     | Linux Kernel PerCPU                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:47Z`                               |
| Updated @ | `2026-12-06T03:55:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/763) |

-----

# per-CPU 变量

**per-CPU 变量**为**每个 CPU 保留一份独立副本**，各 CPU
访问自己的副本，**无需加锁**，也避免**缓存行在核间弹跳**。统计计数、调度队列、内存分配器缓存、网络统计等热点路径都大量使用。用户态类似概念见
[线程本地存储 TLS](0716_Linux_Kernel_TLS.md)。

## 基本用法

``` c
#include <linux/percpu.h>
// 静态定义
DEFINE_PER_CPU(unsigned long, my_counter);
// 访问当前 CPU 的副本（需禁止抢占，否则任务可能迁到别的 CPU）
get_cpu_var(my_counter)++;     // 内部 preempt_disable
put_cpu_var(my_counter);
// 或
this_cpu_inc(my_counter);      // 单条指令，抢占与中断安全（x86 用 gs 前缀）
this_cpu_add(my_counter, 5);
// 访问指定 CPU 的副本（需要同步）
per_cpu(my_counter, cpu) = 0;
// 汇总
unsigned long sum = 0; int cpu;
for_each_possible_cpu(cpu) sum += per_cpu(my_counter, cpu);

// 动态分配
unsigned long __percpu *p = alloc_percpu(unsigned long);
*per_cpu_ptr(p, cpu) = 0;
this_cpu_inc(*p);
free_percpu(p);
```

## 实现

``` mermaid
flowchart LR
    A["内核启动 为每个 CPU 复制一份 .data..percpu 段"] --> B["每 CPU 的 gs 基址 指向 自己的 per-CPU 区"]
    B --> C["访问 my_counter 编译为 gs 前缀 偏移寻址 mov %gs:offset"]
    C --> D["单条指令 无锁 无原子 总线操作"]
```

图中：x86-64 内核用 **`GS` 段基址**指向当前 CPU 的 per-CPU 区；变量访问只是 `%gs:偏移`，**不需要先查当前
CPU 号**，且 `this_cpu_*` 操作是**单条指令**，对本 CPU 的中断/抢占天然原子。

## 并发规则

| 情形                | 是否安全                                                      |
| ----------------- | --------------------------------------------------------- |
| 在抢占已禁止的上下文读写自己的副本 | 安全                                                        |
| `this_cpu_*` 单次操作 | 对**抢占/中断**安全                                              |
| 多条语句（读-改-写）、不禁抢占  | **不安全**：任务可能迁移 CPU（用 `preempt_disable()` 或 `get_cpu_var`） |
| 中断/软中断也修改同一变量     | 需 `local_irq_save` 或使用 `local_t`/`this_cpu_*`             |
| 其他 CPU 读取你的副本     | **需要同步**（可能读到旧/撕裂值）；统计类容忍近似即可，精确需要 `percpu_counter`       |

## 相关工具

| 机制                                                 | 用途                                                                                                          |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `percpu_counter`                                   | **近似计数器**：每 CPU 累加，达阈值再合并到全局；`percpu_counter_sum` 精确求和（慢）。用于 ext4 空闲块、`vm_committed_as`、`sockets_allocated` |
| `percpu_ref`                                       | per-CPU 引用计数：快速路径无原子操作，**关闭时才切换到原子**（cgroup、block 请求队列、`kobject` 生命周期）                                      |
| `percpu_rw_semaphore`                              | 读侧 per-CPU 极快、写侧很慢（`mmap_lock` 类场景）                                                                         |
| `local_t`                                          | 本 CPU 原子（中断安全）                                                                                              |
| `DEFINE_PER_CPU_ALIGNED` / `____cacheline_aligned` | 避免与相邻变量**伪共享**，见 [perf c2c 伪共享](0676_Linux_Perf_perfc2c.md)                                                 |

## 为什么快

  - **无共享**：不同 CPU 写不同缓存行，没有一致性协议开销（MESI 弹跳）。
  - **无锁/无原子**：省去 `lock` 前缀指令（约 20+ 周期）。
  - **代价**：内存占用 × CPU 数；读全局值要遍历所有 CPU；热插拔 CPU 时要处理。

## 观察

``` bash
sudo cat /proc/vmstat | head                 # 部分统计由 per-CPU 汇总
sudo cat /proc/interrupts                     # per-CPU 中断计数
grep -E 'percpu|PerCPU' /proc/meminfo         # Percpu: 内核 per-CPU 内存占用
sudo cat /sys/kernel/debug/percpu/* 2>/dev/null
nm -n vmlinux | grep '__per_cpu'              # per-CPU 符号段
perf stat -e cache-misses ...                 # 评估前后差异
```

`Percpu:` 在 `/proc/meminfo` 中可观察，核数很多时占用显著（每核数百 KB–数 MB）。

## 使用示例（统计）

``` c
struct pcpu_stats { u64 packets, bytes; struct u64_stats_sync sync; };   // 64 位计数在 32 位机需 u64_stats_sync
DEFINE_PER_CPU(struct pcpu_stats, stats);
void rx(unsigned len) {
    struct pcpu_stats *s = this_cpu_ptr(&stats);
    u64_stats_update_begin(&s->sync); s->packets++; s->bytes += len; u64_stats_update_end(&s->sync);
}
```

网络设备统计、`/proc/stat` 等都是这种模式，汇总见 [CPU 使用率分解 us sy
wa](0311_Linux_Perf_CPUUsage.md)。

## Reference

  - [内核文档
    this\_cpu\_ops](https://docs.kernel.org/core-api/this_cpu_ops.html)
  - [per-CPU 变量 (LWN)](https://lwn.net/Articles/258238/)
