-----

| Title     | Linux Perf DPDK                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:09Z`                               |
| Updated @ | `2026-12-07T03:57:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/667) |

-----

# DPDK 简介

**DPDK（Data Plane Development Kit）**
是用户态高性能数据包处理框架：**绕过内核协议栈**，用\*\*轮询模式驱动（PMD）\*\*直接操作网卡，实现线速（单核千万
PPS）转发。用于 NFV、虚拟交换机（OVS-DPDK）、5G UPF、防火墙、负载均衡。存储领域对应 **SPDK**（NVMe
用户态驱动）。

## 为什么快

| 内核栈的开销         | DPDK 对策                                                           |
| -------------- | ----------------------------------------------------------------- |
| 中断、软中断、上下文切换   | **轮询**，占用专属核，无中断                                                  |
| 内核/用户态切换与拷贝    | 用户态直接访问网卡 DMA，**零拷贝**                                             |
| `sk_buff` 分配与锁 | 预分配**内存池（mempool/mbuf）**，无锁环形队列                                   |
| 4KB 页 TLB miss | **大页**（见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)）            |
| 缓存抖动、NUMA 远端访问 | **绑核、NUMA 本地**（见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md)） |

``` mermaid
flowchart LR
    A["网卡 NIC 已绑定到 vfio-pci"] --> B["PMD 轮询线程 绑定专属 CPU"]
    B --> C["mbuf 大页内存池"]
    C --> D["应用逻辑 转发 过滤 封装"]
    D --> E["发送队列 回网卡"]
    B -.无内核介入.-> F["内核协议栈 不参与"]
```

图中：网卡被从内核驱动解绑、绑定到 `vfio-pci`，由用户态 PMD 线程在独占 CPU
上持续轮询收发，数据放在大页内存池中，内核基本不参与数据面。

## 环境准备

``` bash
# 1 IOMMU 与大页（启动参数）
#   intel_iommu=on iommu=pt default_hugepagesz=1G hugepagesz=1G hugepages=8 isolcpus=2-7 nohz_full=2-7
# 2 绑定网卡到 vfio-pci（见 [VFIO 与 IOMMU](0788_Linux_Virt_VFIO.md)）
sudo modprobe vfio-pci
sudo dpdk-devbind.py --status
sudo dpdk-devbind.py --bind=vfio-pci 0000:03:00.0
# 3 运行 testpmd
sudo dpdk-testpmd -l 2-4 -n 4 -a 0000:03:00.0 -- -i --nb-cores=2
testpmd> start ; show port stats all
```

核心隔离见 [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md)，大页见 [THP 与
HugePages 调优](0652_Linux_Perf_THP.md)。

## DPDK 与替代方案

| 方案                                      | 特点                                                                  |
| --------------------------------------- | ------------------------------------------------------------------- |
| 内核栈 + 调优                                | 通用，工具齐全，PPS 有上限，见 [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md) |
| [XDP / AF\_XDP](0665_Linux_Perf_XDP.md) | 内核内/近内核，保留驱动与工具，性能接近 DPDK                                           |
| **DPDK**                                | 极限性能，需要独占网卡与核，运维与调试复杂                                               |
| 智能网卡 / DPU / SR-IOV                     | 卸载到硬件，见 [SR-IOV](0789_Linux_Virt_SRIOV.md)                          |

## SPDK（存储）

SPDK 是 DPDK 思想用于存储：用户态 **NVMe 驱动 + 轮询**，绕过内核块层，单核百万 IOPS，微秒延迟。包含 NVMe-oF
target、vhost（给虚拟机）。

``` bash
sudo scripts/setup.sh                       # 绑定 NVMe 到 vfio/uio，预留大页
sudo build/bin/spdk_nvme_perf -q 128 -o 4096 -w randread -t 10 -r 'trtype:PCIe traddr:0000:04:00.0'
```

对比内核路径见 [NVMe 调优](0656_Linux_Perf_NVMe.md)、[io\_uring
性能](0661_Linux_Perf_iouring.md)。

## 注意

  - 独占核 100% 占用（轮询），功耗与成本高。
  - 不再有内核协议栈：ARP、ICMP、TCP 需自己实现或使用用户态栈（F-Stack、VPP、mTCP）。
  - 调试工具少（无 `tcpdump`，用 `dpdk-pdump`）。
  - 适合**包转发类**场景，不适合普通业务。

## Reference

  - [DPDK 文档](https://doc.dpdk.org/guides/)
  - [SPDK](https://spdk.io/)
