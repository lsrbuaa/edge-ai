# 端侧大模型部署深度调研

> 调研日期：2026-06-30  
> 范围：按“硬件基础 - 部署形态 - 优化方法 - 部署调用架构 - 端云协同 - 场景验证”的思路，重新组织一版公开、脱敏、可执行的研究结论。  
> 说明：本报告不引用或提交任何原始调研材料。所有事实性判断优先基于公开官方文档、开源仓库和论文；涉及设备性能的部分在没有实机数据前只给出判断框架。

## 0. 总结

端侧大模型的关键结论是：**手机可以承载 1B-4B 级模型的常态任务，但不应被当成持续运行的“专用算力盒子”；算力盒子适合共享服务和长时间任务；可穿戴更适合做输入端、传感器端和轻量预处理端。**

推荐路线：

| 目标 | 推荐路径 | 原因 |
|---|---|---|
| 快速验证端侧 LLM | `llama.cpp` + GGUF + OpenAI-compatible local server | 安装和模型替换成本最低，适合建立 baseline |
| Android App 产品化 | ML Kit GenAI / Gemini Nano 优先，其次 MNN / ExecuTorch / MLC LLM | 系统模型省模型管理成本，自带模型路线保留可控性 |
| iOS App 产品化 | Apple Foundation Models 优先，自带模型再评估 Core ML / MLX | 系统级模型有更好的权限、生命周期和能耗边界 |
| 多客户端共享 | Local Gateway + RuntimeAdapter | 业务层不绑定某个模型文件或后端 |
| 转录 | 本地 VAD + 本地 ASR 保底，长会议或高准确率上云 | 实时、隐私和成本优先端侧，质量优先云端 |
| 翻译 | 短句和常用语对端侧，专业/长文云端 | 本地翻译适合低延迟和隐私，但高保真仍需云端 |

端侧优化投入顺序：

1. 先选小模型和限制上下文。
2. 再做 INT4 / GGUF / AWQ 等成熟量化。
3. 再做服务层队列、KV Cache 复用、流式输出和取消。
4. 最后才做 NPU 后端、算子级优化、LoRA 动态热插拔和专用芯片适配。

## 1. 端侧硬件基础盘点

### 1.1 核心问题

端侧硬件评估不能只看 TOPS。真实瓶颈是五件事：

- 模型权重能否装入 RAM。
- KV Cache 能否在目标上下文长度下稳定存在。
- 内存带宽能否支撑 decode 阶段持续读权重。
- 散热能否支撑 3-10 分钟的连续任务。
- 软件栈能否真正把算子落到 CPU/GPU/NPU。

### 1.2 当前公开硬件信号

| 平台 | 公开信息 | 对端侧 LLM 的含义 |
|---|---|---|
| Apple A19 Pro | Apple 称 A19 Pro 配合 vapor chamber 可提升持续性能，并明确提到运行 large local language models；GPU 每核心集成 Neural Accelerators，配合 16-core Neural Engine | iPhone Pro 形态开始把持续性能和本地大模型一起宣传，但第三方仍优先走 Foundation Models 或 Core ML/MLX |
| Snapdragon 8 Elite Gen 5 | Qualcomm 公开宣称 Hexagon NPU 性能提升、能效提升，并支持 INT2 / FP8 等精度 | 高通路线适合探索 QNN、ONNX Runtime QNN、厂商 SDK，但产品化需验证算子覆盖和 fallback |
| MediaTek Dimensity 9500 | MediaTek 公开宣称 NPU 990、Gen-AI Engine 2.0、CIM-based NPU、token generation 加速和 peak power 降低 | “存算一体”开始进入手机 SoC 官方卖点，但仍需实测它对 LLM decode 的稳定收益 |
| Android AICore / Gemini Nano | Google 明确 Gemini Nano 运行在 AICore 中，强调本地执行、隐私、离线、低延迟；ML Kit GenAI 设备支持列表持续扩展 | Android 系统级共享模型已成为量产路线，但后台调用和配额限制会影响产品形态 |

### 1.3 参数规模与硬件门槛

