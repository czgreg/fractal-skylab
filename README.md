# Fractal Skylab

> 🚀 给 AI 编程助手装上一整套"高级架构师大脑"。从想法到上线，全流程覆盖。

## Goal and Philosophy

**让 AI 先想清楚，再写代码。**

合并了两套互补的 AI 编码方法论：
- **架构设计层**（来自 [Antigravity Workflow System](https://github.com/Haaaiawd/Antigravity-Workflow-System)）——让 AI 像高级架构师一样思考
- **代码质量层**（来自 [everything-claude-code](https://github.com/affaan-m/everything-claude-code)）——让 AI 写出生产级代码

## What's Fractal Skylab

一句话：**给 Antigravity 装上的"全栈工程师操作系统"**。

包含 **13 个工作流命令** + **19 个专业技能** + **5 个规则守则**，覆盖从"我有个模糊想法"到"代码上线"的完整生命周期。

---

## 🚀 30 秒快速上手

### 安装

```bash
# 把 .agent 目录复制到你的任何项目根目录
cp -r .agent/ /path/to/your/project/.agent/
```

### 你的第一个项目

打开 Antigravity，说一句：

```
我想做一个待办事项 App，支持分类和提醒功能。请从零开始。
```

AI 会自动执行 `/genesis` 流程，带你走完：**需求建模 → PRD → 技术选型 → 架构设计 → 任务拆解 → 开始编码**。

> 💡 你也可以随时在对话里打 `/genesis` 直接触发。

---

## 📖 完整使用指南（小白友好版）

### 第一步：理解核心概念

```
想象你在盖房子：

  /genesis     = 画蓝图（从想法变成设计文档）
  /blueprint   = 列施工计划（把设计拆成一步步任务）
  /plan        = 细化每步怎么干（具体实施方案）
  /tdd         = 开始砌墙（先测试，后编码）
  /code-review = 质检员验收（审查代码质量）
```

### 第二步：知道什么时候用什么命令

根据你当前在项目的哪个阶段，选择对应的命令：

```
┌─────────────────┐
│   你在哪个阶段？  │
└────────┬────────┘
         │
    ┌────┼────────────────┐
    ▼    ▼                ▼
 新项目  接手别人的项目    改现有功能
    │    │                │
    ▼    ▼              是小改动吗？
 /genesis /scout         /  \
    │    │              /    \
    └────┤           是的   不是
         │            │      │
         ▼         /change  /genesis
      /blueprint     │      │
         │           └──────┘
         ▼
    开始写代码 →  /plan → /tdd → /code-review
```

### 第三步：每个命令详解

#### 🏗️ 架构设计阶段（编码前）

| 命令 | 什么时候用 | 做什么 | 举例 |
|------|----------|--------|------|
| `/genesis` | 新项目启动 / 重大功能 | 从模糊想法生成 PRD + 架构文档 | "我想做个电商平台" |
| `/scout` | 接手别人的项目 | 扫描代码风险、找地雷 | "帮我分析这个遗留项目" |
| `/design-system` | genesis 后，细化某个系统 | 详细的接口、数据模型设计 | "设计用户系统的详细方案" |
| `/challenge` | 架构确定前 | 质疑架构，找漏洞 | "挑战一下这个设计" |
| `/blueprint` | genesis 后，开始干活前 | 把架构拆成可执行的任务清单 | "拆解任务，准备开干" |
| `/change` | 项目进行中，小修改 | 安全地微调已有设计 | "把登录页的错误提示改改" |
| `/explore` | 需要调研 | 结构化的技术调研 | "调研一下用什么数据库" |
| `/craft` | 想造新工具 | 创建新的工作流或技能 | "帮我写一个新的 workflow" |

#### 💻 编码实施阶段（写代码时）

| 命令 | 什么时候用 | 做什么 | 举例 |
|------|----------|--------|------|
| `/plan` | 准备实现某个任务 | 细化实施步骤 | "规划一下支付模块怎么写" |
| `/tdd` | 开始写代码 | 先写测试，再写实现 | "用 TDD 开发登录功能" |
| `/code-review` | 代码写完后 | 审查代码质量和安全 | "审查一下我刚写的代码" |
| `/build-fix` | 编译报错 | 最小改动修复构建错误 | "帮我修修 TypeScript 报错" |
| `/refactor-clean` | 代码臃肿了 | 清理死代码、合并重复 | "清理一下无用代码" |

### 第四步：实战场景演示

---

#### 场景 1：从零开始一个新项目

```
你:  我想做一个背单词 App，支持 AI 生成例句。
AI:  [自动执行 /genesis]
     → 提取领域概念（单词、例句、用户进度...）
     → 生成 PRD 文档
     → 推荐技术栈（React + Node.js + SQLite）
     → 设计系统架构
     → 等你确认 ✅

你:  架构看着不错，开始吧。
AI:  [自动执行 /blueprint]
     → 拆解为 12 个任务
     → 标注依赖关系和优先级

你:  从第一个任务开始。
AI:  [执行 /plan → /tdd]
     → 先写测试，后写代码
     → 任务完成后执行 /code-review
```

#### 场景 2：接手一个遗留项目

```
你:  这是同事留下的项目，帮我搞清楚它。
AI:  [执行 /scout]
     → 扫描目录结构
     → 分析构建系统
     → 找出 Git 热点（经常改的高风险文件）
     → 产出风险报告

你:  我需要加个新功能。
AI:  先看看是小改动还是大功能——
     → 大功能 → /genesis 创建新版本架构
     → 小改动 → /change 安全微调
```

#### 场景 3：日常开发

```
你:  用 TDD 开发用户注册接口。
AI:  [执行 /tdd]
     → 🔴 RED: 先写失败的测试
     → 🟢 GREEN: 写最少代码让测试通过
     → 🔵 REFACTOR: 重构优化
     → 确保覆盖率 80%+

你:  审查一下代码。
AI:  [执行 /code-review]
     → 安全检查（SQL 注入、XSS...）
     → 性能检查
     → 可读性检查
     → 产出审查报告
```

---

### 第五步：理解技能（Skills）的作用

技能是工作流的"原子能力"，被工作流自动调用。**你通常不需要直接使用它们**，但了解它们有助于理解系统：

| 技能 | 负责什么 | 来源 |
|------|---------|------|
| `concept-modeler` | 从模糊需求提取领域概念（DDD） | AWS |
| `spec-writer` | 撰写产品需求文档（PRD） | AWS |
| `system-architect` | 系统拆解和架构设计 | AWS |
| `tech-evaluator` | 12 维度技术选型评估 | AWS |
| `task-planner` | WBS 任务拆解 | AWS |
| `complexity-guard` | 过度设计审计 | AWS |
| `build-inspector` | 构建系统分析 | AWS |
| `runtime-inspector` | 运行时通信分析 | AWS |
| `git-forensics` | Git 热点和耦合分析 | AWS |
| `system-designer` | 详细系统设计 | AWS |
| `report-template` | 报告模板 | AWS |
| `planner` | 实施规划 | ECC |
| `architect` | 架构决策 + ADR | ECC |
| `code-reviewer` | 代码审查 | ECC |
| `security-reviewer` | OWASP 安全审查 | ECC |
| `tdd-guide` | TDD 方法论 | ECC |
| `build-error-resolver` | 构建错误修复 | ECC |
| `refactor-cleaner` | 死代码清理 | ECC |
| `doc-updater` | 文档同步 | ECC |

### 第六步：项目产出物

使用本系统后，你的项目会自动生成这些文档：

```
你的项目/
├── .agent/                          # AI 配置（你复制进来的）
│   ├── rules/agents.md              # 🧠 AI 的"大脑锚点"
│   ├── workflows/                   # 13 个工作流命令
│   └── skills/                      # 19 个专业技能
│
├── genesis/                         # 📐 架构设计文档（自动生成）
│   ├── v1/                          # 第一版架构
│   │   ├── 00_MANIFEST.md           # 版本清单
│   │   ├── 01_PRD.md                # 产品需求文档
│   │   ├── 02_ARCHITECTURE_OVERVIEW.md # 架构总览
│   │   ├── 03_ADR/                  # 架构决策记录
│   │   ├── 04_SYSTEM_DESIGN/        # 详细系统设计
│   │   ├── 05_TASKS.md              # 任务清单
│   │   └── 06_CHANGELOG.md          # 变更日志
│   └── v2/                          # 第二版（演进，不覆盖）
│
├── src/                             # 你的代码
└── README.md
```

> 💡 **核心理念**：架构文档只演进，不修改。v1 → v2 → v3，每次重大变更创建新版本。

---

## ❓ 常见问题

**Q: 我只是想写点代码，需要这么复杂吗？**
A: 不需要。小功能直接用 `/plan` + `/tdd` 就够了。完整流程（genesis → blueprint）适合新项目或大功能。

**Q: 这些命令是强制的吗？**
A: 不是。你可以只用其中任何一个。它们互相独立，但组合起来效果最好。

**Q: 我不打斜杠命令，直接说需求行吗？**
A: 行。Antigravity 会根据你的意图自动选择合适的工作流。比如"帮我分析这个旧项目" → 自动触发 `/scout`。

**Q: Sequential Thinking MCP Server 是必须的吗？**
A: 不是，但推荐安装。它让 AI 的思考更深入。在 Antigravity 编辑器的"MCP Servers"里搜索安装即可。

**Q: 可以只用架构部分或只用代码质量部分吗？**
A: 当然。删掉你不需要的 workflow 文件就行。

---

## 📜 Credits

- 架构设计层：[Haaaiawd/Antigravity-Workflow-System](https://github.com/Haaaiawd/Antigravity-Workflow-System)
- 代码质量层：[affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)

## License

MIT
