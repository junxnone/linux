-----

| Title     | Linux Driver NPUOpenVINO                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:20Z`                               |
| Updated @ | `2026-12-07T03:46:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/854) |

-----

# NPU 与 OpenVINO

**NPU（神经网络处理器）** 是面向 AI 推理的专用加速器：Intel **Core Ultra NPU（VPU）**、AMD
**XDNA（Ryzen AI）**、各类 SoC NPU（Rockchip RKNN、华为昇腾、Qualcomm Hexagon）。Linux
的 **`accel` 子系统（`/dev/accel/accel0`）** 统一计算加速器设备；**OpenVINO** 是 Intel
的推理框架，**通过插件**使用 CPU、iGPU/Arc GPU、NPU。

## 软件栈（Intel）

``` mermaid
flowchart TD
    A["应用 Python C++ 模型 ONNX PyTorch TF"] --> B["OpenVINO Runtime 设备插件 AUTO CPU GPU NPU"]
    B --> C["NPU 插件 编译 blob 编译器 NPU compiler"]
    C --> D["Level Zero 用户态驱动 libze_intel_vpu"]
    D --> E["内核 intel_vpu accel 驱动 /dev/accel/accel0 提交 作业 管理固件"]
    E --> F["NPU 硬件 与 固件 vpu_37xx"]
```

图中：OpenVINO 把模型编译为 NPU 可执行二进制，通过 **Level Zero** 用户态驱动与内核 `accel`
驱动提交；固件由内核加载。Level Zero 见 [OpenCL 与 Level
Zero](0852_Linux_Driver_OpenCLLevelZero.md)。

## 检查驱动

``` bash
ls -l /dev/accel/ ; lsmod | grep -E 'intel_vpu|amdxdna' ; dmesg | grep -iE 'vpu|accel|npu'
ls /lib/firmware/intel/vpu/ ; sudo usermod -aG render $USER             # 访问 /dev/accel/accel0
cat /sys/class/accel/accel0/device/{npu_busy_time_us,npu_memory_utilization} 2>/dev/null
python3 -c "import openvino as ov; print(ov.Core().available_devices)"   # ['CPU','GPU','NPU']
```

## OpenVINO 使用

``` bash
pip install openvino openvino-dev
benchmark_app -m model.xml -d NPU -hint latency -t 15                   # 在 NPU 上基准
benchmark_app -m model.xml -d AUTO:NPU,GPU,CPU                          # 自动选择并回退
ovc model.onnx --output_model model.xml                                  # 模型转换（IR），见 [OpenVINO 安装与使用](0931_Linux_AI_OpenVINO.md)
```

``` python
import openvino as ov
core = ov.Core()
model = core.read_model("model.xml")
compiled = core.compile_model(model, "NPU", {"PERFORMANCE_HINT": "LATENCY", "CACHE_DIR": "./cache"})   # 缓存编译结果，加快启动
result = compiled(input_tensor)
```

## 特点与限制

| 项目       | 说明                                                                  |
| -------- | ------------------------------------------------------------------- |
| 擅长       | **低功耗持续推理**（语音、视频分析、小模型、Stable Diffusion 部分阶段），**CPU/GPU 释放**用于其他任务 |
| 精度       | 主要 INT8/FP16；**模型需量化**或使用支持的算子子集                                    |
| 算子支持     | 并非所有算子都支持，不支持的回退 CPU（`AUTO`/`HETERO`）                               |
| **静态形状** | NPU 常要求固定输入形状，动态形状需 reshape                                         |
| 编译时间     | 首次编译慢，**缓存 blob**（`CACHE_DIR`）                                      |
| 内存       | 与 CPU **共享系统内存**（UMA），带宽受限                                          |
| 大模型      | LLM 推理在 NPU 上受带宽/算子限制，常需特殊优化（OpenVINO GenAI/NPU 专用路径）               |

## 性能与功耗比较

| 设备       | 吞吐         | 功耗    | 适用          |
| -------- | ---------- | ----- | ----------- |
| CPU      | 低–中        | 中–高   | 通用、预处理      |
| iGPU/Arc | 中–高        | 中–高   | 大批量、并行      |
| **NPU**  | 中（INT8 高效） | **低** | 持续后台推理、电池场景 |

## 开发与调试

``` bash
export OPENVINO_LOG_LEVEL=5 ; export ZE_ENABLE_TRACING_LAYER=1              # 调试日志
sudo cat /sys/kernel/debug/accel/0/* 2>/dev/null
journalctl -k | grep -iE 'vpu|ivpu'
```

| 现象           | 原因                                                                                 |
| ------------ | ---------------------------------------------------------------------------------- |
| `NPU` 不在设备列表 | 内核/固件版本不够新（≥6.8/6.11）、用户态驱动缺失、权限（`render` 组）、BIOS 关闭                               |
| 编译失败         | 不支持的算子/形状                                                                          |
| 比 CPU 慢      | 小模型启动/拷贝开销；模型未量化                                                                   |
| 与容器          | 映射 `/dev/accel`，加 `render` 组，见 [容器网络模型 CNI](0771_Linux_Cloud_CNI.md) 的设备插件思路       |
| 其他厂商         | AMD XDNA（`amdxdna` 驱动 + XRT）、Rockchip RKNN-Toolkit、Ascend CANN；均通过 `accel` 或各自内核驱动 |

安装步骤见 [OpenVINO 安装与使用](0931_Linux_AI_OpenVINO.md)；转换工具链见
openvino-converter 类流程；调度与资源隔离见 [GPU 调度与
cgroup](0853_Linux_Driver_GPUCgroup.md)。

## Reference

  - [内核文档 accel](https://docs.kernel.org/accel/index.html)
  - [OpenVINO NPU
    设备](https://docs.openvino.ai/2024/openvino-workflow/running-inference/inference-devices-and-modes/npu-device.html)
