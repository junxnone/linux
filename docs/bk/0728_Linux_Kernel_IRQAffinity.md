-----

| Title     | Linux Kernel IRQAffinity                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:45:05Z`                               |
| Updated @ | `2026-12-06T03:45:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/728) |

-----

# IRQ 亲和性

**IRQ 亲和性**决定一个硬件中断由**哪些 CPU**
处理。默认中断可能落在任意核，造成缓存抖动或抢占关键业务；合理绑定能提高吞吐、降低延迟。网卡场景见
[网卡中断绑定](0668_Linux_Perf_NICIRQ.md)，中断机制见
[硬中断与软中断](0377_Linux_Kernel_IRQ.md)。

## 接口

``` bash
cat /proc/interrupts                                # 每个 IRQ 在各 CPU 的计数
cat /proc/irq/<N>/smp_affinity                      # 十六进制 CPU 位掩码
cat /proc/irq/<N>/smp_affinity_list                 # CPU 列表（更直观）
cat /proc/irq/<N>/effective_affinity_list           # 实际生效（可能是掩码的子集）
cat /proc/irq/default_smp_affinity                  # 新 IRQ 的默认掩码
echo 2-3 | sudo tee /proc/irq/45/smp_affinity_list  # 绑定到 CPU 2、3
echo f | sudo tee /proc/irq/45/smp_affinity         # 掩码 f = CPU 0-3
cat /proc/irq/45/node                               # IRQ 所属 NUMA 节点
```

掩码示例：CPU 0→`1`，CPU 1→`2`，CPU 0-3→`f`，CPU 4→`10`，CPU 0-7→`ff`。

## 中断路由

``` mermaid
flowchart LR
    A["设备 产生中断"] --> B["IO-APIC 或 MSI-X 消息中断"]
    B --> C["中断控制器 LAPIC 按 affinity 路由"]
    C --> D["目标 CPU 执行 irq handler 与 softirq"]
    E["irqbalance 或 手工 写 smp_affinity"] -.配置路由.-> C
```

图中：affinity 写入的是中断控制器的**路由配置**；MSI-X 设备每个队列一个向量，可分别绑定到不同 CPU。

## 常见策略

| 场景         | 策略                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| 通用服务器      | 交给 `irqbalance`（定期均衡）                                                                                  |
| 多队列网卡/NVMe | 每队列绑一个核，与网卡**同 NUMA 节点**                                                                               |
| 低延迟/实时     | 把所有中断集中到 housekeeping CPU（`irqaffinity=0-1`），业务核无中断，见 [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md) |
| 避免超线程冲突    | 绑到不同物理核而非兄弟线程                                                                                          |
| 虚拟化        | vCPU 与中断同核，直通设备注意 VFIO 与 IOMMU                                                                         |

``` bash
# 启动参数：把默认中断放到 CPU 0-1
#   irqaffinity=0-1
# 设置所有中断（除受管理的）到 0-1
for f in /proc/irq/*/smp_affinity_list; do echo 0-1 | sudo tee $f >/dev/null 2>&1; done
```

## irqbalance

``` bash
systemctl status irqbalance
# /etc/default/irqbalance
# IRQBALANCE_BANNED_CPUS=0000ff00   # 不处理这些 CPU（隔离核）
# IRQBALANCE_ARGS="--policyscript=/usr/local/bin/policy.sh"
sudo irqbalance --oneshot --debug
```

手动绑定时**停止 irqbalance** 或把对应 CPU/IRQ 禁掉，否则被改回。

## managed IRQ

现代多队列设备（NVMe、部分网卡）使用 **managed interrupts**：内核**自动分配**亲和性（每个队列对应一组
CPU），**用户无法修改**（写入会失败 `Input/output error`）。要避免它们落在隔离核上用
`isolcpus=managed_irq`。

## 观察效果

``` bash
watch -n1 "grep -E 'CPU|eth0|nvme' /proc/interrupts"
mpstat -P ALL 1                                          # %irq %soft
sudo perf stat -e irq:irq_handler_entry -a sleep 5
sudo bpftrace -e 'tracepoint:irq:irq_handler_entry { @[cpu, str(args->name)] = count(); }'
```

软中断 `NET_RX` 通常在**处理硬中断的同一个 CPU** 上执行，因此绑定硬中断也决定软中断位置，进一步配合 [网卡多队列 RSS
RPS RFS](0663_Linux_Perf_NICQueues.md)。

## 排错

| 现象                  | 原因                                                                                            |
| ------------------- | --------------------------------------------------------------------------------------------- |
| 写 `smp_affinity` 报错 | managed IRQ，或该中断控制器不支持重定向                                                                     |
| 绑定被覆盖               | irqbalance 在运行                                                                                |
| 隔离核仍收到中断            | 个别中断（`LOC` 本地定时器、`RES` 重调度 IPI、`TLB shootdown`）不可迁移，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md) |
| 单核 `%soft` 100%     | 单队列/哈希不均，见 RSS                                                                                |

## Reference

  - [内核文档 IRQ
    affinity](https://docs.kernel.org/core-api/irq/irq-affinity.html)
