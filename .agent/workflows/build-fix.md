---
description: 修复构建错误。增量地修复构建和类型错误，每次最小修改，确保不引入新问题。
---
// turbo-all

1. 阅读 build-error-resolver 技能 (`.agent/skills/build-error-resolver/SKILL.md`) 获取修复策略

2. 检测项目的构建系统并运行构建：
   - `package.json` → `npm run build` 或 `pnpm build`
   - `tsconfig.json` → `npx tsc --noEmit`
   - `Cargo.toml` → `cargo build`
   - `go.mod` → `go build ./...`
   - `pyproject.toml` → `mypy .`

3. 解析错误输出，按文件分组，按依赖顺序排序

4. 逐个修复（每次一个错误）：
   a. 读取错误上下文（错误行上下 10 行）
   b. 诊断根因
   c. 用最小修改修复
   d. 重新构建验证

5. 安全阀——遇到以下情况时停下询问用户：
   - 修复引入更多错误
   - 同一错误 3 次尝试仍存在
   - 需要架构变更
   - 缺少依赖需要安装

6. 输出修复总结：已修复 / 剩余 / 新引入的错误数
