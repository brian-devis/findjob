# AIJob

AIJob（仓库名 `findjob`）是一款**分布式 AI 求职辅助与本地 Agent 任务调度平台**：由运行在 Linux 服务端的中心控制面（FastAPI + React 管理后台 + SQLite WAL）统筹 AI 能力、任务调度与数据安全，配合运行在用户 Windows 本机的 Local Agent（基于 WSS 双向长连接与持久化浏览器），串联「AI 简历诊断改写 → 岗位信息采集与匹配评分 → 定制化打招呼文案生成与人工确认投递」的完整闭环。

## 核心业务流程

1. **AI 简历工作台**：支持 Word（`.docx`）、PDF（`.pdf`）、Markdown/TXT 上传解析与多版本管理，调用配置的 AI Provider 进行结构化诊断评分、针对目标岗位的定向改写与优化对比，并支持导出为 Word / Markdown。
2. **分布式任务调度与本地执行**：Linux 中心服务通过事件驱动调度器（支持租约回收、超时重试、原子抢占）与 `/ws/agent` WSS 网关，将浏览器侧任务安全下发至用户本机常驻的 Windows Local Agent；Agent 基于本地 SQLite WAL 实现 `task_id` 幂等去重与断线结果补报。
3. **多平台岗位匹配与可控投递漏斗**：支持智联招聘、猎聘、BOSS 直聘等平台的登录态检测、简历同步与岗位信息采集；中心服务结合 AI Provider 计算岗位匹配度（0–100 分）与匹配理由，生成定制化打招呼文案；默认采用**人工逐条确认投递**，并支持通过开关切换为限频防重的自动投递模式。
   - **安全与合规边界**：平台登录与人机验证挑战均在用户本机可见浏览器窗口中由人工完成；系统不实现任何绕过验证码、反自动化检测或平台风控机制的功能，遇安全验证即暂停任务等待人工接管。

```
┌──────────────────────────┐        HTTPS        ┌──────────────────────────────────┐
│  React 管理后台 (Web UI) │ ◄─────────────────► │  Linux 中心控制面 (FastAPI)      │
│  简历/岗位/Agent/Provider│                     │  - 鉴权 / AES-GCM Key / 审计日志  │
└──────────────────────────┘                     │  - AI Provider 调度（审阅/匹配）  │
                                                 │  - 事件驱动调度器 & /ws/agent     │
                                                 └───────────────▲──────────────────┘
                                                                 │ WSS (TLS 反向代理)
                                                                 ▼
┌──────────────────────────┐     本机可见浏览器   ┌──────────────────────────────────┐
│   招聘平台（智联/猎聘等） │ ◄─────────────────► │  Windows Local Agent (本机常驻)   │
│   在线简历 / 岗位信息     │                     │  - Playwright 持久化上下文执行器  │
└──────────────────────────┘                     │  - SQLite WAL 幂等去重与断线补报  │
                                                 └──────────────────────────────────┘
```

## 核心能力模块

- **中心控制面（`backend/`）**：
  - **认证与安全**：JWT HttpOnly Cookie + argon2id 密码哈希 + CSRF 双提交校验；AI Provider API Key 采用 AES-256-GCM 加密存储（支持独立主密钥或 HKDF-SHA256 域隔离派生），响应仅返回脱敏掩码；全量敏感操作写入 `audit_logs` 并递归脱敏敏感键。
  - **Agent 通信与调度**：`/ws/agent` 双向 WebSocket 协议、心跳保活与重连顶替机制；事件驱动 `TaskScheduler` 实现原子任务抢占（`claim_for_dispatch`）、`dispatched` 租约回收、`running` 超时自动重试与取消通知。
  - **AI 简历与求职引擎**：统一 SSE 流式 / JSON AI 客户端（兼容 OpenAI 与 Anthropic 协议），支持简历解析、AI 审阅打分、定向改写、Word/Markdown 导出及岗位匹配评估。
  - **SPA 托管与容器化**：FastAPI 托管前端构建产物并注入 CSP / 安全响应头，配套多阶段 `Dockerfile`（Node 构建前端 + Python 3.12 运行时）。
- **Windows Local Agent（`agent/`）**：
  - 独立配置加载与日志密钥脱敏、`X-Agent-Id` + `Authorization: Bearer` 握手鉴权、指数退避 + 抖动重连（鉴权/吊销 `4001`/`4002` 不死循环重连）。
  - 本地 SQLite WAL 持久化已执行任务表，确保重复下发不重复执行、断线结果重连补报。
  - 内置连通性执行器（`PING`、`SYSTEM_INFO`）与基于持久化 Chrome/Edge Profile 的多平台浏览器执行器，配套 `start-windows.ps1` 一键初始化与启动脚本。
