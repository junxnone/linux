-----

| Title     | Linux Driver GPUCgroup                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:13Z`                               |
| Updated @ | `2026-12-07T03:45:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/853) |

-----

# GPU 调度与 cgroup

多进程/多容器**共享一块 GPU** 时，需要**调度与隔离**：谁先用、各占多少时间/显存、一个任务卡住是否影响其他。Linux 里 GPU
调度分**内核 DRM 调度器**、**硬件分时/分区（MIG、SR-IOV）**、\*\*cgroup
资源控制（新）**与**用户态/平台调度（Kubernetes device
plugin）\*\*多层。

## 层次

``` mermaid
flowchart TD
    A["应用进程 提交命令缓冲"] --> B["用户态驱动 Mesa CUDA 运行时 每进程 GPU 上下文"]
    B --> C["内核 drm_sched 调度器 每个 ring 的作业队列 优先级 fence 超时重置"]
    C --> D["GPU 硬件调度 引擎 时间片 抢占 MIG 分区 SR-IOV VF"]
    E["cgroup drm 控制器 与 资源限制 显存 时间权重"] -.限额.-> C
    F["K8s device plugin 整卡 或 MIG 分配"] --> A
```

图中：应用在**各自的 GPU 上下文**中提交；内核 **drm\_sched**
对作业排队、处理依赖（fence）与超时；硬件可做**分时/抢占**或**物理分区**；cgroup
与编排平台在更高层给出限额。

## 内核 DRM 调度（drm\_sched）

| 概念                  | 说明                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `drm_gpu_scheduler` | 每个硬件 ring（GFX、compute、SDMA、video）一个调度器                                                                              |
| entity              | 每个进程上下文的作业队列；按**优先级**（KERNEL/HIGH/NORMAL/LOW）选择                                                                     |
| job + fence         | 作业的完成信号，依赖通过 fence 表达，见 [DMA-BUF 与零拷贝](0843_Linux_Driver_DMABUF.md)                                                 |
| **超时与复位**           | `timedout_job` 回调：GPU 挂起时重置并丢弃有问题的上下文（dmesg "GPU reset"）；`gpu_recovery`，见 [AMD amdgpu](0850_Linux_Driver_amdgpu.md) |
| 公平调度（fair）          | 6.x 起 FIFO → 公平（CFS 风格）的 `drm_sched` 调度策略改进                                                                         |

## cgroup 与 GPU

| 机制                            | 状态/说明                                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **cgroup `dmem`（6.14+）**      | \*\*设备内存（VRAM）\*\*的 cgroup 限额：`dmem.max`、`dmem.min/low`、`dmem.current`，驱动注册区域                                               |
| **cgroup `drm`**（提案中）         | GPU **时间权重/预算**（`drm.weight`、`drm.budget_us`）、引擎使用统计，尚未全面合入                                                                 |
| `/proc/<pid>/fdinfo/<drm fd>` | **每进程 GPU 使用量**：`drm-engine-gfx: 12345678 ns`、`drm-memory-vram: 512 MiB`，`gputop`/`nvtop`/`intel_gpu_top -p`/`radeontop` 读取 |
| **设备访问控制（cgroup devices）**    | 限制容器能否打开 `/dev/dri/*`、`/dev/nvidia*`，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)                                 |
| 传统方式                          | 无细粒度 cgroup：**整卡独占**、MIG、vGPU、时间切片（NVIDIA）                                                                                  |

``` bash
cat /proc/$(pgrep -n firefox)/fdinfo/* 2>/dev/null | grep -E '^drm-'        # 每进程 GPU 引擎/显存
nvtop ; intel_gpu_top -l ; radeontop
cat /sys/fs/cgroup/<g>/dmem.current /sys/fs/cgroup/<g>/dmem.capacity 2>/dev/null     # 新内核
```

## NVIDIA 的多租户方案

| 方式                                              | 说明                                                                                       |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **时间切片（time-slicing）**                          | 多个进程轮流使用 GPU，无隔离，不保证性能（K8s `nvidia.com/gpu` 超分）                                          |
| **MPS（Multi-Process Service）**                  | 多进程**同时**共享 SM，提高利用率，故障隔离较弱                                                              |
| **MIG（Multi-Instance GPU，A100/H100）**           | **硬件分区**：独立 SM、显存、缓存与带宽，强隔离（`nvidia-smi mig`）                                            |
| **vGPU**                                        | 虚拟化许可方案，见 [GPU 虚拟化](0855_Linux_Driver_GPUVirt.md)                                        |
| `CUDA_VISIBLE_DEVICES`、`NVIDIA_VISIBLE_DEVICES` | 控制可见的 GPU                                                                                |
| 显存限制                                            | 无原生；用 `CUDA_MPS_PINNED_DEVICE_MEM_LIMIT`、框架参数（PyTorch `set_per_process_memory_fraction`） |

``` bash
nvidia-smi mig -cgi 1g.10gb,1g.10gb,2g.20gb -C ; nvidia-smi -L                # 见 [nvidia-smi 与 nvtop](0842_Tools_OS_nvidiasmi.md)
nvidia-cuda-mps-control -d ; echo set_default_active_thread_percentage 30 | nvidia-cuda-mps-control
```

## Kubernetes 视角

``` yaml
resources: { limits: { nvidia.com/gpu: 1 } }                 # 整卡
# MIG：nvidia.com/mig-1g.10gb: 1 ；AMD：amd.com/gpu；Intel：gpu.intel.com/i915（共享 gpu.intel.com/millicores）
```

device plugin 报告资源，调度器按整数分配，**不理解显存/算力大小**；需要拓扑感知（NVLink、NUMA）见 [多 GPU
监控与拓扑](0936_Linux_AI_MultiGPUTopo.md)、[NUMA 与 PCIe
亲和](0930_Linux_AI_NUMAPCIe.md)。

## 实践建议

1.  **关键任务整卡独占或 MIG**，开发测试用时间切片。
2.  监控每进程显存/引擎（fdinfo、DCGM），限制失控任务。
3.  防止一个进程挂死 GPU 影响他人：开启 GPU
    复位恢复、设置作业超时（`lockup_timeout`：`amdgpu.lockup_timeout=10000`）。
4.  容器权限：不要给无关容器 `/dev/dri`、`/dev/nvidia*`，见 [seccomp
    profile](0922_Security_seccompProfile.md)。
5.  对公平性要求高的桌面/云游戏：用 drm 优先级与 compositor 调度。

## Reference

  - [内核文档 DRM scheduler](https://docs.kernel.org/gpu/drm-mm.html)
  - [内核文档 cgroup v2
    dmem](https://docs.kernel.org/admin-guide/cgroup-v2.html)
