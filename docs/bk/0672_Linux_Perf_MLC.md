-----

| Title     | Linux Perf MLC                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:45Z`                               |
| Updated @ | `2026-12-06T03:29:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/672) |

-----

# MLC 内存延迟

**Intel MLC（Memory Latency Checker）** 测量**内存延迟、带宽**，包括 NUMA
节点间的延迟矩阵与带宽矩阵，以及不同读写比例、负载下的"延迟-带宽曲线"。用于验证服务器内存配置（通道数、频率）、NUMA
拓扑与性能。

## 使用

``` bash
# 官网下载 mlc（仅限 Linux/Windows x86），需要 root 与 msr、hugepages
sudo modprobe msr
sudo ./mlc                              # 完整默认测试
sudo ./mlc --idle_latency               # 空闲延迟矩阵（ns）
sudo ./mlc --peak_injection_bandwidth   # 各读写比例下的峰值带宽
sudo ./mlc --max_bandwidth              # 最大带宽
sudo ./mlc --loaded_latency             # 加载延迟曲线
sudo ./mlc --bandwidth_matrix           # NUMA 节点间带宽矩阵
sudo ./mlc --latency_matrix
```

## 输出示例

``` text
Measuring idle latencies (in ns)...
Numa node        0       1
       0      82.1   139.4
       1     138.9    81.7
```

| 读法   | 含义                              |
| ---- | ------------------------------- |
| 对角线  | 本地节点访问延迟（约 80–100ns，现代 DDR5 更高） |
| 非对角线 | 远端节点（跨 UPI/xGMI），通常高 1.5–2 倍    |

## 延迟-带宽曲线

``` mermaid
flowchart LR
    A["低负载 延迟 约等于 空闲延迟"] --> B["负载增加 带宽上升 延迟小幅增加"]
    B --> C["接近饱和 带宽平台 延迟急剧上升"]
    C --> D["队列延迟 与 Little 定律 相符"]
```

图中：内存系统在接近峰值带宽时延迟陡增（类似排队系统，见 [Little
定律与排队论](0636_Linux_Perf_LittleLaw.md)），所以实际应用往往在远低于峰值的带宽下已受延迟影响。

## 应用

| 场景                      | 方法                                                           |
| ----------------------- | ------------------------------------------------------------ |
| 验证内存配置                  | 带宽是否接近理论值：通道数 × 频率 × 8B；少插条/没插满通道会明显偏低                       |
| NUMA 拓扑                 | 延迟矩阵确认远端惩罚，见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md) |
| 子 NUMA 簇（SNC）/ NPS 设置效果 | 对比 BIOS 设置                                                   |
| 比较不同平台                  | 同样参数运行                                                       |
| CXL 内存延迟                | 显示 CXL 节点延迟，见 CXL 内存                                         |
| 容量规划                    | 内存带宽受限应用的上限                                                  |

## 其他内存基准

| 工具                                 | 特点                                                                                                    |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **STREAM**                         | 经典带宽基准（copy/scale/add/triad），见 [内存带宽测试](https://junxnone.github.io/xwiki/#/0407_Hardware_Perf_STREAM) |
| **lmbench** (`lat_mem_rd`)         | 内存层次延迟曲线                                                                                              |
| `perf mem`、`pcm-memory`（Intel PCM） | 运行时带宽监控                                                                                               |
| `sysbench memory`                  | 简易                                                                                                    |

## 测试注意

  - 需要**关闭节能**、固定频率（governor `performance`），见 [CPU governor
    调优](0646_Linux_Perf_Governor.md)。
  - 关闭 THP 或使用大页以排除 TLB 影响，见 [THP 与 HugePages
    调优](0652_Linux_Perf_THP.md)。
  - 隔离干扰进程，多次运行取均值，见 [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。
  - 虚拟机内结果受宿主与 vCPU 绑定影响，不具参考性。

## Reference

  - [Intel
    MLC](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html)
