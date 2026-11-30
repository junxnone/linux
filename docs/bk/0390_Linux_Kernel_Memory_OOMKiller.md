-----

| Title     | Linux Kernel Memory OOMKiller                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:22:12Z`                               |
| Updated @ | `2026-11-30T02:22:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/390) |

-----

# OOM killer

当内存分配无法满足、回收也无济于事时，内核的**最后手段**是 **OOM
killer**：选择一个进程杀掉，释放它的内存让系统继续运行。运维视角的日志解读与排查见
[OOM 分析](0320_Linux_Perf_OOM.md)，本文介绍**内核内部如何触发、如何选择受害者、如何回收**。

## 触发路径

``` mermaid
flowchart TD
    A["分配页失败：__alloc_pages_slowpath"] --> B["唤醒 kswapd 同步直接回收 规整 多次重试"]
    B --> C{"仍失败 且 允许 OOM（非 NOWARN 等 GFP 约束）"}
    C -->|"是"| D["out_of_memory：检查是否有进程已在退出 或 是否 panic_on_oom"]
    D --> E["select_bad_process：遍历候选进程 计算 oom_badness 得分"]
    E --> F["oom_kill_process：向受害者及其线程组发 SIGKILL 并记录日志"]
    F --> G["oom_reaper 内核线程：异步回收受害者匿名内存 避免被其阻塞的退出路径卡住"]
```

图中：

  - OOM 不是在"内存用满"时立即发生，而是**所有回收手段（kswapd、直接回收、规整、换页）都失败**后才触发，见 [内存回收与
    kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。
  - 内核先看是否**已有进程正在退出**（它们释放内存即可，不必再杀）；然后给候选进程打分选最高者；杀进程使用
    `SIGKILL`（不可捕获，无法做清理）。
  - 受害者可能卡在**不可中断睡眠**里无法立即退出，于是 **`oom_reaper`**
    内核线程直接回收其匿名页/私有映射，让系统先喘口气。

## 全局 OOM 与 cgroup OOM

| 类型            | 触发                                   | 候选范围                                                                      |
| ------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| 全局 OOM        | 整机（或 NUMA 节点/cpuset 约束下）物理内存+swap 耗尽 | 所有进程（受 cpuset/mempolicy 约束时仅限相关进程）                                        |
| **memcg OOM** | 某 cgroup 达到 `memory.max` 且回收失败       | **该 cgroup 内**的进程，不影响其他组，见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md) |

约束类型（`constraint`）在日志里体现为
`CONSTRAINT_NONE`（无约束）、`CONSTRAINT_MEMCG`、`CONSTRAINT_CPUSET`、`CONSTRAINT_MEMORY_POLICY`。

## 如何给进程打分

`oom_badness()` 的思路：**占用内存越多，得分越高**；再用 `oom_score_adj` 修正。

$$ \\text{points} = \\frac{\\text{rss} + \\text{swap\_entries} +
\\text{pagetable\_pages}}{\\text{totalpages}} \\times 1000 +
\\text{oom\_score\_adj} $$

其中：

  - $\\text{rss}$：进程常驻物理内存页数（匿名页+文件映射页+共享内存页）。
  - $\\text{swap\_entries}$：该进程已换出到 swap 的页数。
  - $\\text{pagetable\_pages}$：进程页表占用的页数，见
    [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)。
  - $\\text{totalpages}$：参与比较的总页数（全局为物理内存+swap，memcg 为该 cgroup 限额）。
  - $\\text{oom\_score\_adj}$：用户可调的修正值，范围 -1000 到 1000；**-1000
    表示免疫（永不被选）**，正值更易被杀。
  - 得分归一化到 0–1000，**占内存比例最大的进程得分最高**。

排除规则：内核线程、PID 1（init）、`oom_score_adj = -1000`
的进程、已经在退出的进程不会被选中。如果一个进程占用大量内存，它的**子进程**的内存也会计入（`oom_kill_process`
会先偏向杀掉占内存多的子进程）。

``` bash
cat /proc/<pid>/oom_score          # 当前得分（越高越先被杀）
cat /proc/<pid>/oom_score_adj      # 调节值
echo -500 | sudo tee /proc/<pid>/oom_score_adj     # 降低被杀概率
echo -1000 | sudo tee /proc/<pid>/oom_score_adj    # 免疫（慎用）
# systemd：OOMScoreAdjust=-500，见 unit 文件编写
for p in /proc/[0-9]*; do printf "%s %s %s\n" "$(cat $p/oom_score 2>/dev/null)" "${p#/proc/}" "$(cat $p/comm 2>/dev/null)"; done | sort -rn | head      # 谁最危险，见 排序 文章
```

## 相关参数（`/proc/sys/vm/`）

