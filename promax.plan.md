# AgentX 技术模块学习计划 (Promax)

## 学习理念

**以功能模块为中心，不拘泥于编程语言**

您已掌握 Python + SQL，本计划以**技术模块**为单位，学习市面上的主流业务框架实现。每个模块都强调：
- 理解核心概念
- 掌握主流框架
- 完成产出任务
- 验证学习成果

---

## 技术栈总览

| 模块类别 | 主流框架/技术 | 语言 |
|----------|---------------|------|
| 后端框架 | FastAPI / Django | Python |
| ORM | SQLAlchemy 2.0 | Python |
| 认证授权 | JWT / OAuth2 / Authlib | Python |
| 消息队列 | RabbitMQ + Celery | Python |
| 缓存 | Redis | Python |
| 文件存储 | S3 / OSS | Python |
| 实时通信 | WebSocket / SSE | Python |
| Agent框架 | LangChain / LangChain4j | Python/Java |
| RAG | ChromaDB / FAISS / Milvus | Python |
| 前端框架 | React + TypeScript | TypeScript |

---

## 学习阶段总览

```
第一阶段：基础设施搭建（Day 1-14）
    ↓
第二阶段：认证与权限模块（Day 15-21）
    ↓
第三阶段：数据与存储模块（Day 22-35）
    ↓
第四阶段：消息与任务模块（Day 36-42）
    ↓
第五阶段：Agent 核心模块（Day 43-56）
    ↓
第六阶段：RAG 与知识模块（Day 57-70）
    ↓
第七阶段：前端交互模块（Day 71-84）
    ↓
第八阶段：部署与运维（Day 85-90）
```

---

## 第一阶段：基础设施搭建

### Day 1-2：开发环境与项目架构

**学习目标**：搭建 Python 后端项目，理解分层架构

**核心概念**：
- 项目分层结构（API → Service → Repository）
- 依赖注入模式
- 配置管理（环境变量）
- 日志规范

**产出任务**：
- [ ] 创建 `project structure` 目录
- [ ] 编写 `requirements.txt`（FastAPI、SQLAlchemy、Pydantic等）
- [ ] 创建项目分层目录结构
- [ ] 编写基础配置模块 `config.py`
- [ ] 编写统一日志模块 `logger.py`

**验证方式**：能够启动 FastAPI 服务并访问 `/health` 端点

---

### Day 3-4：API 设计规范

**学习目标**：掌握 RESTful API 设计，理解参数校验和响应格式

**核心概念**：
- RESTful 路由设计
- 请求参数校验（Pydantic）
- 统一响应格式
- 错误处理规范

**产出任务**：
- [ ] 创建 `schemas/` 目录，定义基础响应模型
- [ ] 编写统一错误处理中间件
- [ ] 创建示例 API 路由 `app/api/v1/agents.py`
- [ ] 编写 API 文档注释

**验证方式**：API 通过 Swagger UI 可访问，参数校验生效

---

### Day 5-7：数据库连接与 ORM 基础

**学习目标**：掌握 SQLAlchemy 2.0，理解 ORM 模式

**核心概念**：
- SQLAlchemy 2.0 新特性
- Session 与 Engine 管理
- 模型定义与映射
- 基础 CRUD 操作

**产出任务**：
- [ ] 创建 `database.py` 数据库连接模块
- [ ] 定义 `Agent` 模型类
- [ ] 实现 `AgentRepository` 仓储类
- [ ] 编写单元测试验证 CRUD

**验证方式**：`pytest` 测试通过，数据库操作正常

---

### Day 8-10：FastAPI 框架深入

**学习目标**：掌握 FastAPI 依赖注入、生命周期、中间件

**核心概念**：
- Depends 依赖注入
- 生命周期事件（startup/shutdown）
- 中间件模式
- 路由分组与前缀

**产出任务**：
- [ ] 重构项目使用 Depends 注入仓储
- [ ] 添加 startup 事件初始化数据库
- [ ] 编写日志中间件记录请求
- [ ] 创建 `app/api/v1/` 路由分组

