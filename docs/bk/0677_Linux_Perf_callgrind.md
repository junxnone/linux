-----

| Title     | Linux Perf callgrind                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:30:20Z`                               |
| Updated @ | `2026-12-06T03:30:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/677) |

-----

# callgrind 与 kcachegrind

**callgrind** 是 Valgrind
的**调用图剖析工具**：精确记录**每个函数执行的指令数**和调用关系（确定性，不是采样），可选模拟缓存与分支预测。**kcachegrind/qcachegrind**
是其可视化前端。适合分析**小型/可重复的程序**的算法热点与指令级成本。Valgrind 基础见
[valgrind](0319_Tools_valgrind.md)。

## 使用

``` bash
sudo apt install valgrind kcachegrind
gcc -g -O2 -fno-omit-frame-pointer app.c -o app            # 保留调试信息，便于关联源码
valgrind --tool=callgrind ./app args
# 输出 callgrind.out.<pid>
valgrind --tool=callgrind --dump-instr=yes --collect-jumps=yes ./app    # 指令级、跳转
valgrind --tool=callgrind --cache-sim=yes --branch-sim=yes ./app        # 模拟缓存与分支
callgrind_annotate callgrind.out.12345 | head -40          # 文本报告
kcachegrind callgrind.out.12345                             # 图形界面
callgrind_control -d && callgrind_control -z               # 运行中转储 / 清零计数
valgrind --tool=callgrind --toggle-collect=compute_fn ./app   # 只统计某函数
```

| 选项                       | 含义                    |
| ------------------------ | --------------------- |
| `--cache-sim=yes`        | 模拟 L1/LL 缓存，给出 miss 数 |
| `--branch-sim=yes`       | 模拟分支预测                |
| `--dump-instr=yes`       | 记录到指令级别（汇编视图）         |
| `--toggle-collect=fn`    | 仅在进入某函数后收集            |
| `--separate-threads=yes` | 每线程一个文件               |

## 输出指标

| 指标               | 含义                            |
| ---------------- | ----------------------------- |
| `Ir`             | 执行的指令数（instruction reads）     |
| `Incl.` / `Self` | 包含子调用 / 仅自身                   |
| `I1mr` `ILmr`    | 指令缓存 L1/LL miss               |
| `D1mr` `DLmr`    | 数据读 miss；`D1mw` `DLmw` 写 miss |
| `Bcm` `Bim`      | 条件 / 间接分支预测失败                 |

## kcachegrind 视图

``` mermaid
flowchart LR
    A["Flat Profile 按函数排序的指令数"] --> B["Call Graph 谁调用谁 比例"]
    B --> C["Callee Map 树图 面积代表成本"]
    C --> D["Source 与 Machine Code 行级成本"]
```

图中：从总体函数排行逐步下钻到调用图、被调用者树图，直到源码行和汇编级别，找到最贵的代码行。

## 与采样剖析器对比

| 项目   | callgrind           | perf（采样） |
| ---- | ------------------- | -------- |
| 方式   | 模拟执行，**精确计数**       | 周期采样     |
| 开销   | 约 20–100 倍慢         | 低（1–5%）  |
| 结果   | 确定、可复现，指令数不受机器噪声影响  | 有统计误差    |
| 环境   | 用户态单进程，难以剖析大型服务     | 全系统，含内核  |
| 缓存信息 | 模拟（可能与真实 CPU 不同）    | 硬件计数器    |
| 适合   | **算法分析、微优化、对比两个实现** | 线上、真实负载  |

**典型用法**：用小规模、可重复的输入，比较优化前后的 `Ir`；指令数差异是确定的，非常适合 CI
里做**稳定的性能回归检测**（不受共享机器噪声影响），见
[性能回归测试](0638_Linux_Perf_Regression.md)。

## 注意

  - 只统计 CPU 指令，不反映 IO、锁等待、系统调用耗时（用
    [strace](0343_Tools_Trace_strace.md)、[off-CPU
    分析](0341_Tools_Perf_OffCPU.md)）。
  - 编译应开优化（`-O2`）并带 `-g`，否则剖析的是未优化代码。
  - 多线程程序线程被串行化，不反映真实并行行为。
  - 配合 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md) 在线上定位后，再用 callgrind
    精细分析。

## Reference

  - [Callgrind 手册](https://valgrind.org/docs/manual/cl-manual.html)
  - [KCachegrind](https://kcachegrind.github.io/)
