# Edge AI Research

端侧 AI 与端侧大模型系统研究笔记。这个仓库聚焦手机、可穿戴、车机、IoT 与边缘盒子上的本地推理：硬件边界、模型选型、运行时栈、优化方法、本地 API 化和端云协同。

> 脱敏说明：本仓库只包含重新组织后的公开研究内容。原始调研材料、演示文档、表格、PDF、网页抓取和任何非公开上下文均不进入仓库。

## 阅读路径

1. [研究总览](docs/00-overview.md)：先建立端侧 AI 的问题框架。
2. [硬件边界](docs/01-hardware.md)：理解内存、带宽、功耗与 NPU 的真实约束。
3. [模型选型](docs/02-models.md)：按设备形态和任务复杂度选择模型规模。
4. [部署栈](docs/03-runtime-stack.md)：理解系统 SDK、应用自带运行时和本地服务三类路线。
5. [优化方法](docs/04-optimization.md)：量化、KV Cache、LoRA 与硬件后端的优先级。
6. [端云协同](docs/05-edge-cloud.md)：决定任务在端上跑、云上跑，还是混合执行。
7. [本地 API](docs/06-local-api.md)：把端侧模型封装成稳定服务接口。
8. [部署深度调研](docs/10-deployment-deep-research.md)：按 11 个课题重做的端侧大模型部署研究。

## 研究范围

- 端侧大模型：1B-8B 级语言模型、多模态轻量模型、系统级共享模型。
- 设备形态：手机、笔记本、可穿戴、车机、IoT、边缘盒子。
- 工程栈：Apple Foundation Models、Android Gemini Nano / ML Kit GenAI、llama.cpp、MLC LLM、MNN、ExecuTorch、ONNX Runtime QNN 等公开技术路线。
- 产品策略：离线可用、隐私保护、低延迟、成本控制、端云协同、工具调用和本地 Gateway。

## 不包含

- 不包含任何原始材料、未公开路演文档、商业计划、客户信息或测试设备清单。
- 不提供模型权重下载，不镜像第三方数据集。
- 不声称覆盖所有厂商或所有 SoC 的最新参数；快速变化的信息以官方资料为准。

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    ├── 00-overview.md
    ├── 01-hardware.md
    ├── 02-models.md
    ├── 03-runtime-stack.md
    ├── 04-optimization.md
    ├── 05-edge-cloud.md
    ├── 06-local-api.md
    ├── glossary.md
    └── references.md
```

## 引用原则

本仓库优先引用官方文档、论文、开源项目主页和厂商技术资料。关键来源集中在 [references.md](docs/references.md)。

## License

Unless otherwise noted, the content in this repository is licensed under
[CC BY 4.0](LICENSE).