| 参数                                       | 含义                                                                                           |
| ---------------------------------------- | -------------------------------------------------------------------------------------------- |
| `oom_kill_allocating_task`               | 1：直接杀**触发 OOM 的那个分配者**，不遍历扫描（快，但可能不公平）；默认 0                                                  |
| `panic_on_oom`                           | 0 不 panic；1 无约束时 panic；2 总是 panic（配合 kdump 取现场，见 [kdump 与 crash](0351_Linux_Debug_kdump.md)） |
| `oom_dump_tasks`                         | 1（默认）：OOM 日志中输出所有进程的内存表，便于分析                                                                 |
| `overcommit_memory` / `overcommit_ratio` | 影响**能否分配成功**：0 启发式，1 总是允许，2 严格按比例，**策略 2 下分配直接失败而不是触发 OOM**                                  |
| `min_free_kbytes`                        | 水位线，影响回收启动时机                                                                                 |
| `memory.oom.group`（cgroup）               | 设为 1 时 OOM 杀**整个 cgroup 的全部进程**（避免只杀一个造成不一致）                                                 |
| `memory.events` 的 `oom`/`oom_kill`       | 统计该 cgroup 发生的 OOM 次数                                                                        |

## 内核日志里的信息

内核按固定格式输出（`dump_header`）：

1.  `xxx invoked oom-killer: gfp_mask=…, order=…, oom_score_adj=…` —
    谁触发的。
2.  调用栈 — 触发路径（页缓存分配、缺页、`kmalloc`…）。
3.  `Mem-Info:` — 各类页数量（active\_anon、file、free 等）。
4.  各 zone 的水位与空闲情况。
5.  `Tasks state (memory values in pages)` — 所有进程的
    `rss`、`pgtables_bytes`、`swapents`、`oom_score_adj`。
6.  `Out of memory: Killed process <pid> (<name>) total-vm:…,
    anon-rss:…, file-rss:…, shmem-rss:…` — 受害者。
7.  `oom_reaper: reaped process …` — 回收结果。

逐字段的解读见 [OOM 分析](0320_Linux_Perf_OOM.md)。

## 与其他机制

| 机制                                                         | 关系                                                                                 |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **用户态 OOM 守护进程**（`systemd-oomd`、`earlyoom`、Android `lmkd`） | 基于 **PSI**（压力）和可用内存**提前**、更精细地杀进程，避免系统进入严重抖动才触发内核 OOM（内核 OOM 往往发生得太晚，此前系统可能已卡死数分钟） |
| **PSI**（`/proc/pressure/memory`）                           | 衡量因内存不足造成的停顿，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)                 |
| **cgroup 限额**                                              | 把 OOM 限制在组内，保护整机                                                                   |
| **`MAP_NORESERVE`、`overcommit`**                           | 影响"分配成功但访问时才 OOM"，见 [mmap 与 brk](0389_Linux_Kernel_Memory_mmap.md)                 |
| **内核内部的 `GFP_NOFAIL`/`__GFP_NORETRY`**                     | 控制特定分配是否会触发 OOM                                                                    |

## 调试与实验

``` bash
# 在容器/cgroup 里做可控实验，避免影响整机，见 cgroup 内存限制 与 stress-ng
sudo systemd-run --scope -p MemoryMax=200M stress-ng --vm 1 --vm-bytes 400M --timeout 20s
journalctl -k -g 'oom' --no-pager | tail
sudo bpftrace -e 'kprobe:oom_kill_process { printf("OOM kill by %s\n", comm); }'        # 见 eBPF 与 bpftrace
sudo oomkill-bpfcc                                                                       # 见 BCC 工具集
```

## 常见问题

1.  **为什么杀的是我的主服务而不是泄漏的小进程**：评分以**内存占用大小**为主，主服务通常占用最大；用 `oom_score_adj`
    调整并找泄漏源，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。
2.  **OOM 发生前系统已经卡很久**：内核 OOM 触发太晚（长时间抖动），使用 `systemd-oomd`/`earlyoom`。
3.  **`overcommit_memory=2` 下不再 OOM 但 `malloc` 失败**：严格模式把问题变成分配失败，应用需处理
    `ENOMEM`。
4.  **容器被 OOM 杀但宿主机内存充裕**：memcg OOM，限额过小。
5.  **`oom_score_adj=-1000` 的进程也占满了内存**：内核会杀别的进程，整机仍可能不稳；同时限制其
    `MemoryMax`。
6.  **想在 OOM 时保留现场**：`panic_on_oom=1` + kdump，或 `oom_dump_tasks`、告警脚本，见
    [kdump 与 crash](0351_Linux_Debug_kdump.md)。

## 相关文章

  - [OOM 分析](0320_Linux_Perf_OOM.md)
  - [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)
  - [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)
  - [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)
