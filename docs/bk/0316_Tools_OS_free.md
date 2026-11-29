-----

| Title     | Tools OS free                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:06Z`                               |
| Updated @ | `2026-11-29T17:13:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/316) |

-----

# free 与 available

`free` 显示系统内存使用情况。最常见的误解是：**"free 很小就是内存不够用了"**。其实 Linux
会把空闲内存用作**文件缓存**加速磁盘访问，这部分内存在需要时能立刻回收。判断内存是否紧张，要看
**`available`** 这一列，而不是 `free`。

## 基本用法

``` bash
free                    # 默认单位 KiB
free -h                 # 人类可读（Ki/Mi/Gi）
free -m                 # MiB
free -g                 # GiB
free -s 2               # 每 2 秒刷新
free -w                 # 把 buffers 与 cache 分开显示
free -t                 # 加一行总计（物理 + 交换）
free --si               # 使用 1000 进制（KB MB GB）
```

## 输出各列

``` text
               total        used        free      shared  buff/cache   available
Mem:            15Gi       4.2Gi       1.1Gi       320Mi       10Gi        10Gi
Swap:          2.0Gi          0B       2.0Gi
```

| 列            | 含义                                                                               |
| ------------ | -------------------------------------------------------------------------------- |
| `total`      | 物理内存总量（减去内核保留部分，比硬件标称略少）                                                         |
| `used`       | 被程序和内核**实际占用**、不能随便回收的内存（= total − free − buff/cache，新版本基于 total − available 计算） |
| `free`       | **完全没被使用**的内存                                                                    |
| `shared`     | 共享内存（tmpfs、`shm`、`/dev/shm` 等）                                                   |
| `buff/cache` | 缓冲区 + 页缓存 + 可回收的 slab，**多数可以在需要时回收**                                             |
| `available`  | **在不使用交换的情况下，可分配给新程序的内存估计值**（free + 可回收的缓存）                                      |

重点：**`available` ≈ free + 可回收部分**，是评估"还能用多少内存"的正确指标。上例中 `free` 只有 1.1
GiB，但 `available` 有 10 GiB，说明内存完全够用。

## 内存的分配去向

``` mermaid
flowchart TD
    T["物理内存 total"] --> U["used：应用匿名内存 内核数据结构 不可轻易回收"]
    T --> C["buff/cache：页缓存 文件缓存 可回收 slab"]
    T --> F["free：完全空闲"]
    C -->|"内存紧张时回收"| A["available = free + 可回收的 cache"]
    F --> A
```

图中：

  - Linux
    的策略是"**空闲内存是浪费**"：尽量把空闲内存用来缓存磁盘文件（页缓存），重复读取同一文件时直接从内存取，速度快几个数量级。
  - 缓存在内存紧张时可以被回收（丢弃或写回磁盘），不会让程序因此失败；所以 `buff/cache` 大是**好事**。
  - 关键结论：运行一段时间后 `free` 趋近 0 是正常现象；看 `available` 与交换使用情况。

### 页缓存的演示

``` bash
free -h                                   # 记录
cat /var/log/big.log > /dev/null          # 读取一个大文件
free -h                                   # buff/cache 增大，free 减小，available 基本不变
sudo sh -c 'echo 1 > /proc/sys/vm/drop_caches'   # 丢弃页缓存（仅测试，不要在生产随意执行）
free -h                                   # buff/cache 回落
```

说明见 [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)。

## 判断内存是否紧张

| 观察                            | 解读                                                                |
| ----------------------------- | ----------------------------------------------------------------- |
| `available` 充足（\> 总量的 10–20%） | 正常                                                                |
| `available` 很低且持续下降           | 内存压力，找占用者，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)               |
| Swap 使用量大且持续增长                | 在换页，`vmstat` 的 `si/so` 非 0 确认，见 [vmstat](0307_Tools_OS_vmstat.md) |
| 出现 OOM 日志                     | 已发生内存耗尽，见 [OOM 分析](0320_Linux_Perf_OOM.md)                        |
| `used` 很大但 `available` 也大     | 多半是缓存统计口径差异，仍以 `available` 为准                                     |

Swap 有少量使用**不一定有问题**（不活跃的页被换出以腾出更多缓存），**持续的换入换出**才是性能问题。交换空间管理见 [增加
Swap](0083_Ubuntu_IncreaseSwap.md)、[交换与
zswap](0386_Linux_Kernel_Memory_zswap.md)。