**验证方式**：启动服务无报错，中间件正常记录日志

---

### Day 11-14：项目结构实战

**学习目标**：将 AgentX 的分层架构用 Python 实现

**核心概念**：
- 四层架构（Interface → Application → Domain → Infrastructure）
- 依赖反转原则
- 工厂模式创建对象
- 业务异常定义

**产出任务**：
- [ ] 创建 DDD 分层目录结构
- [ ] 实现 `AgentDomainService` 领域服务
- [ ] 实现 `AgentAppService` 应用服务
- [ ] 实现 `AgentRepository` 仓储
- [ ] 编写 API 控制器调用应用服务

**验证方式**：能够通过 API 创建、查询 Agent

---

## 第二阶段：认证与权限模块

### Day 15-16：JWT 认证

**学习目标**：理解 JWT 认证机制，实现 Token 管理

**核心概念**：
- JWT 结构（Header、Payload、Signature）
- Access Token 与 Refresh Token
- Token 校验与刷新
- 黑名单机制

**产出任务**：
- [ ] 创建 `security.py` 认证工具模块
- [ ] 实现 Token 生成与校验函数
- [ ] 创建登录 API `/auth/login`
- [ ] 添加 JWT 中间件保护路由

**验证方式**：登录获取 Token，受保护接口需携带 Token

---

### Day 17-18：用户权限管理

**学习目标**：实现 RBAC 权限控制模型

**核心概念**：
- 用户-角色-权限模型
- RBAC（基于角色的访问控制）
- 装饰器鉴权
- 权限中间件

**产出任务**：
- [ ] 创建 `User`、`Role`、`Permission` 模型
- [ ] 实现权限校验装饰器 `@require_permission`
- [ ] 创建管理员接口示例
- [ ] 编写权限测试用例

**验证方式**：不同角色访问不同接口权限控制生效

---

### Day 19-21：第三方认证集成

**学习目标**：理解 OAuth2 流程，集成 GitHub 登录

**核心概念**：
- OAuth2 授权码流程
- 第三方登录集成
- 会话管理
- 安全最佳实践

**产出任务**：
- [ ] 创建 OAuth2 授权码流程实现
- [ ] 集成 GitHub 登录 API
- [ ] 实现用户信息绑定与创建
- [ ] 编写完整的登录测试流程

**验证方式**：能够通过 GitHub OAuth 登录并获取 Token

---

## 第三阶段：数据与存储模块

### Day 22-24：关系型数据库设计

**学习目标**：掌握数据库设计，理解索引与外键

**核心概念**：
- 实体关系设计（Agent、Session、Message）
- 索引设计与优化
- 软删除与逻辑删除
- 数据迁移（Alembic）

**产出任务**：
- [ ] 设计 AgentX 核心表结构（ER图或SQL）
- [ ] 使用 Alembic 创建迁移脚本
- [ ] 实现软删除基类模型
- [ ] 编写复杂查询示例（分页、模糊搜索）

**验证方式**：迁移脚本成功执行，查询性能正常

---

### Day 25-27：Redis 缓存

**学习目标**：掌握 Redis 作为缓存的使用场景

**核心概念**：
- Redis 数据结构（String、Hash、List、Set）
- 缓存策略（Cache-Aside）
- Session 存储
- 分布式锁

**产出任务**：
- [ ] 创建 `redis_client.py` 连接模块
- [ ] 实现 Token  blacklist 存储
- [ ] 实现接口缓存装饰器 `@cache`
- [ ] 实现分布式锁 `DistributedLock`

**验证方式**：Redis 存储正常，缓存命中率高

---

### Day 28-31：文件存储服务

**学习目标**：掌握 OSS/S3 对象存储集成

**核心概念**：
- 对象存储概念（Bucket、Object）
- 预签名 URL
- 文件分片上传
- CDN 加速

