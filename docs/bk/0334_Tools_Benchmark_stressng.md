-----

| Title     | Tools Benchmark stressng                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:26:59Z`                               |
| Updated @ | `2026-11-29T17:26:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/334) |

-----

# stress-ng

stress-ng 是**系统压力测试**工具：用数百种"压力源（stressor）"对
CPU、内存、磁盘、网络、内核接口等施加负载，用来验证系统在高压下的**稳定性、散热、供电、容错**，复现性能问题，测试监控与告警，或检验
cgroup 限制是否生效。与
[sysbench](0333_Tools_Benchmark_sysbench.md)、[fio](0327_Tools_Benchmark_fio.md)
这类以"测出分数"为目的的基准测试不同，stress-ng 重点是**把系统压到极限，看它会不会出问题**。

## 安装与基本用法

``` bash
sudo apt install stress-ng
stress-ng --cpu 4 --timeout 60s                    # 4 个 CPU 压力进程，持续 60 秒
stress-ng --cpu 0 --timeout 60s --metrics-brief    # --cpu 0：自动使用全部核；输出简要指标
stress-ng --vm 2 --vm-bytes 80% --timeout 60s      # 2 个内存压力进程，各占用 80% 内存（总量见下）
stress-ng --hdd 2 --hdd-bytes 1G --timeout 60s     # 磁盘读写压力
stress-ng --io 4 --timeout 60s                     # 反复 sync 的 I/O 压力
stress-ng --sock 4 --timeout 60s                   # 套接字压力
stress-ng --class cpu --sequential 4 --timeout 30s    # 依次运行 cpu 类的全部压力源
stress-ng --all 1 --timeout 60s                    # 每种压力源各 1 个（极端压力，谨慎）
stress-ng --verify ...                             # 验证计算结果，发现因硬件不稳定产生的错误
```

## 常用压力源

| 压力源                                     | 作用                            | 适合验证                                                              |
| --------------------------------------- | ----------------------------- | ----------------------------------------------------------------- |
| `--cpu N`                               | CPU 密集计算（多种算法，`--cpu-method`） | 散热、功耗墙、降频，见 [turbostat](0314_Tools_OS_turbostat.md)               |
| `--cpu-load P`                          | 把每个 CPU 进程的占用控制在 P%（0–100）    | 制造指定的 CPU 使用率                                                     |
| `--vm N`                                | 反复分配、写入、校验匿名内存                | 内存容量、内存条稳定性，OOM 行为，见 [OOM 分析](0320_Linux_Perf_OOM.md)             |
| `--vm-bytes`                            | 每个进程占用内存大小（可用 `%` 表示占总内存比例）   | 控制压力强度                                                            |
| `--hdd N` / `--hdd-opts`                | 文件读写                          | 磁盘与文件系统稳定性，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)          |
| `--io N`                                | 持续 `sync()`，制造 I/O 等待         | 观察 `iowait`                                                       |
| `--cache N`                             | 对 CPU 缓存施压                    | 缓存相关问题，见 [CPU 缓存与 perf 计数器](0315_Linux_Perf_CPUCache.md)          |
| `--matrix N` / `--fp` / `--int`         | 数值/向量运算                       | 浮点单元压力                                                            |
| `--sock N`                              | 套接字连接与收发                      | 网络栈                                                               |
| `--switch N` / `--pipe N` / `--futex N` | 上下文切换、管道、futex                | 调度与同步，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)                 |
| `--fork N` / `--pthread N`              | 频繁创建进程/线程                     | 进程数/线程数上限，见 [fork exec clone](0368_Linux_Kernel_ForkExecClone.md) |
| `--sigq`、`--timer`、`--clock` 等          | 内核接口                          | 内核稳定性                                                             |

`stress-ng --stressors` 或 `stress-ng --help`
列出全部，常见分类：`cpu`、`memory`、`io`、`network`、`scheduler`、`pipe`、`device`、`filesystem`、`os`。

## 典型用法场景

``` mermaid
flowchart TD
    A["使用 stress-ng 的目的"] --> B["硬件稳定性 烧机"]
    A --> C["性能问题复现"]
    A --> D["测试监控与告警"]
    A --> E["验证资源限制 cgroup"]
    B --> B1["--cpu 0 --vm 2 --verify 长时间 配合 sensors dmesg"]
    C --> C1["模拟 CPU 满载 内存压力 I/O 等待 再观察应用表现"]
    D --> D1["制造 80% 90% 的指定使用率 看告警是否触发"]
    E --> E1["在 cgroup 内运行 看是否被限流 OOM"]
```

图中：

  - 压力测试的几类典型目的：**烧机**（新机器上线前的稳定性验证）、**复现问题**、**监控验证**、**限制验证**，每种对应不同的参数组合。
  - 烧机时务必同时监控温度、日志与硬件错误，才有意义。

### 1\. 新服务器烧机