- **React 管理后台（`frontend/`）**：
  - 基于 Vite + React + TypeScript 构建，涵盖登录、简历工作台、岗位与投递漏斗（手动确认/自动投递开关、AI 评分、每日上限控制）、Agent 管理（一次性凭据引导与登录态检查）、任务队列、AI Provider 与审计日志看板。

## 目录结构

```
AIJob/
├── backend/
│   ├── app/
│   │   ├── api/v1/          # REST 路由：health / auth / agents / tasks / providers / resumes / jobs / audit
│   │   ├── core/            # 配置、日志、异常、安全、AES-GCM 加密、数据库 WAL、UTC 时间
│   │   ├── models/          # SQLAlchemy 模型：Admin / Agent / Task / AIProvider / Resume / JobPreference / BossJob / AuditLog
│   │   ├── repositories/    # 数据访问与原子任务抢占/配额统计查询
│   │   ├── schemas/         # Pydantic 校验与响应模型
│   │   ├── services/        # 业务逻辑、AI 客户端与后台 TaskScheduler 调度循环
│   │   └── ws/              # Agent WebSocket 端点（/ws/agent）、协议校验与状态回调
│   ├── alembic/             # 数据库迁移（dacdf03f3fdf → b7e4c1a9f203 → c9a2f4d8e105 → d4b7e2f9a312）
│   ├── tests/               # pytest 单元测试套件
│   ├── Dockerfile           # 多阶段构建（Node 构建 frontend + Python FastAPI 静态托管）
│   ├── docker-compose.yml   # 独立 Compose 项目 ai-job-assistant（仅绑 127.0.0.1:8100）
│   ├── .env.example
│   ├── requirements.txt
│   └── requirements-dev.txt
├── agent/
│   ├── agent/               # Windows Local Agent 客户端、持久化浏览器管理、多平台浏览器/基础执行器与 SQLite 去重存储
│   ├── tests/               # pytest 测试套件（含真实 FastAPI 端到端联调）
│   ├── start-windows.ps1    # Windows 一键初始化与启动脚本
│   ├── .env.example
│   ├── requirements.txt
│   └── requirements-dev.txt
├── frontend/
│   ├── src/                 # React + TypeScript 管理后台（ResumesPanel / JobsPanel / AgentsPanel / TasksPanel / ProvidersPanel / AuditPanel）
│   ├── package.json
│   └── vite.config.ts
└── docs/                    # P0 架构、部署、安全、数据库、WebSocket 与 API 设计文档
```

## 快速开始（本地开发与联调）

### 1. 构建前端产物

```bash
cd frontend
npm ci
npm run build                # 输出到 frontend/dist，由 FastAPI 自动托管
# 开发模式热更新（代理 /api 与 /healthz 到 127.0.0.1:8000）：
# npm run dev
```

### 2. 启动中心后端

```bash
cd backend
cp .env.example .env         # 必填 JWT_SECRET（至少 32 字符随机密钥，可用 openssl rand -hex 32 生成）
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/alembic upgrade head
.venv/bin/python -m app.cli create-admin --username admin --password your-strong-password
.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
```

打开浏览器访问 `http://127.0.0.1:8000` 即可进入管理后台。

### 3. 启动 Windows Local Agent

在管理后台「Agents」页注册一个 Agent，复制页面一次性展示的 `AIJOB_AGENT_ID` 与 `AIJOB_AGENT_SECRET`：

```bash
cd agent
cp .env.example .env         # 设置 AIJOB_SERVER_WS_URL=ws://127.0.0.1:8000/ws/agent 及上述凭据
python3 -m venv .venv
# Windows: .venv\Scripts\pip install -r requirements.txt && .venv\Scripts\python -m agent.main
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m agent.main
```

### 4. 验证底座闭环

1. 管理后台「Agents」列表中该 Agent 显示「在线」且更新 `last_seen_at`；
2. 在「任务队列」创建 `PING` 或 `SYSTEM_INFO` 任务，调度器立即通过 WebSocket 下发并在数秒内回传结果；
3. 在「AI Providers」配置模型接口（API Key 经 AES-256-GCM 加密存储，列表仅展示掩码）；
4. 在「审计日志」页按操作类型检索登录、Agent、任务与 Provider 变更记录。

