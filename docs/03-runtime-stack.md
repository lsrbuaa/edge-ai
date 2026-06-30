# 部署与调用软件栈

端侧大模型部署栈的核心问题是：模型由谁提供、在哪个进程里运行、通过什么接口调用、如何调度硬件。

## 三类路线

| 路线 | 代表 | 优势 | 风险 |
|---|---|---|---|
| 系统 SDK | Apple Foundation Models、Android ML Kit GenAI | 接入成本低、权限和模型更新由系统管理 | 自由度有限，模型和能力由平台决定 |
| 应用内运行时 | llama.cpp、MNN、MLC LLM、ExecuTorch | 可自带模型，跨平台控制更强 | 包体、内存、格式转换和后端适配成本高 |
| 本地 Gateway | 本机 HTTP/gRPC/Binder 服务 | 多应用共享模型，便于 Agent 和自动化 | 权限、安全、并发、生命周期要自行设计 |

## 系统 SDK 路线

系统 SDK 适合大多数 App 的第一选择：

- Apple Foundation Models 提供面向 Apple Intelligence 模型的原生 Swift API，重点能力包括生成、结构化输出和工具调用。
- Android ML Kit GenAI API 基于 Gemini Nano 和 AICore，提供摘要、改写、校对、图像描述等高层接口。

这类路线的关键优势是少维护模型资产，关键限制是模型能力、可用设备和 API 形态由平台控制。

## 应用内运行时路线

应用内运行时适合需要控制模型、格式和跨平台体验的团队。

| 运行时 | 定位 | 适合场景 |
|---|---|---|
| llama.cpp | C/C++ 本地推理和 GGUF 生态 | 快速验证、桌面/移动统一模型包、研究原型 |
| MLC LLM | 编译优化的跨平台 LLM 部署 | 需要 GPU 编译优化和端到端部署工具链 |
| MNN | 轻量推理引擎和移动端 LLM | 移动 App、Android/iOS 嵌入式推理 |
| ExecuTorch | PyTorch Edge 生态运行时 | PyTorch 模型从训练到边缘部署的一体化链路 |
| ONNX Runtime QNN | ONNX 到 Qualcomm 后端 | Snapdragon 设备上利用 QNN/HTP 后端 |

应用内路线要重点管理模型下载、热更新、license、崩溃隔离和设备兼容。

## 本地 Gateway 路线

本地 Gateway 是把端侧模型服务化的方式。它让上层应用通过稳定 API 调用模型，而不是直接依赖某个运行时。

推荐最小模块：

```text
LocalAIService
├── ModelManager       # 模型下载、加载、卸载、预热
├── SessionManager     # 会话、KV Cache、上下文裁剪
├── Scheduler          # 队列、优先级、取消、超时
├── RuntimeAdapter     # llama.cpp / MNN / MLC / system SDK
├── PolicyRouter       # 端侧、云端、混合路由
└── API Layer          # OpenAI-compatible HTTP / Binder / gRPC
```

## Android 特别注意

- NNAPI 在 Android 15 起已废弃，新的项目应优先评估 LiteRT、厂商 SDK、QNN、ExecuTorch、MNN、MLC LLM 等路径。
- 后台长时间推理会受系统生命周期限制，服务形态要与前台任务、通知、权限和电池策略匹配。
- NPU 后端通常需要厂商工具链和设备实测，不能只依赖模拟器。

## iOS 特别注意

- 系统级模型优先走 Foundation Models 等官方框架。
- 自带模型可以用 Core ML、MLX 或第三方运行时，但要关注 App 包体、内存峰值和后台限制。
- 本机 HTTP 服务只适合受控场景，正式产品更建议通过 App Intents、扩展或应用内 API 暴露能力。

## 运行时选择原则

- 快速验证：优先 llama.cpp 或系统 SDK。
- 移动端产品化：优先系统 SDK、MNN、ExecuTorch 或目标芯片官方工具链。
- 跨平台统一：优先抽象服务层，不要让业务代码绑定某个运行时。
- 性能极限：建立设备级 benchmark，再决定是否投入 NPU/算子专项优化。

