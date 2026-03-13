# Fractal Skylab

> 🚀 给 AI 编程助手装上"架构师大脑"。从想法到上线，全流程覆盖。

## 一句话介绍

**让 AI 先想清楚，再写代码。**

基于 [Antigravity Workflow System](https://github.com/Haaaiawd/Antigravity-Workflow-System) 的结构化工作流框架，包含 **9 个工作流命令** + **8 个专业技能** + **编码规范**，覆盖从"我有个模糊想法"到"代码上线"的完整生命周期。

---

## 🚀 30 秒快速上手

### 安装

```bash
# 把 .agent 目录复制到你的任何项目根目录
cp -r .agent/ /path/to/your/project/.agent/
```

### 开始使用

打开 AI 编程助手，说一句：

```
我想做一个待办事项 App，支持分类和提醒功能。请从零开始。
```

AI 会自动执行 `/quickstart` 流程，诊断你的项目状态，然后一步步引导你走完全流程。

> 💡 你也可以随时输入 `/quickstart` 直接触发。

---

## 📖 新手三步走

**不知道用什么命令？只需要记住这个流程：**

```
/quickstart → AI 自动诊断 → 跟着走就行
```

`/quickstart` 会自动判断你在什么阶段，然后引导你执行正确的工作流。

### 如果你想手动选择：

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
      /forge → 开始写代码
```

---

## 📋 9 个命令速查表

### 🏗️ 核心流程（从想法到代码）

| 命令 | 什么时候用 | 做什么 | 举例 |
|------|----------|--------|------|
| `/quickstart` | 不知从何开始 | 自动诊断，编排流程 | "帮我从头开始" |
| `/genesis` | 新项目启动 / 重大功能 | 从模糊想法生成 PRD + 架构文档 | "我想做个电商平台" |
| `/blueprint` | genesis 后 | 把架构拆成可执行的任务清单 | "拆解任务，准备开干" |
| `/forge` | blueprint 后 | 波次执行：编码→验证→提交 | "开始写代码" |

### 🔧 辅助工具

| 命令 | 什么时候用 | 做什么 | 举例 |
|------|----------|--------|------|
| `/scout` | 接手别人的项目 | 扫描代码风险、找地雷 | "帮我分析这个遗留项目" |
| `/change` | 项目进行中，小修改 | 安全地微调已有任务 | "把登录页的错误提示改改" |
| `/explore` | 需要调研 | 结构化的技术调研 | "调研一下用什么数据库" |
| `/challenge` | 架构确定前 | 质疑架构，找漏洞 | "挑战一下这个设计" |
| `/refactor` | 代码臃肿 / 技术债 | 诊断→方案→重构→验证 | "帮我重构这个项目" |

---

## 🎬 实战场景

### 场景 1：从零开始一个新项目

```
你:  我想做一个背单词 App，支持 AI 生成例句。
AI:  [自动执行 /genesis]
     → 提取领域概念 → 生成 PRD → 推荐技术栈 → 设计架构
     → 等你确认 ✅

你:  架构看着不错，开始吧。
AI:  [自动执行 /blueprint → /forge]
     → 拆解为 12 个任务
     → 波次执行：每波 2-5 个任务
     → 编码 → 验证 → 提交
```

### 场景 2：接手一个遗留项目

```
你:  这是同事留下的项目，帮我搞清楚它。
AI:  [执行 /scout]
     → 扫描目录结构 → 分析构建系统 → 找出 Git 热点
     → 产出风险报告

你:  我需要加个新功能。
AI:  小改动 → /change    大功能 → /genesis
```

---

## 📁 项目结构

```
你的项目/
├── .agent/                          # AI 配置
│   ├── rules/
│   │   ├── agents.md                # 🧠 AI 的"锚点"
│   │   └── coding-rules.md          # 编码规范
│   ├── workflows/                   # 9 个工作流
│   │   ├── quickstart.md            # 自动导航
│   │   ├── genesis.md               # 想法 → 架构
│   │   ├── blueprint.md             # 架构 → 任务
│   │   ├── forge.md                 # 任务 → 代码
│   │   ├── scout.md                 # 探测遗留代码
│   │   ├── change.md                # 微调任务
│   │   ├── explore.md               # 技术调研
│   │   ├── challenge.md             # 设计审查
│   │   └── refactor.md              # 重构现有项目
│   └── skills/                      # 8 个专业技能
│       ├── concept-modeler/         # 领域建模
│       ├── spec-writer/             # PRD 撰写
│       ├── tech-evaluator/          # 技术选型
│       ├── system-architect/        # 系统架构
│       ├── complexity-guard/        # 复杂度审计
│       ├── task-planner/            # 任务拆解
│       ├── build-inspector/         # 构建分析
│       └── git-forensics/           # Git 热点分析
│
├── genesis/                         # 📐 架构文档（自动生成）
│   ├── v1/                          # 第一版架构
│   │   ├── 00_MANIFEST.md           # 版本清单
│   │   ├── 01_PRD.md                # 产品需求文档
│   │   ├── 02_ARCHITECTURE_OVERVIEW.md
│   │   ├── 03_ADR/                  # 架构决策记录
│   │   ├── 05_TASKS.md              # 任务清单
│   │   └── 06_CHANGELOG.md          # 变更日志
│   └── v2/                          # 第二版（演进，不覆盖）
│
├── src/                             # 你的代码
└── README.md
```

> 💡 **核心理念**：架构文档只演进，不修改。v1 → v2 → v3。

---

## ❓ 常见问题

**Q: 我只是想写点代码，需要这么复杂吗？**
A: 不需要。小功能直接说需求，AI 会帮你处理。完整流程适合新项目或大功能。

**Q: 这些命令是强制的吗？**
A: 不是。你可以只用其中任何一个，但组合起来效果最好。

**Q: 不打斜杠命令，直接说需求行吗？**
A: 行。AI 会根据你的意图自动选择合适的工作流。

**Q: 想要更高级的功能？**
A: 上游仓库有更多选择：
- `/design-system` — 详细系统设计（大项目推荐）
- `/craft` — 创建自定义工作流
- 从 [Antigravity](https://github.com/Haaaiawd/Antigravity-Workflow-System) 获取

---

## 📜 Credits

- 核心框架：[Haaaiawd/Antigravity-Workflow-System](https://github.com/Haaaiawd/Antigravity-Workflow-System)
- 代码质量理念：[affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)

## License

MIT
