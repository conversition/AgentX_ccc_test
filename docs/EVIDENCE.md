# EVIDENCE:核心模块源码路径索引

> 用途:让面试官可以**点进去逐文件验证**。所有路径相对 `AgentX/src/main/java/org/xhy/`(后端)或 `agentx-frontend-plus/`(前端)。

## 工程规模(可核验)

- 后端 Java 源文件:**753 个**(`AgentX/src/main/java/org/xhy/`)
- DDD 分层:interfaces 116 / application 216 / domain 251 / infrastructure 169
- 领域模块 22 个(agent、conversation、token、memory、rag、task、tool、billing、trace、scheduledtask 等)
- 测试位于 `AgentX/src/test/java/org/xhy/`(JUnit;另有若干 main 方法联调类)

## 一、Agent 工作流引擎(自研核心)

| 模块 | 源码路径 | 一句话验证点 |
|---|---|---|
| 消息主链路模板方法 | `application/conversation/service/message/AbstractMessageHandler.java` | `chat()` 全流程编排 |
| Agent 子类处理链 | `application/conversation/service/message/agent/handler/AbstractAgentHandler.java` | handle/shouldHandle/processEvent/transitionToNextState |
| 任务状态机 | `application/conversation/service/message/agent/workflow/AgentWorkflowState.java` | 7+ 业务状态定义 |
| 事件总线 | `application/conversation/service/message/agent/event/AgentEventBus.java` | 按状态注册与发布 |
| 工具管理器 | `application/conversation/service/message/agent/AgentToolManager.java` | McpToolProvider 构建、预设参数注入 |
| 双通道传输 | `infrastructure/transport/MessageTransport.java` | SSE / Sync 策略 |

## 二、上下文 / Token 管理

| 模块 | 源码路径 | 验证点 |
|---|---|---|
| 会话三表模型 | `domain/conversation/model/SessionEntity.java` / `MessageEntity.java` / `ContextEntity.java` | 跨请求上下文恢复 |
| 滑动窗口策略 | `domain/token/service/impl/SlidingWindowTokenOverflowStrategy.java` | 超阈值裁历史 |
| 摘要策略 | `domain/token/service/impl/SummarizeTokenOverflowStrategy.java` | 长对话压缩 |
| 策略工厂 | `domain/token/service/TokenOverflowStrategyFactory.java` | 可插拔策略 |

## 三、记忆 / RAG

| 模块 | 源码路径 | 验证点 |
|---|---|---|
| 记忆领域服务 | `domain/memory/service/MemoryDomainService.java` | 抽取/去重/召回编排 |
| 记忆模型 | `domain/memory/model/MemoryItemEntity.java` 等 | 落库结构 |
| RAG 文档切分 | `infrastructure/rag/`(processor/splitter) | 解析与切片 |
| RAG 检索实现 | `infrastructure/rag/`(retriever/embedding) | pgvector 混合检索 + Rerank |

## 四、基础设施

| 模块 | 源码路径 | 验证点 |
|---|---|---|
| LLM 多服务商 | `infrastructure/llm/LLMServiceFactory.java` / `LLMProviderService.java` | OpenAI 协议兼容、多商切换 |
| MCP 网关客户端 | `infrastructure/mcp_gateway/MCPGatewayService.java` | 统一网关接入 |
| 消息队列 | `infrastructure/mq/core/MessageEnvelope.java` | 异步任务/手动 ACK/traceId |
| 应用用例 | `application/agent/service/AgentAppService.java` | createAgent 完整用例(预检→创建→扣费) |

## 五、测试现状

- `AgentX/src/test/java/org/xhy/`:JUnit 测试含计费链路(Product→Rule→Strategy)、token 溢出策略、延迟任务队列、文档切分等(搜索 `*Test.java`)
- 主要联调类(需真实 API Key):ChatTest / MCPStandTest / OssUploadTest 等

## 六、前端

- `agentx-frontend-plus/`(Next.js 15 + TypeScript):对话端、管理端、工具市场、知识库等页面

> 诚实备注:本索引指向的类可能随迭代移动,若路径失效以 git 历史为准;面试时建议提前在本地 clone 熟悉 5~8 个关键类,可现场逐行讲解。
