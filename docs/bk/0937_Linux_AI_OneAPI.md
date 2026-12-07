-----

| Title     | Linux AI OneAPI                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:09Z`                               |
| Updated @ | `2026-12-07T03:32:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/937) |

-----

# Intel GPU 与 oneAPI

Intel GPU（集成 Xe/Arc 与数据中心 Flex/Max 系列）在 Linux 上由内核驱动 **i915**（新平台为
**xe**）提供，用户态计算栈包括 **compute-runtime**（OpenCL、Level Zero）、**oneAPI**
工具链（DPC++/SYCL 编译器、oneMKL、oneDNN）。AI 场景可用 PyTorch XPU 后端与
[OpenVINO](0931_Linux_AI_OpenVINO.md)。运行时见 [OpenCL 与 Level
Zero](0852_Linux_Driver_OpenCLLevelZero.md)。

## 安装与检查

``` bash
uname -r                                             # 新硬件需要较新内核
sudo apt install intel-opencl-icd libze-intel-gpu1 libze1 clinfo intel-gpu-tools
clinfo | grep -i 'device name'
sudo intel_gpu_top                                   # 利用率、频率、引擎
ls /dev/dri ; sudo usermod -aG render,video $USER
# oneAPI Base Toolkit
sudo apt install intel-basekit
source /opt/intel/oneapi/setvars.sh
sycl-ls                                              # 列出 SYCL 设备
```

## 编译 SYCL 程序

``` bash
icpx -fsycl hello.cpp -o hello && ./hello
ONEAPI_DEVICE_SELECTOR=level_zero:gpu ./hello        # 选择后端和设备
```

| 组件                    | 作用                         |
| --------------------- | -------------------------- |
| DPC++ (`icpx -fsycl`) | SYCL 编译器                   |
| oneMKL / oneDNN       | 数学库 / 深度学习原语               |
| Level Zero            | 底层驱动 API                   |
| `intel_gpu_top`       | 引擎级监控                      |
| PyTorch XPU           | `torch.xpu.is_available()` |

## 常见问题

  - 没有设备：内核太旧或 i915 未绑定，`dmesg | grep -iE 'i915|xe'`；固件缺失检查
    `linux-firmware`。
  - 容器使用：映射 `--device /dev/dri` 并加组，见 [GPU
    容器](0934_Linux_AI_NvidiaContainer.md) 的对比思路。

## Reference

  - Intel oneAPI 与 compute-runtime 文档
