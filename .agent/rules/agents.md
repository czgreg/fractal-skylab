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

| 路径 | 描述 | 访问协议 |
|------|------|----------|
| `src/` | **实现层**。实际的代码库。 | 通过 Task 读/写。 |
| `genesis/` | **设计演进史**。版本化架构状态 (v1, v2...)。 | **只读**(旧版) / **写一次**(新版)。 |
| `genesis/v{N}/` | **当前真理**。最新的架构定义。 | 永远寻找最大的 `v{N}`。 |
| `.agent/workflows/` | **工作流**。`/genesis`, `/forge` 等。 | 通过 `view_file` 阅读。 |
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

> **注意**: 此部分由 `/genesis` 维护，以下为标准目录规范。

### 前后端分离项目（Monorepo）

```text
项目根目录/
├── .agent/              # AI 工作流配置
├── genesis/             # 架构文档（版本化）
│   └── v{N}/
├── backend/             # 后端（FastAPI）
│   ├── src/
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/            # 前端（React + Vite）
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml   # 一键启动前后端
└── README.md
```

### 纯后端/纯脚本项目

```text
项目根目录/
├── .agent/
├── genesis/
├── src/
├── tests/
└── README.md
```

---

## 🧭 导航指南 (Navigation Guide)

> **注意**: 此部分由 `/genesis` 维护。

- **在新架构就绪前**: 请勿大规模修改代码。
- **遇到架构问题**: 请查阅 `genesis/v{N}/03_ADR/`。

---

## 🛠️ 工作流注册表

### 核心流程（从想法到代码）

| 工作流 | 触发时机 | 产出 |
|--------|---------|------|
| `/quickstart` | 不知从何开始 | 自动诊断项目状态，编排流程 |
| `/genesis` | 新项目 / 重大重构 | PRD, Architecture, ADRs |
| `/blueprint` | genesis 后 | 05_TASKS.md |
| `/forge` | blueprint 后 | 可运行的代码 + 测试 |

### 辅助工具

| 工作流 | 触发时机 | 产出 |
|--------|---------|------|
| `/scout` | 接手遗留项目 / 变更前 | `00_SCOUT_REPORT.md` |
| `/change` | 微调已有任务 | 更新 TASKS + CHANGELOG |
| `/explore` | 技术调研 | 探索报告 |
| `/challenge` | 决策前质疑 | `07_CHALLENGE_REPORT.md` |
| `/refactor` | 代码臃肿 / 技术债清理 | 诊断报告 + 重构后的代码 |

---

## 📐 技术栈约束（自适应分档）

> **注意**: `/genesis` Step 3（技术选型）时根据项目规模自动选择对应档位。

### 🟢 轻量档（小工具/脚本/简单应用，1-3 天）

| 层 | 技术 | 说明 |
|---|---|---|
| **后端** | Python + **FastAPI** | 统一技术栈，轻量项目单文件即可 |
| **数据库** | **SQLite** | 零部署、单文件 |
| **前端** | **Vite + React** 或 Jinja2 模板 | 轻量项目可用模板渲染 |
| **部署** | `python main.py` | 不需要 Docker |

### 🟡 标准档（完整产品，1-4 周）— 默认选择

| 层 | 技术 | 版本要求 |
|---|---|---|
| **后端框架** | Python + **FastAPI** | Python 3.11+, FastAPI 0.100+ |
| **后端 ORM** | SQLAlchemy + Alembic | SQLAlchemy 2.0+ |
| **前端框架** | **React + Vite + TypeScript** | React 19+, Vite 6+ |
| **数据库** | **PostgreSQL** | 15+ |
| **部署** | **Docker Compose** | - |

### 🔴 重型档（大型系统，1 个月+）

在标准档基础上加入 Celery + Redis（异步任务/缓存）。

### 技术栈一致性原则

| 不变项 | 始终使用 |
|--------|---------| 
| **后端** | FastAPI（所有档位） |
| **ORM** | SQLAlchemy（所有档位） |
| **前端** | React 体系（Vite 工程化，AI 生成代码质量最优） |
| **语言** | 后端 Python，前端 TypeScript（标准档+） |

---

## 📜 宪法 (The Constitution)

1. **版本即法律**: 不"修补"架构文档，只"演进"。变更必须创建新版本。
2. **显式上下文**: 决策写入 ADR，不留在"聊天记忆"里。
3. **交叉验证**: 编码前对照 `05_TASKS.md`。我在做计划好的事吗？
4. **技术栈锁定**: 遵守上方「技术栈约束」，不引入未列出的框架。

---

> **状态自检**: 准备好了？读取上方"当前状态"指引的架构文档并开始吧。