| 模型规模 | 推荐设备 | 常见任务 | 风险 |
|---|---|---|---|
| <1B | 可穿戴、IoT、低端手机 | 唤醒、分类、意图识别、VAD 后处理 | 语言泛化能力弱 |
| 1B-2B | 中高端手机、车机 | 摘要、改写、抽取、短翻译、简单工具参数生成 | 复杂推理不稳定 |
| 3B-4B | 旗舰手机、平板 | 本地助手主力、结构化输出、多轮短对话 | 上下文和发热要管控 |
| 7B-8B | 高端手机短任务、笔记本、边缘盒子 | 更强推理、长一点的文本任务 | 手机常态化运行风险高 |
| >8B | 桌面、服务器、强边缘节点 | 高质量长推理、多模态重任务 | 不适合作为普通手机常驻目标 |

### 1.4 初步结论

- **16GB RAM + 256GB Flash** 是验证 3B-7B 端侧模型的舒适起点，但不是长期后台推理的充分条件。
- 手机 SoC 的 NPU 能力正在增强，但端侧 LLM 仍经常受内存带宽、KV Cache、运行时后端和热管理约束。
- 对目标产品，硬件上限不应按“能跑最大模型”定义，而应按“目标场景连续 10 分钟内的稳定延迟、温度、功耗、失败率”定义。

## 2. 存算一体架构专题

### 2.1 PIM / CIM 的本质

PIM/CIM 试图把部分计算靠近存储或直接放到存储阵列中，减少数据搬运。对 LLM 来说，潜在价值在于降低权重读取和矩阵乘的数据搬运成本。

对端侧 LLM 的核心影响：

- decode 阶段常是 memory-bound，减少搬运可能比提高峰值 TOPS 更有效。
- 如果只优化某类矩阵乘，但运行时无法映射实际 Transformer 算子，产品收益会被削弱。
- PIM/CIM 的落地需要硬件、编译器、量化格式和模型结构共同适配。

### 2.2 当前状态

可确认的公开信号是：MediaTek 已在 Dimensity 9500 官方资料中把 CIM-based NPU 作为卖点；学术界和存储厂商也长期研究 PIM。但这不等于消费级设备已经能让任意 LLM 自动受益。

### 2.3 跟进建议

| 决策 | 建议 |
|---|---|
| 是否立刻投入合作 | 暂不以 PIM/CIM 作为近期产品依赖 |
| 是否持续跟踪 | 是，重点跟踪手机 SoC 中的 CIM NPU 是否对 LLM decode、KV Cache、低比特模型有真实 benchmark |
| 是否做实测 | 有目标机型后，使用同一模型在 CPU/GPU/NPU/CIM 路径下测 TTFT、decode、温度、功耗 |

## 3. 端侧发热与功耗影响因素

### 3.1 三层因素

| 层级 | 因素 | 影响 |
|---|---|---|
| 模型层 | 参数量、量化位宽、上下文长度、激活模式 | 决定权重和 KV Cache 的基础占用 |
| 芯片层 | CPU/GPU/NPU 后端、内存带宽、调度策略 | 决定能效和持续性能 |
| 任务层 | 实时 vs 批处理、持续推理 vs 间歇推理、LoRA 是否热切换 | 决定热峰值和用户感知 |

### 3.2 敏感度排序

在没有实机数据前，建议按以下优先级控制风险：

1. 上下文长度和输出长度。
2. 模型规模。
3. 量化位宽。
4. 后端选择。
5. 并发数量。
6. LoRA / adapter 加载方式。

### 3.3 工程建议

- 所有端侧生成任务必须支持取消。
- UI 要默认流式输出，降低感知延迟。
- 连续推理应有 thermal guard：温度、低电量、后台状态触发降级。
- 对语音场景，用 VAD 切段，避免把静音也送入 ASR。
- 对 Agent 场景，用任务队列避免 VLM、planner、critic 同时抢模型。

## 4. 手机端大模型部署现状

### 4.1 Android

Android 当前有两条主线：

