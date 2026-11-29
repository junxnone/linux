-----

| Title     | Linux Perf MemoryBandwidth                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:19:55Z`                               |
| Updated @ | `2026-11-29T17:19:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/322) |

-----

# 内存带宽测试

内存带宽（memory
bandwidth）是内存子系统每秒能传输的数据量（GB/s），是**大量顺序访问数据**的程序（科学计算、数据库扫描、视频/AI
推理、`memcpy`）的重要上限。CPU
再快，数据喂不上也只能空等，所以带宽常是真正的瓶颈。测试带宽能验证内存配置是否正确（通道数、频率）、NUMA
布局是否合理。

## 理论带宽

DDR 内存的峰值带宽由频率、位宽和通道数决定：

$$ B\_{\\text{peak}} = f\_{\\text{MT/s}} \\times W\_{\\text{bytes}}
\\times N\_{\\text{channel}} $$

其中：

  - $f\_{\\text{MT/s}}$：内存传输速率，单位 MT/s（百万次传输每秒），如 DDR4-3200 为 3200
    MT/s（注意不是 MHz）。
  - $W\_{\\text{bytes}}$：每个通道的数据位宽，DDR4/DDR5 通道通常 64 位 = 8 字节（DDR5 每条
    DIMM 是两个 32 位子通道，总宽度相同）。
  - $N\_{\\text{channel}}$：同时工作的内存通道数。

例：DDR4-3200、双通道：$3200 \\times 8 \\times 2 = 51200$ MB/s ≈ **51.2
GB/s**。实际可达到的带宽通常是理论值的
**70%–90%**。**只插一条内存会变成单通道，带宽减半**——这是最常见的配置错误，见
[dmidecode](0283_Tools_OS_dmidecode.md) 检查插槽。

## 带宽、延迟与并发

``` mermaid
flowchart LR
    C["多个核心并发发起内存请求"] --> M["内存控制器 多通道"]
    M --> D["DRAM 芯片"]
    D -->|"延迟约 80–100 ns"| M
    M -->|"带宽 GB/s"| C
```

图中：

  - **延迟**是单个请求往返的时间；**带宽**是单位时间能搬运的总量。要打满带宽，需要**足够多的并发请求**（多核、多线程、预取）同时在途，见
    [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md) 中的 Little 定律。
  - 单个核心通常打不满整机带宽（受限于单核的并发请求数），需要多线程才能测出系统峰值。
  - 关键结论：测试要区分**单线程带宽**与**全机带宽**，以及**带宽**与**延迟**两个维度。

## 工具一：STREAM

STREAM 是最经典的内存带宽基准，测量四种简单向量操作的持续带宽：

| 操作    | 含义                                  |
| ----- | ----------------------------------- |
| Copy  | `c[i] = a[i]`                       |
| Scale | `b[i] = q * c[i]`                   |
| Add   | `c[i] = a[i] + b[i]`                |
| Triad | `a[i] = b[i] + q * c[i]`（最常引用，代表性强） |

``` bash
wget https://www.cs.virginia.edu/stream/FTP/Code/stream.c       # 下载，见 wget 文章
gcc -O3 -fopenmp -march=native -DSTREAM_ARRAY_SIZE=200000000 -DNTIMES=20 stream.c -o stream
OMP_NUM_THREADS=$(nproc) ./stream
```

其中：

  - `STREAM_ARRAY_SIZE`：数组元素数，必须**远大于最后一级缓存**（建议至少是 L3 的 4
    倍），否则测的是缓存而不是内存；见 [CPU 缓存与 perf
    计数器](0315_Linux_Perf_CPUCache.md)。
  - `-fopenmp` 与 `OMP_NUM_THREADS`：多线程并发；线程数从 1 逐步增加，观察带宽何时饱和。
  - `-march=native -O3`：开启向量化。

输出：

``` text
Function    Best Rate MB/s  Avg time   Min time   Max time
Copy:           41000.5     0.039      0.039      0.040
Triad:          43800.2     0.055      0.055      0.056
```

`Best Rate` 就是该操作的最大带宽（MB/s）。把它与理论值对比，就知道是否达到合理水平。编译见 [gcc 与
make](0242_Tools_gcc.md)。

## 工具二：Intel MLC（Memory Latency Checker）

``` bash
sudo ./mlc                              # 默认：空闲延迟矩阵 + 带宽矩阵（NUMA 各节点之间）
sudo ./mlc --bandwidth_matrix           # 各 NUMA 节点间的带宽
sudo ./mlc --latency_matrix             # 各节点间的访问延迟
sudo ./mlc --loaded_latency             # 带负载时的延迟（带宽与延迟的曲线）
sudo ./mlc --max_bandwidth              # 不同读写比例下的峰值带宽
```