**产出任务**：
- [ ] 创建 `storage.py` 存储服务抽象
- [ ] 实现 S3/OSS 具体存储类
- [ ] 实现文件上传 API（支持大文件分片）
- [ ] 生成预签名下载 URL

**验证方式**：文件上传成功，预签名 URL 可访问

---

### Day 32-35：数据导出与报表

**学习目标**：实现数据导出功能，支持多种格式

**核心概念**：
- Excel/CSV 导出
- 大数据量分批处理
- 报表生成
- 流式响应

**产出任务**：
- [ ] 创建 `export.py` 导出服务
- [ ] 实现 Agent 列表 Excel 导出
- [ ] 实现聊天记录 CSV 导出
- [ ] 使用流式响应处理大文件

**验证方式**：导出文件格式正确，可正常打开

---

## 第四阶段：消息与任务模块

### Day 36-38：RabbitMQ 消息队列

**学习目标**：掌握消息队列概念，实现异步任务

**核心概念**：
- 生产者-消费者模式
- Exchange 与 Queue
- 消息确认机制
- 死信队列

**产出任务**：
- [ ] 创建 `rabbitmq.py` 连接模块
- [ ] 实现消息生产者 `MessageProducer`
- [ ] 实现消息消费者 `MessageConsumer`
- [ ] 实现聊天记录异步存储任务

**验证方式**：消息发送成功，消费端正常接收

---

### Day 39-42：Celery 异步任务

**学习目标**：掌握 Celery 实现复杂异步任务

**核心概念**：
- Celery 任务定义与调用
- 任务调度（Periodic Tasks）
- 任务链与任务组
- 任务结果存储

**产出任务**：
- [ ] 创建 `celery_app.py` Celery 应用
- [ ] 定义异步任务：发送邮件、生成报表
- [ ] 实现定时任务清理会话
- [ ] 实现任务链：创建Agent后发送通知

**验证方式**：任务正常异步执行，结果可查询

---

## 第五阶段：Agent 核心模块

### Day 43-45：对话管理

**学习目标**：理解对话系统架构，实现会话管理

**核心概念**：
- Session 会话管理
- 消息历史管理
- 上下文窗口
- Token 计算

**产出任务**：
- [ ] 创建 `SessionService` 会话服务
- [ ] 实现消息历史存储与查询
- [ ] 实现上下文窗口裁剪
- [ ] 实现 Token 计数与限制

**验证方式**：多轮对话正常，历史记录正确

---

### Day 46-49：LLM 集成

**学习目标**：掌握多 LLM 服务商集成，理解 LangChain

**核心概念**：
- LangChain 核心概念（Prompt、Model、Output Parser）
- 多服务商切换（OpenAI、Anthropic、硅基流动）
- Prompt 模板管理
- 流式输出处理

**产出任务**：
- [ ] 创建 `llm.py` LLM 服务工厂
- [ ] 实现 OpenAI GPT 调用
- [ ] 实现流式输出处理
- [ ] 创建 Agent Prompt 模板

**验证方式**：能够调用 LLM 并获取回复

---

### Day 50-53：工具调用体系

**学习目标**：理解 MCP 协议，实现 Agent 工具调用

**核心概念**：
- MCP（Model Context Protocol）协议
- 工具注册与发现
- 工具参数传递
- 工具结果处理

**产出任务**：
- [ ] 创建 `Tool` 工具基类
- [ ] 实现工具注册表 `ToolRegistry`
- [ ] 实现 MCP 工具提供者
- [ ] 实现工具调用的请求/响应处理

**验证方式**：Agent 能够调用注册的工具并获取结果

---

### Day 54-56：工作流编排

**学习目标**：理解 Agent 工作流，实现状态机

**核心概念**：
- 状态机模式
- 任务拆分算法
- 结果汇总策略
- 错误处理与重试

**产出任务**：
- [ ] 创建 `AgentWorkflowState` 状态枚举
- [ ] 实现 `WorkflowContext` 工作流上下文
- [ ] 实现 `TaskSplitHandler` 任务拆分
- [ ] 实现 `TaskExecutionHandler` 任务执行

