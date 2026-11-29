-----

| Title     | Tools Perf perftop                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:27:25Z`                               |
| Updated @ | `2026-11-29T17:27:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/339) |

-----

# perf top

`perf top` 是**实时的热点查看器**：像 `top` 显示占 CPU 最多的进程一样，它显示占 CPU
最多的**函数**（包括内核函数），并持续刷新。适合"系统现在很忙，立刻看看 CPU
在干什么"的场景，无需先录制再分析。完整采样分析见 [perf record 与
report](0338_Tools_Perf_perfrecord.md)。

## 基本使用

``` bash
sudo perf top                                   # 全系统实时热点函数
sudo perf top -p 1234                           # 只看某进程
sudo perf top -F 99 -g                          # 指定采样频率并记录调用栈
sudo perf top -e cache-misses                   # 按缓存未命中事件
sudo perf top -e cpu-clock                      # 虚拟机内无硬件计数器时
sudo perf top --sort comm,dso,symbol            # 排序/分组方式
sudo perf top -C 2                              # 只看 CPU 2
sudo perf top -U / -K                           # 只看用户态 / 只看内核态
sudo perf top --stdio                           # 文本输出（可重定向）
```

## 界面解读

``` text
Samples: 25K of event 'cycles', 4000 Hz, Event count (approx.): 8531045000
Overhead  Shared Object        Symbol
  18.40%  myprog               [.] compute_hash
   9.10%  [kernel]             [k] _raw_spin_lock
   6.70%  libc.so.6            [.] __memcpy_avx_unaligned
   4.20%  [kernel]             [k] copy_user_enhanced_fast_string
```

| 部分              | 含义                            |
| --------------- | ----------------------------- |
| 头部              | 已采集样本数、事件（默认 `cycles`）、采样频率   |
| `Overhead`      | 当前窗口内该符号占样本的百分比（近似为 CPU 时间占比） |
| `Shared Object` | 所属二进制/库；`[kernel]` 是内核        |
| `Symbol`        | 函数名；`[.]` 用户态，`[k]` 内核态       |

### 交互快捷键

| 按键           | 作用                                                                            |
| ------------ | ----------------------------------------------------------------------------- |
| `↑` `↓` / 回车 | 选择符号；回车进入菜单（注解、过滤到此进程/库等）                                                     |
| `a`          | 对选中符号做汇编**注解**，查看热点指令，见 [perf record 与 report](0338_Tools_Perf_perfrecord.md) |
| `d`          | 过滤到当前的共享对象（库）                                                                 |
| `/`          | 搜索符号                                                                          |
| `E`          | 展开全部调用链（启用 `-g` 时）                                                            |
| `P`          | 把当前内容输出到文件                                                                    |
| `z`          | 清零统计，重新开始                                                                     |
| `s`          | 切换到某符号的注解                                                                     |
| `q`          | 退出                                                                            |

## 典型使用

``` mermaid
flowchart TD
    A["系统突然变慢 或 CPU 飙高"] --> B["sudo perf top 看热点函数"]
    B --> C{"热点类型"}
    C -->|"应用函数"| D["定位到具体业务代码 再 perf record -g 做详细分析"]
    C -->|"内核：spin_lock mutex 等"| E["锁竞争 看调用链找到触发的代码"]
    C -->|"内核：网络 tcp ip 软中断"| F["网络包处理开销 检查流量 中断分布"]
    C -->|"内核：页回收 compaction"| G["内存压力 检查 free vmstat"]
    C -->|"内核：copy_user 系统调用相关"| H["大量数据拷贝 read write 调用"]
```

图中：

  - `perf top`
    的价值是**快速分类**：从热点函数名就能判断问题类型（应用计算、锁、网络、内存回收、数据拷贝），再换用其他工具深入。
  - 热点符号的含义可以查源码或文档；常见内核符号如
    `_raw_spin_lock`（自旋锁）、`try_to_wake_up`（唤醒）、`mem_cgroup_*`（cgroup
    记账）、`do_syscall_64`（系统调用入口）。

## 与 top、perf record 的关系

| 工具                                                                    | 粒度       | 特点                                               |
| --------------------------------------------------------------------- | -------- | ------------------------------------------------ |
| [top](0009_Tools_Process_top.md) / [htop](0247_Tools_Process_htop.md) | 进程       | 找到"谁"占 CPU                                       |
| **perf top**                                                          | 函数       | 实时看"在做什么"，内核+用户态，立即可用                            |
| [perf record 与 report](0338_Tools_Perf_perfrecord.md)                 | 函数 + 调用栈 | 录制后反复分析，可生成 [火焰图](0340_Tools_Perf_FlameGraph.md) |
| [perf stat](0337_Tools_Perf_perfstat.md)                              | 计数       | 总览体检（IPC、缓存等）                                    |

常见组合：`top` 找到进程 → `perf top -p PID` 看热点 → 需要调用关系再用 `perf record -g`。

## 注意事项

1.  **符号与权限**：需要 root（或设置 `perf_event_paranoid`）；缺少符号时显示十六进制地址；内核符号需要
    `kptr_restrict=0`，见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。
2.  **采样频率**：`perf top` 默认频率较高（如 4000 Hz），在高负载系统上有**一定开销**，可降低 `-F`。
3.  **只反映 on-CPU 时间**：看不到等待（I/O、锁睡眠）的时间；程序"慢但 CPU 不高"时要用 [off-CPU
    分析](0341_Tools_Perf_OffCPU.md)。
4.  **统计是滚动衰减的**：`perf top` 会让旧样本逐渐衰减，反映"最近"的热点；要累计看用 `perf record`。
5.  **虚拟机**：无硬件计数器时使用 `-e cpu-clock`。
6.  **容器**：需要权限；宿主机上观察不同容器的进程，用 `--sort comm`。

## 常见问题

1.  **显示一堆 `[unknown]` 或地址**：缺少符号，安装调试符号包或带符号编译，见 [perf record 与
    report](0338_Tools_Perf_perfrecord.md)。
2.  **启动报 `Permission denied`**：`sudo`，或调整 `kernel.perf_event_paranoid`。
3.  **顶部总是内核函数**：程序大量进入内核，使用 `-g` 看调用链定位触发者，或看
    [strace](0343_Tools_Trace_strace.md)。
4.  **想保存当前画面**：按 `P`，或改用 `perf top --stdio` 重定向。
5.  **在无图形终端使用**：`perf top` 本身是文本界面（TUI），可在 ssh 下使用。

## 相关文章

  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [perf stat](0337_Tools_Perf_perfstat.md)
  - [top](0009_Tools_Process_top.md)
  - [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)
