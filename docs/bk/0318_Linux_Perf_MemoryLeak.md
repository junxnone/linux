-----

| Title     | Linux Perf MemoryLeak                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:16Z`                               |
| Updated @ | `2026-11-29T17:13:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/318) |

-----

# 内存泄漏排查

内存泄漏（memory leak）指程序分配了内存却**不再使用也不释放**，导致内存占用随时间不断增长，最终触发交换、变慢甚至被 OOM
杀掉。排查的关键是**先确认是否真的泄漏、再确定泄漏在哪一层、最后定位到代码**。

## 先确认：是泄漏还是正常增长

内存占用上升不一定是泄漏，可能是：

| 现象                     | 实际含义                                                 |
| ---------------------- | ---------------------------------------------------- |
| 页缓存增长                  | 文件缓存，可回收，见 [free 与 available](0316_Tools_OS_free.md) |
| 进程启动后缓慢增长然后趋于平稳        | 缓存预热、对象池、堆扩张后复用                                      |
| 内存随请求量增加，请求结束后下降       | 正常的负载相关占用                                            |
| **随时间单调增长、从不回落、与负载无关** | 疑似泄漏                                                 |
| 堆碎片导致 RSS 不降           | 释放的内存未归还 OS（分配器行为），不是严格泄漏                            |

判断方法：在稳定负载下**持续观察 RSS/PSS 趋势**。

``` bash
pidstat -r -p <pid> 60                      # 每分钟一次，看 RSS 趋势，见 pidstat 文章
while sleep 60; do echo "$(date +%T) $(awk '/VmRSS/{print $2}' /proc/<pid>/status)"; done | tee rss.log
ps -o pid,rss,vsz,cmd -p <pid>
smem -P myapp -tk                           # 用 PSS，见 slabtop 与 smem
```

可以把时间序列画成曲线，或用线性回归估计增长斜率。持续稳定上升的斜线是泄漏的典型形状。

## 泄漏在哪一层

``` mermaid
flowchart TD
    A["系统内存持续增长"] --> B{"free 与 smem：增长在哪里"}
    B -->|"某个进程的 RSS 或 PSS 增长"| C["应用泄漏：堆 匿名内存"]
    B -->|"所有进程总和不大 但 used 增长"| D["内核泄漏：slabtop 的 SUnreclaim 页表 驱动"]
    B -->|"buff/cache 或 Shmem 增长"| E["缓存 tmpfs 共享内存：/dev/shm 与 df 检查"]
    C --> F["区分：堆 mmap 文件映射 线程栈"]
    F --> G["用工具定位分配点：valgrind heaptrack bpftrace"]
```

图中：

  - 第一步是用 `smem`/`slabtop`/`free` **划分增长发生在哪一块**：进程、内核，还是缓存/共享内存。
  - 对进程泄漏，再区分是**堆**（`malloc/new`）、**匿名
    mmap**、**线程栈**还是**文件映射**，各自的定位方法不同。
  - 内核内存见 [slabtop 与 smem](0317_Tools_OS_slabtop.md)，tmpfs 占用用 `df -h
    /dev/shm /tmp`，见 [du df](0226_Tools_File_DiskUsage.md)。

## 进程内存细分

``` bash
cat /proc/<pid>/status | grep -E 'VmRSS|RssAnon|RssFile|RssShmem|VmSwap|Threads'
pmap -x <pid> | sort -k3 -n | tail -20      # 各映射的 RSS，按大小排序
pmap -X <pid> | head
cat /proc/<pid>/smaps | awk '/^[0-9a-f]+-/ {name=$6} /^Rss:/ {rss[name]+=$2} END {for (n in rss) print rss[n], n}' | sort -nr | head
ls /proc/<pid>/fd | wc -l                   # 文件描述符是否也在增长（资源泄漏）
```

| 增长在哪             | 含义                                        |
| ---------------- | ----------------------------------------- |
| `[heap]` 或大量匿名映射 | 堆泄漏（`malloc`/`new` 没释放）                   |
| 很多 `[stack:TID]` | 线程数增长（线程泄漏）                               |
| 大文件映射            | 内存映射文件，可能是缓存，也可能是不释放                      |
| `RssShmem`       | 共享内存/tmpfs                                |
| 文件描述符数增长         | 句柄泄漏，见 [lsof](0252_Tools_Process_lsof.md) |

## 用 valgrind 定位（C/C++）

适合在测试环境对**短时间可复现**的场景使用，会使程序慢 10–50 倍：

``` bash
gcc -g -O0 app.c -o app                                    # 带调试信息，见 gcc 文章
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./app
```

输出中的泄漏分类：

