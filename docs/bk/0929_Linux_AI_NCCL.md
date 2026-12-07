-----

| Title     | Linux AI NCCL                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:13Z`                               |
| Updated @ | `2026-12-07T03:38:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/929) |

-----

# NCCL

**NCCL**（NVIDIA Collective Communications Library）是多 GPU 集合通信库，提供
AllReduce、Broadcast、AllGather、ReduceScatter 等操作，PyTorch
DDP、Megatron、DeepSpeed 的分布式训练底层都用它。它会自动探测拓扑（NVLink、PCIe、NIC），选择 Ring
或 Tree 算法。拓扑检查见 [多 GPU 监控与拓扑](0936_Linux_AI_MultiGPUTopo.md)。

## 传输路径

| 路径                                 | 带宽量级          | 条件                                                                         |
| ---------------------------------- | ------------- | -------------------------------------------------------------------------- |
| NVLink / NVSwitch                  | 数百 GB/s       | 同机 GPU 直连                                                                  |
| PCIe P2P                           | 约 20\~60 GB/s | 同一 PCIe 根复合体                                                               |
| 经 CPU / 共享内存                       | 较低            | 跨 NUMA、无 P2P                                                               |
| InfiniBand / RoCE + GPUDirect RDMA | 取决于网卡         | 跨机，见 [RDMA](0932_Linux_AI_RDMA.md)、[GPUDirect](0942_Linux_AI_GPUDirect.md) |
| TCP socket                         | 低             | 无 RDMA 时的回退                                                                |

上表说明 NCCL 根据硬件拓扑自动选择的路径，越靠上越快。

## 常用环境变量

``` bash
export NCCL_DEBUG=INFO                    # 打印拓扑、选用的通道（排错第一步）
export NCCL_SOCKET_IFNAME=eth0            # 指定 TCP 引导网卡
export NCCL_IB_HCA=mlx5_0,mlx5_1          # 指定 IB 网卡
export NCCL_IB_GID_INDEX=3                # RoCEv2 常用
export NCCL_P2P_DISABLE=1                 # 排查 P2P 问题时禁用
export NCCL_ALGO=Ring                     # 固定算法
```

## 性能测试

``` bash
git clone https://github.com/NVIDIA/nccl-tests && cd nccl-tests
make MPI=1 CUDA_HOME=/usr/local/cuda
./build/all_reduce_perf -b 8 -e 1G -f 2 -g 8     # 8 卡 AllReduce
mpirun -np 16 -H n1:8,n2:8 ./build/all_reduce_perf -b 1G -e 1G -g 1
```

输出中的 `busbw`（总线带宽）是衡量硬件是否跑满的指标，对比理论带宽（如 NVLink、网卡线速）。

## 排错

  - 卡死/超时：`NCCL_DEBUG=INFO` 看哪一步停；检查防火墙、`NCCL_SOCKET_IFNAME`、各机 NCCL
    版本一致。
  - 速度远低于预期：`nvidia-smi topo -m` 看是否 `SYS`；检查 NUMA 亲和，见 [NUMA 与 PCIe
    亲和](0930_Linux_AI_NUMAPCIe.md)。
  - IB 回退到 socket：日志出现 `NET/Socket`，检查 `ibstat`、GDR 模块 `nvidia_peermem`。

## Reference

  - NCCL 官方文档、nccl-tests
