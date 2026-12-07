-----

| Title     | Tools Trace KernelShark                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:10Z`                               |
| Updated @ | `2026-12-07T04:07:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/683) |

-----

# KernelShark

**KernelShark** 是 [ftrace](0345_Tools_Trace_ftrace.md) / `trace-cmd`
记录数据的**图形化查看器**：以时间轴显示各 CPU
和任务上的调度、中断、系统调用、自定义事件，适合分析**调度延迟、唤醒链、实时任务抖动**。

## 采集与查看

``` bash
sudo apt install trace-cmd kernelshark
sudo trace-cmd record -e sched -e irq -e syscalls -o trace.dat sleep 5         # 记录事件
sudo trace-cmd record -p function_graph -g do_sys_openat2 ./app                # 函数图
sudo trace-cmd record -e sched_switch -e sched_wakeup -e sched_waking -P <PID>
trace-cmd report | head
kernelshark trace.dat                                                           # 图形界面
```

## 界面

``` mermaid
flowchart TD
    A["trace.dat"] --> B["Plot 视图 每个 CPU 一行 每个任务一行 时间轴"]
    A --> C["List 视图 事件文本 可过滤 搜索"]
    B --> D["缩放 平移 标记 测量时间差"]
    C --> D
    D --> E["Latency 分析 调度延迟 唤醒到运行"]
```

图中：Plot 显示谁在哪个 CPU 上运行了多久；用鼠标选区间测量时间差；List 查看具体事件字段。

## 常用操作

| 操作                   | 说明                                |
| -------------------- | --------------------------------- |
| Filter → Show Events | 只显示某些事件，如 `sched/sched_switch`    |
| Filter → Show Tasks  | 只看指定 PID/进程                       |
| 勾选 CPU / Task 绘图     | 添加行                               |
| 双击事件                 | 在 List 中定位                        |
| 鼠标拖选                 | 显示持续时间（Δ）                         |
| Markers A/B          | 测两点间延迟                            |
| Plugin               | `sched_events`（调度关联）、`latency` 分析 |

## 典型分析：调度延迟

关注 `sched_wakeup`（任务就绪）到 `sched_switch`（真正运行）的时间：

``` bash
sudo trace-cmd record -e sched_wakeup -e sched_switch -e sched_waking -- ./rt_app
```

在 KernelShark 中选中该任务一次唤醒，量出 **wakeup→running** 延迟；若很大，查看那段时间该 CPU
上跑着什么（更高优先级任务、中断、`ksoftirqd`），回到
[运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)、[实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 其他

  - 远程采集：`trace-cmd listen` / `trace-cmd record -N host:port`。
  - 把 `perf` 数据转换/对比：`perf sched timehist` 文本替代；`trace-cmd` 与 `perf`
    工具侧重不同。
  - 与 [cyclictest 延迟测量](0792_Linux_RT_Cyclictest.md) 配合：`cyclictest -b
    <us>` 超阈值时停止追踪并保留现场。

<!-- end list -->

``` bash
sudo cyclictest -p80 -t1 -n -i 1000 -b 200 --tracemark       # 延迟 > 200µs 触发 ftrace 停止，再用 KernelShark 看
```

## Reference

  - [KernelShark](https://kernelshark.org/)
  - [trace-cmd](https://trace-cmd.org/)