- **系统共享模型**：Gemini Nano 通过 AICore 提供，ML Kit GenAI 暴露 Prompt、Summarization、Proofreading、Rewriting、Image Description、Speech Recognition 等高层能力。Google 文档同时说明有设备支持差异、配额、后台调用限制。
- **应用自带模型**：llama.cpp、MNN、MLC LLM、ExecuTorch、ONNX Runtime QNN 等路线可以加载自带模型，但需要自己处理模型包、运行时、内存、后端、生命周期。

重要变化：Android NNAPI 已在 Android 15 被废弃，Google 推荐迁移到可更新的运行时、AICore 或其他现代路径。

### 4.2 iOS

iOS 当前优先看：

- Apple Foundation Models：适合系统级文本生成、结构化输出、工具调用等能力。
- Core ML / MLX：适合自带模型和更深控制，但需要处理包体、内存、模型格式、后台策略。

### 4.3 手机是不是“专用算力盒子”

结论：**不是。手机是强交互端和短时本地推理端，不是长时间无人值守推理端。**

| 维度 | 手机 | 算力盒子 |
|---|---|---|
| 供电 | 电池约束强 | 可持续供电 |
| 散热 | 受握持和机身厚度限制 | 可主动散热 |
| OS 生命周期 | 前后台限制强 | 可跑 daemon |
| 交互 | 摄像头、麦克风、传感器强 | 交互依赖外设 |
| 适合任务 | 短任务、即时任务、隐私任务 | 长任务、共享服务、批处理 |

## 5. 算力盒子形态调研

### 5.1 盒子的价值

算力盒子的真实价值不是“比手机更酷”，而是：

- 常供电。
- 更好散热。
- 可挂局域网。
- 可被多个客户端共享。
- 可以运行本地 Gateway。
- 可以承担长转录、批量摘要、家庭/办公室多设备协同。

### 5.2 和手机协同的三种链路

| 链路 | 适合场景 | 风险 |
|---|---|---|
| Bluetooth / BLE 控制，Wi-Fi 数据 | 可穿戴或手机触发盒子任务 | 蓝牙带宽不适合大模型数据 |
| Wi-Fi Direct / LAN | 家庭或办公室低延迟共享推理 | 网络发现、鉴权和稳定性要设计 |
| USB-C tethering | 固定测试或专用硬件扩展 | 用户体验笨重 |

### 5.3 市场启发

AI Pin、Rabbit R1、录音笔/吊坠类产品说明：如果硬件只是把请求转发给云端，且缺少稳定的高频场景，很难长期替代手机。相反，录音、会议、转写、摘要这类明确任务更容易形成专用硬件价值。

### 5.4 决策矩阵

| 形态 | 端侧直接部署 | 手机协同 | 算力盒子 |
|---|---:|---:|---:|
| 隐私短任务 | 高 | 中 | 中 |
| 长时间转录 | 中 | 中 | 高 |
| 可穿戴交互 | 低 | 高 | 中 |
| 多设备共享 | 低 | 中 | 高 |
| 低成本量产 | 中 | 高 | 中 |
| 产品复杂度 | 中 | 高 | 高 |

## 6. 端侧模型优化方法综述

### 6.1 优化分类表

| 方法 | 适用阶段 | 收益 | 复杂度 | 风险 |
|---|---|---|---|---|
| 选小模型 | 立项阶段 | 极高 | 低 | 能力不足 |
| INT4 / GGUF / AWQ / GPTQ | 首版验证 | 高 | 中 | 质量下降、格式绑定 |
| KV Cache 控制 | 多轮和长文 | 高 | 中 | 历史丢失 |
| 流式输出 | 用户交互 | 高 | 低 | UI 复杂度小幅增加 |
| LoRA 合并部署 | 场景定制 | 中 | 中 | 多版本管理 |
| LoRA 动态加载 | 多场景切换 | 中 | 高 | 内存和延迟不稳定 |
| 投机解码 | decode 瓶颈 | 中 | 高 | 小模型一致性、实现复杂 |
| NPU / 算子优化 | 大规模产品 | 高 | 很高 | 设备碎片化、fallback |

