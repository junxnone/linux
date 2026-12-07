-----

| Title     | Linux Perf RDT                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:18Z`                               |
| Updated @ | `2026-12-07T03:59:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/648) |

-----

# Intel RDT 缓存分配

**Intel RDT（Resource Director Technology）** 让软件**监控和分配** CPU
共享资源：**最后一级缓存（L3）容量、内存带宽**。目的是解决**吵闹邻居**问题：一个任务大量占用
L3 和内存带宽，使同机其他延迟敏感任务变慢。AMD 有对应的 **QoS（PQoS）**，ARM 为 MPAM。内核统一接口叫
**resctrl**。

## 功能

| 功能                          | 缩写  | 说明                          |
| --------------------------- | --- | --------------------------- |
| Cache Monitoring            | CMT | 监控各任务的 L3 占用                |
| Memory Bandwidth Monitoring | MBM | 监控各任务的内存带宽                  |
| Cache Allocation            | CAT | 给不同任务分配 L3 的**路（way）**，隔离缓存 |
| Memory Bandwidth Allocation | MBA | 限制带宽                        |
| Code/Data Prioritization    | CDP | 把指令与数据缓存分开分配                |

## 检查与启用

``` bash
grep -o -E 'cat_l3|cdp_l3|mba|cqm_llc|cqm_mbm_total' /proc/cpuinfo | sort -u
lscpu | grep -i 'L3'
sudo mount -t resctrl resctrl /sys/fs/resctrl
cat /sys/fs/resctrl/info/L3/cbm_mask          # 例如 fffff，20 路
cat /sys/fs/resctrl/info/L3/num_closids       # 可用 CLOS（资源组）数量
cat /sys/fs/resctrl/schemata                  # 当前分配
# 启动参数（需要时）：rdt=cmt,mbmtotal,mbmlocal,l3cat,mba
```

## 使用：创建资源组

``` bash
cd /sys/fs/resctrl
sudo mkdir rt noisy
# 给延迟敏感组独占 L3 的低 8 路，噪声组使用高 4 路；L3 缓存 id 0（socket 0）
echo "L3:0=0000ff" | sudo tee rt/schemata
echo "L3:0=00f000" | sudo tee noisy/schemata
echo "MB:0=50"      | sudo tee noisy/schemata       # 限制噪声组内存带宽为 50%
echo <PID> | sudo tee rt/tasks                      # 绑定进程
echo 0-3 | sudo tee rt/cpus_list                    # 或绑定 CPU 集合
cat rt/mon_data/mon_L3_00/llc_occupancy             # 该组 L3 占用（字节）
cat rt/mon_data/mon_L3_00/mbm_total_bytes           # 带宽计数
```

`schemata` 的位图表示 L3 的 way，**必须是连续的位**，不同组可以重叠或不重叠。

## 原理

``` mermaid
flowchart LR
    A["任务 或 CPU"] --> B["关联到 CLOS 资源类 PQR_ASSOC"]
    B --> C["CLOS 对应 L3 位掩码 CBM"]
    C --> D["缓存只能替换掩码允许的 way"]
    B --> E["CLOS 对应 带宽 MBA 限速"]
    D --> F["噪声任务无法挤占 关键任务的缓存"]
```

图中：每个资源组对应一个 CLOS，CLOS 决定其能使用的 L3 路与内存带宽；分区隔离后，关键任务的缓存命中率和延迟更稳定。

## 应用场景

  - **云与容器平台**：Kubernetes（`resctrl` 支持、Intel RDT Operator）、`containerd`
    RDT 支持。
  - **电信 NFV / DPDK**：保证数据面核心的缓存不被控制面污染，配合 [isolcpus 与 CPU
    隔离](0645_Linux_Perf_isolcpus.md)。
  - **混合部署**：在线（延迟敏感）与离线（批处理）任务共置。
  - 与 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md) 一起考虑内存位置。

## 观察效果

``` bash
perf stat -e LLC-loads,LLC-load-misses -p <PID> sleep 10
sudo pqos -s                         # intel-cmt-cat 工具集
sudo pqos -m all:<PID>               # 监控
```

对比分配前后的 **L3 缺失率与 p99 延迟**。更多缓存和 PMU 知识见 [CPU 缓存与 perf
计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)。

## 注意

  - 云虚拟机内一般不可用（需宿主支持并透传）。
  - CAT 掩码过小会让被限制组变慢；需要压测验证。
  - 硬件资源有限（CLOS 数量通常 4–16），不能为每个容器单独分配。

## Reference

  - [内核文档 resctrl](https://docs.kernel.org/arch/x86/resctrl.html)
  - [intel-cmt-cat](https://github.com/intel/intel-cmt-cat)
