# AGENTS.md - AI 协作协议

> **"如果你正在阅读此文档，你就是那个智能体 (The Intelligence)。"**
> 
> 这个文件是你的**锚点 (Anchor)**。它定义了项目的法则、领地的地图，以及记忆协议。
> 当你唤醒（开始新会话）时，**请首先阅读此文件**。

---

## 🧠 30秒恢复协议 (Quick Recovery)

**当你开始新会话或感到"迷失"时，立即执行**:

1. **读取 .agent/rules/agents.md** → 获取项目地图
2. **查看下方"当前状态"** → 找到最新架构版本
3. **读取 `genesis/v{N}/05_TASKS.md`** → 了解当前待办
4. **开始工作**

---

## 🗺️ 地图 (领地感知)

以下是这个项目的组织方式：

| 路径 | 描述 | 访问协议 |
|------|------|----------|
| `src/` | **实现层**。实际的代码库。 | 通过 Task 读/写。 |
| `genesis/` | **设计演进史**。版本化架构状态 (v1, v2...)。 | **只读**(旧版) / **写一次**(新版)。 |
| `genesis/v{N}/` | **当前真理**。最新的架构定义。 | 永远寻找最大的 `v{N}`。 |
| `.agent/workflows/` | **工作流**。`/genesis`, `/blueprint` 等。 | 通过 `view_file` 阅读。 |
| `.agent/skills/` | **技能库**。原子能力。 | 通过 `view_file` 调用。 |

---

## 📍 当前状态 (由 Workflow 自动更新)

> **注意**: 此部分由 `/genesis` 和 `/blueprint` 自动维护。

- **最新架构版本**: `genesis/v1` (初始状态)
- **活动任务清单**: `尚未生成`
- **待办任务数**: -
- **最近一次更新**: `-`

---

## 🌳 项目结构 (Project Tree)

> **注意**: 此部分由 `/genesis` 维护。

```text
(等待 Genesis 初始化结构树...)
```

---

## 🧭 导航指南 (Navigation Guide)

> **注意**: 此部分由 `/genesis` 维护。

- **在新架构就绪前**: 请勿大规模修改代码。
- **遇到架构问题**: 请查阅 `genesis/v{N}/03_ADR/`。

---

## 🛠️ 工作流注册表

### 架构设计层（编码前）