### 6.2 能力优化 vs 场景优化

- 面向能力：追求通用问答、泛化、复杂推理。适合云端或高端设备。
- 面向场景：针对转录、翻译、摘要、意图识别、结构化输出优化。更适合端侧。

产品应优先做场景优化：明确 prompt、schema、输入长度和失败处理，比盲目升级大模型更有效。

### 6.3 优先投入建议

1. 量化和模型尺寸控制。
2. 上下文预算和 KV Cache 策略。
3. Local Gateway 调度、流式输出、取消和超时。
4. 根据目标设备评估 MNN / llama.cpp / MLC LLM / ExecuTorch / QNN。
5. 只有在目标设备和目标任务明确后，才投入 NPU/算子专项。

## 7. 端侧部署-调用软件栈

### 7.1 分层图

```text
Application
  -> Local API / SDK
  -> Gateway / Session / Scheduler
  -> RuntimeAdapter
  -> Model package / tokenizer / chat template
  -> CPU / GPU / NPU backend
```

### 7.2 候选方案

| 方案 | 优势 | 短板 | 推荐定位 |
|---|---|---|---|
| ML Kit GenAI / AICore | 系统共享模型，隐私和更新由系统管理 | 设备覆盖、配额、后台限制 | Android App 首选高层能力 |
| Apple Foundation Models | 原生系统模型能力 | 平台绑定 | iOS App 首选 |
| llama.cpp | GGUF 生态成熟，OpenAI-compatible server 可用，多后端 | 移动产品化需要封装 | baseline 和本地 Gateway |
| MNN | 移动端轻量推理，关注 on-device LLM | 生态和模型格式需适配 | Android/iOS 嵌入式候选 |
| MLC LLM | 编译型部署，Android/iOS/Web 支持 | 构建链较重，需实机 GPU | GPU 优化和研究验证 |
| ExecuTorch | PyTorch Edge 官方路线 | 需要 export/lowering 流程 | PyTorch 模型产品化 |
| ONNX Runtime QNN | Qualcomm HTP/GPU 后端 | 量化、QNN SDK、算子覆盖要求高 | Snapdragon 定向优化 |

### 7.3 最小闭环 Demo

建议实现一个不绑定具体运行时的最小闭环：

```text
POST /v1/chat/completions
  -> RequestPolicy
  -> SessionManager
  -> RuntimeAdapter(llama.cpp first)
  -> stream tokens
  -> MetricsLogger
```

验收：

- 支持本地模型列表。
- 支持流式输出。
- 支持取消。
- 支持最大上下文和最大输出限制。
- 支持记录 TTFT、decode tok/s、峰值内存、温度、错误码。
- 可把 RuntimeAdapter 从 llama.cpp 换成 MNN/MLC/System SDK，而不改业务层。

## 8. 端云协同策略

### 8.1 四种调度模式

| 模式 | 说明 | 适合任务 |
|---|---|---|
| 纯端 | 完全本地执行 | 隐私短任务、离线、低延迟 |
| 纯云 | 完全云端执行 | 长上下文、复杂推理、多模态生成 |
| 先端后云 | 端侧先出结果，云端补强 | 摘要、转录后润色、翻译校验 |
| 先云后端 | 云端生成主结果，端侧做脱敏/缓存/展示 | 高质量内容生成、复杂问答 |
| 分流判别 | 路由器按任务和状态选择 | 产品化默认模式 |

### 8.2 路由判别器

```text
Input
  -> privacy_score
  -> task_type
  -> input_length
  -> latency_budget
  -> device_state
  -> network_state
  -> cost_budget
  -> route(edge | cloud | hybrid)
```

### 8.3 必须本地的任务

- 未经授权的录音、联系人、位置、医疗、法律、企业会议内容。
- 弱网和离线下的基础交互。
- 高频短指令和即时反馈。
- 上传成本明显高于本地推理成本的低价值任务。

### 8.4 必须云端或云端优先的任务

