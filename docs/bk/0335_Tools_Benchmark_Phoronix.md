-----

| Title     | Tools Benchmark Phoronix                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:27:04Z`                               |
| Updated @ | `2026-11-29T17:27:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/335) |

-----

# Phoronix Test Suite

Phoronix Test Suite（PTS）是一个**开源的、自动化的基准测试平台**：提供数百个测试配置（profile），涵盖
CPU、内存、磁盘、图形、编译、压缩、数据库、Web 服务器、AI 推理等，能**自动下载、编译、运行**测试，输出规范的结果，并可在
[OpenBenchmarking.org](https://openbenchmarking.org)
与全球其他机器的结果对比。适合做**系统整体的综合评测、版本回归对比和硬件选型**。

## 特点

| 特点    | 说明                                     |
| ----- | -------------------------------------- |
| 开箱即用  | 一条命令自动处理依赖、下载测试数据、编译、运行、收集结果           |
| 覆盖广   | 系统、处理器、内存、磁盘、图形、网络、AI、科学计算等            |
| 可比较   | 结果带完整系统信息，可上传到 OpenBenchmarking.org 对比 |
| 可重复   | 自动多次运行并计算标准差，保证统计意义                    |
| 支持自动化 | 批处理模式、无人值守、定时测试、持续集成                   |
| 输出丰富  | 终端、HTML、PDF、JSON、CSV 与图表               |

## 安装

``` bash
sudo apt install phoronix-test-suite          # 或从官网下载 deb/tar 包
phoronix-test-suite version
phoronix-test-suite                            # 首次运行会询问是否上传结果与匿名数据等设置
```

PTS 基于 PHP 命令行运行，会自动安装所需依赖；测试可能需要编译器等构建工具，见 [gcc 与
make](0242_Tools_gcc.md)。

## 基本使用

``` bash
phoronix-test-suite list-available-tests              # 可用测试
phoronix-test-suite list-available-suites             # 测试套件（多个测试的集合）
phoronix-test-suite info pts/compress-7zip            # 测试详情
phoronix-test-suite install pts/compress-7zip         # 下载并安装某个测试
phoronix-test-suite run pts/compress-7zip             # 运行（会提示选择选项与结果名）
phoronix-test-suite benchmark pts/sysbench            # 安装 + 运行
phoronix-test-suite system-info                       # 系统信息
phoronix-test-suite sensors                           # 传感器（温度、频率等）
phoronix-test-suite result-file-to-text my-result     # 查看结果
phoronix-test-suite list-saved-results
```

常见套件：

| 套件                | 内容                |
| ----------------- | ----------------- |
| `pts/cpu`         | 综合 CPU 测试         |
| `pts/memory`      | 内存带宽/延迟           |
| `pts/disk`        | 磁盘性能              |
| `pts/server`      | 服务器负载（数据库、Web、压缩） |
| `pts/workstation` | 工作站负载（渲染、编译）      |
| `pts/compression` | 压缩算法              |
| `pts/kernel`      | 内核/系统相关           |

示例测试：`compress-7zip`（7-Zip 压缩，见
[7z](0128_Tools_File_Archiver_7z.md)）、`build-linux-kernel`（编译内核的耗时）、`sysbench`、`fio`（磁盘，见
[fio](0327_Tools_Benchmark_fio.md)）、`stream`（内存带宽，见
[内存带宽测试](0322_Linux_Perf_MemoryBandwidth.md)）、`pgbench`（PostgreSQL）、`nginx`、`openssl`、`x264`
等。**很多 PTS 测试底层就是这些经典工具**。

## 测试流程

``` mermaid
flowchart TD
    A["选择测试 或 套件"] --> B["install：下载源码与数据 编译 配置"]
    B --> C["run：按选项运行 多次迭代"]
    C --> D["计算平均值 与 标准差，若波动大则自动增加运行次数"]
    D --> E["保存结果文件 附带系统信息"]
    E --> F["导出 HTML 报告 或 上传 OpenBenchmarking.org 对比"]
```

图中：

  - PTS 把"准备环境 → 运行 → 统计 → 报告"自动化，用户只需选择测试。
  - 第 D 步体现其统计严谨性：PTS 监视结果的**标准差**，波动过大会自动追加运行次数，直到结果稳定或达到上限。
  - 结果文件包含完整硬件/软件环境，因此不同机器、不同时间的结果才具有可比性，对应
    [基线与对比](0303_Linux_Perf_Baseline.md) 的思想。

## 对比结果

``` bash
phoronix-test-suite run pts/compress-7zip              # 保存为结果名 "before-update"
# 升级内核/修改参数之后，用不同的结果名再次运行
phoronix-test-suite merge-results before-update after-update     # 合并两个结果
phoronix-test-suite result-file-to-text after-update
phoronix-test-suite result-file-to-pdf after-update
phoronix-test-suite result-file-to-html after-update
```

典型场景：

| 场景                   | 做法                                |
| -------------------- | --------------------------------- |
| 内核/驱动升级前后对比          | 同一套测试各跑一次，合并结果看百分比变化              |
| 比较不同发行版 / 编译器 / 文件系统 | 分别运行，合并展示                         |
| 云主机规格选型              | 在候选规格上运行同样的套件                     |
| 检测硬件退化/性能回归          | 定期自动运行并保存历史                       |
| 对比公共数据               | 在 OpenBenchmarking.org 上比对相似硬件的结果 |

## 批处理与自动化

``` bash
phoronix-test-suite batch-setup                        # 配置批处理模式：是否保存结果、是否上传、是否使用默认选项
export TEST_RESULTS_NAME="kernel-6.8-run1"
export TEST_RESULTS_IDENTIFIER="server-a"
export TEST_RESULTS_DESCRIPTION="Ubuntu 24.04 kernel 6.8"
phoronix-test-suite batch-benchmark pts/openssl pts/compress-7zip      # 无人值守运行
```

环境变量用法见 [环境变量与 PATH](0202_Tools_Shell_Env.md)；可放入
[crontab](0071_Tools_TaskSchedule_crontab.md) 或 [systemd
timer](0253_Tools_TaskSchedule_SystemdTimer.md) 定期运行，把历史结果归档，作为性能趋势的基线。

## 使用建议

1.  **记录环境**：PTS 自动记录硬件与软件，但还应注明关键变量（电源策略、频率 governor、是否开启睿频、虚拟机/裸机），见
    [turbostat](0314_Tools_OS_turbostat.md)。
2.  **保持系统安静**：测试期间不要运行其他任务，关闭桌面特效与自动更新。
3.  **多次运行**：让 PTS 自己控制次数，也可 `FORCE_TIMES_TO_RUN=3` 指定。
4.  **选合适的测试**：与你的实际负载相近的测试才有参考价值；综合评分不代表你的业务表现。
5.  **注意磁盘空间**：部分测试下载的数据与编译产物很大（数 GB 到数十 GB），测试目录可用
    `PTS_USER_PATH_OVERRIDE`，监控见 [du df](0226_Tools_File_DiskUsage.md)。
6.  **谨慎处理上传**：上传到 OpenBenchmarking.org 会公开系统硬件信息；内网环境可关闭。

## 与其他工具的关系

| 工具                                                                                                                                                                  | 关系                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| [sysbench](0333_Tools_Benchmark_sysbench.md)、[fio](0327_Tools_Benchmark_fio.md)、[iperf](0330_Tools_Networks_iperf.md)、[stress-ng](0334_Tools_Benchmark_stressng.md) | 单项专用工具，PTS 的许多测试封装了它们  |
| `Geekbench`、`SPEC CPU`                                                                                                                                              | 其他综合评分，SPEC 是行业标准但商业授权 |
| 业务压测（JMeter、wrk、k6）                                                                                                                                                 | 贴近真实业务，最终验证应以此为准       |
| [Benchmark](0129_Tools_Benchmark.md)                                                                                                                                | 本站对基准测试工具的总览           |

## 常见问题

1.  **安装测试失败（缺依赖）**：PTS 会提示缺少的包，按提示 `apt install`；或使用
    `phoronix-test-suite install-dependencies pts/xxx`。
2.  **测试运行很久**：套件包含大量测试，先选单个测试；可按需限制。
3.  **结果波动大**：系统不安静、热降频、云主机邻居；见
    [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。
4.  **想自定义测试**：PTS 支持自定义 test profile（XML + 脚本）。
5.  **无网络环境**：先在联网机器下载测试包（`phoronix-test-suite
    make-download-cache`），再离线安装。

## 相关文章

  - [Benchmark](0129_Tools_Benchmark.md)
  - [基准测试的注意事项](0336_Tools_Benchmark_Notes.md)
  - [基线与对比](0303_Linux_Perf_Baseline.md)
  - [sysbench](0333_Tools_Benchmark_sysbench.md)
