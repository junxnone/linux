-----

| Title     | Tools OS nvidiasmi                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:29:51Z`                               |
| Updated @ | `2026-12-07T04:06:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/842) |

-----

# nvidia-smi 与 nvtop

**nvidia-smi**（System Management Interface）是 NVIDIA 驱动自带的 GPU
监控/管理命令；**nvtop** 是类似 `htop` 的交互式 GPU 监视器（也支持
AMD/Intel）。训练/推理排错、容量规划、故障排查都靠它们。驱动安装见 [NVIDIA 驱动与
CUDA](0928_Linux_AI_NvidiaCUDA.md)。

## nvidia-smi 基础

``` bash
nvidia-smi                                         # 概览：驱动/CUDA 版本、GPU 利用率、显存、温度、功耗、进程
nvidia-smi -L                                      # 列出 GPU 与 UUID
watch -n 1 nvidia-smi
nvidia-smi dmon -s pucvmet -d 1                    # 每秒：功耗、利用率、时钟、显存、温度…
nvidia-smi pmon -d 1                               # 每进程 SM/显存利用率
nvidia-smi --query-gpu=index,name,temperature.gpu,utilization.gpu,utilization.memory,memory.used,memory.total,power.draw,clocks.sm --format=csv -l 5
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
nvidia-smi topo -m                                 # GPU/CPU/NIC 拓扑（NVLink、PCIe 层级）与亲和性
nvidia-smi -q -d PERFORMANCE,CLOCK,POWER           # 详细：降频原因 clocks_throttle_reasons
nvidia-smi nvlink --status ; nvidia-smi -q -d ECC
```

## 概览表字段

| 字段                              | 含义                                                      |
| ------------------------------- | ------------------------------------------------------- |
| `Driver Version`/`CUDA Version` | 驱动版本；**CUDA Version 是驱动最高支持的 CUDA 运行时版本**，不是已安装 toolkit |
| `Perf`                          | 性能状态 P0（最高）–P12                                         |
| `Pwr:Usage/Cap`                 | 当前功耗 / 功耗上限                                             |
| `Memory-Usage`                  | 显存使用 / 总量                                               |
| `GPU-Util`                      | **SM 在采样周期内至少有一个 kernel 运行的时间占比**（不是 SM 占用率）            |
| `Compute M.`、`MIG M.`           | 计算模式、MIG 状态                                             |
| 进程列表                            | 容器内通常看不到宿主 PID（PID namespace）                           |

`GPU-Util` 高不等于算力用满（小 kernel 也算）；更细的用 **DCGM**（`dcgmi dmon
-e 1002,1003,1004`）或 `nsys`/`ncu`。

## 管理操作（需 root）

``` bash
sudo nvidia-smi -pm 1                              # 持久化模式：驱动常驻，避免每次初始化延迟（推荐服务器开启；新驱动用 nvidia-persistenced）
sudo nvidia-smi -pl 250                            # 功耗上限（W）
sudo nvidia-smi -lgc 1410,1410                     # 锁定 GPU 时钟（稳定基准测试）；-rgc 复位
sudo nvidia-smi -c EXCLUSIVE_PROCESS               # 计算模式：DEFAULT/EXCLUSIVE_PROCESS/PROHIBITED
sudo nvidia-smi -i 0 -r                            # 复位 GPU（无进程使用时）
sudo nvidia-smi mig -cgi 19,19 -C                  # MIG 切分（A100/H100）
```

## nvtop

``` bash
sudo apt install nvtop ; nvtop                     # 交互：F2 设置，F6 排序，F9 终止进程
```

显示每个 GPU 的利用率、显存、温度、功耗历史曲线与进程列表，**多 GPU 一屏**，比刷 `watch nvidia-smi`
直观；还支持 AMD、Intel（`intel_gpu_top` 类）。

## 排错场景

| 现象                                                                             | 查看                                                                                                                             |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver` | 驱动未加载/版本不匹配；\`dmesg                                                                                                            |
| 显存满、进程残留                                                                       | `nvidia-smi` 找 PID 并 kill；`fuser -v /dev/nvidia*`                                                                              |
| 训练速度降低                                                                         | `-q -d PERFORMANCE`：`Thermal slowdown`/`SW Power Cap`/`HW Slowdown` 降频原因，见 [thermal 框架](0797_Linux_Kernel_thermal.md)          |
| 多卡通信慢                                                                          | `topo -m` 看 `NV#`（NVLink）vs `PHB/SYS`（跨 PCIe/NUMA），见 [NUMA 与 PCIe 亲和](0930_Linux_AI_NUMAPCIe.md)、[NCCL](0929_Linux_AI_NCCL.md) |
| ECC 错误                                                                         | `-q -d ECC`，Xid 错误见 `dmesg \| grep Xid`                                                                                        |
| 掉卡 `GPU has fallen off the bus`                                                | 供电/过热/PCIe 链路，查 `lspci`、重插、更新驱动                                                                                                |
| 容器看不到 GPU                                                                      | 需 NVIDIA Container Toolkit，见 [GPU 容器 nvidia-container-toolkit](0934_Linux_AI_NvidiaContainer.md)                               |

## 监控导出

``` bash
# Prometheus：dcgm-exporter 或 nvidia_gpu_exporter（见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md)）
docker run -d --gpus all -p 9400:9400 nvcr.io/nvidia/k8s/dcgm-exporter:3.3.5-3.4.1-ubuntu22.04
curl -s localhost:9400/metrics | grep DCGM_FI_DEV_GPU_UTIL
```

Xid 错误码文档、`nvidia-bug-report.sh` 用于提交故障。AMD GPU 对应 `rocm-smi`，见
[ROCm](0933_Linux_AI_ROCm.md)。

## Reference

  - [nvidia-smi
    文档](https://developer.nvidia.com/system-management-interface)
  - [nvtop](https://github.com/Syllo/nvtop)