## /proc/meminfo：free 的数据来源

``` bash
cat /proc/meminfo | head -25
grep -E 'MemTotal|MemFree|MemAvailable|Buffers|^Cached|SwapTotal|SwapFree|Shmem|SReclaimable|Slab|AnonPages|Dirty' /proc/meminfo
```

| 字段                                      | 含义                                                                                                                       |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `MemTotal` / `MemFree` / `MemAvailable` | 总量 / 空闲 / 可用（`available` 的来源）                                                                                            |
| `Buffers`                               | 块设备缓冲                                                                                                                    |
| `Cached`                                | 页缓存（文件内容）                                                                                                                |
| `AnonPages`                             | 进程的匿名内存（堆、栈，没有文件背景），**不能直接回收**（需换出）                                                                                      |
| `Shmem`                                 | 共享内存、tmpfs                                                                                                               |
| `Slab` / `SReclaimable` / `SUnreclaim`  | 内核对象缓存 / 可回收部分 / 不可回收部分，见 [slabtop 与 smem](0317_Tools_OS_slabtop.md)、[伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md) |
| `Dirty` / `Writeback`                   | 待写回磁盘的脏页 / 正在写回                                                                                                          |
| `HugePages_*`                           | 大页，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)                                                                     |
| `SwapCached`                            | 已换入但仍保留在交换区的页                                                                                                            |

`MemAvailable` 的估算大致为：

$$ \\text{MemAvailable} \\approx \\text{MemFree} + \\text{Cached} +
\\text{SReclaimable} - \\text{保留水位} $$

其中：

  - $\\text{MemFree}$：空闲内存。
  - $\\text{Cached}$：页缓存，大部分可回收（不含正在使用的 tmpfs/shmem 部分）。
  - $\\text{SReclaimable}$：可回收的内核缓存（如目录项、inode 缓存）。
  - 保留水位：内核为了避免内存耗尽而保留的最小空闲量（`min_free_kbytes` 相关）。

更多指标含义见 [Memory 指标](0125_Tools_OS_Memory.md)。

## 常用组合

``` bash
free -h; vmstat 1 5                           # 内存 + 换页活动
ps aux --sort=-%mem | head                    # 谁占内存最多，见 ps 文章
smem -rtk | head                              # 按 PSS 统计更准确，见 slabtop 与 smem
cat /sys/fs/cgroup/memory.current             # 容器/服务的内存，见 cgroup 内存限制
watch -n 2 free -h                            # 持续观察，见 watch 文章
```

## 容器与虚拟机中的 free

  - 容器内 `free` 显示的是**宿主机**的内存（`/proc/meminfo` 未隔离，除非使用 lxcfs），不反映容器的
    cgroup 限制；应读取 cgroup 文件，见 [cgroup
    内存限制](0321_Linux_Perf_CgroupMemory.md)、[Docker
    基础](0295_Linux_Container_Docker.md)。
  - 虚拟机里的内存可能被宿主机的 balloon 驱动回收，`free` 显示的是客户机视角。

## 常见问题

1.  **`free` 只有几十 MB 是不是要加内存**：不是，看 `available`。
2.  **`available` 与 `free + buff/cache` 不同**：不是所有缓存都可回收（如正被使用的
    tmpfs/共享内存），`available` 更准确。
3.  **清缓存可以"释放内存"吗**：不要在生产环境频繁 `drop_caches`，缓存被丢弃后读取要重新访问磁盘，性能下降。
4.  **Swap 用了一点是不是有问题**：不一定，看是否有持续的 `si/so`。
5.  **`used` 的含义在不同版本不同**：老版本 `used` 含缓存，新版本 procps 不含；判断以 `available`
    为准。
6.  **某进程内存增长无上限**：疑似泄漏，用 `pidstat -r`、`smem`、`valgrind` 排查，见
    [valgrind](0319_Tools_valgrind.md)。

## 相关文章

  - [Memory 指标](0125_Tools_OS_Memory.md)
  - [vmstat](0307_Tools_OS_vmstat.md)
  - [OOM 分析](0320_Linux_Perf_OOM.md)
  - [增加 Swap](0083_Ubuntu_IncreaseSwap.md)
