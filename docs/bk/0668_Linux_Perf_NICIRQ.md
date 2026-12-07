-----

| Title     | Linux Perf NICIRQ                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:16Z`                               |
| Updated @ | `2026-12-07T03:58:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/668) |

-----

# 网卡中断绑定

网卡收到包后触发中断。**中断绑定（IRQ affinity）** 把每个队列的中断固定到特定
CPU，使收包处理分布均衡、缓存命中高，并避免与关键业务线程争用。内核机制见
[硬中断与软中断](0377_Linux_Kernel_IRQ.md)、[IRQ
亲和性](0728_Linux_Kernel_IRQAffinity.md)。

## 查看

``` bash
grep eth0 /proc/interrupts                    # 各队列中断号与每 CPU 计数
watch -n1 "grep eth0 /proc/interrupts"        # 看哪个核在增长
cat /proc/irq/<N>/smp_affinity_list           # 当前亲和 CPU 列表
cat /proc/irq/<N>/smp_affinity                # 十六进制掩码
cat /proc/irq/<N>/effective_affinity_list     # 实际生效
mpstat -P ALL 1 | awk '$3 ~ /[0-9]/ {print $3, $(NF-4)}'    # 看 %soft
lscpu | grep NUMA ; cat /sys/class/net/eth0/device/numa_node
```

## 设置

``` bash
echo 3 | sudo tee /proc/irq/123/smp_affinity_list         # 绑定到 CPU 3
echo 2-5 | sudo tee /proc/irq/124/smp_affinity_list
# 脚本：把 eth0 的每个队列依次绑定到网卡所在 NUMA 节点的各核
node=$(cat /sys/class/net/eth0/device/numa_node)
cpus=($(cat /sys/devices/system/node/node$node/cpulist | tr ',' '\n' | awk -F- '{if(NF==2){for(i=$1;i<=$2;i++)print i}else print $1}'))
i=0; for irq in $(grep eth0 /proc/interrupts | awk -F: '{print $1}' | tr -d ' '); do
  echo ${cpus[$((i % ${#cpus[@]}))]} | sudo tee /proc/irq/$irq/smp_affinity_list >/dev/null; i=$((i+1)); done
```

厂商提供 `set_irq_affinity`（Intel）、`mlnx_affinity`（Mellanox）脚本。

## irqbalance

``` bash
systemctl status irqbalance
# /etc/default/irqbalance：IRQBALANCE_BANNED_CPUS=<掩码> 排除隔离核；--policyscript
```

`irqbalance` 自动均衡，一般场景足够。**手动绑定时必须停止它**，否则会被改回；对隔离核要用
`IRQBALANCE_BANNED_CPUS`，见 [isolcpus 与 CPU
隔离](0645_Linux_Perf_isolcpus.md)。

## 绑定原则

``` mermaid
flowchart TD
    A["每个网卡队列 一个中断"] --> B["绑定到 网卡所在 NUMA 节点 的核"]
    B --> C["队列数 约等于 该节点物理核数 避免超线程兄弟共用"]
    C --> D["应用线程尽量同核 或 同 LLC 配合 RFS"]
    D --> E["隔离核上不放中断 除非是转发专用"]
```

图中：中断要**与网卡同 NUMA 节点**，否则每个包要跨节点访问内存；队列与核一一对应；关键业务核通常不处理网卡中断，见 [numactl
与 NUMA 调优](0650_Linux_Perf_numactl.md)。

## 自适应合并

高 PPS 下每包一个中断开销太大：

``` bash
ethtool -c eth0                              # 中断合并参数
sudo ethtool -C eth0 adaptive-rx on rx-usecs 50
```

低延迟需求则关闭或调小 `rx-usecs`。更多见
[ethtool](0575_Tools_Networks_ethtool.md)、[网卡多队列 RSS RPS
RFS](0663_Linux_Perf_NICQueues.md)。

## 验证

``` bash
sar -I SUM 1 ; cat /proc/softirqs | grep -E 'NET_RX|NET_TX'
sudo perf stat -e irq:irq_handler_entry -a sleep 5
sudo bpftrace -e 'tracepoint:irq:irq_handler_entry { @[cpu, str(args->name)] = count(); }'
```

绑定后同一队列的中断只应在目标 CPU 上增长。

## Reference

  - [内核文档 IRQ
    affinity](https://docs.kernel.org/core-api/irq/irq-affinity.html)
