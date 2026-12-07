-----

| Title     | Linux Kernel Memcg                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:24Z`                               |
| Updated @ | `2026-12-07T03:52:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/740) |

-----

# memcg 实现

**memcg（Memory Controller）** 是 cgroup
的内存控制器：给一组进程设置**内存使用上限**，统计并回收其内存，限额超出触发
**cgroup OOM**。用户视角见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)、[内存
cgroup 限流排查](0654_Linux_Perf_MemcgThrottle.md)，本文看内核实现。

## 核心结构

``` mermaid
flowchart TD
    A["cgroup 层级 每个 cgroup 一个 struct mem_cgroup"] --> B["page_counter 层级计数 usage limit high max"]
    A --> C["每节点 每 memcg 的 LRU lruvec"]
    A --> D["stat 统计 anon file slab 等 per-cpu"]
    E["页分配 charge"] --> B
    F["页释放 uncharge"] --> B
    B -->|超 high| G["限流 同步回收 reclaim_high"]
    B -->|超 max| H["直接回收 失败则 memcg OOM"]
```

图中：每个 cgroup 有一个 `mem_cgroup` 与层级式 `page_counter`；每次页分配要
**charge**（记账）到所属 memcg，释放时 **uncharge**；超限触发回收或 OOM。

| 结构/概念                         | 说明                                                                 |
| ----------------------------- | ------------------------------------------------------------------ |
| `struct mem_cgroup`           | 一个内存 cgroup                                                        |
| `page_counter`                | 带层级父指针的计数器，charge 沿父链向上，**任何祖先超限都会失败**                             |
| `lruvec`                      | 每个（memcg, NUMA 节点）一套 LRU 链表（含 [MGLRU](0732_Linux_Kernel_MGLRU.md)） |
| `memcg_data`（`struct folio`）  | 页属于哪个 memcg                                                        |
| per-cpu stock                 | 每 CPU 预取一批额度，减少原子操作的竞争（`memcg_stock_pcp`）                          |
| `memory.events`、`memory.stat` | 事件与统计（`memcg_vm_event_item`）                                       |

## charge 路径

``` c
// 简化
int try_charge(struct mem_cgroup *memcg, gfp_t gfp, unsigned int nr_pages)
{
    if (consume_stock(memcg, nr_pages))        // 先用 per-cpu 预取额度（快路径）
        return 0;
    if (page_counter_try_charge(&memcg->memory, nr_pages, &fail)) // 沿层级加
        goto done;
    // 超出 max：直接回收
    nr_reclaimed = try_to_free_mem_cgroup_pages(mem_over_limit, nr_pages, gfp, ...);
    if (!nr_reclaimed && !should_retry) mem_cgroup_oom(...);   // 回收无果：memcg OOM
done:
    if (page_counter_read(&memcg->memory) > READ_ONCE(memcg->high))
        schedule_work(&memcg->high_work);       // 或 current->memcg_nr_pages_over_high 返回用户态前限流
    return 0;
}
```

## 记账范围

| 类型                         | 是否计入                                      |
| -------------------------- | ----------------------------------------- |
| 匿名页（堆、栈、mmap 匿名）           | 是                                         |
| 页缓存（file）                  | 是（首次访问的 cgroup 被 charge）                  |
| tmpfs/shmem                | 是                                         |
| 内核内存：slab、内核栈、socket 缓冲、页表 | 是（`kmem` 统一并入 `memory`，需 `__GFP_ACCOUNT`） |
| huge pages                 | 是                                         |
| swap                       | 单独 `memory.swap.*`                        |
| 其他 cgroup 已缓存的页            | 不重复计，第一个使用者承担，**可能被"借"**                  |

## 回收与 OOM

  - 超过 `memory.high`：在**分配方返回用户态前**被限流并同步回收（见 [内存 cgroup
    限流排查](0654_Linux_Perf_MemcgThrottle.md)）。
  - 超过 `memory.max`：直接回收；仍失败 → **memcg OOM**：只在该 cgroup
    内选择受害者（`oom_score` 基于 memcg 使用量），`memory.oom.group=1`
    可整组杀死，见 [OOM killer](0390_Linux_Kernel_Memory_OOMKiller.md)。
  - `memory.low`/`memory.min`：回收时的**保护**（尽量不回收/绝不回收），沿层级计算有效保护值。
  - 节点级 `kswapd` 回收时按各 memcg 的 **超出 low 的比例**分配压力。

## 调试

``` bash
cat /sys/fs/cgroup/<g>/memory.{current,high,max,swap.current,events,stat,pressure}
sudo bpftrace -e 'kprobe:mem_cgroup_oom_synchronize { printf("memcg oom pid %d\n", pid); }'
sudo bpftrace -e 'tracepoint:vmscan:mm_vmscan_memcg_reclaim_begin { @[comm] = count(); }'
cat /proc/<PID>/cgroup ; cat /proc/<PID>/smaps_rollup
```

## 取舍

  - **成本**：每次分配 charge 的开销（per-cpu stock 缓解）、页上的 `memcg_data`、每 memcg 的
    LRU。
  - **共享页归属**：首个访问者被 charge，之后别的 cgroup 使用同一页不计费，会造成统计偏差。
  - **cgroup v1** 有独立的 kmem/tcp 限额与 `memsw`，v2 简化为统一接口，见 [cgroup v1 与 v2
    对比](0769_Linux_Kernel_CgroupV1V2.md)、[cgroup
    v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## Reference

  - [内核文档 cgroup-v2
    memory](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory)
  - [mm/memcontrol.c](https://elixir.bootlin.com/linux/latest/source/mm/memcontrol.c)
