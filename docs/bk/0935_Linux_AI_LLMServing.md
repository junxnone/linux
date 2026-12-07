-----

| Title     | Linux AI LLMServing                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:31:55Z`                               |
| Updated @ | `2026-12-07T03:31:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/935) |

-----

# 模型服务 vLLM 与 llama.cpp

在 Linux 上自建大模型服务有两条主流路线：**vLLM**（GPU 高吞吐服务端，PagedAttention + 连续批处理）与
**llama.cpp**（C/C++ 实现，支持 CPU、Apple、各类 GPU，GGUF 量化格式，适合边缘与单机）。两者都提供
OpenAI 兼容的 HTTP 接口。

## 对比

| 项目   | vLLM                               | llama.cpp                 |
| ---- | ---------------------------------- | ------------------------- |
| 目标场景 | 多用户高并发 GPU 服务                      | 单机/边缘/CPU/小显存             |
| 模型格式 | HF safetensors，AWQ/GPTQ/FP8        | GGUF（Q4\_K\_M、Q8\_0 等）    |
| 并行   | 张量并行、流水线并行                         | 层拆分，多 GPU 简单              |
| 关键技术 | PagedAttention、continuous batching | mmap、量化、CPU+GPU 混合卸载      |
| 接口   | `vllm serve`（OpenAI 兼容）            | `llama-server`（OpenAI 兼容） |

## vLLM

``` bash
pip install vllm
vllm serve Qwen/Qwen2.5-7B-Instruct --port 8000 \
  --tensor-parallel-size 2 --gpu-memory-utilization 0.90 --max-model-len 8192
curl localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen2.5-7B-Instruct","messages":[{"role":"user","content":"你好"}]}'
```

多卡张量并行依赖 NCCL，见 [NCCL](0929_Linux_AI_NCCL.md)；容器部署见 [GPU
容器](0934_Linux_AI_NvidiaContainer.md)。

## llama.cpp

``` bash
cmake -B build -DGGML_CUDA=ON && cmake --build build -j       # 或 -DGGML_VULKAN=ON / 纯 CPU
./build/bin/llama-server -m model-Q4_K_M.gguf -c 8192 -ngl 99 --port 8080
./build/bin/llama-cli -m model.gguf -p "你好" -n 128
./build/bin/llama-bench -m model.gguf                         # 基准
```

`-ngl` 是卸载到 GPU 的层数，显存不够就调小，余下在 CPU 上运行。

## 容量估算

显存约等于：权重 + KV Cache + 运行时开销。

$$ \\text{KV} = 2 \\times L \\times n\_{kv} \\times d\_h \\times T
\\times B \\times b $$

其中：$L$ 是层数，$n\_{kv}$ 是 KV 头数，$d\_h$ 是每头维度，$T$ 是上下文长度，$B$ 是并发序列数，$b$
是每个元素字节数（FP16 为 2）。

## 运维要点

  - 用 systemd 管理服务（`Restart=on-failure`），日志入 journald；反向代理加鉴权与限流。
  - 监控：vLLM 的 `/metrics`（Prometheus）、`nvidia-smi`。
  - 显存碎片或 OOM：降低 `--max-model-len`、`--gpu-memory-utilization`，或换量化模型。

## Reference

  - vLLM 文档、llama.cpp 仓库
