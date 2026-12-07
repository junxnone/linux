-----

| Title     | Linux RT Cyclictest                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:35Z`                               |
| Updated @ | `2026-12-07T04:00:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/792) |

-----

# cyclictest 延迟测量

**cyclictest**（rt-tests
套件）是测量**实时系统调度延迟**的标准工具：以周期定时器唤醒高优先级线程，记录\*\*"应该唤醒时刻"与"实际运行时刻"之差\*\*，统计平均、最大值，找到**最坏延迟**。是
[PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md) 调优的核心验证手段。

## 原理

``` mermaid
flowchart LR
    A["线程 SCHED_FIFO 高优先级 clock_nanosleep 到绝对时刻 T"] --> B["系统在 T 时刻唤醒"]
    B --> C["线程实际开始运行 时刻 T2"]
    C --> D["延迟 = T2 - T"]
    D --> E["记录 最小 平均 最大 直方图 然后下一周期"]
```

图中：延迟包含**定时器中断响应 + 调度器决策 + 上下文切换 +
可能的抢占/中断/缓存冷启动**，反映系统**对实时事件的最坏响应时间**。

## 使用

``` bash
sudo apt install rt-tests
sudo cyclictest -t1 -p 90 -n -i 1000 -l 100000                    # 1 个线程，优先级 90，间隔 1ms，10 万次
sudo cyclictest --smp -p 90 -n -i 200 -D 1h -q                    # 每核一个线程，每 200µs，跑 1 小时
sudo cyclictest -a 2-5 -t 4 -p 90 -m -n -i 200 -h 200 -D 10m -q --policy=fifo   # 绑到 2-5 核
```

| 参数                 | 含义                          |
| ------------------ | --------------------------- |
| `-t N` / `--smp`   | 线程数 / 每 CPU 一个              |
| `-p PRIO`          | 实时优先级（1–99）                 |
| `-i US`            | 间隔（微秒）                      |
| `-n`               | 用 `clock_nanosleep`（推荐，高精度） |
| `-m`               | `mlockall`                  |
| `-a CPUS`          | 绑核                          |
| `-h MAX`           | 直方图，最大 MAX 微秒               |
| `-D 10m` / `-l N`  | 时长 / 次数                     |
| `-b US`            | **超过阈值就停止**，配合 ftrace 抓现场   |
| `--tracemark`、`-b` | 触发 ftrace 标记，用于定位           |
| `-q`               | 只输出汇总                       |

输出：

``` text
T: 0 ( 1234) P:90 I:200 C:5000000 Min:      2 Act:    4 Avg:    4 Max:     38
```

## 与负载配合

空闲系统测出的延迟没有意义，要**在压力下**测量：

``` bash
sudo stress-ng --cpu 8 --io 4 --vm 2 --vm-bytes 1G --hdd 2 -t 1h &     # 见 [stress-ng](0334_Tools_Benchmark_stressng.md)
hackbench -l 100000 -g 20 &                                              # rt-tests 自带
sudo cyclictest --smp -p 95 -n -i 200 -D 1h -h 400 -q > hist.txt         # 记录直方图
```

结果通常以**最大延迟**为准（长尾）：多跑数小时、保留**最坏情况**，用延迟分布图判断。

## 目标参考（量级）

| 场景                          | 常见最大延迟          |
| --------------------------- | --------------- |
| 普通非 RT 内核（有负载）              | 数百 µs – 数十 ms   |
| PREEMPT\_RT 未调优             | 约 50–200 µs     |
| PREEMPT\_RT + 隔离核 + BIOS 调优 | **\< 20–50 µs** |
| 专用硬实时/FPGA                  | 微秒以下            |

## 找出延迟来源

``` bash
# 超过 100µs 时停止并保留 trace
sudo cyclictest -p 90 -a 3 -t1 -n -i 200 -b 100 --tracemark -q
sudo trace-cmd record -p wakeup_rt -e sched -e irq -b 20000 -- cyclictest -a 3 -t1 -p 90 -n -i 200 -b 100
kernelshark trace.dat                        # 见 [KernelShark](0683_Tools_Trace_KernelShark.md)
sudo hwlatdetect --duration=60 --threshold=10      # 检测硬件/固件延迟（SMI）
cat /sys/kernel/debug/tracing/trace | head -100
```

| 观察到                      | 原因与对策                                                                      |
| ------------------------ | -------------------------------------------------------------------------- |
| 偶发超大尖刺（几百 µs 至 ms）且无内核事件 | **SMI/固件**：BIOS 关闭节能与管理功能，见 [CPU governor 调优](0646_Linux_Perf_Governor.md) |
| 其他 CPU 上中断/softirq 干扰    | 绑核，见 [IRQ 亲和性](0728_Linux_Kernel_IRQAffinity.md)                           |
| tick 引起周期性小抖动            | `nohz_full`，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md)                      |
| 缓存/内存带宽争用                | 隔离、[Intel RDT 缓存分配](0648_Linux_Perf_RDT.md)                                |
| 长时间关抢占/关中断的驱动            | `preemptirqsoff` tracer：`echo preemptirqsoff > current_tracer`             |
| 页错误、swap                 | `mlockall`                                                                 |
| 同核超线程                    | 关闭 SMT，见 [SMT 超线程影响](0644_Linux_Perf_SMT.md)                               |

## 其他 rt-tests 工具

| 工具                                  | 作用                   |
| ----------------------------------- | -------------------- |
| `hackbench`                         | 调度压力                 |
| `signaltest`                        | 信号延迟                 |
| `pi_stress`                         | 优先级继承测试              |
| `pmqtest`、`ptsematest`、`svsematest` | IPC/锁延迟              |
| `rt-migrate-test`                   | RT 任务迁移延迟            |
| `oslat`                             | 用户态忙等测量被打断时间（不依赖定时器） |
| `hwlatdetect`                       | 硬件延迟                 |

调优方法见 [实时系统调优](0793_Linux_RT_Tuning.md)。

## Reference

  - [rt-tests](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start)
