-----

| Title     | Linux Perf asyncprofiler                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:30:06Z`                               |
| Updated @ | `2026-12-07T03:59:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/675) |

-----

# Java 剖析 async-profiler

**async-profiler** 是低开销的 JVM 采样剖析器，使用 `AsyncGetCallTrace` 与
`perf_events`，**不受安全点偏差（safepoint bias）影响**，同时能展示 **Java + 本地 + 内核**栈。支持
CPU、墙钟、分配、锁、硬件计数器剖析，输出火焰图。

## 使用

``` bash
# 下载解压 async-profiler
./asprof -d 30 -f cpu.html <pid>                    # 采样 CPU 30 秒，输出 HTML 火焰图
./asprof -e wall -d 30 -f wall.html <pid>           # 墙钟（包括阻塞等待，看延迟）
./asprof -e alloc -d 30 -f alloc.html <pid>         # 堆分配热点
./asprof -e lock -d 30 -f lock.html <pid>           # 锁竞争
./asprof -e cache-misses -d 30 -f cm.html <pid>     # 硬件事件
./asprof start -e cpu -i 10ms <pid>                 # 手动开始 / 结束
./asprof stop -f out.html <pid>
# 启动时挂载
java -agentpath:/path/libasyncProfiler.so=start,event=cpu,file=out.html -jar app.jar
```

| 事件       | 回答的问题                       |
| -------- | --------------------------- |
| `cpu`    | CPU 时间花在哪                   |
| `wall`   | 线程**时间**花在哪（含 IO、sleep、锁等待） |
| `alloc`  | 谁在分配对象（GC 压力）               |
| `lock`   | 谁在等锁                        |
| `itimer` | 无 perf 权限时的 CPU 替代          |

## 需要的权限

``` bash
sudo sysctl -w kernel.perf_event_paranoid=1 kernel.kptr_restrict=0       # 看内核栈
# 容器：--cap-add=SYS_ADMIN 或 PERFMON，并确保能访问 /tmp 里的 attach 文件
java -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints ...         # 更精确的行号
```

## 为什么需要它

``` mermaid
flowchart LR
    A["传统采样 jstack VisualVM 安全点采样"] --> B["只在 safepoint 停下 看到的栈有偏差"]
    C["async-profiler 信号驱动 AsyncGetCallTrace"] --> D["任意时刻采样 无安全点偏差"]
    C --> E["结合 perf_events 同时看 Java 与 内核 与 JIT 栈"]
```

图中：基于安全点的剖析器只能在 JVM 允许的位置采样，会**系统性地错过某些热点**（如紧循环）；async-profiler
用信号随时采样，更接近真实分布。

## 读火焰图

  - 颜色区分：Java（绿）、内联（青）、本地（黄）、内核（红）。
  - **JIT 内联**使栈看起来比源码浅；`-Xint` 才无内联但不代表生产。
  - `Interpreted` 帧多说明代码还没预热。
  - GC 线程（`G1 Conc#`）出现说明 GC 开销，对照
    `-Xlog:gc`、[内存泄漏案例](0693_Linux_Perf_CaseMemLeak.md)
    思路。
  - 通用读法见 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md)。

## 其他 JVM 工具

| 工具                                | 用途                                |
| --------------------------------- | --------------------------------- |
| `jstack`、`jcmd Thread.print`      | 线程转储，查死锁                          |
| `jcmd GC.heap_info`、`jmap -histo` | 堆信息                               |
| JFR（Java Flight Recorder）         | 内置，低开销事件记录，`jcmd <pid> JFR.start` |
| `jstat -gcutil <pid> 1s`          | GC 统计                             |
| Eclipse MAT                       | 堆转储分析泄漏                           |
| Arthas                            | 在线诊断                              |
| JMH                               | 微基准                               |

## 容器内使用

``` bash
docker exec -it app sh -c 'wget ... && ./asprof -d 30 -f /tmp/out.html 1'
docker cp app:/tmp/out.html .
```

注意容器 PID namespace，PID 常为 1；`/tmp` 需要对 JVM 与 profiler 共享。需要
`SYS_PTRACE`/`PERFMON` 的限制见
[capabilities](0413_Linux_Kernel_Container_Capabilities.md)。

## Reference

  - [async-profiler](https://github.com/async-profiler/async-profiler)
