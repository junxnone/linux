-----

| Title     | Linux Perf CaseCPU                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:24Z`                               |
| Updated @ | `2026-12-06T03:33:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/692) |

-----

# CPU 飙高案例

**现象**：监控告警某服务器 CPU 使用率 95%+，接口延迟上升。目标：找出**哪个进程、哪个线程、哪段代码**占用 CPU。方法论见
[CPU 使用率分解 us sy wa](0311_Linux_Perf_CPUUsage.md)。

## 第 1 步：分解 CPU 时间

``` bash
top -bn1 | head -15
mpstat -P ALL 1 3
```

``` text
%Cpu(s): 82.3 us, 12.1 sy, 0.0 ni, 3.2 id, 0.1 wa, 0 hi, 2.3 si, 0 st
```

| 占比高的项  | 含义             | 方向                                                |
| ------ | -------------- | ------------------------------------------------- |
| `us` 高 | 用户态计算          | 应用代码热点                                            |
| `sy` 高 | 内核态（系统调用、锁、网络） | `strace -c`、perf                                  |
| `si` 高 | 软中断（网络）        | [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md) |
| `wa` 高 | 等 IO           | [服务器卡顿排查案例](0691_Linux_Perf_CaseSlow.md)          |
| `st` 高 | 虚拟机被宿主抢占       | 联系云厂商/迁移                                          |

本例 `us` 82%：用户态计算。

## 第 2 步：定位进程与线程

``` bash
top -c                                   # 按 P 排序：进程 java PID 4321，CPU 780%
top -H -p 4321                           # -H 线程视图，找最忙线程 TID，比如 4388
pidstat -t -p 4321 1 3                   # 每线程 CPU
printf '%x\n' 4388                       # 转十六进制 0x1124，用于对照 jstack 的 nid
```

## 第 3 步：定位代码

Java 示例：

``` bash
jstack 4321 | grep -A 20 'nid=0x1124'    # 该线程栈：停在 com.app.PriceCalc.compute
# 或 async-profiler，见 [Java 剖析 async-profiler](0675_Linux_Perf_asyncprofiler.md)
./asprof -d 30 -e cpu -f cpu.html 4321
```

通用 native / 其他语言：

``` bash
sudo perf top -p 4321 -g                  # 实时热点函数
sudo perf record -F 99 -p 4321 -g -- sleep 30 && sudo perf report --stdio | head -40
sudo perf script | stackcollapse-perf.pl | flamegraph.pl > cpu.svg    # 火焰图，见 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md)
```

Python：`py-spy top --pid 4321`，见 [py-spy 与 Python
剖析](0674_Linux_Perf_pyspy.md)。

## 判断路径

``` mermaid
flowchart TD
    A["CPU 高"] --> B["top 分解 us sy si wa st"]
    B -->|us| C["top -H 找线程 工具 jstack perf py-spy"]
    B -->|sy| D["strace -c perf trace 看系统调用 或 锁"]
    B -->|si| E["网络 软中断"]
    C --> F["火焰图 定位热点函数"]
    D --> F
    F --> G["修复 或 回滚 或 扩容"]
```

图中：先分解 CPU 类型，再逐层定位，从进程到线程到函数，最后做决策。

## 案例结果

火焰图显示 `String.matches` 与 `Pattern.compile` 占 60%：**每次请求都编译正则**。修复：把
`Pattern` 提升为静态常量复用。发布后 CPU 降到 25%。

## 常见 CPU 飙高原因

| 原因          | 线索                                                                 |
| ----------- | ------------------------------------------------------------------ |
| 死循环/热点算法    | 单线程 100%、栈固定                                                       |
| 正则回溯（ReDoS） | 栈在 regex 匹配，见 [正则进阶 PCRE](0528_Tools_Text_PCRE.md)                 |
| 频繁 GC       | JVM GC 线程占 CPU，`jstat -gcutil`                                     |
| 锁自旋/竞争      | `sy` 高、`futex`、`native_queued_spin_lock_slowpath`                  |
| 日志同步写       | 栈在 `write`、`fsync`                                                 |
| 流量突增/爬虫     | 请求量与 QPS 同步增长，`ss`/日志，见 [sed 与 awk 实战案例](0533_Tools_Text_Cases.md) |
| 挖矿木马        | 陌生进程、`/tmp` 下文件，见 应急响应流程                                           |
| 内核漏洞缓解/频率变化 | 升级后变化，见 [微码与漏洞缓解的性能影响](0647_Linux_Perf_Mitigations.md)             |

## 处置

1.  **先止血**：限流、重启实例、回滚版本、扩容；必要时先保留现场（线程栈、火焰图）。
2.  定位根因再修复；**修复后复测**。
3.  加入监控：CPU 使用率、每进程 CPU、告警，见 [Prometheus 与
    Grafana](0630_Linux_Ops_Prometheus.md)。

## Reference

  - [Java 线程 CPU
    高排查](https://docs.oracle.com/en/java/javase/17/troubleshoot/)
