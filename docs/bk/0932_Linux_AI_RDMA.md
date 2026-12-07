-----

| Title     | Linux AI RDMA                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:34Z`                               |
| Updated @ | `2026-12-07T03:31:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/932) |

-----

# RDMA 与 InfiniBand

**RDMA**（Remote Direct Memory Access）允许网卡直接读写远端内存，绕过内核协议栈与 CPU
拷贝，延迟低至微秒级、吞吐接近线速。实现有三种：**InfiniBand**（专用网络）、**RoCE
v1/v2**（以太网上，需无损网络）、**iWARP**（基于 TCP）。AI 训练集群里用它承载 NCCL 的跨机通信，见
[NCCL](0929_Linux_AI_NCCL.md)。

## 核心概念

| 概念                | 说明                             |
| ----------------- | ------------------------------ |
| QP（Queue Pair）    | 发送队列 + 接收队列，通信端点               |
| CQ                | 完成队列，轮询或事件获取完成                 |
| MR（Memory Region） | 注册（锁页）的内存，网卡才能 DMA             |
| PD / Key          | 保护域、lkey/rkey 访问授权             |
| Verbs             | 用户态 API（libibverbs），内核旁路       |
| 操作                | SEND/RECV、RDMA WRITE/READ、原子操作 |

## 环境与命令

``` bash
sudo apt install rdma-core ibverbs-utils infiniband-diags perftest
ibv_devices ; ibv_devinfo                    # 设备与端口状态
ibstat ; ibstatus                            # 链路 State: Active
rdma link show ; rdma res show               # iproute2 的 rdma 工具
# 带宽/延迟测试
ib_write_bw -d mlx5_0 -a                     # 服务端
ib_write_bw -d mlx5_0 -a 192.168.1.10        # 客户端
ib_send_lat -d mlx5_0
# RoCE 常用
show_gids                                    # GID 索引（RoCEv2 选 IPv4 对应项）
```

## RoCE 无损配置

RoCE 对丢包敏感，需在交换机与网卡两端配置 **PFC**（优先级流控）和 **ECN/DCQCN** 拥塞控制，并设置 DSCP
到优先级的映射：

``` bash
mlnx_qos -i eth0 --pfc 0,0,0,1,0,0,0,0 --trust dscp
```

## 排错

  - `ibstat` 不是 Active：线缆、子网管理器（`opensm`）未运行。
  - 带宽低：PCIe 速度/宽度（`lspci -vv`）、NUMA 亲和，见 [NUMA 与 PCIe
    亲和](0930_Linux_AI_NUMAPCIe.md)。
  - 容器内使用：SR-IOV VF 或 `rdma-shared-device-plugin`，见
    [SR-IOV](0789_Linux_Virt_SRIOV.md)。

## Reference

  - rdma-core、perftest、NVIDIA/Mellanox OFED 文档
