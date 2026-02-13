# Hooks 参考文档（需手动实施）

> Antigravity 目前不支持类似 Claude Code 的 Hooks 机制。以下是 everything-claude-code 中的 Hooks 功能参考，供了解和手动实施替代方案。

## 什么是 Hooks

Hooks 是基于工具事件的自动触发器，分为以下生命周期阶段：

| 阶段 | 触发时机 | 用途 |
|------|---------|------|
| **PreToolUse** | 工具执行前 | 拦截/验证/修改 |
| **PostToolUse** | 工具执行后 | 记录/分析/格式化 |
| **SessionStart** | 会话开始时 | 加载上下文 |
| **SessionEnd** | 会话结束时 | 保存状态 |
| **PreCompact** | 压缩上下文前 | 保存压缩前状态 |
| **Stop** | AI 响应完成后 | 最终检查 |

## ECC 中的 Hooks 功能

### PreToolUse Hooks

1. **阻止 dev server 在 tmux 外运行**
   - 拦截 `npm run dev` 等命令
   - 建议使用 `tmux new-session -d -s dev`

2. **长时间命令提醒使用 tmux**
   - 检测 `npm install`、`npm test`、`docker` 等
   - 建议在 tmux 中运行

3. **git push 前提醒审查**
   - 检测 `git push` 命令
   - 提醒审查变更

4. **阻止随意创建 .md 文件**
   - 只允许 README.md、CONTRIBUTING.md 等标准文档
   - 其余文档应合并到 README

### PostToolUse Hooks

1. **PR 创建后记录 URL**
   - 检测 `gh pr create` 输出
   - 提取 PR URL 并提供审查命令

2. **编辑后自动格式化**（Prettier）

3. **编辑后 TypeScript 类型检查**

4. **编辑后警告 console.log**

### Stop Hooks

1. **检查修改文件中的 console.log**

### Session Lifecycle Hooks

1. **SessionStart** — 加载上次会话状态
2. **SessionEnd** — 保存会话状态 + 提取可学习的模式

## Antigravity 替代方案

由于 Antigravity 无 Hooks 支持，可通过以下方式间接实现部分功能：

1. **规则文件**：将关键检查项写入 `.agent/rules/` 作为始终遵守的准则
2. **工作流**：将常用检查流程封装为 `.agent/workflows/` 斜杠命令
3. **技能提示**：在 Skills 中明确要求 AI 主动执行检查（如代码审查中检查 console.log）
4. **手动检查**：在提交前手动运行 lint/format/typecheck 命令
