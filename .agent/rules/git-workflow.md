# Git 工作流

## 提交信息格式

```
<type>: <description>

<optional body>
```

类型：feat、fix、refactor、docs、test、chore、perf、ci

## 功能实施工作流

1. **先规划**
   - 使用 `/plan` 工作流创建实施计划
   - 识别依赖和风险
   - 分解为阶段

2. **TDD 方式**
   - 使用 `/tdd` 工作流
   - 先写测试（RED）
   - 实现代码通过测试（GREEN）
   - 重构（IMPROVE）
   - 验证 80%+ 覆盖率

3. **代码审查**
   - 使用 `/code-review` 工作流
   - 处理 CRITICAL 和 HIGH 问题
   - 尽可能修复 MEDIUM 问题

4. **提交与推送**
   - 详细的提交信息
   - 遵循 Conventional Commits 格式

## Pull Request 工作流

创建 PR 时：
1. 分析完整的提交历史（不仅是最新提交）
2. 使用 `git diff [base-branch]...HEAD` 查看所有变更
3. 撰写全面的 PR 摘要
4. 包含测试计划和待办事项
