-----

| Title     | Linux Virt Virtio                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:03:44Z`                               |
| Updated @ | `2026-12-07T04:01:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/786) |

-----

# virtio 设备模型

**virtio** 是**半虚拟化 I/O
标准**：客户机知道自己在虚拟机里，通过一套\*\*标准化的设备接口与共享内存队列（virtqueue/vring）\*\*与宿主通信，避免完全模拟真实硬件（e1000、IDE）的大量
VM
Exit。virtio-net、virtio-blk、virtio-scsi、virtio-fs、virtio-gpu、virtio-balloon
是云上默认设备。

## 架构

``` mermaid
flowchart LR
    A["客户机 virtio 前端驱动 virtio_net virtio_blk"] --> B["virtqueue 共享内存环 描述符表 可用环 已用环"]
    B --> C["宿主 后端 QEMU 或 vhost 内核 或 vhost-user DPDK"]
    A -->|notify kick 写寄存器 或 ioeventfd| C
    C -->|中断 irqfd| A
```

图中：前端驱动把请求（缓冲区地址与长度）放进共享内存的 **virtqueue**，**通知（kick）**后端；后端处理完放到 **used
ring**，通过中断通知前端。数据在共享内存里**零拷贝**交接，只有通知才触发 VM Exit。

## virtqueue（split ring）

| 结构                      | 内容                                            |
| ----------------------- | --------------------------------------------- |
| **描述符表（desc）**          | 每项：缓冲区 GPA、长度、标志（`NEXT` 链接、`WRITE` 设备可写）、next |
| **可用环（avail）**          | 前端提交的描述符链头索引                                  |
| **已用环（used）**           | 后端完成的链头索引与写入长度                                |
| packed ring（virtio 1.1） | 单一环，缓存友好，性能更高                                 |

流程：前端填描述符 → 写 avail 环 → kick；后端读 avail → 处理 → 写 used → 注入中断。

## 传输方式

| 传输             | 说明                         |
| -------------- | -------------------------- |
| **virtio-pci** | 作为 PCI 设备（x86 主流），MSI-X 中断 |
| virtio-mmio    | 嵌入式/microVM（Firecracker）   |
| virtio-ccw     | s390                       |
| vDPA           | 硬件实现 virtio 数据面，控制面仍标准     |

``` bash
# 客户机内
lspci | grep -i virtio ; lsmod | grep virtio
ls /sys/bus/virtio/devices/ ; cat /sys/bus/virtio/devices/virtio0/{device,vendor,features}
ethtool -i eth0 | head -3                          # driver: virtio_net
ethtool -l eth0 ; ethtool -g eth0                  # 多队列
cat /sys/block/vda/queue/{rotational,scheduler}
# 宿主 QEMU 参数
# -device virtio-net-pci,netdev=n0,mq=on,vectors=18 -netdev tap,id=n0,vhost=on,queues=8
# -drive file=disk.qcow2,if=none,id=d0,cache=none,aio=native -device virtio-blk-pci,drive=d0,iothread=io1,num-queues=4
```

## 特性协商

设备与驱动通过 **feature bits**
协商（`VIRTIO_NET_F_MQ`、`_CSUM`、`_GUEST_TSO4`、`_MRG_RXBUF`、`VIRTIO_F_VERSION_1`、`VIRTIO_RING_F_EVENT_IDX`、`VIRTIO_F_RING_PACKED`）。`EVENT_IDX`
让双方**抑制不必要的通知**，是性能关键。

## 常见设备

| 设备                                                                 | 说明                                                                       |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| virtio-net                                                         | 网卡，多队列、TSO/GSO、vhost 加速，见 [vhost 与 vhost-user](0787_Linux_Virt_Vhost.md) |
| virtio-blk / virtio-scsi                                           | 块设备（scsi 支持更多、直通、热插拔）                                                    |
| virtio-fs                                                          | 共享宿主目录（基于 FUSE 协议，DAX），见 [FUSE](0744_Linux_Kernel_FUSE.md)               |
| virtio-balloon                                                     | 内存气球（回收/借用内存），见 [内存热插拔](0738_Linux_Kernel_MemHotplug.md)                 |
| virtio-gpu / virtio-input / virtio-vsock / virtio-rng / virtio-mem | 图形、输入、主机-客户机 socket、随机数、按块内存                                             |

## 性能调优要点

| 项                   | 建议                                                            |
| ------------------- | ------------------------------------------------------------- |
| 多队列                 | `queues=N` 与 vCPU 数匹配，客户机 `ethtool -L eth0 combined N`        |
| **vhost**           | 网络数据面放内核/用户态，避免回到 QEMU                                        |
| IOThread            | virtio-blk 独立 IO 线程，`cache=none aio=native`                   |
| 大页与 NUMA            | 见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)                |
| 中断合并/轮询             | 客户机侧 `NAPI`，宿主 busy-poll                                      |
| `vhost-user` + DPDK | 极致性能，见 [DPDK 简介](0667_Linux_Perf_DPDK.md)                     |
| virtio-net 卸载       | 保持 TSO/GSO/GRO，见 [TSO GSO GRO 卸载](0664_Linux_Perf_Offload.md) |

## 与全模拟/直通对比

| 方式             | 性能    | 兼容性      | 灵活性                                              |
| -------------- | ----- | -------- | ------------------------------------------------ |
| 全模拟（e1000、IDE） | 低     | **无需驱动** | 高                                                |
| **virtio**     | **高** | 需客户机驱动   | 高（可迁移、快照）                                        |
| 设备直通（VFIO）     | 近原生   | 需硬件支持    | 低（难迁移），见 [VFIO 与 IOMMU](0788_Linux_Virt_VFIO.md) |
| SR-IOV VF 直通   | 近原生   |          | 中，见 [SR-IOV](0789_Linux_Virt_SRIOV.md)           |

## Reference

  - [Virtio
    规范](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)
  - [内核文档 virtio](https://docs.kernel.org/driver-api/virtio/index.html)
