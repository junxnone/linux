-----

| Title     | Linux Perf GeekbenchSPEC                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:52Z`                               |
| Updated @ | `2026-12-06T03:29:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/673) |

-----

# Geekbench 与 SPEC CPU

综合性 CPU 基准测试用于跨平台、跨代**比较 CPU 性能**。**Geekbench** 简单快速，适合初步对比；**SPEC CPU**
是行业标准，方法严谨，用于服务器采购和学术研究。

## 对比

| 项目   | Geekbench               | SPEC CPU 2017                        |
| ---- | ----------------------- | ------------------------------------ |
| 运行时间 | 几分钟                     | 数小时                                  |
| 负载   | 短小的合成/应用片段（加密、压缩、图像、ML） | 真实应用（编译器、压缩、物理仿真、AI）                 |
| 结果   | 单核分 / 多核分               | SPECrate（吞吐）/ SPECspeed（单任务）× Int/FP |
| 成本   | 免费版（上传结果公开），Pro 收费      | 商业授权                                 |
| 可复现性 | 一般                      | 严格的运行规则与披露（编译器、选项）                   |
| 适合   | 快速比较手机、PC、服务器           | 服务器选型、研究                             |

## Geekbench

``` bash
wget https://cdn.geekbench.com/Geekbench-6.x-Linux.tar.gz
tar xf Geekbench-*.tar.gz && cd Geekbench-*
./geekbench6                         # 运行并上传结果到浏览器查看（免费版）
./geekbench6 --cpu --no-upload       # Pro 版才能不上传
```

测试结果受 **governor、温度降频、后台进程**影响，应固定条件，见 [CPU governor
调优](0646_Linux_Perf_Governor.md)。

## SPEC CPU 2017 运行概念

``` bash
# 需购买授权与安装
source shrc
runcpu --config=gcc.cfg --iterations=3 --tune=base intrate     # SPECrate Integer
runcpu --config=gcc.cfg --threads=32 fpspeed
```

| 套件                     | 含义                            |
| ---------------------- | ----------------------------- |
| `intrate` / `fprate`   | 同时运行 N 份拷贝，衡量**吞吐**（多核/多路服务器） |
| `intspeed` / `fpspeed` | 单任务，OpenMP 多线程，衡量**速度**       |
| base / peak            | 保守统一编译选项 / 允许逐程序优化            |

结果为相对基准机的几何平均比值，越高越好。

## 轻量替代与专项

``` bash
sysbench cpu --threads=$(nproc) run         # 见 [sysbench](0333_Tools_Benchmark_sysbench.md)
stress-ng --cpu 0 --cpu-method matrixprod --metrics -t 30     # 见 [stress-ng](0334_Tools_Benchmark_stressng.md)
openssl speed -multi $(nproc) aes-256-gcm   # 加密吞吐
7z b                                         # 7-zip 内置基准
phoronix-test-suite benchmark pts/build-linux-kernel          # 见 [Phoronix Test Suite](0335_Tools_Benchmark_Phoronix.md)
```

## 如何正确使用结果

``` mermaid
flowchart TD
    A["要比较 CPU 性能"] --> B{"目标"}
    B -->|大致档位| C["Geekbench 单核 多核"]
    B -->|服务器采购| D["SPECrate 与 业务负载实测"]
    B -->|你的应用| E["用自己的负载 或 贴近的开源基准"]
    C --> F["注意 频率 温度 内存 散热 编译器"]
    D --> F
    E --> F
```

图中：综合基准反映的是**通用能力**；最终决策应以**你的真实负载**为准，因为缓存大小、内存带宽、指令集（AVX-512、AMX）对不同应用影响不同。

## 注意事项

  - 比较时对齐：同样的**操作系统/编译器/内核**、同样的内存配置、同样的电源策略。
  - 虚拟机与容器：vCPU 与宿主绑定、超配会影响结果。
  - 笔记本/手机的**短时睿频**会高估持续性能：看多次/长时间的成绩。
  - 参考 [基准测试的注意事项](0336_Tools_Benchmark_Notes.md) 与
    [性能回归测试](0638_Linux_Perf_Regression.md)。

## Reference

  - [Geekbench](https://www.geekbench.com/)
  - [SPEC CPU 2017](https://www.spec.org/cpu2017/)
