-----

| Title     | Linux AI MultiGPUTopo                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:02Z`                               |
| Updated @ | `2026-12-07T03:32:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/936) |

-----

# 多 GPU 监控与拓扑

多 GPU
服务器排错的两个问题：**每张卡忙不忙、健不健康**，以及**卡与卡、卡与网卡之间怎么连**。后者决定了分布式训练的通信带宽，前者用于发现掉卡、过热、降频。单卡命令见
[nvidia-smi](0842_Tools_OS_nvidiasmi.md)。

## 监控

``` bash
nvidia-smi dmon -s pucvmet -d 2          # 每 2 秒：功耗、利用率、时钟、显存、ECC、温度
nvidia-smi --query-gpu=index,name,utilization.gpu,memory.used,temperature.gpu,power.draw \
           --format=csv -l 5
nvidia-smi pmon -s um                    # 进程级
nvtop                                    # 类 htop 界面
dcgmi discovery -l ; dcgmi dmon -e 203,252,1004   # DCGM：数据中心级监控
dcgmi diag -r 3                          # 诊断（压力测试）
```

| 现象         | 可能原因                                                |
| ---------- | --------------------------------------------------- |
| 利用率低、CPU 满 | 数据加载瓶颈，增加 worker、绑核                                 |
| 时钟被降       | 过热/功耗墙，`nvidia-smi -q -d PERFORMANCE` 看 throttle 原因 |
| Xid 错误     | \`dmesg                                             |
| 某卡显存/利用率异常 | 僵尸进程，`fuser -v /dev/nvidia*`                        |

## 拓扑

``` bash
nvidia-smi topo -m             # 矩阵：NV#、PIX、PHB、SYS
nvidia-smi nvlink -s           # NVLink 状态
nvidia-smi topo -p2p r         # P2P 读能力
```

读法：`NV#` 最快；同 `PIX/PHB` 次之；`SYS` 跨 CPU 插槽最慢。把需要大量通信的进程放到彼此 NV 互联的 GPU
上，并与 NIC 就近，见 [NUMA 与 PCIe
亲和](0930_Linux_AI_NUMAPCIe.md)、[NCCL](0929_Linux_AI_NCCL.md)。

## Prometheus 方案

部署 **dcgm-exporter** 暴露 `DCGM_FI_DEV_GPU_UTIL` 等指标，接入 Prometheus 与
Grafana，见 [Prometheus](0630_Linux_Ops_Prometheus.md)。

## Reference

  - NVIDIA DCGM 文档
