-----

| Title     | Linux Perf MemcgThrottle                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:25:00Z`                               |
| Updated @ | `2026-12-07T03:58:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/654) |

-----

# 内存 cgroup 限流排查

容器/服务设置了内存限制（`memory.max`、`memory.high`）后，常见问题：**进程变慢但没被 OOM kill**——这是被
**memory.high 限流（throttle）** 或在 cgroup 内持续直接回收。需要区分"限流变慢"与"OOM 杀死"。基础见
[cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)。

## cgroup v2 内存接口

| 文件                                        | 含义                                                       |
| ----------------------------------------- | -------------------------------------------------------- |
| `memory.max`                              | **硬上限**，超过触发 cgroup OOM                                  |
| `memory.high`                             | **软上限**，超过后**限流**：分配方被迫同步回收，变慢，但不 OOM                    |
| `memory.low` / `memory.min`               | 保护：尽量不回收 / 绝不回收                                          |
| `memory.current`                          | 当前使用量                                                    |
| `memory.swap.max` / `memory.swap.current` | swap 限制                                                  |
| `memory.events`                           | 事件计数：`low`、`high`、`max`、`oom`、`oom_kill`                 |
| `memory.stat`                             | 细分：`anon`、`file`、`slab`、`pgfault`、`workingset_refault_*` |
| `memory.pressure`                         | PSI，见 [PSI 压力指标](0643_Linux_Perf_PSI.md)                 |

## 排查步骤

``` bash
cg=/sys/fs/cgroup/system.slice/myapp.service        # 容器：/sys/fs/cgroup/kubepods.slice/...
cat $cg/memory.max $cg/memory.high $cg/memory.current
cat $cg/memory.events
# high 1234   ← 被 high 限流的次数
# max 56      ← 触达 max 的次数
# oom 2 ; oom_kill 2
cat $cg/memory.pressure
grep -E '^(anon|file|slab|shmem|file_mapped|workingset_refault_file|pgmajfault) ' $cg/memory.stat
systemd-cgtop -m ; systemctl status myapp | grep -i memory
journalctl -k | grep -i 'memory cgroup'             # 内核 OOM 日志：Memory cgroup out of memory
```

``` mermaid
flowchart TD
    A["应用变慢"] --> B["读 memory.events"]
    B --> C{"high 计数增长"}
    C -->|是| D["被 memory.high 限流 分配时同步回收"]
    B --> E{"max 与 oom_kill 增长"}
    E -->|是| F["触达硬上限 被 cgroup OOM 杀"]
    B --> G{"都没有 但 pgmajfault 高 workingset_refault 高"}
    G -->|是| H["工作集大于限额 file 缓存被反复回收 读盘变慢 thrashing"]
```

图中：先看 `memory.events`
判断是限流（high）、杀死（oom\_kill）还是**工作集抖动**（页缓存被挤掉后频繁重新读盘）。

## 常见情况

| 现象                             | 根因与处理                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------- |
| `high` 事件多、延迟高                 | `memory.high` 设得太低；调高，或增加内存，或使用 `memory.max` + 应用内限制                                            |
| `oom_kill` 增长                  | `memory.max` 不够；调大，或找泄漏，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)                               |
| 容器 `docker stats` 内存接近限额但无 OOM | 大部分是**可回收页缓存**（`file`），并非真正压力，看 `anon` 与 PSI                                                    |
| 读 IO 突增                        | `workingset_refault_file` 高：页缓存工作集 \> 限额，限额应覆盖热数据                                               |
| swap 抖动                        | 该 cgroup 使用 swap：`memory.swap.current`，限制或关闭 `memory.swap.max=0`                                |
| JVM 被 OOM kill                 | 堆 + 堆外 + 元空间 \> 限额；`-XX:MaxRAMPercentage` 配合，见 [容器 OOM 案例](0697_Linux_Perf_CaseContainerOOM.md) |

## 调整

``` bash
echo 2G | sudo tee $cg/memory.high
echo 3G | sudo tee $cg/memory.max
sudo systemctl set-property myapp.service MemoryHigh=2G MemoryMax=3G       # systemd，见 [systemd-run 与 scope](0561_Linux_systemd_Run.md)
docker update --memory 3g --memory-swap 3g myapp
kubectl set resources deploy myapp --limits=memory=3Gi
```

## 经验法则

  - **`memory.high` 比 `memory.max` 低 10–20%**，让限流先于 OOM 起作用，应用有机会回收。
  - 限额至少覆盖 **匿名内存 + 热文件缓存**。
  - 设置 Kubernetes `requests == limits`（Guaranteed）降低驱逐风险。
  - 观察指标：`container_memory_working_set_bytes`（用于驱逐判断），不是 `usage_bytes`。

内核实现见 [memcg 实现](0740_Linux_Kernel_Memcg.md)，OOM 细节见 [OOM
killer](0390_Linux_Kernel_Memory_OOMKiller.md)。

## Reference

  - [内核文档 cgroup v2
    memory](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory)
