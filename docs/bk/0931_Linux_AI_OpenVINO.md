-----

| Title     | Linux AI OpenVINO                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:27Z`                               |
| Updated @ | `2026-12-07T03:31:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/931) |

-----

# OpenVINO

**OpenVINO** 是 Intel 的推理工具套件，支持在 Intel CPU、集成/独立 GPU、NPU
上高效运行深度学习模型（ONNX、PyTorch、TensorFlow
等），提供模型转换、量化（NNCF）、基准测试与异步推理 API。

## 安装

``` bash
python3 -m venv ov && source ov/bin/activate
pip install openvino openvino-dev nncf            # 运行时、工具、量化
python -c "import openvino as ov; print(ov.Core().available_devices)"
# ['CPU', 'GPU', 'NPU'] 取决于硬件与驱动
```

GPU/NPU 需要先装内核驱动与用户态运行时（compute-runtime、level-zero），见 [OpenCL 与 Level
Zero](0852_Linux_Driver_OpenCLLevelZero.md)、[NPU
驱动](0854_Linux_Driver_NPUOpenVINO.md)。

## 转换与推理

``` bash
ovc model.onnx --output_model model.xml           # 转 IR（xml + bin）
benchmark_app -m model.xml -d CPU -hint latency   # 基准
benchmark_app -m model.xml -d GPU -hint throughput
```

``` python
import openvino as ov
core = ov.Core()
model = core.read_model("model.xml")
compiled = core.compile_model(model, "AUTO")      # AUTO 自动选设备
result = compiled(input_array)
```

| 设备字符串                           | 含义                   |
| ------------------------------- | -------------------- |
| `CPU` / `GPU` / `GPU.1` / `NPU` | 指定设备                 |
| `AUTO`                          | 自动选最优设备，先用 CPU 起步再切换 |
| `HETERO:GPU,CPU`                | 算子级异构拆分              |
| `MULTI:GPU,CPU`                 | 多设备并行吞吐              |

## 性能要点

  - `PERFORMANCE_HINT`：`LATENCY` 或 `THROUGHPUT`，由运行时选线程/流数。
  - 开启 `ov::cache_dir` 缓存编译结果，加快 GPU 首次加载。
  - 量化到 INT8（NNCF PTQ）通常有 2\~4 倍加速。
  - LLM 使用 `optimum-intel` 与 `openvino-genai`。

## Reference

  - OpenVINO 官方文档（docs.openvino.ai）
