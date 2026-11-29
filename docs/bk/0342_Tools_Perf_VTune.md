-----

| Title     | Tools Perf VTune                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:34:50Z`                               |
| Updated @ | `2026-11-29T17:34:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/342) |

-----

# Intel VTune

Intel VTune Profiler 是 Intel 提供的**图形化性能剖析器**，能在 Intel（也支持 AMD
的部分功能）处理器上做**热点分析、微架构分析、线程/锁分析、内存访问分析、GPU 分析、I/O
分析**。与 [perf](0338_Tools_Perf_perfrecord.md) 相比，VTune 的优势是**对 Intel
CPU 微架构的深入解读**（自顶向下的瓶颈分类、直观的 GUI），适合在 Intel 平台上做精细优化。VTune 现已作为 oneAPI
工具包的一部分**免费**提供。

## 安装

``` bash
# 方式一：oneAPI 仓库（Ubuntu/Debian）
wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB | sudo gpg --dearmor -o /usr/share/keyrings/oneapi-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
sudo apt update && sudo apt install intel-oneapi-vtune          # 源与密钥见 APT 源 文章
source /opt/intel/oneapi/setvars.sh                              # 设置环境变量，见环境变量文章
vtune --version
```

也可从官网下载独立安装包。仓库配置见 [APT 源](0119_Ubuntu_APT_Source.md)，环境变量见 [环境变量与
PATH](0202_Tools_Shell_Env.md)。

## 采集驱动与权限

VTune 的**硬件事件采样**依赖内核的 perf 接口或 Intel 采样驱动：

``` bash
cat /proc/sys/kernel/perf_event_paranoid               # 需 <= 1（或 0/-1）才能使用硬件事件采样
sudo sysctl -w kernel.perf_event_paranoid=0
sudo sysctl -w kernel.kptr_restrict=0                   # 允许读取内核符号
sudo sysctl -w kernel.yama.ptrace_scope=0               # 附加到已运行进程需要
vtune-self-checker.sh                                   # 检查环境是否满足
```

参数含义见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。**在虚拟机中，硬件事件采样通常不可用**（缺
PMU），只能使用用户态采样，功能受限。

## 分析类型概览

| 分析类型                             | 命令                           | 回答的问题                              |
| -------------------------------- | ---------------------------- | ---------------------------------- |
| Hotspots（热点）                     | `-collect hotspots`          | CPU 时间花在哪些函数（类似 perf record）       |
| Microarchitecture Exploration    | `-collect uarch-exploration` | **CPU 流水线为什么没有充分发挥**：前端、后端、分支预测、缓存 |
| Memory Access                    | `-collect memory-access`     | 内存带宽/延迟瓶颈、NUMA、缓存未命中               |
| Threading                        | `-collect threading`         | 并行度、线程等待、锁竞争                       |
| HPC Performance Characterization | `-collect hpc-performance`   | 并行（OpenMP/MPI）与向量化综合               |
| GPU Offload / Compute            | `-collect gpu-offload`       | 异构程序的 GPU 使用                       |
| I/O                              | `-collect io`                | 磁盘、PCIe 设备 I/O                     |
| Platform Profiler                | `-collect platform-profiler` | 整机长期（小时级）低开销视图                     |

## 命令行使用

``` bash
# 1. 采集
vtune -collect hotspots -result-dir r001hs -- ./myprog arg1
vtune -collect uarch-exploration -result-dir r002ue -- ./myprog
vtune -collect hotspots -target-pid 1234 -duration 30 -result-dir r003      # 附加到进程 30 秒
vtune -collect-with runsa -knob event-config=CPU_CLK_UNHALTED.THREAD,INST_RETIRED.ANY -- ./myprog   # 自定义事件

# 2. 文本报告
vtune -report summary -result-dir r001hs
vtune -report hotspots -result-dir r001hs -group-by function | head -30
vtune -report callstacks -result-dir r001hs -filter function=compute_hash

# 3. 图形界面（本机或通过 X11 转发/远程桌面）
vtune-gui r001hs
```

远程服务器常见做法：**在服务器上命令行采集，把结果目录拷到本地用 GUI 查看**（`scp`/`rsync`，见
[scp](0010_Tools_Remote_scp.md)、[rsync](0044_Tools_Remote_rsync.md)），或使用
VTune 的 Web Server 模式（`vtune-backend`）通过浏览器访问。

## 编译建议

``` bash
gcc -g -O2 -fno-omit-frame-pointer myprog.c -o myprog      # 保留调试信息和帧指针，见 gcc 文章
icx -g -O2 myprog.c -o myprog                              # Intel oneAPI 编译器
```

带 `-g` 才能把热点关联到源代码行；保留符号表（不要 strip）。优化级别保持**与发布一致**，才能分析真实情况。

## Hotspots：找热点

结果的 `Summary` 页包含：

  - **Elapsed Time / CPU Time**：总耗时 / CPU 时间；两者的比值反映并行度。
  - **Top Hotspots**：最耗时的函数，点击进入源码/汇编视图，看到每行的耗时。
  - **Effective CPU Utilization Histogram**：并发使用的 CPU 核数分布，判断并行是否有效。
  - **Bottom-up / Top-down Tree**：自底向上（谁耗时）或自顶向下（调用关系）。

使用方式与 [perf record 与
report](0338_Tools_Perf_perfrecord.md)、[火焰图](0340_Tools_Perf_FlameGraph.md)
类似：先找热点函数，再优化算法与实现。

## Microarchitecture Exploration：自顶向下分析

