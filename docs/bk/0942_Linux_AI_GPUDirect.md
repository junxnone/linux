-----

| Title     | Linux AI GPUDirect                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:52Z`                               |
| Updated @ | `2026-12-07T03:32:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/942) |

-----

# GPUDirect

**GPUDirect** 是 NVIDIA 一组绕过 CPU 与系统内存拷贝的数据通路技术，减少延迟并释放 CPU：

| 技术                      | 作用                                           |
| ----------------------- | -------------------------------------------- |
| GPUDirect P2P           | 同机 GPU 之间通过 PCIe/NVLink 直接拷贝                 |
| GPUDirect RDMA          | 第三方设备（IB/RoCE 网卡、NVMe）直接读写 GPU 显存            |
| GPUDirect Storage (GDS) | NVMe/NVMe-oF 与 GPU 显存直接 DMA，绕过 bounce buffer |
| GPUDirect Async         | GPU 直接触发网卡操作                                 |

没有 GPUDirect RDMA 时，跨机数据路径是：GPU → 主机内存 → 网卡；启用后变成：GPU → 网卡，少一次拷贝。网络层见
[RDMA 与 InfiniBand](0932_Linux_AI_RDMA.md)。

## 启用 GPUDirect RDMA

``` bash
sudo modprobe nvidia_peermem              # 新驱动提供，替代旧 nv_peer_mem
lsmod | grep nvidia_peermem
nvidia-smi topo -m                        # GPU 与 NIC 最好是 PIX/PXB
NCCL_DEBUG=INFO NCCL_NET_GDR_LEVEL=PIX ./all_reduce_perf ...   # 日志中出现 GDRDMA 即生效
```

要求：支持的网卡（Mellanox ConnectX）、MLNX\_OFED 或带内驱动、GPU 与网卡在 PCIe 拓扑上较近（同 PCIe
交换机最佳），BIOS 关闭 ACS/IOMMU 对 P2P 的拦截（或配置透传）。参见 [NUMA 与 PCIe
亲和](0930_Linux_AI_NUMAPCIe.md)。

## GPUDirect Storage

``` bash
sudo apt install nvidia-gds
/usr/local/cuda/gds/tools/gdscheck -p       # 检查平台支持
gdsio -f /mnt/nvme/test -d 0 -w 4 -s 1G -i 1M -x 0 -I 1   # 基准
```

需要文件系统支持（ext4/xfs 的特定模式、WekaFS、Lustre 等）与 `nvidia_fs` 模块。

## 排错

  - 日志 `NET/IB : GPU Direct RDMA Disabled`：`nvidia_peermem` 没加载，或拓扑跨越太远。
  - 性能不升反降：检查 ACS（`lspci -vvv | grep ACSCtl`）与
    [NCCL](0929_Linux_AI_NCCL.md) 的 `NCCL_NET_GDR_LEVEL`。

## Reference

  - NVIDIA GPUDirect 文档
