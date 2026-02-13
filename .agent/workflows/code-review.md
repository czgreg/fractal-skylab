---
description: 代码审查。对未提交的变更进行安全和质量审查，按严重程度分级报告问题。
---
// turbo-all

1. 阅读 code-reviewer 技能 (`.agent/skills/code-reviewer/SKILL.md`) 获取审查标准

2. 获取已变更的文件列表
   ```bash
   git diff --name-only HEAD
   ```

3. 对每个变更文件，按以下优先级审查：

   **安全 (CRITICAL)**：
   - 硬编码凭证、API 密钥
   - SQL 注入、XSS 漏洞
   - 缺少输入验证
   - 缺少认证/授权检查

   **代码质量 (HIGH)**：
   - 函数 > 50 行 / 文件 > 800 行
   - 嵌套深度 > 4 层
   - 缺少错误处理
   - console.log 残留

   **最佳实践 (MEDIUM)**：
   - 直接修改对象（应不可变）
   - 新代码缺少测试
   - 魔术数字未提取为常量

4. 生成审查报告，包含：
   - 严重程度分级（CRITICAL / HIGH / MEDIUM / LOW）
   - 文件位置和行号
   - 问题描述
   - 建议修复

5. 如果存在 CRITICAL 或 HIGH 问题，建议阻止提交

6. **永远不批准存在安全漏洞的代码**