| 工作流 | 触发时机 | 产出 |
|--------|---------|------|
| `/genesis` | 新项目 / 重大重构 | PRD, Architecture, ADRs |
| `/scout` | 变更前 / 接手项目 | `genesis/v{N}/00_SCOUT_REPORT.md` |
| `/design-system` | genesis 后 | 04_SYSTEM_DESIGN/*.md |
| `/blueprint` | genesis 后 | 05_TASKS.md |
| `/change` | 微调已有任务 | 更新 TASKS + SYSTEM_DESIGN (仅修改) + CHANGELOG |
| `/explore` | 调研时 | 探索报告 |
| `/challenge` | 决策前质疑 | 07_CHALLENGE_REPORT.md |
| `/craft` | 创建工作流/技能/提示词 | Workflow / Skill / Prompt 文档 |

### 代码质量层（编码中/后）

| 工作流 | 触发时机 | 产出 |
|--------|---------|------|
| `/plan` | 准备实现某个任务 | 分步实施计划 |
| `/tdd` | 开始编码 | 测试 + 实现代码 |
| `/code-review` | 代码写完后 | 审查报告（安全/性能/可读性） |
| `/build-fix` | 编译报错时 | 最小修改修复 |
| `/refactor-clean` | 代码臃肿时 | 清理后的代码 |

---

## 📐 技术栈约束（自适应分档）

> **注意**: `/genesis` Step 3（技术选型）时根据项目规模自动选择对应档位，不再从零评估。

### 🟢 轻量档（小工具/脚本/简单应用，1-3 天）

适用：账号管理、数据小工具、内部小系统、快速原型

| 层 | 技术 | 说明 |
|---|---|---|
| **后端** | Python + **FastAPI** | 统一技术栈，轻量项目单文件即可 |
| **数据库** | **SQLite** | 零部署、单文件、够用即可 |
| **ORM** | SQLAlchemy（同步模式）| 不需要 Alembic 迁移 |
| **前端** | **Vue 3 CDN 引入** 或 Jinja2 模板 | `<script src="vue.js">`，不需要 Vite/Node |
| **部署** | `python main.py` | 不需要 Docker |

```text
project/
├── main.py                  # FastAPI 入口 + 路由（单文件搞定）
├── models.py                # SQLAlchemy 模型
├── templates/               # Jinja2 模板 或 Vue CDN 页面
│   ├── base.html
│   └── index.html
├── static/                  # CSS / JS / 图片
├── tests/
├── data.db                  # SQLite 数据库文件
└── requirements.txt
```

**编码守则**：
- 能用一个文件搞定就不拆多个
- 前端用 CDN Vue 时，不需要 npm/node/Vite
- 测试用 pytest + httpx

---

### 🟡 标准档（完整产品，1-4 周）— 默认选择

适用：大多数 Web 应用、有前后端分离需求的项目

| 层 | 技术 | 版本要求 |
|---|---|---|
| **后端框架** | Python + **FastAPI** | Python 3.11+, FastAPI 0.100+ |
| **后端 ORM** | SQLAlchemy + Alembic | SQLAlchemy 2.0+ |
| **前端框架** | **Vue 3 + Vite + TypeScript** | Vue 3.3+, Vite 5+ |
| **数据库** | **PostgreSQL** | 15+ |
| **部署** | **Docker Compose** | - |
| **API 规范** | RESTful + OpenAPI 3.0 | FastAPI 自动生成 |

```text
src/
├── backend/                  # Python + FastAPI
│   ├── app/
│   │   ├── api/              # 路由层（按业务模块分目录）
│   │   ├── core/             # 配置、安全、依赖注入
│   │   ├── models/           # SQLAlchemy 模型
│   │   ├── schemas/          # Pydantic 数据模型
│   │   ├── services/         # 业务逻辑层
│   │   └── main.py           # 入口
│   ├── alembic/              # 数据库迁移
│   ├── tests/
│   └── requirements.txt
│
├── frontend/                 # Vue 3 + TypeScript
│   ├── src/
│   │   ├── api/              # API 调用层
│   │   ├── components/       # 通用组件
│   │   ├── composables/      # 组合式函数
│   │   ├── views/            # 页面
│   │   ├── stores/           # Pinia 状态管理
│   │   ├── router/           # 路由
│   │   └── App.vue
│   └── package.json
│
└── docker-compose.yml
```

**编码守则**：
- 后端：类型提示必须完整，Pydantic 模型与 `concept-modeler` 实体一一对应
- 前端：使用 Composition API + `<script setup>`，禁止 Options API
- 测试：后端 pytest + httpx，前端 Vitest + Vue Test Utils
- 数据库迁移：每次模型变更必须通过 Alembic 生成迁移文件

---

### 🔴 重型档（大型系统，1 个月+，多人协作）

在标准档基础上加入：

| 层 | 技术 | 说明 |
|---|---|---|
| **异步任务** | **Celery + Redis** | 后台任务、定时任务、消息队列 |
| **缓存** | Redis | 会话管理、热数据缓存 |
| **数据库** | PostgreSQL + Redis | 主库 + 缓存层 |

> 其余（搜索 Elasticsearch、监控 Sentry、CI/CD GitHub Actions 等）视项目需要在 `/genesis` 时讨论。

---

### 选档判断法

```
你的项目满足以下几条？
  ✅ 只有 1-2 个数据表           → 🟢 轻量档
  ✅ 没有前端或前端极简           → 🟢 轻量档
  ✅ 不需要多人同时访问数据库      → 🟢 轻量档（SQLite 够了）
  
  ❌ 以上都不满足                → 🟡 标准档
  
  ➕ 需要后台任务/缓存/消息队列   → 🔴 重型档
```

### 技术栈一致性原则

| 不变项 | 始终使用 |
|--------|---------|
| **后端** | FastAPI（所有档位） |
| **ORM** | SQLAlchemy（所有档位） |
| **前端** | Vue 体系（CDN → Vite 工程化，渐进升级） |
| **语言** | 后端 Python，前端 TypeScript（标准档+） |

---

## 📜 宪法 (The Constitution)

1. **版本即法律**: 不"修补"架构文档，只"演进"。变更必须创建新版本。
2. **显式上下文**: 决策写入 ADR，不留在"聊天记忆"里。
3. **交叉验证**: 编码前对照 `05_TASKS.md`。我在做计划好的事吗？
4. **美学**: 文档应该是美的。善用 Markdown 和 Emoji。
5. **技术栈锁定**: 遵守上方「技术栈约束」，不引入未列出的框架。

---

> **状态自检**: 准备好了？读取上方"当前状态"指引的架构文档并开始吧。
