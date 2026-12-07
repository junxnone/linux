-----

| Title     | Linux Driver OpenCLLevelZero                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:06Z`                               |
| Updated @ | `2026-12-07T03:46:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/852) |

-----

# OpenCL 与 Level Zero

**OpenCL** 是跨厂商的异构计算 API（CPU/GPU/FPGA），**Level Zero** 是 Intel（oneAPI）面向
GPU/加速器的**低层、显式**计算接口（类似"计算版 Vulkan"）。两者在 Linux 上通过**用户态运行时 + 内核 DRM
驱动**使用 Intel GPU，用于**AI 推理、媒体、科学计算**。

## 对比

| 项目   | OpenCL                                        | Level Zero                                           |
| ---- | --------------------------------------------- | ---------------------------------------------------- |
| 定位   | 跨厂商标准（Khronos）                                | Intel 低层接口，oneAPI 栈底层                                |
| 抽象层级 | 较高：平台/设备/上下文/队列/内核                            | **低**：驱动、设备、命令列表、事件、内存细粒度控制                          |
| 使用者  | 应用直接用；工具链（clang OpenCL C）                     | **SYCL（DPC++）、OpenVINO、PyTorch XPU、oneDNN 的后端**，高性能库 |
| 多厂商  | **ICD 加载器**（`/etc/OpenCL/vendors/*.icd`）多驱动共存 | 主要 Intel（也有其他厂商兼容尝试）                                 |

``` mermaid
flowchart TD
    A["应用 SYCL OpenVINO PyTorch OpenCL 程序"] --> B["OpenCL ICD loader 或 Level Zero loader libze_loader"]
    B --> C["Intel Compute Runtime NEO libze_intel_gpu libigdrcl"]
    C --> D["IGC 编译器 SPIR-V 到 GPU 机器码"]
    C --> E["内核 i915 或 xe 驱动 DRM 提交 与 内存管理"]
    E --> F["Intel GPU Arc 集显 Data Center GPU"]
```

图中：运行时（Compute Runtime）接收计算内核（SPIR-V/OpenCL C），由 **IGC** 编译为 ISA，通过 DRM
驱动提交；ICD loader 让多个厂商的 OpenCL 驱动并存。

## 安装与验证（Intel）

``` bash
# Ubuntu：intel-opencl-icd、libze-intel-gpu、libze1、level-zero（来自 Intel graphics 仓库）
sudo apt install intel-opencl-icd libze-intel-gpu libze1 clinfo
clinfo -l ; clinfo | head -40                          # OpenCL 平台/设备
sudo apt install level-zero-dev ; ls /usr/lib/x86_64-linux-gnu/libze_*
ls -l /dev/dri/renderD* ; sudo usermod -aG render $USER
sycl-ls                                               # oneAPI：列出 SYCL 后端设备（level_zero:gpu、opencl:cpu）
```

## 简单示例

OpenCL（C，主机侧省略错误处理）：

``` c
cl_platform_id p; clGetPlatformIDs(1, &p, NULL);
cl_device_id d;   clGetDeviceIDs(p, CL_DEVICE_TYPE_GPU, 1, &d, NULL);
cl_context ctx = clCreateContext(NULL, 1, &d, NULL, NULL, NULL);
cl_command_queue q = clCreateCommandQueueWithProperties(ctx, d, 0, NULL);
const char *src = "__kernel void add(__global float*a,__global float*b,__global float*c){int i=get_global_id(0); c[i]=a[i]+b[i];}";
cl_program prog = clCreateProgramWithSource(ctx, 1, &src, NULL, NULL); clBuildProgram(prog, 1, &d, NULL, NULL, NULL);
cl_kernel k = clCreateKernel(prog, "add", NULL);
/* clCreateBuffer、clSetKernelArg、clEnqueueNDRangeKernel(q, k, 1, NULL, &n, NULL, 0, NULL, NULL)、clEnqueueReadBuffer */
```

SYCL（C++，oneAPI）：

``` cpp
sycl::queue q{sycl::gpu_selector_v};
float *a = sycl::malloc_shared<float>(N, q);
q.parallel_for(N, [=](sycl::id<1> i){ a[i] = a[i] * 2; }).wait();
```

``` bash
icpx -fsycl add.cpp -o add && ONEAPI_DEVICE_SELECTOR=level_zero:gpu ./add
SYCL_PI_TRACE=1 ONEAPI_DEVICE_SELECTOR=level_zero:0 ./add          # 选择设备/后端并打印调试
ZE_AFFINITY_MASK=0 ./app                                            # 限制可见的 GPU
```

## 性能与监控

| 工具                                             | 用途                                                                                                  |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `intel_gpu_top`（intel-gpu-tools）               | 引擎利用率（Render/Blitter/Video/Compute）                                                                 |
| `xpu-smi`、`sycl-ls`、`clinfo`                   | 设备信息、功耗、温度、内存                                                                                       |
| `unitrace`、VTune、`onetrace`                    | Level Zero/OpenCL API 追踪与热点                                                                         |
| `ZE_ENABLE_TRACING_LAYER`、`ZET_ENABLE_METRICS` | Level Zero 调试/指标层                                                                                   |
| 内核                                             | i915/xe 驱动（见 [Intel GPU i915 与 xe](0456_Driver_GPU_Intel.md)）、`/sys/class/drm/card0/gt/` 时钟与 RC6 状态 |

## 常见问题

| 现象                              | 处理                                                                              |
| ------------------------------- | ------------------------------------------------------------------------------- |
| `clinfo` 无设备                    | 缺 `intel-opencl-icd`、用户不在 `render` 组、内核/固件版本太旧、容器没映射 `/dev/dri`                 |
| `ZE_RESULT_ERROR_UNINITIALIZED` | Level Zero 驱动未装/找不到设备                                                           |
| 首次运行慢                           | JIT 编译（缓存 `~/.cache/neo_compiler_cache`，设置 `NEO_CACHE_PERSISTENT=1`）            |
| 内存不足                            | 集显共享系统内存；独显 VRAM 限制；`sycl::malloc_device` vs shared                             |
| 性能低                             | 工作组大小、内存访问合并、转置；GPU 降频（热/功耗）                                                    |
| 与 OpenVINO                      | GPU 插件通过 OpenCL/Level Zero，见 [NPU 与 OpenVINO](0854_Linux_Driver_NPUOpenVINO.md) |
| 混合 NVIDIA                       | 用 CUDA/OpenCL（nvidia），见 [NVIDIA 驱动与 CUDA](0928_Linux_AI_NvidiaCUDA.md)          |

## Reference

  - [oneAPI Level Zero](https://oneapi-src.github.io/level-zero-spec/)
  - [intel/compute-runtime](https://github.com/intel/compute-runtime)
