-----

| Title     | Linux AI NUMAPCIe                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:20Z`                               |
| Updated @ | `2026-12-07T03:31:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/930) |

-----

# NUMA 与 PCIe 亲和

多路服务器上，内存和 PCIe 设备都挂在特定 **NUMA 节点**（CPU 插槽）下。GPU、NIC、NVMe 与处理它们的 CPU
核、内存处在**同一节点**时延迟最低、带宽最高；跨节点要经过 UPI/Infinity Fabric
互联，吞吐下降、延迟升高。通用调优见 [numactl 与 NUMA
调优](0650_Linux_Perf_numactl.md)。

## 查看拓扑

``` bash
lscpu | grep -i numa
numactl -H                                          # 节点、CPU、内存、距离矩阵
lstopo --no-io ; lstopo                             # hwloc 图形化/文本拓扑
cat /sys/bus/pci/devices/0000:3b:00.0/numa_node     # 设备所在节点（-1 表示未知）
cat /sys/class/net/eth0/device/numa_node
nvidia-smi topo -m                                  # GPU/NIC 亲和与连接类型
```

`nvidia-smi topo -m` 的连接类型：

| 标记        | 含义                     |
| --------- | ---------------------- |
| NV\#      | NVLink，\# 为链路数         |
| PIX / PXB | 经一个 / 多个 PCIe 交换机      |
| PHB       | 经 PCIe 主机桥（同 CPU）      |
| NODE      | 同 NUMA 节点内不同主桥         |
| SYS       | 跨 NUMA 节点，经 CPU 互联（最慢） |

## 绑定

``` bash
numactl --cpunodebind=0 --membind=0 python train.py      # 进程绑 0 号节点
CUDA_VISIBLE_DEVICES=0 numactl -N 0 -m 0 ./app          # GPU0 在节点 0
taskset -c 0-15 ./app
```

  - 数据加载进程、pinned memory 放在 GPU 所在节点。
  - 每块 GPU 配套就近的 NIC（多网卡 NCCL 用 `NCCL_IB_HCA` 指定）。
  - BIOS 中 SNC/NPS 设置会改变节点划分，调整后重新查看拓扑。
  - IRQ 亲和：网卡中断绑到所在节点的核，见 `/proc/irq/*/smp_affinity_list`。

## Reference

  - hwloc 文档、NVIDIA 多 GPU 拓扑文档
