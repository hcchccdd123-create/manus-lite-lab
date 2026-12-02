# CLAUDE.md — Manus Lite Lab

## 项目概述

Manus-lite 是一个单用户、本地优先的 AI Chat 客户端，聚焦传统聊天能力：会话隔离、流式输出、记忆连续、自动联网搜索、RAG 文档检索。

系统形态：
- **后端**：Python + FastAPI（`llm-python/`），负责会话管理、Provider 调度、记忆摘要、SSE 流式输出、RAG 检索
- **前端**：Vue 3 + Vite（`web-vue3-vite/`），负责会话 UI、流式展示、Think 展示、IndexedDB 持久化

## 目录结构

```
manus-lite-lab/
├── llm-python/              # Python 后端
│   ├── app/
│   │   ├── api/             # FastAPI 路由与请求响应模型
│   │   │   ├── routes/      # chat, conversations, health 路由
│   │   │   ├── schemas.py   # 请求/响应 schema
│   │   │   └── deps.py      # 依赖注入
│   │   ├── core/            # 配置、日志、错误处理
│   │   ├── db/              # SQLAlchemy 模型、session、仓储层
│   │   │   └── repositories/# conversation, message, memory, document, knowledge_base
│   │   ├── memory/          # 上下文拼装、摘要策略、摘要执行
│   │   ├── providers/       # ollama/glm/codex 统一抽象与实现
│   │   ├── rag/             # RAG: embedding, ingestion, intent detection, retriever
│   │   ├── services/        # 核心业务：chat, conversation, provider_router, thinking_loop_guard
│   │   ├── tools/           # 工具实现（当前含 get_current_datetime）
│   │   └── utils/           # ID 生成、时间工具
│   ├── scripts/             # 部署与工具脚本
│   ├── tests/               # pytest 测试
│   ├── docs/                # API 文档、FAQ
│   ├── deploy/              # systemd 服务配置
│   ├── Makefile             # 常用命令入口
│   └── pyproject.toml       # Python 项目配置与依赖
├── web-vue3-vite/           # Vue 3 前端
│   ├── src/
│   │   ├── api/             # HTTP 客户端与 API 调用
│   │   ├── components/      # ChatPanel, Composer, MessageList, Sidebar, ThinkPanel 等
│   │   ├── composables/     # useSseStream, useAutoScroll, useMarkdown
│   │   ├── persistence/     # IndexedDB 持久化
│   │   ├── stores/          # Pinia stores (chat, streams)
│   │   ├── styles/          # 全局样式
│   │   └── types/           # TypeScript 类型定义
│   ├── package.json
│   └── vite.config.ts
├── chroma/                  # ChromaDB 本地数据（gitignore）
├── PRD.md                   # 产品需求文档
├── APP_FLOW.md              # 页面与交互流程
├── TECH_STACK.md            # 技术栈与版本基线
├── FRONTEND_GUIDELINES.md   # UI 视觉与交互规范
├── BACKEND_STRUCTURE.md     # 数据模型、API 合约、SSE 协议
├── IMPLEMENTATION_PLAN.md   # 分阶段执行与验收
├── POSTGRESQL_GUIDE.md      # PostgreSQL 本地开发教程
└── DOCS_INDEX.md            # 文档总索引
```

## 技术栈

### 后端
- Python >= 3.11
- FastAPI + Uvicorn + Pydantic
- SQLAlchemy + asyncpg（PostgreSQL）
- ChromaDB（向量检索，HTTP Server 模式）
- llama-index + pypdf（RAG 文档处理）
- sse-starlette（SSE 流式）
- httpx、tenacity（HTTP 客户端与重试）
- pytest + pytest-asyncio（测试）

### 前端
- Vue 3.5 + TypeScript + Vite 6
- Pinia（状态管理）
- Vue Router 4
- Element Plus（UI 组件）
- markdown-it + DOMPurify（Markdown 渲染与安全净化）
- idb（IndexedDB 封装）

### 模型与 Provider
- 默认 Provider：`glm`，默认模型：`glm-4.7`
- 可选 Provider：`ollama` / `glm` / `codex`
- Ollama 本地推理：`http://127.0.0.1:11434`
- GLM API：`https://open.bigmodel.cn/api/paas/v4`

## 常用命令

### 后端（llm-python/）
```bash
cd llm-python
make install-dev          # 创建 venv 并安装开发依赖
make run                  # 启动开发服务器 (uvicorn --reload, port 8000)
make test                 # 运行 pytest
```