VTune 的"杀手锏"。它使用 **Top-down Microarchitecture Analysis（TMA）** 方法，把 CPU
流水线的"槽位（slot）"利用率分成四大类：

``` mermaid
flowchart TD
    A["流水线槽位总数 100%"] --> B["Retiring：有效完成指令 越高越好"]
    A --> C["Bad Speculation：分支预测失败导致浪费"]
    A --> D["Front-End Bound：取指译码跟不上 指令供给不足"]
    A --> E["Back-End Bound：执行单元或内存跟不上"]
    E --> F["Memory Bound：等待内存 缓存未命中"]
    E --> G["Core Bound：执行单元不足 依赖链长"]
    F --> H["L1 L2 L3 DRAM 带宽 延迟 细分"]
```

图中：

  - **Retiring** 是"干活"的比例，越接近理想越好（但并不意味着没有优化空间，例如指令数本身太多）。
  - **Bad Speculation**：分支预测错误浪费的工作，对应 `branch-misses`（见 [perf
    stat](0337_Tools_Perf_perfstat.md)）。
  - **Front-End Bound**：指令获取与译码瓶颈（代码太大、指令缓存未命中）。
  - **Back-End Bound** 又分 **Memory Bound**（等数据，最常见）与 **Core
    Bound**（计算资源）。
  - 关键结论：VTune 会**直接指出最大的瓶颈类别并往下细分**（例如 DRAM Bound →
    带宽还是延迟），告诉你该往哪个方向优化，这比单看 IPC
    更有指导性，见 [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)。

典型对应的优化方向：

| 瓶颈                  | 优化方向                                                                               |
| ------------------- | ---------------------------------------------------------------------------------- |
| Memory Bound（DRAM）  | 改善数据局部性、分块（tiling）、减少数据量、预取，NUMA 绑定，见 [内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md) |
| Memory Bound（L1/L2） | 数据结构紧凑、对齐、避免伪共享                                                                    |
| Core Bound          | 向量化（SIMD/AVX）、减少依赖链、改变算法                                                           |
| Bad Speculation     | 减少不可预测分支、排序数据、使用无分支写法                                                              |
| Front-End Bound     | 缩小代码体积、减少过度内联、热点代码布局（PGO）                                                          |

perf 也提供 `perf stat --topdown`，但 VTune 的可视化与往下钻取更完整。

## Threading：并行问题

关注指标：

  - **Wait Time / Spin Time**：线程等待与自旋的时间，高说明同步开销大。
  - **Top Waiting Objects**：哪些锁/同步对象阻塞最多，并给出代码位置。
  - **Parallelism**：同一时间有多少线程真正在运行，与核数对比。

对应概念：[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[线程与
futex](0369_Linux_Kernel_Futex.md)、[off-CPU
分析](0341_Tools_Perf_OffCPU.md)。

## 使用流程

``` mermaid
flowchart TD
    A["perf stat 或 VTune Summary 初判：CPU 受限 还是 等待"] --> B["Hotspots：找最耗时函数"]
    B --> C["对热点函数做 Microarchitecture Exploration 找瓶颈类别"]
    C --> D{"瓶颈"}
    D -->|"Memory Bound"| E["Memory Access 分析 数据布局 NUMA"]
    D -->|"线程等待"| F["Threading 分析 锁与负载均衡"]
    D -->|"Core / FE / BS"| G["向量化 代码布局 分支"]
    E --> H["修改后再采集 对比结果"]
    F --> H
    G --> H
```

图中：

  - 由粗到细：先确认是计算受限还是等待，再定位热点函数，然后用微架构分析确定瓶颈类别并选择专用分析。
  - 每次优化后**再次采集并对比**（VTune 支持两次结果的 Compare），确认效果，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。

## 与 perf 的比较

| 对比    | VTune                     | perf                   |
| ----- | ------------------------- | ---------------------- |
| 界面    | 图形化 GUI + 命令行             | 命令行（TUI）               |
| 微架构分析 | TMA 层层钻取，指引明确             | `--topdown` 基础支持，需自行解读 |
| 平台    | Intel 为主（对 AMD/ARM 功能有限）  | 通用（含 ARM、RISC-V）       |
| 开销    | 取决于分析类型，采样通常低             | 采样低                    |
| 许可    | 免费（oneAPI），闭源             | 开源，内核自带                |
| 适合    | 深入优化 Intel 平台上的计算密集程序、HPC | 日常排查、服务器、跨平台、脚本化       |

## 常见问题

1.  **提示无法使用硬件事件采样**：`perf_event_paranoid` 过严；虚拟机无
    PMU；需要加载采样驱动（`sep`）或使用 perf 模式。
2.  **符号显示 `[Unknown]`**：缺少调试信息或被 strip，保留符号并加 `-g`。
3.  **远程服务器无图形界面**：命令行采集，拷贝结果到本地 GUI，或使用 `vtune-backend` Web 模式。
4.  **采集后程序变慢**：部分分析类型（如 threading、内存访问）开销大，选用轻量的 hotspots；降低采样频率。
5.  **在 AMD 机器上**：VTune 对 AMD 支持有限，建议用 AMD uProf 或 perf。
6.  **和容器使用**：容器内采集需要权限（`--cap-add SYS_ADMIN` 等），见 [Docker
    基础](0295_Linux_Container_Docker.md)。

## 相关文章

  - [perf record 与 report](0338_Tools_Perf_perfrecord.md)
  - [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)
  - [火焰图](0340_Tools_Perf_FlameGraph.md)
  - [USE 方法](0300_Linux_Perf_USE.md)
