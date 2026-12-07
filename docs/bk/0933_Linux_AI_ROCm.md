-----

| Title     | Linux AI ROCm                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:41Z`                               |
| Updated @ | `2026-12-07T03:31:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/933) |

-----

# ROCm

**ROCm** 是 AMD 的开源 GPU 计算平台，对应 NVIDIA 的 CUDA 栈：内核驱动 `amdgpu`、运行时
HIP/ROCr、库（rocBLAS、MIOpen、RCCL）、工具（`rocm-smi`、`rocminfo`）。**HIP** 是类
CUDA 的编程接口，可用 `hipify` 转换 CUDA 代码。内核驱动见
[amdgpu](0850_Linux_Driver_amdgpu.md)。

## 与 CUDA 对照

| NVIDIA                   | AMD ROCm                   |
| ------------------------ | -------------------------- |
| nvidia-smi               | rocm-smi / amd-smi         |
| CUDA / nvcc              | HIP / hipcc                |
| cuBLAS / cuDNN           | rocBLAS / MIOpen           |
| NCCL                     | RCCL                       |
| nvidia-container-toolkit | 直接映射 `/dev/kfd`、`/dev/dri` |

## 安装与验证

``` bash
# 使用 amdgpu-install 脚本（以 Ubuntu 为例）
sudo apt install ./amdgpu-install_*.deb
sudo amdgpu-install --usecase=rocm
sudo usermod -aG render,video $USER ; newgrp render
rocminfo | grep -i gfx                 # 架构，如 gfx90a、gfx1100
rocm-smi                               # 温度、功耗、显存、利用率
/opt/rocm/bin/hipcc --version
```

## 使用

``` bash
pip install torch --index-url https://download.pytorch.org/whl/rocm6.0
python -c "import torch; print(torch.cuda.is_available(), torch.version.hip)"
# 消费级卡不在官方支持列表时可覆盖架构
export HSA_OVERRIDE_GFX_VERSION=11.0.0
# 容器
docker run --device=/dev/kfd --device=/dev/dri --group-add video --group-add render rocm/pytorch
```

PyTorch 的 ROCm 版仍使用 `torch.cuda` 接口，因此多数代码无需改动。

## 常见问题

  - 找不到 GPU：用户不在 `render`/`video` 组；内核/ROCm 版本不匹配；检查 `dmesg | grep
    amdgpu`。
  - 显存不足：`rocm-smi --showmeminfo vram`。
  - 多卡通信用 RCCL，拓扑查看 `rocm-smi --showtopo`。

## Reference

  - ROCm 官方文档（rocm.docs.amd.com）