**验证方式**：复杂任务被正确拆分并逐步执行

---

## 第六阶段：RAG 与知识模块

### Day 57-60：文档处理与向量化

**学习目标**：掌握文档处理流程，理解 Embedding

**核心概念**：
- 文档解析（PDF、Word、TXT）
- 文本分块（Chunking）策略
- Embedding 模型
- 向量数据库

**产出任务**：
- [ ] 创建 `document.py` 文档处理服务
- [ ] 实现 PDF/TXT 文件解析
- [ ] 实现文本分块处理
- [ ] 集成 Embedding 模型（OpenAI/Cohere）

**验证方式**：文档上传后成功切分并生成向量

---

### Day 61-64：向量数据库

**学习目标**：掌握 ChromaDB/FAISS 向量存储

**核心概念**：
- 向量相似度检索
- ChromaDB 集成
- FAISS 索引
- 元数据过滤

**产出任务**：
- [ ] 创建 `vector_store.py` 向量存储模块
- [ ] 实现 ChromaDB 存储类
- [ ] 实现相似度检索功能
- [ ] 实现元数据过滤查询

**验证方式**：能够存储向量并检索相似文档

---

### Day 65-70：RAG 对话实现

**学习目标**：实现完整的 RAG 对话流程

**核心概念**：
- RAG 检索流程
- 上下文组装
- RAG Prompt 优化
- 混合检索策略

**产出任务**：
- [ ] 创建 `RAGService` RAG 服务
- [ ] 实现检索 → 组装 → 生成流程
- [ ] 实现流式 RAG 回复
- [ ] 实现来源引用标注

**验证方式**：基于知识库的问答准确率高

---

## 第七阶段：前端交互模块

### Day 71-74：React 基础与状态管理

**学习目标**：掌握 React Hooks，理解状态管理模式

**核心概念**：
- useState、useEffect、useReducer
- Context 跨组件通信
- 自定义 Hook 封装
- TypeScript 接口定义

**产出任务**：
- [ ] 创建 React 项目，配置 TypeScript
- [ ] 实现 `ChatContext` 聊天状态管理
- [ ] 创建 `useChatSession` 自定义 Hook
- [ ] 实现消息列表组件

**验证方式**：能够渲染消息列表，状态更新正常

---

### Day 75-78：HTTP 客户端与 API 调用

**学习目标**：封装 HTTP 客户端，实现 API 服务层

**核心概念**：
- Axios 封装
- 请求/响应拦截器
- Token 自动注入
- SSE 流式请求

**产出任务**：
- [ ] 创建 `httpClient.ts` 封装 Axios
- [ ] 实现 JWT Token 自动注入
- [ ] 创建 `agentService.ts` Agent 服务
- [ ] 实现 SSE 流式聊天 `ragStreamChat`

**验证方式**：API 调用正常，SSE 流式接收消息

---

### Day 79-84：核心 UI 组件

**学习目标**：实现 Agent 对话界面，理解组件设计

**核心概念**：
- 组件拆分原则
- Tailwind CSS 样式
- 流式消息渲染
- 思考过程展示

**产出任务**：
- [ ] 创建 `ChatPanel` 主聊面板组件
- [ ] 实现 `MessageList` 消息列表
- [ ] 实现 `ChatInput` 输入组件
- [ ] 实现 `ThinkingIndicator` 思考动画

**验证方式**：能够进行完整的流式对话交互

---

## 第八阶段：部署与运维

### Day 85-87：Docker 容器化

**学习目标**：掌握 Docker 部署，实现多服务编排

**核心概念**：
- Dockerfile 编写
- Docker Compose 多服务编排
- 环境变量管理
- 数据卷挂载

**产出任务**：
- [ ] 编写后端 `Dockerfile`
- [ ] 编写 `docker-compose.yml`（后端 + Redis + PostgreSQL）
- [ ] 创建 `.env.docker` 部署配置
- [ ] 编写部署脚本

**验证方式**：`docker-compose up` 成功启动所有服务