### 前端（web-vue3-vite/）
```bash
cd web-vue3-vite
npm install
npm run dev               # 启动开发服务器 (port 5173)
npm run build             # TypeScript 检查 + Vite 构建
npm run preview           # 预览构建产物
```

### 本地服务启动顺序
```bash
brew services start postgresql@16
chroma run --host 127.0.0.1 --port 8001   # 或 python -m chromadb.cli.cli run ...
cd llm-python && source .venv/bin/activate && make run
cd web-vue3-vite && npm run dev
```

## API 端点

所有端点前缀 `/api/v1`，统一响应 envelope：`{ "request_id": "...", "data": {...}, "error": null }`

- `GET /api/v1/health` — 健康检查
- `POST /api/v1/conversations` — 创建会话
- `GET /api/v1/conversations` — 会话列表
- `GET /api/v1/conversations/{id}` — 会话详情
- `PATCH /api/v1/conversations/{id}` — 更新会话
- `DELETE /api/v1/conversations/{id}` — 删除会话（软删）
- `GET /api/v1/conversations/{id}/messages` — 消息列表
- `POST /api/v1/chat/stream` — SSE 流式聊天

### SSE 事件协议
`message.start` → `message.thinking` → `message.delta` → `memory.updated`（可选）→ `message.end`

## 环境变量

后端 `.env`（从 `.env.example` 复制）：

| 变量 | 说明 |
|------|------|
| `DB_URL` | PostgreSQL 连接串 |
| `DEFAULT_PROVIDER` | 默认 provider（glm） |
| `GLM_API_KEY` / `GLM_BASE_URL` / `GLM_MODEL` | GLM 配置 |
| `OLLAMA_BASE_URL` / `DEFAULT_MODEL_OLLAMA` | Ollama 配置 |
| `CHROMA_HOST` / `CHROMA_PORT` / `CHROMA_COLLECTION` | ChromaDB 配置 |
| `RAG_ENABLED` / `RAG_DOCS_DIR` / `RAG_TOP_K` | RAG 配置 |
| `MEMORY_WINDOW_SIZE` / `SUMMARY_TRIGGER_MESSAGES` | 记忆策略 |
| `THINKING_LOOP_MAX_CHARS` / `THINKING_LOOP_REPEAT_THRESHOLD` / `THINKING_LOOP_MAX_SECONDS` | Thinking guard |
| `APP_TIMEZONE` | 时区（默认 Asia/Shanghai） |

前端 `.env`：
- `VITE_API_BASE_URL` — 后端地址（默认 `http://127.0.0.1:8000`）

## 开发规范

### 代码风格
- 后端：Python 标准风格，类型注解，async/await 异步优先
- 前端：Vue 3 Composition API + `<script setup>`，TypeScript 严格模式
- 数据库模型变更需同步更新 `BACKEND_STRUCTURE.md`

### 文档维护
- 影响产品行为、接口协议、依赖版本的代码变更，必须同步更新对应文档
- 每份文档保留 `Last updated from codebase on YYYY-MM-DD`
- 文档索引：`DOCS_INDEX.md`

### 测试
- 后端测试：`cd llm-python && make test`
- 测试文件位于 `llm-python/tests/`
- 覆盖：SSE 解析、think 解析、联网意图识别、provider fallback、聊天流式、记忆摘要、RAG 格式化

### Git 分支
- 主分支：`main`
- 当前开发分支：`RagDemo`（RAG 功能开发）

## 部署

### 后端（OpenCloudOS）
1. 上传代码到 `/opt/manus-lite-chat/app`
2. 运行 `scripts/deploy_opencloudos_backend.sh`
3. 配置 `.env`（从 `.env.prod.example` 复制）
4. 使用 systemd 服务管理（`deploy/manus-lite-chat.service`）

### 前端
- `npm run build` 后将 `dist/` 部署到 Nginx，反向代理 `/api` 到后端服务

## 注意事项

- `GLM_API_KEY` 仅在本地 `.env` 或部署密钥管理器中配置，禁止硬编码或提交
- 当前版本仅支持 Chat 模式，Agent 模式暂不纳入
- 联网搜索由后端自动处理，前端不提供开关
- Thinking guard 默认开启，防止模型长时间重复推理
- `use_rag` 是请求级覆盖：`true` 强制开启，`false` 强制关闭，省略则由后端根据 `RAG_ENABLED` + 意图检测决定
