-----

| Title     | Linux AI NvidiaContainer                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:48Z`                               |
| Updated @ | `2026-12-07T03:38:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/934) |

-----

# GPU 容器 nvidia-container-toolkit

**NVIDIA Container Toolkit** 让容器访问宿主机 GPU：它在容器启动时通过 runtime hook 把
`/dev/nvidia*` 设备节点、驱动库（`libcuda.so` 等）注入容器。**容器内不需要装驱动，只需宿主机装驱动**，镜像里放
CUDA 运行时库即可。容器基础见 [Docker 基础](0295_Linux_Container_Docker.md)。

## 安装与配置

``` bash
# 添加 NVIDIA 仓库后
sudo apt install nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker       # 写入 /etc/docker/daemon.json
sudo systemctl restart docker
# containerd / CRI-O
sudo nvidia-ctk runtime configure --runtime=containerd
# 验证
docker run --rm --gpus all nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi
```

## 使用

``` bash
docker run --gpus all ...                         # 所有 GPU
docker run --gpus '"device=0,2"' ...              # 指定 GPU
docker run --gpus all -e NVIDIA_DRIVER_CAPABILITIES=compute,utility ...
# CDI（Container Device Interface，新方式）
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
docker run --device nvidia.com/gpu=all ...
```

| 环境变量                         | 作用                               |
| ---------------------------- | -------------------------------- |
| `NVIDIA_VISIBLE_DEVICES`     | 可见 GPU：`all`、`0,1`、UUID、`none`   |
| `NVIDIA_DRIVER_CAPABILITIES` | `compute,utility,video,graphics` |
| `NVIDIA_REQUIRE_CUDA`        | 要求驱动版本约束                         |

## Kubernetes

  - 安装 **NVIDIA device plugin** 或 **GPU Operator**（自动装驱动、toolkit、DCGM
    exporter）。
  - Pod 里 `resources.limits: nvidia.com/gpu: 1`；整卡分配，需要切分用 **MIG** 或
    time-slicing，见 [GPU 虚拟化](0855_Linux_Driver_GPUVirt.md)、[GPU cgroup
    与调度](0853_Linux_Driver_GPUCgroup.md)。
  - 监控：DCGM exporter + Prometheus。

## 排错

  - `could not select device driver "" with capabilities: [[gpu]]`：未配置
    runtime，重新 `nvidia-ctk runtime configure`。
  - 容器内 `nvidia-smi` 找不到：检查宿主机驱动、`NVIDIA_DRIVER_CAPABILITIES` 是否包含
    `utility`。
  - cgroup v2 + systemd 管理器：更新后设备权限丢失，用 CDI 方式更稳。

## Reference

  - NVIDIA Container Toolkit 文档