MLC 不仅测带宽，还测**延迟**以及**负载下的延迟变化**，输出 NUMA 矩阵能直观显示"本地 vs 远端"访问的差异：

``` text
Measuring Memory Bandwidths between nodes
Numa node         0         1
       0     95000.0   42000.0
       1     42000.0   95000.0
```

对角线是**本地**访问，非对角线是\*\*跨节点（远端）\*\*访问，通常低一半以上。见
[NUMA](0388_Linux_Kernel_Memory_NUMA.md)。

## 工具三：sysbench / 简单手段

``` bash
sysbench memory --memory-block-size=1M --memory-total-size=50G --threads=$(nproc) run     # 见 sysbench 文章
sysbench memory --memory-oper=read --memory-access-mode=seq run
dd if=/dev/zero of=/dev/null bs=1M count=20000                            # 粗略测 memcpy（受内核实现影响）
```

`dd` 的结果受单线程与内核拷贝路径限制，只作粗略对比，不能代表峰值带宽。

## NUMA 与绑定

多路服务器上，每个 CPU 插槽有自己的本地内存：

``` bash
numactl --hardware                              # 查看 NUMA 拓扑与各节点内存
numactl --cpunodebind=0 --membind=0 ./stream    # 本地：CPU 与内存都在节点 0
numactl --cpunodebind=0 --membind=1 ./stream    # 远端：CPU 在节点 0 访问节点 1 的内存
numactl --interleave=all ./stream               # 内存交错分布
taskset -c 0-7 ./stream                         # 绑定到特定核，见 taskset 文章
```

对比三次的带宽，就能量化 NUMA 惩罚。优化方法：让线程和它的数据在同一节点，见 [CPU 亲和与 NUMA
调度](0375_Linux_Kernel_Sched_Affinity.md)、[taskset](0034_Tools_Process_taskset.md)。

## 结果解读

``` mermaid
flowchart TD
    A["STREAM Triad 带宽"] --> B{"与理论值比较"}
    B -->|"约 70–90%"| C["正常"]
    B -->|"约 50%"| D["可能只有单通道 检查内存插法 dmidecode"]
    B -->|"很低"| E["频率被降低 / XMP 未开 / 混插不同规格 / NUMA 跨节点 / 线程不足 / 省电模式"]
```

图中：

  - 约一半的理论值是**少一个通道**的典型信号；其他常见原因还有内存运行频率低于标称（见 `dmidecode -t memory` 的
    `Configured Memory Speed`）、BIOS 未开启 XMP/EXPO、线程数不足、数组太小仍在缓存内、虚拟机限制。
  - 频率与功耗状态影响也很大，见 [turbostat](0314_Tools_OS_turbostat.md)。

## 测试注意事项

1.  **数组远大于缓存**，否则测到的是缓存带宽。
2.  **预热并多次运行取最好/平均**，见 [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。
3.  **固定 CPU 频率与 governor**，关闭其他负载。
4.  **绑定线程**到物理核，必要时关闭超线程以观察差别。
5.  **虚拟机**中结果受宿主机与 NUMA 配置影响；与物理机比较需谨慎。
6.  要区分 **读、写、读写混合**：写带宽通常低于读，且写分配会引入额外读流量（可用非临时存储 `-DUSE_NT`/`nt-store`
    优化）。

## 带宽不足的优化方向

| 手段        | 说明                                                           |
| --------- | ------------------------------------------------------------ |
| 增加通道/提高频率 | 插满通道、同规格内存，开启 XMP                                            |
| 减少内存流量    | 压缩数据、缓存分块（tiling）、减小数据类型（float32 → float16）                  |
| 提高局部性     | 数据布局（SoA）、循环合并，让数据在缓存内多次复用                                   |
| NUMA 感知   | 数据放本地节点，线程绑核                                                 |
| 大页        | 减少 TLB 未命中，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md) |
| 预取/向量化    | 让硬件更好地并发                                                     |

## 常见问题

1.  **STREAM 结果远低于理论值**：见上图的排查；先确认通道数与频率。
2.  **多线程反而更慢**：线程过多导致争抢/跨节点；用 `numactl` 绑定，线程数不超过核数。
3.  **虚拟机里结果波动大**：邻居干扰；多次取平均。
4.  **想测延迟而不是带宽**：用 MLC 的 `--idle_latency`，或 `lat_mem_rd`（lmbench）。
5.  **不同工具结果不一致**：访问模式、读写比例、编译选项不同，以同一工具做对比。

## 相关文章

  - [Benchmark](0129_Tools_Benchmark.md)
  - [lscpu lsmem
    lsblk](0281_Tools_OS_lscpu.md)、[dmidecode](0283_Tools_OS_dmidecode.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
  - [NUMA](0388_Linux_Kernel_Memory_NUMA.md)