``` bash
stress-ng --cpu 0 --cpu-method matrixprod --vm 2 --vm-bytes 75% --hdd 1 --verify --timeout 4h --metrics-brief &
watch -n 5 'sensors | grep -E "Package|Core 0"; dmesg -T | tail -3'      # 观察温度与内核报错，见 sensors 与 dmesg 文章
```

  - 检查有无降频（`turbostat` 看 `Bzy_MHz`）、过热关机、内核 MCE/EDAC 内存错误、`--verify`
    报告的校验失败。
  - 内存稳定性问题常表现为 `--vm --verify` 出现 `bad checksum` 等错误；更严格可用专用的
    memtest86+。

### 2\. 复现 CPU/内存/IO 压力下的应用行为

``` bash
stress-ng --cpu 8 --cpu-load 70 --timeout 10m        # 8 个进程，每个约 70% 的 CPU
stress-ng --vm 1 --vm-bytes 4G --vm-hang 0 --timeout 5m     # 占住 4G 内存不释放
stress-ng --hdd 4 --hdd-ops 1000000 --timeout 5m
```

同时观察应用延迟（见
[延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)）、[vmstat](0307_Tools_OS_vmstat.md)、[pidstat](0309_Tools_OS_pidstat.md)
看资源争用如何影响应用。

### 3\. 验证 cgroup 限制

``` bash
sudo systemd-run --scope -p MemoryMax=500M -p CPUQuota=50% \
     stress-ng --vm 1 --vm-bytes 800M --cpu 2 --timeout 30s
journalctl -k | tail                                  # 看 cgroup OOM 记录，见 cgroup 内存限制
systemd-cgtop                                          # 观察该 scope 实际使用
```

确认限制确实生效、被限流或被 OOM Kill，见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)、[cgroup CPU
控制](0376_Linux_Kernel_Sched_cgroupCPU.md)、[OOM
分析](0320_Linux_Perf_OOM.md)。

## 输出指标

``` bash
stress-ng --cpu 4 --timeout 30s --metrics-brief
```

``` text
stressor       bogo ops real time  usr time  sys time   bogo ops/s     bogo ops/s
                          (secs)    (secs)    (secs)   (real time) (usr+sys time)
cpu              120344     30.00    119.80      0.05      4011.47        1004.34
```

| 列                        | 含义                                     |
| ------------------------ | -------------------------------------- |
| `bogo ops`               | "伪操作数"：每个压力源自定义的操作计数，**不同压力源间不可比**     |
| `real time`              | 实际运行时间                                 |
| `usr time` / `sys time`  | 用户态 / 内核态 CPU 时间总和（4 个进程，所以约 4 × 30 s） |
| `bogo ops/s (real time)` | 按真实时间折算的速率                             |

注意："bogo ops"不是标准性能单位，只适合同一台机器、同一压力源下**前后对比**，不能用来跨机器比较性能（跨机器比较请用
sysbench 等）。

## 安全使用注意

1.  **会真的把系统压到卡死**：`--vm` 占用大量内存可能触发 OOM 杀死其他进程（包括 sshd）；在远程服务器上先保守（如
    `--vm-bytes 50%`），并保证有带外管理，必要时设置内存上限（`systemd-run -p MemoryMax=`）。
2.  **磁盘压力会产生大量写入**：对 SSD 有磨损，对生产盘慎用；指定测试目录 `--temp-path
    /data/stress`，并保证有足够空间。
3.  **不要在生产系统上运行**未经评估的压力测试，应在维护窗口或测试环境。
4.  **与监控联动**：压测时应同时看温度、日志和硬件事件，否则无法发现问题，见 [sensors
    温度](0284_Tools_OS_sensors.md)、[dmesg](0277_Tools_OS_dmesg.md)。
5.  **清理**：测试结束后确认没有遗留进程（`pgrep stress-ng`）和临时文件。

## 与其他工具的区别

| 工具                                           | 定位                         |
| -------------------------------------------- | -------------------------- |
| stress-ng                                    | **施压**：把系统推到极限看稳定性，制造特定压力  |
| [sysbench](0333_Tools_Benchmark_sysbench.md) | **测分**：CPU/内存/磁盘/数据库基准，可比较 |
| [fio](0327_Tools_Benchmark_fio.md)           | **磁盘 I/O 精确基准**            |
| [iperf](0330_Tools_Networks_iperf.md)        | 网络吞吐                       |
| memtest86+                                   | 离线内存检测，最彻底                 |
| `stress`（旧）                                  | stress-ng 的前身，功能少          |

## 常见问题

1.  **`--cpu 0` 到底用几个进程**：等于在线 CPU 数（`nproc`）。
2.  **内存压力没有达到预期**：`--vm-bytes` 是**每个进程**的量，总量 = N × bytes；用 `%`
    更直观；容器内受 cgroup 限制。
3.  **CPU 占用没有到 100%**：压力源受限于瓶颈（如 `--hdd` 等待 I/O），或设置了 `--cpu-load`。
4.  **测试时机器突然失联**：内存压力过大触发 OOM/卡死，下次降低强度，见 [OOM
    分析](0320_Linux_Perf_OOM.md)。
5.  **结果不可比**：bogo ops 不通用，只做前后对比。

## 相关文章

  - [Benchmark](0129_Tools_Benchmark.md)
  - [sysbench](0333_Tools_Benchmark_sysbench.md)
  - [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)
  - [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)
