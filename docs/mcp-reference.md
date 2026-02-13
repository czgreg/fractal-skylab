# MCP 配置参考

> 以下是 everything-claude-code 推荐的 MCP 服务器配置。根据你的项目需求选择性安装。

## 推荐 MCP 服务器

### 开发工具

| 服务 | 安装命令 | 用途 |
|------|---------|------|
| **GitHub** | `npx -y @modelcontextprotocol/server-github` | PR、Issue、仓库操作 |
| **Filesystem** | `npx -y @modelcontextprotocol/server-filesystem /path` | 文件系统操作 |
| **Memory** | `npx -y @modelcontextprotocol/server-memory` | 跨会话持久记忆 |

### 部署与基础设施

| 服务 | 配置方式 | 用途 |
|------|---------|------|
| **Vercel** | HTTP: `https://mcp.vercel.com` | 部署和项目管理 |
| **Railway** | `npx -y @railway/mcp-server` | Railway 部署 |
| **Cloudflare Docs** | HTTP: `https://docs.mcp.cloudflare.com/mcp` | CF 文档搜索 |
| **Cloudflare Workers** | HTTP: `https://builds.mcp.cloudflare.com/mcp` | Workers 构建 |

### 数据库

| 服务 | 安装命令 | 用途 |
|------|---------|------|
| **Supabase** | `npx -y @supabase/mcp-server-supabase@latest --project-ref=YOUR_REF` | Supabase 数据库 |
| **ClickHouse** | HTTP: `https://mcp.clickhouse.cloud/mcp` | 分析查询 |

### AI 增强

| 服务 | 安装命令 | 用途 |
|------|---------|------|
| **Sequential Thinking** | `npx -y @modelcontextprotocol/server-sequential-thinking` | 链式推理 |
| **Context7** | `npx -y @context7/mcp-server` | 实时文档查询 |
| **Magic UI** | `npx -y @magicuidesign/mcp@latest` | UI 组件 |

### 爬虫工具

| 服务 | 安装命令 | 用途 |
|------|---------|------|
| **Firecrawl** | `npx -y firecrawl-mcp` | 网页爬取 |

## 注意事项

- 替换 `YOUR_*_HERE` 占位符为实际值
- 建议**同时启用不超过 10 个** MCP 服务，避免消耗过多上下文窗口
- 环境变量（如 `GITHUB_PERSONAL_ACCESS_TOKEN`）应配置在系统环境中
- 每个项目可按需禁用不需要的 MCP 服务
