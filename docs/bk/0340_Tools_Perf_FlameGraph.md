-----

| Title     | Tools Perf FlameGraph                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:27:31Z`                               |
| Updated @ | `2026-11-29T17:27:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/340) |

-----

# 火焰图

火焰图（Flame Graph）是 Brendan Gregg
发明的**性能剖析可视化方法**：把成千上万条采样的**调用栈**合并成一张图，宽度表示"占用
CPU 的比例"，一眼就能看出"时间花在了哪些函数，以及它们是被谁调用的"。它把几万行的 `perf report` 文本变成直观的图，是定位
CPU 热点最有效的方式之一。采样原理见 [perf record 与
report](0338_Tools_Perf_perfrecord.md)。

## 如何读火焰图

``` mermaid
flowchart TD
    subgraph 火焰图的构成
      X["x 轴：该函数在样本中占比 宽度越宽 占用越多（不是时间顺序）"]
      Y["y 轴：调用栈深度 底部是入口 main 向上是被调用的函数"]
      C["颜色：通常随机，仅用于区分 不代表含义"]
    end
```

图中：

  - **纵向**是调用栈：下方的函数调用上方的函数；最底层是入口（如 `main`、`start_thread`），顶层是**当时正在
    CPU 上执行**的函数。
  - **横向宽度**是该函数（及其子函数）出现在样本中的比例，**越宽越耗 CPU**；x 轴只是按字母顺序排列，**不是时间轴**。
  - 找优化点：看**最宽的"平顶"**（顶部很宽、上面没有更多子调用的框），那是真正消耗 CPU 的函数（"自身耗时"最大）。
  - 关键结论：**宽度 = 占比，高度 = 调用深度，平顶 = 热点。**

例（文字示意）：

``` text
                  [  compute_hash  ]          ← 平顶且宽：热点
          [ process_request                 ]
 [ main ──────────────────────────────────  ]
```

读法：`main` 调用 `process_request`，后者大部分时间花在 `compute_hash` 上，优化它收益最大。

## 生成火焰图的步骤

``` bash
# 1. 采样（见 perf record）
sudo perf record -F 99 -a -g -- sleep 30

# 2. 导出调用栈文本
sudo perf script > out.perf

# 3. 用 FlameGraph 工具折叠并生成 SVG
git clone https://github.com/brendangregg/FlameGraph       # 见 git 文章
cd FlameGraph
./stackcollapse-perf.pl ../out.perf | ./flamegraph.pl > flame.svg
# 用浏览器打开 flame.svg，可点击缩放、搜索
```

其中：

  - `perf script`：把采样记录转成文本格式（每个样本一段调用栈）。
  - `stackcollapse-perf.pl`：把相同的调用栈折叠成"栈 + 次数"的一行。
  - `flamegraph.pl`：根据折叠结果绘制 SVG，宽度与次数成正比。
  - 常用参数：`--title "My Service"`、`--width 1600`、`--colors
    java`（按语言上色）、`--reverse`（冰柱图）。

也可以使用集成的工具：

``` bash
perf script report flamegraph                  # 较新版本 perf 内置
sudo bpftrace / profile-bpfcc -F 99 -adf 30 | flamegraph.pl > f.svg    # 用 BCC 的 profile 采样（见 BCC 工具集文章），开销更小
```

## 栈信息的前提

火焰图依赖正确的调用栈，因此要保证符号与栈展开：

| 问题                          | 对策                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------ |
| 栈不完整/很扁                     | 编译加 `-fno-omit-frame-pointer`；或 `perf record --call-graph dwarf`；或 LBR               |
| 函数显示 `[unknown]`            | 安装调试符号，保留符号表（不要 `strip`）                                                             |
| JIT 语言（Java/Node/Python/Go） | Java：`perf-map-agent`；Node：`--perf-basic-prof`；Go 使用 pprof 的火焰图；Python 3.12+ 支持 perf |
| 用户态与内核态混合                   | `perf record -g` 默认包含内核栈，可用 `--kernel`/`--user` 过滤                                   |

详见 [perf record 与 report](0338_Tools_Perf_perfrecord.md)；编译选项见 [gcc 与
make](0242_Tools_gcc.md)。

## 火焰图的常见类型

