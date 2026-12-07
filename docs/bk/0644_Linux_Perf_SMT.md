-----

| Title     | Linux Perf SMT                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:50Z`                               |
| Updated @ | `2026-12-07T03:59:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/644) |

-----

# SMT 超线程影响

**SMT（Simultaneous Multi-Threading，Intel 称 Hyper-Threading）**
让一个物理核同时运行两个硬件线程，共享执行单元、缓存等资源，从而提高利用率。操作系统把它们当作两个"逻辑
CPU"。**对吞吐有益，但对延迟敏感、计算密集与安全场景不一定。**

## 查看

``` bash
lscpu | grep -E 'Thread|Core|Socket|^CPU\(s\)'
# Thread(s) per core: 2
cat /sys/devices/system/cpu/smt/active          # 1 开启
cat /sys/devices/system/cpu/cpu0/topology/thread_siblings_list     # 0,16 说明 CPU0 和 16 是同一物理核
lscpu -e                                         # 每个逻辑 CPU 对应的 CORE
```

## 性能影响

| 负载                 | SMT 影响                   |
| ------------------ | ------------------------ |
| 大量等待（IO、内存延迟、分支错误） | **+15%–30% 吞吐**：兄弟线程填补空闲 |
| 计算密集（AVX、向量、紧循环）   | 几乎无收益，甚至下降：争用同一执行单元      |
| 延迟敏感（低延迟交易、实时）     | **抖动增大**：兄弟线程会干扰缓存与端口    |
| 内存带宽受限（HPC）        | 常无收益，反而竞争缓存              |
| 许可证按核计费            | 注意计费口径                   |

``` mermaid
flowchart LR
    A["物理核"] --> B["硬件线程 0"]
    A --> C["硬件线程 1"]
    B --> D["共享 执行单元 L1 L2 缓存 分支预测器"]
    C --> D
    D --> E["线程 A 等待内存时 线程 B 使用执行单元"]
```

图中：两个线程共享核内资源；一个线程停顿时另一个能使用空闲资源，所以对"经常停顿"的工作负载收益大，对"始终满载"的则收益有限。

## 控制 SMT

``` bash
echo off | sudo tee /sys/devices/system/cpu/smt/control        # 运行时关闭（on|off|forceoff）
# 内核启动参数：nosmt      永久关闭
# 只关闭部分：offline 兄弟线程
echo 0 | sudo tee /sys/devices/system/cpu/cpu16/online
# 绑核避免兄弟冲突：只用每个核的第一个线程
taskset -c 0-7 ./app
```

BIOS 里也可关闭 Hyper-Threading。绑核见
[taskset](0034_Tools_Process_taskset.md)、[isolcpus 与 CPU
隔离](0645_Linux_Perf_isolcpus.md)。

## 调度器相关

  - 调度器知道 SMT 拓扑（sched domain），优先把任务分散到**不同物理核**，再使用兄弟线程，见
    [调度域与负载均衡](0721_Linux_Kernel_SchedDomain.md)。
  - **安全**：L1TF、MDS 等漏洞使同核兄弟线程可能窥探数据，云租户隔离需要考虑关闭 SMT 或 core scheduling，见
    [微码与漏洞缓解的性能影响](0647_Linux_Perf_Mitigations.md)。
  - CPU 使用率：SMT 开启时 100% 的"逻辑 CPU 利用率"并不等于物理核满载。

## 实验方法

``` bash
# 对比 SMT on / off 的吞吐
sysbench cpu --threads=$(nproc) --time=20 run
echo off | sudo tee /sys/devices/system/cpu/smt/control
sysbench cpu --threads=$(nproc) --time=20 run
perf stat -e cycles,instructions,cache-misses ./app           # IPC 变化，见 [perf stat](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
```

## 选择建议

| 场景            | 建议              |
| ------------- | --------------- |
| 通用服务器、Web、数据库 | 开启              |
| 低延迟、实时、HPC    | 关闭或把关键线程绑到独占物理核 |
| 多租户云且不信任租户    | 评估关闭/核调度        |
| 开发机           | 开启              |

## Reference

  - [内核文档：SMT
    控制](https://docs.kernel.org/admin-guide/hw-vuln/index.html)
