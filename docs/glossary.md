# 术语表

| 术语 | 解释 |
|---|---|
| Edge AI | 在靠近数据产生位置的设备或边缘节点上运行 AI 推理。 |
| On-device AI | 在用户设备本机运行 AI 模型，通常强调隐私、离线和低延迟。 |
| LLM | Large Language Model，大语言模型。 |
| SLM | Small Language Model，小语言模型，端侧常用 1B-4B 区间。 |
| TOPS | Tera Operations Per Second，每秒万亿次运算，常用于描述 NPU 峰值算力。 |
| NPU | Neural Processing Unit，神经网络处理器。 |
| GPU delegate | 推理框架把部分计算委派给 GPU 的机制。 |
| QNN | Qualcomm AI Engine Direct / AI Runtime 相关工具链中的神经网络后端能力。 |
| NNAPI | Android Neural Networks API；Android 15 起 NDK API 已废弃。 |
| KV Cache | Transformer 解码时缓存历史 key/value，减少重复计算，但会占用上下文相关内存。 |
| Quantization | 量化，把权重或激活从 FP16/FP32 压缩到 INT8/INT4 等低位表示。 |
| GGUF | llama.cpp 生态常见模型文件格式。 |
| LoRA | Low-Rank Adaptation，用低秩 adapter 适配模型能力或风格。 |
| Prefill | 模型处理输入上下文的阶段。 |
| Decode | 模型逐 token 生成输出的阶段。 |
| TTFT | Time To First Token，首 token 延迟。 |
| Tool calling | 模型生成结构化参数，调用外部工具或应用能力。 |
| Gateway | 位于应用和模型运行时之间的服务层，负责接口、调度和路由。 |
| Hybrid inference | 端侧和云端协同完成推理。 |
| AICore | Android 上用于端侧生成式 AI 基础模型执行的系统服务。 |
| Foundation Models | Apple 平台面向 Apple Intelligence 模型能力的开发框架。 |

