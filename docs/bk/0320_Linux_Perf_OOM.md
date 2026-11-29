-----

| Title     | Linux Perf OOM                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:27Z`                               |
| Updated @ | `2026-11-29T17:13:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/320) |

-----

# OOM 分析

OOM（Out Of Memory）指系统**物理内存和交换空间都耗尽**时，内核为了自保，选择**杀死某个（些）进程**来释放内存，这个机制叫
**OOM Killer**。服务"莫名其妙消失"、日志里没有报错就退出，很多时候是被 OOM Killer 杀掉的。分析 OOM
要回答三个问题：**谁被杀了、为什么选它、内存到底被谁用掉了**。

## 如何确认发生了 OOM

``` bash
dmesg -T | grep -iE 'out of memory|oom-killer|killed process'
journalctl -k -g 'Out of memory' --no-pager          # 内核日志，含历史启动，见 journalctl 文章
journalctl -k -b -1 | grep -i oom                    # 上一次启动
grep -i oom /var/log/syslog /var/log/kern.log        # 文本日志，见 rsyslog 文章
systemctl status myapp                                # 看 "Result: oom-kill"（cgroup OOM）
docker inspect -f '{{.State.OOMKilled}}' web          # 容器是否被 OOM 杀，见 Docker 基础
```

被杀进程的**退出状态是 137**（128 + SIGKILL=9），见
[信号详解](0249_Tools_Process_Signal.md)。OOM Killer 发送的是
`SIGKILL`，进程**无法捕获、没有机会做清理**，所以应用日志里往往什么也没有。

## 读懂 OOM 日志

``` text
[ 1234.567890] myapp invoked oom-killer: gfp_mask=0x140cca(GFP_HIGHUSER_MOVABLE|__GFP_COMP), order=0, oom_score_adj=0
[ 1234.567920] Mem-Info:
[ 1234.567925] active_anon:3900000 inactive_anon:250000 isolated_anon:0
                active_file:500 inactive_file:300 ...
                free:12000 free_pcp:100 free_cma:0
[ 1234.568000] Tasks state (memory values in pages):
[ 1234.568010] [  pid  ]   uid  tgid total_vm      rss pgtables_bytes swapents oom_score_adj name
[ 1234.568020] [   4321]  1000  4321  4200000  3800000    31000000        0          0 java
[ 1234.568100] Out of memory: Killed process 4321 (java) total-vm:16800000kB, anon-rss:15200000kB, file-rss:0kB, shmem-rss:0kB, UID:1000
[ 1234.568200] oom_reaper: reaped process 4321 (java), now anon-rss:0kB
```

| 部分                           | 含义                                                                 |
| ---------------------------- | ------------------------------------------------------------------ |
| `myapp invoked oom-killer`   | **触发 OOM 的是谁**（申请内存失败的进程），不一定是被杀的那个                                |
| `gfp_mask` / `order`         | 申请的内存类型与阶数（order=0 表示单个页；高阶分配可能因碎片失败）                              |
| `oom_score_adj`              | 触发者的 OOM 调节值                                                       |
| `Mem-Info`                   | 当时的内存分布：匿名页（active\_anon/inactive\_anon）、文件缓存、free 等               |
| `Tasks state`                | 每个进程的 `total_vm`、`rss`（单位：页，一页通常 4 KiB）、`swapents`、`oom_score_adj` |
| `Killed process 4321 (java)` | **被杀的进程**，及其 `anon-rss`（匿名内存）、`file-rss`、`shmem-rss`               |
| `oom_reaper`                 | 内核线程异步回收被杀进程的内存                                                    |

分析要点：

  - 看 `Mem-Info`：`active_anon + inactive_anon` 巨大且 `file`
    很小，说明内存被**应用匿名内存**占满（缓存已被压缩到极致）。
  - 看 `Tasks state`：按 `rss` 找出占用最大的进程（页数 × 4 KiB），通常它就是被杀者或罪魁。
  - 若 `swapents` 与交换空间大小相关：交换也耗尽。
  - 若 `Mem-Info` 显示 `free` 很多、`order` 很高：是**碎片**导致的高阶分配失败，不是总量不足，见
    [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md)。

## OOM Killer 如何选择受害者

``` mermaid
flowchart TD
    A["内存分配失败 且 回收 换页 都无法满足"] --> B["触发 OOM Killer"]
    B --> C["为每个进程计算 oom_score"]
    C --> D["oom_score = 内存占用比例 × 1000 + oom_score_adj"]
    D --> E["选择得分最高的进程"]
    E --> F["发送 SIGKILL 并由 oom_reaper 回收"]
```

图中：

  - 内核先尝试回收页缓存、换出内存等；仍无法满足时才进入 OOM。
  - 每个进程的得分与其**占用内存的比例**成正比，再加上可调整的 `oom_score_adj`（-1000 到
    1000）。**占内存最多的进程通常得分最高**，所以常常是你的主服务被杀。
  - 关键结论：**被杀的是"最大的"，不一定是"泄漏的"**；要找到真正导致内存耗尽的原因。

<!-- end list -->

``` bash
cat /proc/<pid>/oom_score          # 当前得分（越高越容易被杀）
cat /proc/<pid>/oom_score_adj      # 调节值
echo -500 | sudo tee /proc/<pid>/oom_score_adj     # 降低被杀概率
echo -1000 | sudo tee /proc/<pid>/oom_score_adj    # 完全免疫（慎用，关键进程 如 sshd）
echo 500  | sudo tee /proc/<pid>/oom_score_adj     # 更容易被杀（让批处理任务先死）
```