---

### Day 88-90：生产环境部署

**学习目标**：理解生产环境配置，实现 CI/CD

**核心概念**：
- Nginx 反向代理
- HTTPS 配置
- 日志管理
- 监控告警

**产出任务**：
- [ ] 配置 Nginx 代理前端和后端
- [ ] 配置 HTTPS（Let's Encrypt）
- [ ] 配置日志收集
- [ ] 编写部署文档

**验证方式**：生产环境可访问，服务稳定运行

---

## 学习资源汇总

### 官方文档

| 技术 | 文档地址 |
|------|----------|
| FastAPI | https://fastapi.tiangolo.com/ |
| SQLAlchemy | https://docs.sqlalchemy.org/ |
| Pydantic | https://docs.pydantic.dev/ |
| Redis | https://redis.io/docs/ |
| RabbitMQ | https://www.rabbitmq.com/docs/ |
| Celery | https://docs.celeryq.dev/ |
| LangChain | https://python.langchain.com/ |
| ChromaDB | https://docs.trychroma.com/ |
| React | https://react.dev/ |
| Docker | https://docs.docker.com/ |

### 学习路径建议

1. **官方文档优先**：每个框架先看官方 Getting Started
2. **边学边做**：每个产出任务都要实际编码
3. **代码审查**：对照 AgentX 源码理解实现差异
4. **输出笔记**：每完成一个模块写学习笔记

---

## 产出检查清单

### 基础设施（Day 1-14）
- [ ] FastAPI 项目结构
- [ ] 统一响应格式
- [ ] SQLAlchemy 仓储模式
- [ ] DDD 分层实现

### 认证授权（Day 15-21）
- [ ] JWT Token 管理
- [ ] RBAC 权限控制
- [ ] OAuth2 第三方登录

### 数据存储（Day 22-35）
- [ ] Alembic 数据库迁移
- [ ] Redis 缓存服务
- [ ] OSS/S3 文件存储
- [ ] 数据导出功能

### 消息任务（Day 36-42）
- [ ] RabbitMQ 消息队列
- [ ] Celery 异步任务

### Agent 核心（Day 43-56）
- [ ] 会话管理系统
- [ ] LLM 服务集成
- [ ] 工具调用体系
- [ ] 工作流编排

### RAG 知识（Day 57-70）
- [ ] 文档处理服务
- [ ] 向量数据库
- [ ] RAG 对话实现

### 前端交互（Day 71-84）
- [ ] React 状态管理
- [ ] HTTP 客户端封装
- [ ] 对话界面组件

### 部署运维（Day 85-90）
- [ ] Docker 容器化
- [ ] 生产环境部署

---

## AgentX 核心代码对照索引

学习过程中，对照以下 AgentX 源码理解实现：

### 后端核心
| 模块 | AgentX 源码路径 |
|------|----------------|
| 对话入口 | `AgentX/AgentX/src/main/java/org/xhy/application/conversation/service/ConversationAppService.java` |
| 消息处理 | `AgentX/AgentX/src/main/java/org/xhy/application/conversation/service/message/AbstractMessageHandler.java` |
| Agent工具 | `AgentX/AgentX/src/main/java/org/xhy/application/conversation/service/message/agent/AgentToolManager.java` |
| RAG检索 | `AgentX/AgentX/src/main/java/org/xhy/application/rag/service/search/RAGSearchAppService.java` |
| MCP网关 | `AgentX/AgentX/src/main/java/org/xhy/infrastructure/mcp_gateway/MCPGatewayService.java` |

### 前端核心
| 模块 | AgentX 源码路径 |
|------|----------------|
| HTTP客户端 | `agentx-frontend-plus/lib/http-client.ts` |
| RAG服务 | `agentx-frontend-plus/lib/rag-chat-service.ts` |
| 聊天面板 | `agentx-frontend-plus/components/chat-panel.tsx` |
| 状态管理 | `agentx-frontend-plus/contexts/RagChatContext.tsx` |
