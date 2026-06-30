# 端云协同

端云协同的目标不是简单地把任务分成“端侧”或“云端”，而是基于隐私、延迟、质量、成本和可用性做动态路由。

## 路由维度

| 维度 | 端侧优先 | 云端优先 |
|---|---|---|
| 隐私 | 私人文本、联系人、位置、录音、设备状态 | 已公开或已授权上传的数据 |
| 延迟 | 短输入、短输出、交互即时反馈 | 长推理、批处理、可等待任务 |
| 网络 | 离线、弱网、漫游 | 稳定网络 |
| 成本 | 高频小任务 | 低频高价值复杂任务 |
| 质量 | 模板化、结构化、局部任务 | 专业推理、最新知识、多文档综合 |
| 能耗 | 短时轻量任务 | 设备发热或电量低时 |

## 常见模式

| 模式 | 描述 | 示例 |
|---|---|---|
| 端侧先答 | 端侧快速生成初版，云端补强或校验 | 摘要、翻译、邮件草稿 |
| 云端兜底 | 端侧失败、置信度低或超出预算时升级 | 长文档问答、复杂规划 |
| 端侧过滤 | 端侧先做脱敏、压缩、分类，再上传最小必要信息 | 录音摘要、图片描述 |
| 双路并行 | 端侧先返回即时结果，云端稍后返回高质量版本 | 会议纪要、客服建议 |
| 策略固定 | 某些数据永不上云，某些任务永远走云 | 合规场景、专业推理场景 |

## 路由器设计

推荐把路由逻辑从业务代码中独立出来：

```text
Request
  -> PrivacyClassifier
  -> TaskClassifier
  -> DeviceStateProbe
  -> CostAndLatencyPolicy
  -> RouteDecision(edge | cloud | hybrid)
  -> ResultMerger
```

路由决策应包含：

- route：`edge`、`cloud` 或 `hybrid`。
- reason：为什么这么选，便于调试和合规审计。
- budget：最大 tokens、最大时延、最大重试次数。
- fallback：失败时如何降级。
- redaction：上传前需要删除或压缩的字段。

## 用户体验原则

- 不让用户感知“切换”：端侧和云端输出格式要一致。
- 不暴露底层错误：云端失败时保留端侧可用结果。
- 明确隐私边界：用户应知道哪些内容会离开设备。
- 支持取消：长任务必须可取消，取消后清理队列和临时上下文。
- 保留来源：云端补强的结果应标记为联网或远端增强。

## 示例策略

```text
if input.contains_sensitive_data:
    route = edge
elif device.battery_low or device.thermal_hot:
    route = cloud
elif task.requires_latest_knowledge or input.tokens > edge_context_budget:
    route = cloud
elif task.is_short_and_frequent:
    route = edge
else:
    route = hybrid
```

这只是策略框架，正式产品应结合用户授权、法规、成本和质量评测调整。

## 验收标准

一个可用的端云协同系统至少应验证：

- 敏感输入不会被默认上传。
- 弱网时有端侧可用路径。
- 云端超时时有确定降级结果。
- 同一任务在端侧和云端输出 schema 一致。
- 路由原因可记录、可复现、可调试。