systemd 中设置：`OOMScoreAdjust=-500`，见 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## 两种 OOM：全局与 cgroup

| 类型         | 触发                            | 日志特征                                                                                          |
| ---------- | ----------------------------- | --------------------------------------------------------------------------------------------- |
| 全局 OOM     | 整机物理内存+交换耗尽                   | `Out of memory: Killed process`，`Mem-Info` 显示整机状态                                             |
| cgroup OOM | 某个**容器/服务达到 `memory.max` 上限** | `Memory cgroup out of memory: Killed process`，日志里有 `memory: usage ... limit ...`，机器整体内存可能还很充足 |

容器/服务的内存限制与 OOM 行为见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)、[cgroup
v2](0412_Linux_Kernel_Container_cgroupv2.md)。**看到服务被杀但 `free`
显示机器内存充裕**，多半是 cgroup OOM（限制设置过小或应用泄漏）。

## 排查流程

``` mermaid
flowchart TD
    A[发现进程被杀或日志中有 OOM] --> B["dmesg / journalctl -k 取得 OOM 日志"]
    B --> C{"全局 OOM 还是 cgroup OOM"}
    C -->|全局| D["看 Mem-Info 与 Tasks：谁占内存 swap 是否耗尽"]
    C -->|cgroup| E["检查该 cgroup 的 memory.max 与 memory.events"]
    D --> F{"是否泄漏 持续增长"}
    E --> F
    F -->|是| G["内存泄漏排查：valgrind 堆分析"]
    F -->|否 工作集本身太大| H["增加内存 / 提高限制 / 优化内存使用 / 限制并发"]
    G --> I["修复并加监控告警"]
    H --> I
```

图中：

  - 先区分全局还是 cgroup OOM，再根据内存趋势区分**泄漏**与**容量不足**；两者的处理完全不同。
  - 泄漏：用
    [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)、[valgrind](0319_Tools_valgrind.md)
    找代码问题；容量不足：加内存、调限额或优化工作集。
  - 最后加上监控与告警，让问题在 OOM 之前就被发现，见 [基线与对比](0303_Linux_Perf_Baseline.md)。

## 事后与事前的检查

``` bash
# 事后：当时是谁占内存
journalctl -k -b -1 | sed -n '/Tasks state/,/Out of memory/p'            # 提取任务表
journalctl -k -g 'Killed process' --since '2 days ago'

# 事前/平时：内存压力与趋势
free -h; vmstat 1 5; sar -r                       # 见 free 与 vmstat 文章
cat /proc/pressure/memory                          # PSI 内存压力：some/full 的 avg10
smem -rtk | head                                   # 按 PSS 排行，见 slabtop 与 smem
cat /sys/fs/cgroup/<path>/memory.events            # oom、oom_kill 计数
```

PSI（Pressure Stall Information）的 `/proc/pressure/memory`
显示任务因内存不足而**停顿的时间比例**，是比 `free` 更早的预警指标。

## 防御与调优

| 措施                     | 说明                                                                                                        |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| 合理的交换空间                | 提供缓冲，避免瞬时峰值导致 OOM，见 [增加 Swap](0083_Ubuntu_IncreaseSwap.md)、[交换与 zswap](0386_Linux_Kernel_Memory_zswap.md) |
| 限制资源                   | 用 cgroup 给每个服务设置 `MemoryMax`，让**单个服务**失控时只杀它自己，不拖垮整机，见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)     |
| 调整 `oom_score_adj`     | 保护关键进程（sshd、数据库），牺牲可重启的批处理                                                                                |
| 用户态 OOM 守护进程           | `systemd-oomd`、`earlyoom`：在内核 OOM 前基于 PSI/可用内存提前、更温和地终止进程                                                 |
| `vm.overcommit_memory` | 控制内存超额分配策略：0 启发式（默认）、1 总是允许、2 严格限制；见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)                             |
| `vm.panic_on_oom`      | 发生 OOM 时直接 panic（集群中让节点重启并被替换，通常配合 kdump，见 [kdump 与 crash](0351_Linux_Debug_kdump.md)）                    |
| 修复泄漏、限制并发              | 根本解决                                                                                                      |

``` bash
sudo sysctl vm.overcommit_memory vm.overcommit_ratio vm.min_free_kbytes
sudo apt install earlyoom && sudo systemctl enable --now earlyoom
systemctl status systemd-oomd
```

## 常见问题

1.  **进程莫名消失无日志**：查 `dmesg`/`journalctl -k` 的 OOM 记录，退出码 137。
2.  **`free` 显示内存充足却被杀**：cgroup 限制，或高阶内存分配碎片，不是整机总量问题。
3.  **杀掉的不是泄漏的那个进程**：OOM Killer 只看占用大小，需要自己溯源。
4.  **把关键进程 `oom_score_adj` 设为 -1000
    就安全了**：它不会被杀，但内核会杀其他进程，可能导致整机不稳定；谨慎使用，同时限制其内存上限。
5.  **容器重启循环**：OOM 后被 `--restart` 重新拉起再次 OOM，增大限制或修复泄漏，见 [Docker
    基础](0295_Linux_Container_Docker.md)。
6.  **服务器没有 swap 更容易 OOM 吗**：没有缓冲，峰值时更容易直接 OOM；但 swap
    过大又会让系统极度缓慢（thrashing），需要平衡。

## 相关文章

  - [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)
  - [free 与 available](0316_Tools_OS_free.md)
  - [OOM killer](0390_Linux_Kernel_Memory_OOMKiller.md)（内核实现原理）
  - [Memory 指标](0125_Tools_OS_Memory.md)