- 长文档、多文档、长会议全量推理。
- 需要最新知识或联网工具。
- 高质量图片/视频生成。
- 专业领域高风险推理。

## 9. 云端多模态能力基准测评

### 9.1 为什么要做云端基准

端侧能力必须有云端参照，否则无法判断“端侧够不够用”。云端基准不只是模型榜单，还要覆盖：

- 文本推理。
- 视觉理解。
- ASR。
- TTS。
- 翻译。
- 图像生成。
- 视频理解/生成。
- 工具调用和结构化输出。
- 延迟、价格、配额和区域可用性。

### 9.2 供应商维度

| 供应商 | 关注点 |
|---|---|
| OpenAI | 文本、多模态、Realtime、ASR/TTS、工具调用、价格页变化 |
| Anthropic | 长上下文、文本推理、工具使用、安全策略 |
| Google Gemini | 多模态、Android/AICore 生态、Gemini API 价格 |
| DeepSeek | 成本和中文推理能力，需单独验证多模态覆盖 |
| DeepL | 翻译质量、术语表、企业文档翻译 |
| 国内云厂商 | 合规、中文语音/翻译、部署区域和价格 |

### 9.3 建议基准表

| 维度 | 指标 |
|---|---|
| 质量 | 人工评分、BLEU/COMET、WER/CER、结构化输出成功率 |
| 延迟 | TTFT、完整响应时间、P95 |
| 成本 | 输入/输出 token、音频分钟、图像/视频单价 |
| 稳定性 | 错误率、限流、重试成功率 |
| 合规 | 数据保留、区域、企业条款 |
| 可集成性 | SDK、流式、工具调用、批处理、日志 |

价格和配额变化快，报告只保存方法和链接，不固化长期数值。

## 10. 场景专题：转录 ASR

### 10.1 本地模型路线

| 方案 | 特点 | 适合 |
|---|---|---|
| Whisper tiny/base/small | 模型公开，生态成熟，多语言 | 离线 baseline、英文/多语种实验 |
| FunASR / Paraformer / SenseVoice | 中文和工业 ASR 生态强，支持流式、说话人、OpenAI-compatible API 等方向 | 中文会议、实时转写、端边服务 |
| ML Kit Speech Recognition GenAI | Android 系统能力，设备支持差异 | Android App 高层 API |

Whisper 官方仓库给出 tiny/base/small/medium/large/turbo 等模型规模和显存/速度权衡；FunASR 仓库提供中文长音频 benchmark、流式和 OpenAI-compatible API 等信息。实际产品应自己测 WER/CER。

### 10.2 端云分工

| 场景 | 推荐 |
|---|---|
| 实时字幕 | 本地 VAD + 本地 ASR，云端可异步纠错 |
| 会议纪要 | 本地录音和初转写，云端生成高质量摘要 |
| 医疗/法律/企业会议 | 默认本地，上传需显式授权和脱敏 |
| 长音频归档 | 盒子或云端批处理，手机不适合长时间高负载 |

### 10.3 实测设计

必须测：

- 中文普通话、英文、中英混合。
- 噪声、远场、多人重叠。
- 实时流和离线批处理。
- WER/CER、分段延迟、功耗、温度。
- VAD 错切、漏切对最终摘要的影响。

## 11. 场景专题：翻译

### 11.1 本地翻译能力边界

Google ML Kit on-device translation 支持 50+ 语言，动态管理语言包，并在设备上执行；同时文档明确说明更适合 casual/simple translations，非英语互译会通过英语作为中间语言，质量可能受影响。

因此端侧翻译适合：

- 短句、菜单、提示语。
- 常用中英互译。
- 离线和隐私敏感文本。
- 实时对话中的低延迟初稿。

不适合直接作为唯一结果：

- 法律、医疗、合同。
- 长文档和文学翻译。
- 低资源语言和长尾语言对。
- 要求术语一致性的企业翻译。

### 11.2 LLM 翻译 vs 专用翻译系统

