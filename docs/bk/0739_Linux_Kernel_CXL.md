-----

| Title     | Linux Kernel CXL                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:16Z`                               |
| Updated @ | `2026-12-06T03:50:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/739) |

-----

# CXL 内存

**CXL（Compute Express Link）** 是基于 PCIe 物理层的高速互连协议，让 CPU
以**缓存一致**方式访问外部设备，其中 **CXL.mem**
使**扩展内存**（内存条、内存池、内存分层）成为可能：容量超出 DIMM 插槽限制，延迟比本地
DRAM 高（约 +100–200ns）、比 SSD 低几个数量级。

## 协议与设备类型

| 协议          | 作用                 |
| ----------- | ------------------ |
| CXL.io      | 基于 PCIe：发现、配置、DMA  |
| CXL.cache   | 设备缓存主机内存（一致）       |
| **CXL.mem** | **主机访问设备内存**（内存扩展） |

| 类型         | 组合               | 例子             |
| ---------- | ---------------- | -------------- |
| Type 1     | io + cache       | SmartNIC       |
| Type 2     | io + cache + mem | GPU/加速器（带本地内存） |
| **Type 3** | io + mem         | **内存扩展卡/内存池**  |

``` mermaid
flowchart LR
    A["CPU 本地 DRAM 约 80ns"] --- B["CXL 内存 扩展卡 约 200-300ns 作为 无 CPU 的 NUMA 节点"]
    A --- C["CXL 交换机 内存池 多主机共享 CXL 3.x"]
    C --> D["多台服务器"]
```

图中：CXL 内存在系统里表现为一个**没有 CPU 的 NUMA 节点**（远端，延迟更高），可由操作系统分层管理，把冷数据放到 CXL
以降低 DRAM 成本。

## Linux 支持

``` bash
lspci -vv | grep -iE 'CXL|Compute Express'
ls /sys/bus/cxl/devices/                    # mem0, port1, decoder0.0, region0 ...
cxl list -M -R                              # ndctl 提供的 cxl 工具：内存设备与区域
sudo cxl create-region -m -d decoder0.0 -t ram mem0     # 创建区域（interleave 可选）
sudo daxctl list ; sudo daxctl reconfigure-device --mode=system-ram dax0.0    # 作为系统内存上线
numactl --hardware                          # 出现无 CPU 的新节点
lsmem ; free -m
```

内核子系统 `drivers/cxl/`：端口枚举、HDM 解码器编程、区域（region）组装、RAS 错误、固件命令（mailbox）。

## 内存分层（memory tiering）

内核把 NUMA 节点按**性能**排成 tier：DRAM 为快层，CXL 为慢层。核心问题：**热页留在 DRAM，冷页放 CXL**。

| 机制                                     | 说明                                                                      |
| -------------------------------------- | ----------------------------------------------------------------------- |
| **demotion**（降级）                       | 内存回收时把冷页**迁移到慢层**而不是 swap/丢弃（`numa_demotion_enabled`）                   |
| **promotion**（晋升）                      | NUMA balancing 检测到慢层的热页，迁回快层（`numa_balancing=2`，memory tiering 模式）      |
| DAMON                                  | 用访问监控驱动迁移，见 [DAMON 访问监控](0655_Linux_Perf_DAMON.md) 的 `migrate_cold/hot` |
| `/sys/devices/virtual/memory_tiering/` | 查看 tier                                                                 |

``` bash
echo 1 | sudo tee /sys/kernel/mm/numa/demotion_enabled
echo 2 | sudo tee /proc/sys/kernel/numa_balancing       # 内存分层感知模式
cat /sys/devices/virtual/memory_tiering/memory_tier*/nodelist
numastat -m ; grep -E 'pgdemote|pgpromote' /proc/vmstat
```

## 使用方式

| 方式        | 说明                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------ |
| 作为系统内存    | 上线为 NUMA 节点，由 OS 自动分层（透明）                                                                        |
| 绑定策略      | `numactl --membind=2`、`--preferred`，大内存工作集手工放置，见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md) |
| 作为 DAX 设备 | 应用直接 mmap，见 DAX 与持久内存                                                                            |
| 热插拔       | 与 [内存热插拔](0738_Linux_Kernel_MemHotplug.md) 机制配合                                                  |

## 评估与基准

``` bash
sudo ./mlc --idle_latency                    # 各节点延迟，见 [MLC 内存延迟](0672_Linux_Perf_MLC.md)
sudo ./mlc --bandwidth_matrix
```

典型：CXL.mem 延迟约为本地 DRAM 的 2–3 倍，带宽取决于 PCIe 通道（x8 约 30GB/s）。

## 适用场景

  - 内存容量大于单机 DIMM 上限的数据库、内存缓存、大模型推理（KV cache）。
  - 内存池化：降低**闲置内存搁浅（stranded memory）**，提升云数据中心利用率。
  - 冷热分层：成本更低的"二级内存"。

## 注意

  - 延迟敏感的热数据别落在 CXL，需要监控 tier 命中，用 [PSI 压力指标](0643_Linux_Perf_PSI.md) 与
    `perf mem` 观察。
  - RAS：CXL 设备故障/热移除处理；固件与 BIOS 版本影响很大。
  - 安全：多主机共享内存池的隔离与加密（CXL IDE）。

## Reference

  - [内核文档 CXL](https://docs.kernel.org/driver-api/cxl/index.html)
  - [CXL Consortium](https://www.computeexpresslink.org/)