| 类别                | 含义                                |
| ----------------- | --------------------------------- |
| `definitely lost` | **确定泄漏**：没有任何指针指向该内存，必须修复         |
| `indirectly lost` | 因其他丢失块而丢失（如链表节点）                  |
| `possibly lost`   | 可能泄漏（存在指向内部的指针），需要判断              |
| `still reachable` | 程序退出时仍有指针指向，未释放；通常是全局/静态数据，不一定是问题 |

报告附带分配时的**调用栈**，直接指向 `malloc` 的位置。详见 [valgrind](0319_Tools_valgrind.md)。

## 其他工具

| 工具                                | 说明                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| AddressSanitizer / LeakSanitizer  | `gcc -fsanitize=address -g`，开销小（约 2 倍），退出时报告泄漏，可用于 CI                                                                                |
| `heaptrack`                       | 记录所有分配并提供 GUI/文本分析，找出分配最多/泄漏最多的调用栈                                                                                                   |
| `jemalloc`/`tcmalloc` 的 profiling | 在线堆剖析，适合长期运行的服务                                                                                                                      |
| `bpftrace` / BCC `memleak`        | **无需重启、无需重编译**地跟踪运行中进程的 `malloc/free`，列出未释放的调用栈，见 [BCC 工具集](0348_Tools_Trace_BCC.md)、[eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md) |
| `gdb` + `gcore`                   | 抓取运行中进程快照，事后分析，见 [gdb](0243_Tools_gdb.md)                                                                                            |
| 语言运行时工具                           | Java：`jmap`、`jcmd GC.heap_dump`、MAT；Go：`pprof` heap；Python：`tracemalloc`、`objgraph`；Node：`--inspect` heap snapshot                   |

运行中进程的在线定位示例：

``` bash
sudo memleak-bpfcc -p <pid> --top 10 30        # 每 30 秒输出未释放最多的分配调用栈
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc /pid==<pid>/ { @bytes[ustack] = sum(arg0); }'
```

## 常见的泄漏模式

| 模式        | 例子                                                                                                    |
| --------- | ----------------------------------------------------------------------------------------------------- |
| 忘记释放      | `malloc` 后遇到错误分支直接 `return`；`new` 没有对应 `delete`                                                       |
| 容器只增不减    | 缓存/Map 没有淘汰策略，key 不断增加                                                                                |
| 引用环       | 垃圾回收/引用计数语言中循环引用                                                                                      |
| 回调/监听器未注销 | 对象被事件系统一直引用                                                                                           |
| 线程/连接泄漏   | 每个请求创建线程或连接但不回收                                                                                       |
| 文件描述符泄漏   | `open` 后未 `close`，常伴随内存增长                                                                             |
| 第三方库      | 库本身的泄漏，需要升级或规避                                                                                        |
| 内核/驱动     | `kmalloc` 后未 `kfree`，见 [OOM 分析](0320_Linux_Perf_OOM.md)、[KASAN 与 lockdep](0465_Driver_Debug_KASAN.md) |

## 临时缓解

在找到根因之前，可以用以下手段控制影响（**治标不治本**）：

``` bash
# systemd 服务：内存限制 + 自动重启
# [Service]
# MemoryMax=2G
# Restart=on-failure
sudo systemctl edit myapp                      # 见 unit 文件编写 文章
# 定期重启（滚动），作为临时措施
```

内存上限见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)，被杀后的现象见 [OOM
分析](0320_Linux_Perf_OOM.md)。同时务必**保留现场**（核心转储、堆转储、`/proc/<pid>/smaps`）再重启，见
[排错流程](0302_Linux_Perf_Troubleshooting.md)。

## 常见问题

1.  **RSS 不下降是泄漏吗**：不一定，分配器可能没把释放的内存还给 OS；用
    `malloc_trim`、`MALLOC_ARENA_MAX`，或换 jemalloc 观察。
2.  **valgrind 报 `still reachable`**：通常不是严重问题，重点看 `definitely lost`。
3.  **多线程程序内存"碎片"导致增长**：glibc 的多 arena 机制导致，设置 `MALLOC_ARENA_MAX=2` 验证。
4.  **容器里内存涨到限制就被杀**：设置合理的限制并监控，见 [Docker
    基础](0295_Linux_Container_Docker.md)。
5.  **只在生产出现**：使用在线工具（bpftrace、heaptrack attach、语言级
    profiler）、采集定期的堆快照做对比。
6.  **泄漏很慢**：长期记录趋势并外推，必要时提高压力放大现象。

## 相关文章

  - [free 与 available](0316_Tools_OS_free.md)
  - [slabtop 与 smem](0317_Tools_OS_slabtop.md)
  - [valgrind](0319_Tools_valgrind.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
