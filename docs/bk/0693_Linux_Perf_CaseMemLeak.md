-----

| Title     | Linux Perf CaseMemLeak                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:31Z`                               |
| Updated @ | `2026-12-06T03:33:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/693) |

-----

# 内存泄漏案例

**现象**：某服务内存占用随时间持续上升，数天后被 OOM killer
杀掉重启，之后又缓慢增长。目标：确认是**泄漏**（而非缓存），并找到泄漏代码。基础见
[内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。

## 第 1 步：确认是否泄漏

``` bash
free -m ; cat /proc/meminfo | grep -E 'MemAvailable|Slab|Cached|AnonPages'
ps -o pid,rss,vsz,cmd -p 1234
watch -n 60 'ps -o rss= -p 1234'               # 记录 RSS 随时间变化
pidstat -r -p 1234 60                          # 每分钟内存
grep -E 'VmRSS|VmSwap|RssAnon|RssFile' /proc/1234/status
cat /proc/1234/smaps_rollup
```

| 指标                      | 判断                                                           |
| ----------------------- | ------------------------------------------------------------ |
| `RssAnon` 持续单调上升，即使负载平稳 | **堆泄漏**嫌疑                                                    |
| `RssFile`/页缓存上涨         | 通常是文件缓存，可回收，不是泄漏，见 [free 与 available](0316_Tools_OS_free.md) |
| `Slab`（`SUnreclaim`）上涨  | 内核对象泄漏，`slabtop`，见 [slabtop](0317_Tools_OS_slabtop.md)       |
| 与请求量相关                  | 缓存增长，需看上限                                                    |

本例：`RssAnon` 每天 +500MB，请求量平稳 → 用户态堆泄漏。

## 第 2 步：缩小范围

``` bash
pmap -x 1234 | sort -k3 -n -r | head          # 哪段映射在增长
sudo cat /proc/1234/maps | grep heap
# 对比两个时间点的 pmap/smaps，增长的是 [heap] 还是大量 anon mmap
```

  - 增长在 `[heap]`（brk）或大量 `anon` 区：应用 malloc/new 泄漏或 **glibc 碎片**。
  - 大量线程栈：线程泄漏（`ls /proc/1234/task | wc -l`）。

## 第 3 步：找到泄漏点

C/C++：

``` bash
valgrind --leak-check=full --show-leak-kinds=all ./app                       # 见 [valgrind](0319_Tools_valgrind.md)
LD_PRELOAD=libtcmalloc.so HEAPPROFILE=/tmp/heap ./app ; pprof --text ./app /tmp/heap.0010.heap
sudo memleak -p 1234 -a 30                                                    # BCC memleak：未释放分配的栈
gcc -fsanitize=address ... ; ASAN_OPTIONS=detect_leaks=1 ./app                # 见 [Valgrind 与 sanitizer 入门](0552_Tools_Dev_Sanitizer.md)
```

Java：`jcmd 1234 GC.heap_dump heap.hprof` → Eclipse MAT 找 "Leak
Suspects"；`jmap
-histo:live`。Python：`tracemalloc`、`memray`、`objgraph`。Go：`pprof`
heap。

``` mermaid
flowchart TD
    A["RSS 持续上涨"] --> B["区分 匿名内存 文件缓存 slab"]
    B -->|匿名| C["对比时间点 smaps heap"]
    C --> D["用 memleak heaptrack tcmalloc 或 语言级 heap dump"]
    D --> E["对象数量与持有链 找谁没释放"]
    E --> F["修复 并 压测验证 RSS 平稳"]
```

图中：先确认类型，再用与语言匹配的堆分析工具；**两次快照对比增长项**最有效。

## 案例结果

BCC `memleak` 显示大量分配栈指向 `parse_request → alloc_header`；代码在错误处理分支**提前
return 未 free**。补上释放并加单元测试后，RSS 稳定。

## 常见泄漏模式

| 模式             | 说明                                                          |
| -------------- | ----------------------------------------------------------- |
| 异常/错误分支漏释放     | 资源获取后多个 return                                              |
| 全局缓存/Map 无限增长  | 无淘汰策略（`maxsize`、TTL）                                        |
| 监听器/回调未注销      | Java/JS 事件                                                  |
| 线程/连接未关闭       | 连接池泄漏，FD 增长（`ls /proc/PID/fd \| wc -l`）                     |
| 循环引用（部分运行时）    | 引用计数无法回收                                                    |
| glibc arena 碎片 | RSS 高但实际使用不高；`MALLOC_ARENA_MAX=2`，`malloc_trim`，或换 jemalloc |
| mmap 未 munmap  | `maps` 条目增多                                                 |

## 止血与监控

  - 临时：定时/滚动重启、限制 `MemoryMax`（见 [内存 cgroup
    限流排查](0654_Linux_Perf_MemcgThrottle.md)）、扩大 swap 不是根本办法。
  - 监控：`process_resident_memory_bytes` 趋势 + `predict_linear` 预测 OOM 时间，见
    [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md)；OOM 日志见 [OOM
    分析](0320_Linux_Perf_OOM.md)。
  - 长期：压测中跑 sanitizer/valgrind，加上泄漏检测到 CI。

## Reference

  - [heaptrack](https://github.com/KDE/heaptrack)
  - [BCC
    memleak](https://github.com/iovisor/bcc/blob/master/tools/memleak_example.txt)