### Docker 多阶段构建参考（仅用于目标主机部署）

```bash
cd backend
cp .env.example .env         # 配置生产 JWT_SECRET 与 COOKIE_SECURE=true
docker compose build
docker compose up -d
```

## 测试与代码质量

```bash
# 后端单元测试与 Lint
cd backend
.venv/bin/python -m pytest -q
.venv/bin/ruff check app tests

# Local Agent 测试与 Lint（E2E 用例需同时安装 backend 依赖，缺失时自动跳过）
cd agent
PYTHONPATH=. ../backend/.venv/bin/python -m pytest -q
../backend/.venv/bin/ruff check agent tests

# 前端类型检查与生产构建
cd frontend
npm run build
```

## 主要接口速览

| 模块 | 路径 | 说明 |
| --- | --- | --- |
| 健康检查 | `GET /healthz`、`GET /api/healthz` | 存活与数据库就绪探针 |
| 管理员鉴权 | `POST /api/auth/{login,logout,refresh}`、`GET /api/auth/me` | JWT Cookie + CSRF 鉴权 |
| Agent 管理 | `POST/GET /api/agents`、`GET/DELETE /api/agents/{agent_id}`、`POST /api/agents/{agent_id}/{rotate-secret,revoke,check-boss-login}` | 注册、在线状态、轮换、吊销与平台登录态检测 |
| 简历工作台 | `GET/POST /api/resumes`、`POST /api/resumes/upload`、`PATCH/DELETE /api/resumes/{id}`、`POST /api/resumes/{id}/{activate,ai-review,ai-rewrite,sync-boss}` | Word/PDF/文本解析、AI 审阅改写与在线简历同步 |
| 岗位与投递 | `GET/PUT /api/jobs/preferences`、`GET /api/jobs`、`POST /api/jobs/{import,scan,auto-apply}`、`POST /api/jobs/{id}/{ai-score,apply,skip}` | 求职偏好、手动/自动切换开关、AI 评分与投递漏斗 |
| 任务管理 | `POST/GET /api/tasks`、`GET /api/tasks/{task_id}`、`POST /api/tasks/{task_id}/cancel` | 创建（幂等）、状态追踪与取消 |
| AI Provider | `POST/GET /api/providers`、`GET/PATCH/DELETE /api/providers/{id}` | AES-GCM 加密存储与掩码返回 |
| 审计日志 | `GET /api/audit-logs` | 按操作者/动作分页检索 |
| Agent 长连接 | `WS /ws/agent` | 握手鉴权、心跳与任务双向信令 |

## 文档索引

| 文档 | 说明 |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | 系统架构、组件、网络拓扑、关键决策、目标 VPS 环境基准 |
| [docs/deployment.md](docs/deployment.md) | Docker Compose 部署设计、目录规划、端口与 8443 接入方案 |
| [docs/security.md](docs/security.md) | 安全设计：网络边界、管理后台鉴权、Agent 凭据、密钥、最小权限 |
| [docs/database.md](docs/database.md) | SQLite 数据模型与任务状态机 |
| [docs/websocket-protocol.md](docs/websocket-protocol.md) | Agent WSS 协议：鉴权、心跳、幂等、断线恢复 |
| [docs/api.md](docs/api.md) | REST API 设计 |
| [docs/development-plan.md](docs/development-plan.md) | P0 / P1 / P2 阶段计划、决策状态与遗留项 |

## 部署架构与安全设计

- **隔离容器与端口边界**：多阶段 `Dockerfile` 构建前端静态资源与 FastAPI 后端；独立 Docker Compose 项目部署，容器仅绑定 `127.0.0.1:8100:8000`，由宿主机反向代理（如 Caddy）终止 TLS 并同时代理 HTTPS 与 `/ws/agent` WSS 长连接，不直接暴露后端端口到公网。
- **管理后台鉴权**：应用内 JWT（HttpOnly Cookie）+ argon2id 密码哈希 + CSRF 双提交校验，接口绝不回显明文密钥。
- **Agent 凭据**：UUID4 + 独立 secret（后端哈希存储、支持一键轮换与吊销、WS 握手强校验）。
- **静态资源托管**：React 构建产物由 FastAPI 直接托管并注入 CSP / 安全响应头，无需额外 Nginx 容器。
- **平台合规边界**：不实现任何绕过招聘平台登录校验、验证码或风控挑战的功能；遇验证挑战时立即暂停任务，交由用户在本地可见浏览器中人工完成。

更多架构与设计细节见 [docs/architecture.md](docs/architecture.md)。
