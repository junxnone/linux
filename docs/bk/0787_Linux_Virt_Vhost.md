-----

| Title     | Linux Virt Vhost                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:00Z`                               |
| Updated @ | `2026-12-06T04:04:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/787) |

-----

# vhost 与 vhost-user

[virtio](0786_Linux_Virt_Virtio.md) 的**后端**如果放在 QEMU 用户态，每个包要在**客户机 →
KVM → QEMU → 内核网络栈**之间往返，上下文切换多。**vhost** 把 virtio
后端移到**内核线程**（vhost-net、vhost-scsi、vhost-vsock），**vhost-user**
把后端移到**独立用户态进程**（DPDK/OVS、SPDK），绕过 QEMU 数据通路，大幅提升性能。

## 三种后端

``` mermaid
flowchart TD
    A["客户机 virtio 前端"] --> B{"后端位置"}
    B -->|QEMU 内置| C["用户态 QEMU 线程 每包 exit 到 QEMU 拷贝 再经 tap 进内核 最慢"]
    B -->|vhost-net| D["内核线程 vhost 直接读写 virtqueue 与 tap 无需 QEMU 数据通路"]
    B -->|vhost-user| E["独立用户态进程 OVS-DPDK SPDK 共享内存 与 unix socket 控制"]
```

图中：vhost 让**数据面不经过 QEMU**；QEMU 只负责**控制面**（建立 virtqueue 内存映射、事件
fd）。vhost-user 通过 **Unix socket 控制通道 +
共享内存**与外部进程协作，数据面可以完全轮询（DPDK）。

## vhost-net（内核）

``` bash
lsmod | grep vhost ; sudo modprobe vhost_net ; ls -l /dev/vhost-net
# QEMU/libvirt：-netdev tap,id=n0,vhost=on,queues=8 -device virtio-net-pci,netdev=n0,mq=on
ps -ef | grep '\[vhost-'                          # 每个 VM 的 vhost 内核线程（vhost-<qemu pid>）
sudo cat /proc/<vhost thread>/status | grep Cpus_allowed_list
```

工作方式：QEMU 用 ioctl 把 virtqueue 的内存布局与 \*\*eventfd（kick/call）\*\*交给
vhost；vhost 线程等待 kick，直接处理 vring 并与 tap 设备交换数据，用 **irqfd** 注入中断，见
[eventfd signalfd timerfd](0758_Linux_IPC_EventFD.md)。

## vhost-user

QEMU 与后端进程通过 **Unix domain socket** 协商：传递**共享内存的 fd**（`SCM_RIGHTS`，见
[socketpair 与 SCM\_RIGHTS](0760_Linux_IPC_SCMRights.md)）、vring
地址、kick/call eventfd。后端直接访问客户机内存（`mmap` 这些 fd）。

``` bash
# OVS-DPDK 创建 vhost-user 端口
ovs-vsctl add-port br0 vhost-user0 -- set Interface vhost-user0 type=dpdkvhostuserclient options:vhost-server-path=/tmp/vhost-user0
# QEMU
# -chardev socket,id=c0,path=/tmp/vhost-user0,server=on -netdev vhost-user,id=n0,chardev=c0,queues=4
# -device virtio-net-pci,netdev=n0,mq=on -object memory-backend-file,id=mem,size=4G,mem-path=/dev/hugepages,share=on -numa node,memdev=mem
```

**客户机内存必须是 `share=on` 的文件/大页后端**，才能被另一个进程映射。

## 对比

| 项目     | QEMU virtio        | vhost-net               | vhost-user（DPDK）                                              |
| ------ | ------------------ | ----------------------- | ------------------------------------------------------------- |
| 数据通路   | QEMU 用户态           | 内核线程                    | 外部用户态进程                                                       |
| 吞吐（典型） | 低（几 Gbps）          | 高（10–30Gbps）            | 最高（接近线速，轮询）                                                   |
| CPU 占用 | 中                  | 中                       | **轮询独占核**                                                     |
| 灵活性    | 高                  | 与内核栈结合（iptables/OVS 内核） | 可用 DPDK 的 OVS、用户态协议栈                                          |
| 复杂度    | 低                  | 低                       | 高（大页、绑核、NUMA）                                                 |
| 存储类似物  | virtio-blk in QEMU | vhost-scsi              | **vhost-user-blk（SPDK）**，见 [DPDK 简介](0667_Linux_Perf_DPDK.md) |

## 其他 vhost 后端

| 设备            | 说明                                                       |
| ------------- | -------------------------------------------------------- |
| `vhost-scsi`  | 内核 LIO target 直接服务 virtio-scsi                           |
| `vhost-vsock` | 主机–客户机 socket（`AF_VSOCK`），Kata/Firecracker 用             |
| **vDPA**      | 硬件按 virtio 规范实现数据面，用 vhost-vdpa/virtio-vdpa 接入，兼具性能与标准接口 |

## 调优要点

  - vhost 线程绑核（`taskset`、cgroup cpuset）与 vCPU 同 NUMA，见 [numactl 与 NUMA
    调优](0650_Linux_Perf_numactl.md)。
  - 多队列：队列数 = vCPU 数；`ethtool -L`。
  - vhost-user 使用 **hugepages + 独占核 + NUMA 本地**，见 [isolcpus 与 CPU
    隔离](0645_Linux_Perf_isolcpus.md)。
  - 观察：`perf top -p <vhost pid>`、`mpstat`、`virsh domifstat`。

## 常见问题

| 现象                | 处理                                                                           |
| ----------------- | ---------------------------------------------------------------------------- |
| vhost 线程 CPU 100% | 网络吞吐高属正常；多队列分散；检查是否被其他进程抢占                                                   |
| 迁移后 vhost-user 失败 | 后端需支持重连与日志（`vhost-user` reconnect、dirty log）                                 |
| 客户机内存无法共享         | 未使用 `share=on` 的 memory-backend                                              |
| 丢包                | 队列大小（`rx_queue_size=1024`）、后端处理能力，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md) |

## Reference

  - [内核文档 vhost](https://docs.kernel.org/virt/kvm/index.html)
  - [vhost-user
    协议](https://qemu-project.gitlab.io/qemu/interop/vhost-user.html)
