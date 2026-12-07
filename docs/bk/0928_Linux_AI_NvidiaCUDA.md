-----

| Title     | Linux AI NvidiaCUDA                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:06Z`                               |
| Updated @ | `2026-12-07T03:31:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/928) |

-----

# NVIDIA 驱动与 CUDA

**NVIDIA
驱动**是内核模块（`nvidia`、`nvidia_uvm`、`nvidia_drm`、`nvidia_modeset`）加用户态库；**CUDA
Toolkit** 是编译器 `nvcc`、运行时库、cuBLAS/cuDNN 等开发套件。两者版本要匹配：驱动决定能支持的最高 CUDA
版本，Toolkit 可以比驱动旧，但不能更新。监控命令见
[nvidia-smi](0842_Tools_OS_nvidiasmi.md)。

## 安装方式

``` bash
# Ubuntu：推荐用发行版仓库的驱动
ubuntu-drivers devices
sudo ubuntu-drivers install                 # 或 apt install nvidia-driver-550
# 禁用 nouveau（开源驱动，冲突）
echo 'blacklist nouveau' | sudo tee /etc/modprobe.d/blacklist-nouveau.conf
sudo update-initramfs -u && sudo reboot
nvidia-smi                                  # 右上角 CUDA Version 是驱动支持的上限
# CUDA Toolkit（官方 apt 仓库，不装 driver 包）
sudo apt install cuda-toolkit-12-4
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
nvcc --version
```

| 项目                  | 说明                                                                  |
| ------------------- | ------------------------------------------------------------------- |
| Secure Boot         | 开启时需给模块签名（MOK），否则 `modprobe nvidia` 失败                              |
| 内核升级                | 用 DKMS 自动重编译；`dkms status` 检查                                       |
| 多版本 CUDA            | `/usr/local/cuda-12.4`、`/usr/local/cuda-12.1`，`/usr/local/cuda` 是软链 |
| 容器                  | 容器内只放 Toolkit，驱动用宿主机的，见 GPU 容器                                      |
| pip/conda 的 PyTorch | 自带 CUDA 运行时，只要求宿主机驱动足够新                                             |

## 常见问题

  - `nvidia-smi` 报 *couldn't communicate with the NVIDIA
    driver*：模块没加载或内核更新后未重编译，`dmesg | grep -i
    nvrm`、`dkms autoinstall`。
  - `CUDA driver version is insufficient`：驱动太旧，升级驱动。
  - 同时有 `nvcc` 版本和 `nvidia-smi` 的 CUDA Version 不同是正常的，前者是
    Toolkit，后者是驱动上限。

## Reference

  - NVIDIA CUDA Installation Guide for Linux
  - 驱动与 GPU 虚拟化见 [GPU 虚拟化](0855_Linux_Driver_GPUVirt.md)