| 方案 | 优势 | 风险 |
|---|---|---|
| 本地小 LLM | 可控、离线、可结合上下文 | 术语一致性和长文质量不稳定 |
| ML Kit on-device translation | 系统化、轻量、语言包管理 | 面向简单翻译，高保真需云端 |
| DeepL / 云端翻译 | 高质量、术语表、企业能力 | 成本、网络、隐私 |
| 大模型云端翻译 | 可解释、可按风格和上下文改写 | 成本和一致性需评估 |

### 11.3 是否做 LoRA

不建议一开始为翻译做 LoRA。先建立：

- 术语表。
- 翻译记忆。
- prompt/schema。
- 人工评测集。
- 自动指标：BLEU/COMET + 人工偏好。

只有当固定场景、固定语对、固定风格长期存在，且 prompt/术语表不足时，再评估 LoRA。

## 12. 建议的实测计划

### 12.1 基础矩阵

| 维度 | 值 |
|---|---|
| 设备 | 1 台旗舰 Android、1 台 iPhone、1 台边缘盒子 |
| 模型 | 1B、3B、7B 各一个；ASR 至少 Whisper small + FunASR/SenseVoice |
| 运行时 | llama.cpp baseline，Android 加 MNN/MLC/系统 SDK，iOS 加 Foundation Models |
| 任务 | 摘要、翻译、转录、工具参数生成 |
| 指标 | TTFT、decode tok/s、峰值内存、温度、功耗、失败率、质量评分 |

### 12.2 两周交付物

第 1 周：

- 完成硬件表、软件栈表、端云路由策略。
- 跑通 Local Gateway baseline。
- 完成 1B/3B 模型的短任务测评。

第 2 周：

- 完成 7B 可行性边界测评。
- 完成 ASR 和翻译场景测评。
- 输出“手机直跑 vs 手机协同 vs 算力盒子”的决策矩阵。

### 12.3 结论门槛

可以进入产品化的最低门槛：

- P95 首 token 延迟小于 1.5 秒，短任务完整响应小于 5 秒。
- 连续 10 分钟任务无崩溃、无严重热降频。
- 低电量和后台状态有明确降级。
- 本地结果和云端结果 schema 一致。
- 敏感输入默认不上传。

## Sources

- Apple Newsroom: [iPhone 17 Pro and A19 Pro local language model positioning](https://www.apple.com/newsroom/2025/09/apple-unveils-iphone-17-pro-and-iphone-17-pro-max/)
- Apple Developer: [Foundation Models](https://developer.apple.com/documentation/foundationmodels)
- Google Developers: [ML Kit GenAI APIs](https://developers.google.com/ml-kit/genai)
- Android Developers: [Gemini Nano](https://developer.android.com/ai/gemini-nano)
- Android Developers: [NNAPI Migration Guide](https://developer.android.com/ndk/guides/neuralnetworks/migration-guide)
- Qualcomm: [Snapdragon 8 Elite Gen 5](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-8-elite-gen-5)
- MediaTek: [Dimensity 9500](https://www.mediatek.com/products/smartphones/mediatek-dimensity-9500)
- ggml-org: [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Alibaba: [MNN](https://github.com/alibaba/MNN)
- MLC AI: [MLC LLM Android SDK](https://llm.mlc.ai/docs/deploy/android.html)
- PyTorch: [ExecuTorch](https://docs.pytorch.org/executorch/stable/index.html)
- ONNX Runtime: [QNN Execution Provider](https://onnxruntime.ai/docs/execution-providers/QNN-ExecutionProvider.html)
- arXiv: [PowerInfer-2](https://arxiv.org/abs/2406.06282)
- OpenAI: [Whisper](https://github.com/openai/whisper)
- ModelScope: [FunASR](https://github.com/modelscope/FunASR)
- Google Developers: [ML Kit on-device translation](https://developers.google.com/ml-kit/language/translation)
- DeepL: [DeepL API](https://www.deepl.com/en/pro)
- OpenAI: [API pricing](https://platform.openai.com/docs/pricing)
- Anthropic: [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Google AI: [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- DeepSeek: [API pricing](https://api-docs.deepseek.com/quick_start/pricing)

