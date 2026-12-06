-----

| Title     | Linux Perf FlameCPU                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:25Z`                               |
| Updated @ | `2026-12-06T03:24:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/649) |

-----

# 火焰图读法 CPU 篇

火焰图（Flame Graph）把 `perf` 等工具采样得到的**调用栈**聚合成一张图，用宽度表示"该函数（及其子调用）占用 CPU
样本的比例"。用法与生成见 [火焰图](0340_Tools_Perf_FlameGraph.md)。本文重点是**怎么读**。

## 生成

``` bash
sudo perf record -F 99 -a -g -- sleep 30
sudo perf script | stackcollapse-perf.pl | flamegraph.pl > cpu.svg
# 或
sudo perf record -F 99 -p <PID> --call-graph dwarf -- sleep 30       # 无帧指针的程序用 dwarf（开销大）
```

编译时加 `-fno-omit-frame-pointer`，使栈回溯可靠。

## 基本读法

``` mermaid
flowchart TB
    A["Y 轴 调用栈深度 下方是调用者 上方是被调用者"] --> B["X 轴 样本占比 越宽越耗 CPU 不代表时间顺序"]
    B --> C["顶部平顶 是真正消耗 CPU 的函数 on-CPU"]
    C --> D["颜色 无含义 或 区分内核 用户 JIT"]
```

图中：**宽度**才是关键，X 轴从左到右只是按函数名字母序排列，并非时间；最顶部（栈顶）且很宽的"平台"就是 CPU 时间真正花费的地方。

| 要素          | 含义                 |
| ----------- | ------------------ |
| 每个矩形        | 一个栈帧（函数）           |
| 宽度          | 该函数出现在样本中的比例（含子函数） |
| 栈顶（上方）      | 当前正在执行的函数          |
| 平台（plateau） | 栈顶宽的函数=热点，**优先优化** |
| 塔（tower）    | 深层调用，不一定是问题，看顶端宽度  |

## 读图步骤

1.  **先看最宽的栈顶**：从上往下找宽的"平顶"，这是自耗时（self time）最大的函数。
2.  **沿栈向下看调用者**：谁调用了它？能否减少调用次数？
3.  **看左右分布**：同一函数在多处出现，合并后总和才是真实占比（用搜索 `Ctrl+F` 高亮，会显示总比例）。
4.  **区分内核/用户态**：内核函数（`[k]`）占比大说明系统调用、网络栈、文件系统或锁；用户态占比大看应用逻辑。
5.  **找异常模式**：下面表格。

## 常见模式

| 图形特征                               | 可能含义                                                        |
| ---------------------------------- | ----------------------------------------------------------- |
| `memcpy`/`memset` 很宽               | 大量拷贝，考虑零拷贝、批量化                                              |
| `malloc`/`free`/`_int_malloc` 宽    | 内存分配热点，考虑对象池、jemalloc/tcmalloc                              |
| `spin_lock`/`mutex_lock`/`futex` 宽 | 锁竞争，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)             |
| `__GI___libc_write`、`ext4_*` 宽     | 同步 IO 或日志过量，见 [页缓存与写回](0393_Linux_Kernel_Writeback.md)      |
| `tcp_sendmsg`、`net_rx_action` 宽    | 网络栈开销，见 [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md) |
| `[unknown]` 很多                     | 缺符号或帧指针，安装 debuginfo、加 `-fno-omit-frame-pointer`            |
| `native_queued_spin_lock_slowpath` | 内核自旋锁争用                                                     |
| 解释器栈（`PyEval_EvalFrameDefault`）    | 看 py-spy，见 py-spy 与 Python 剖析                               |
| `__softirqentry_text_start`        | 软中断，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)                   |

## 实用技巧

  - **差分火焰图**：对比两个版本，红色表示增加、蓝色减少（`difffolded.pl`）。
  - **反向火焰图（icicle）**：`--inverted`，从栈顶函数向下展开，便于看"谁在调用热点函数"。
  - **按线程/容器过滤**：`perf script --comm nginx`，或 `grep` 折叠栈后再画。
  - **采样频率**：99Hz 避免与 100Hz 定时器同步（lockstep）。
  - 采样只反映 **on-CPU**；等待（锁、IO、sleep）需要 off-CPU 火焰图，见 [off-CPU
    分析](0341_Tools_Perf_OffCPU.md)。

## 常见误区

  - "最宽的就一定要优化"：先确认是否对业务延迟有影响（可能是后台线程）。
  - 把 X 轴当时间轴。
  - 样本太少（采样时间太短）导致形状不稳定，至少采 30 秒以上。

## Reference

  - [Flame Graphs (Brendan
    Gregg)](https://www.brendangregg.com/flamegraphs.html)