| 类型                  | 采样内容                | 回答的问题                                               |
| ------------------- | ------------------- | --------------------------------------------------- |
| **CPU 火焰图**（on-CPU） | 采样正在 CPU 上执行的栈      | 时间花在哪些函数（本文主体）                                      |
| **Off-CPU 火焰图**     | 记录任务**阻塞/睡眠**时的栈及时长 | 程序为什么在等待（I/O、锁、调度）                                  |
| **内存火焰图**           | 记录内存分配的栈            | 谁在分配/泄漏内存，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md) |
| **差分火焰图**           | 对比两次采样（优化前后）        | 哪些函数变多了/变少了（红/蓝着色）                                  |
| **冰柱图（icicle）**     | 把 CPU 火焰图上下翻转       | 视觉偏好，信息相同                                           |

对"程序很慢但 CPU 使用率不高"的情况，要看 **off-CPU** 火焰图，见 [off-CPU
分析](0341_Tools_Perf_OffCPU.md)；CPU 与 off-CPU 合起来才是时间的完整去向。

## 差分火焰图：验证优化

``` bash
perf script -i before.data | ./stackcollapse-perf.pl > before.folded
perf script -i after.data  | ./stackcollapse-perf.pl > after.folded
./difffolded.pl before.folded after.folded | ./flamegraph.pl > diff.svg
```

在差分图中，**红色表示优化后变多（占比增加）、蓝色表示变少**；用来确认优化是否真的减少了目标函数的占用，以及是否引入了新的热点。对比时要保持**相同负载与采样条件**，见
[基线与对比](0303_Linux_Perf_Baseline.md)。

## 分析套路

``` mermaid
flowchart TD
    A["拿到火焰图"] --> B["从下往上看：入口 到 业务逻辑 到 底层"]
    B --> C["找最宽的平顶：自身耗时大的函数"]
    C --> D{"该函数是什么"}
    D -->|"业务函数"| E["看算法与数据结构 是否能减少调用 缓存结果"]
    D -->|"memcpy malloc 等库函数"| F["向上看调用者：减少拷贝 复用内存"]
    D -->|"内核函数"| G["向上看触发的系统调用：减少调用次数 批处理"]
    D -->|"锁相关"| H["并发争用：缩小临界区 无锁结构"]
    E --> I["改动后再采样 差分火焰图验证"]
    F --> I
    G --> I
    H --> I
```

图中：

  - 先从宏观看哪条调用路径占比最大，再聚焦到最宽的平顶。
  - 底层库函数或内核函数本身往往不能直接优化，要**向上找到调用者**并减少调用。
  - 优化后用差分火焰图验证，防止"局部变快、整体没变"。

## 搜索与交互

SVG 火焰图可交互：

  - **点击**某个框，放大到只显示该函数及其子树。
  - **Ctrl+F / 搜索**：高亮匹配的函数，并显示其总占比（例如搜索 `malloc` 看总共占多少）。
  - **鼠标悬停**：显示函数名、样本数、百分比。
  - 在远程服务器上生成后下载 SVG 到本地浏览器查看，传输见 [scp](0010_Tools_Remote_scp.md)。

## 注意与局限

1.  **只反映采样到的 on-CPU 时间**：看不到等待；不是时间线，不能看出"先后顺序"。
2.  **采样足够多才可靠**：占比小于 1% 的函数误差大；采样时间要足够（30 秒以上）。
3.  **内联与优化**：编译器内联会让函数消失，`-O2` 后栈与源码不完全对应。
4.  **栈深度限制**：默认 `perf` 栈深度有限（`kernel.perf_event_max_stack`，默认
    127），深栈会被截断。
5.  **生产环境使用要小心开销**：99 Hz 全系统采样一般可接受，但要先评估。
6.  **火焰图不能替代理解**：它指出"哪里"，不解释"为什么"；结合源码、`perf annotate`、业务背景分析。

## 常见问题

1.  **火焰图全是 `[unknown]`**：缺符号或栈展开失败，见上文表格。
2.  **所有栈只有一层/很扁**：二进制没有帧指针；加 `-fno-omit-frame-pointer` 或用 dwarf。
3.  **没有看到我关心的函数**：被内联、符号缺失，或它根本不占 CPU（在等待，转向 off-CPU）。
4.  **颜色有什么含义**：默认随机（暖色调），不表示快慢；差分图例外（红/蓝）。
5.  **想看 Java 的火焰图**：用 async-profiler，直接生成火焰图并包含 Java 与原生栈。

## 相关文章

  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [off-CPU 分析](0341_Tools_Perf_OffCPU.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
  - [BCC 工具集](0348_Tools_Trace_BCC.md)
