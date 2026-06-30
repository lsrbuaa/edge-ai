# 本地 API 与 Gateway

本地 API 的目标是把端侧模型从“一个模型文件”变成“一个可被应用稳定调用的本地能力”。这对 Agent、自动化、多应用共享和研发验证尤其重要。

## 为什么需要服务层

没有服务层时，上层应用会直接耦合模型、运行时和硬件后端。一旦切换模型格式或设备，业务代码就会被迫修改。

服务层提供：

- 统一接口：对上层暴露稳定 API。
- 模型生命周期：下载、加载、卸载、预热和版本切换。
- 会话管理：上下文裁剪、KV Cache 复用、历史摘要。
- 调度控制：队列、优先级、取消、超时和并发限制。
- 安全边界：本地权限、调用方鉴权、数据留存策略。
- 路由能力：端侧、云端、混合和降级。

## API 形态

| 形态 | 优势 | 适用场景 |
|---|---|---|
| OpenAI-compatible HTTP | 生态兼容，调试方便 | 本地开发、桌面、边缘盒子 |
| gRPC | 类型明确，流式能力强 | 多语言客户端、服务间调用 |
| Binder/AIDL | Android 原生进程间通信 | Android 系统级或多 App 共享 |
| App Intents / Shortcuts | 系统入口友好 | iOS 生态集成 |
| In-process SDK | 延迟低，集成简单 | 单 App、自带模型 |

## 最小接口

建议本地服务至少提供：

```http
GET /v1/models
POST /v1/chat/completions
POST /v1/embeddings
POST /v1/responses
POST /v1/moderate-local
GET /v1/health
```

最小请求字段：

```json
{
  "model": "local-default",
  "messages": [
    {"role": "system", "content": "You are a local assistant."},
    {"role": "user", "content": "Summarize this note."}
  ],
  "stream": true,
  "max_tokens": 256,
  "temperature": 0.2,
  "route": "edge-preferred"
}
```

最小响应字段：

```json
{
  "id": "local-req-001",
  "model": "local-default",
  "route": "edge",
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "..."
      }
    }
  ],
  "usage": {
    "prompt_tokens": 128,
    "completion_tokens": 64
  }
}
```

## 安全要求

- 默认只监听 `127.0.0.1`，不要暴露到局域网。
- 如果需要局域网访问，必须启用 token、mTLS 或设备配对。
- 日志默认不记录完整 prompt，可记录 hash、长度、路由和错误码。
- 模型输出不能直接执行系统动作，工具调用必须经过权限检查。
- 支持清理会话、删除模型和撤销调用方授权。

## 调度策略

端侧资源有限，服务层需要主动拒绝或排队：

- 同一时间只允许有限的生成任务。
- 高优先级交互请求可以取消低优先级后台任务。
- 长上下文请求超过预算时先摘要、截断或转云端。
- 设备过热或低电量时暂停端侧重任务。

## 产品化 checklist

- [ ] 有健康检查和模型状态接口。
- [ ] 有流式输出和取消接口。
- [ ] 有请求超时和最大 tokens 限制。
- [ ] 有模型版本和回滚策略。
- [ ] 有端云路由日志。
- [ ] 有隐私和数据删除策略。
- [ ] 有设备级 benchmark。
- [ ] 有崩溃恢复和冷启动策略。

