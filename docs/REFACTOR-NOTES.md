# REFACTOR-NOTES:基于 AgentX 开源项目的深入重构记录

> 本文件回答三个问题:**原项目提供什么、我改了什么/为什么改、还有哪些技术债**。
> 供面试官对照源码验证,所有路径均相对 `AgentX/src/main/java/org/xhy/`。

---

## 1. 上游与项目边界

- **上游**:[lucky-aeon/AgentX](https://github.com/lucky-aeon/AgentX)(MIT License,本仓库保留上游 LICENSE)
- **本仓库定位**:在开源 AgentX 平台基础上**深入重构/二次开发**的学习项目,核心链路(工作流引擎、工具预设防注入、上下文管理、记忆、RAG、Trace)独立设计并演进
- **诚实声明**:非"从零原创"。面试如被问及,表述为"基于开源项目二开,核心模块自己实现并做了生产级补全"

## 2. 原项目提供什么(继承部分)

- DDD 四层骨架(interfaces / application / domain / infrastructure)
- 基础的 Agent CRUD、模型服务商配置、部分前端页面框架
- 整体工程结构沿用,便于在真实规模上做重构(后端 753 个 Java 类,见 EVIDENCE)

## 3. 我做了什么 / 重构了什么(可逐文件验证)

### 3.1 自研 Agent 工作流引擎(状态机 + 事件总线 + 模板方法)

不依赖 LangChain 高层编排,核心流程全部自研,理由:平台需要明确状态机、跨会话上下文、工具预设参数、计费、Trace、失败恢复,官方高层 Agent 把流程封装在框架内部,业务插不进去。

| 设计 | 源码位置(相对 org.xhy/) | 验证点 |
|---|---|---|
| 模板方法:消息处理主链路 | `application/conversation/service/message/AbstractMessageHandler.java` | `chat()`:建连接 → 余额校验 → 构建历史 → 按需 ToolProvider → 流式/同步分发 |
| 模板方法:子类阶段实现 | `application/conversation/service/message/agent/handler/AbstractAgentHandler.java` | `handle → shouldHandle → processEvent → transitionToNextState` |
| 任务状态机 | `application/conversation/service/message/agent/workflow/AgentWorkflowState.java` | `INITIALIZED → TASK_SPLITTING → … → COMPLETED/FAILED`,含等待用户输入状态 |
| 事件总线 | `application/conversation/service/message/agent/event/AgentEventBus.java` | 按状态注册 Handler,`transitionTo()` 发布 AgentWorkflowEvent |
| 工具编排 | `application/conversation/service/message/agent/AgentToolManager.java` | `createToolProvider()` → McpToolProvider,工具结果回填继续生成 |
| 双通道传输 | `infrastructure/transport/MessageTransport.java` | SSE / Sync 策略模式统一 |

### 3.2 LangChain4j fork:MCP 工具预设参数(防提示词注入)

- **动机**:Agent 创建者需给工具预填账号/密码/路径,且不能让使用者通过提示词注入拿到
- **做法**:fork LangChain4j 的 McpClient,在工具调用前注入 preset params(见 `AgentToolManager` 及依赖的 MCP 客户端)
- **为什么不用官方**:LangChain4j 原版无预设参数能力,只能 fork 改源码后锁版本维护

### 3.3 上下文与 Token 管理

`SessionEntity / MessageEntity / ContextEntity`(三表)承载会话;溢出策略:
- `domain/token/service/impl/SlidingWindowTokenOverflowStrategy.java` — 滑动窗口
- `domain/token/service/impl/SummarizeTokenOverflowStrategy.java` — 摘要压缩

### 3.4 长期记忆

`domain/memory/`:`MemoryDomainService` 驱动 LLM 抽取 → SHA-256 去重 → 向量落库 → 相关度+重要性召回(详见 memory 包与 infrastructure/memory 实现)

### 3.5 基础设施与可观测性

- `infrastructure/llm/`:LLMProviderService / LLMServiceFactory(多服务商协议适配)
- `infrastructure/mq/core/MessageEnvelope.java`:RabbitMQ 异步任务、手动 ACK、traceId 透传
- `infrastructure/mcp_gateway/MCPGatewayService.java`:MCP 统一网关客户端
- `domain/trace`:全链路 Trace(汇总/明细两表、事件驱动、两阶段 Token 记录)

### 3.6 应用层用例(AgentAppService)

`application/agent/service/AgentAppService.java`:如 createAgent = 余额预检 → 创建 Agent → 建工作区 → 扣费 的完整用例;事务统一放 Application 层而非 Domain 层。

## 4. 为什么这么重构(选型判断)

1. **Agent 编排 ≠ 调 model.run()**:需要表达 `WAITING_INPUT_FOR_TASK_SPLIT` 这类业务状态,官方高层编排做不到
2. **DDD 用在复杂流程而非 CRUD**:领域边界(计费/任务/会话/记忆/RAG/Trace 各自成包)、依赖方向严格向内、手写 Assembler 屏蔽敏感字段
3. **双语言网关选型**:Go(MCP 网关)高并发连接管理;Java 网关做模型高可用(熔断状态机、会话亲和)

## 5. 已知技术债(不回避)

- `AgentEventBus` 当前用**静态注册表**实现 Handler 注册:当时为快速解耦,后续可迁移到 Spring 事件或依赖注入
- 部分上游继承代码的测试覆盖待补(见 EVIDENCE 测试现状)
