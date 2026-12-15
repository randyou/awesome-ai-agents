# MCP GitHub 服务器

一个 MCP（Model Context Protocol，模型上下文协议）服务器，可将 GitHub 操作作为工具暴露出来。您可以将它连接到 Claude Desktop、Cursor、VS Code 或任何兼容 MCP 的客户端，让 AI 助手直接与 GitHub 仓库交互。

## 什么是 MCP？

[Model Context Protocol](https://modelcontextprotocol.io/) 是一种开放标准，用于将 AI 助手连接到外部工具和数据源。MCP 服务器通过传输层（通常是 stdio）暴露一组**工具**（具有类型化输入和输出的函数）。当您将 Claude Desktop 等 MCP 客户端配置为使用此服务器时，AI 助手可以在对话过程中调用这些工具，以获取数据或代您执行操作。

## 可用工具

| 工具 | 描述 |
|------|-------------|
| `search_repos` | 根据查询搜索 GitHub 仓库。返回名称、描述、星标数、编程语言和 URL。 |
| `list_issues` | 列出仓库中的 Issue，并支持按状态筛选（open/closed/all）。 |
| `create_issue` | 在仓库中新建 Issue。需要写入权限。 |
| `read_file` | 从仓库读取并解码文件。支持选择分支。 |
| `list_pull_requests` | 列出仓库中的拉取请求，并支持按状态筛选。 |
| `get_pr_diff` | 获取指定拉取请求的统一差异。 |

## 前置要求

- 一个具有 `repo` 和 `read:org` 权限范围的 GitHub个人访问令牌
  - 创建地址：https://github.com/settings/tokens
- TypeScript：Node.js 18+
- Python：Python 3.10+

## 快速开始（TypeScript）

```bash
cd typescript
cp .env.example .env
# 编辑 .env 并添加您的 GITHUB_TOKEN

npm install
npm run dev
```

## 快速开始（Python）

```bash
cd python
cp .env.example .env
# 编辑 .env 并添加您的 GITHUB_TOKEN

pip install -r requirements.txt
python main.py
```

## 客户端配置

### Claude Desktop

将以下内容添加到 `claude_desktop_config.json`：

**TypeScript：**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/typescript/index.ts"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

**Python：**
```json
{
  "mcpServers": {
    "github": {
      "command": "python3",
      "args": ["/absolute/path/to/python/main.py"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

配置文件位置：
- macOS：`~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows：`%APPDATA%\Claude\claude_desktop_config.json`

### Cursor

在项目根目录的 `.cursor/mcp.json`中添加：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/typescript/index.ts"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

### VS Code

在 `.vscode/mcp.json`中添加：

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/typescript/index.ts"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

## 架构

```
MCP 客户端（Claude Desktop / Cursor / VS Code）
    |
    | stdio传输（JSON-RPC）
    |
MCP GitHub服务器
    |
    | HTTPS（REST API）
    |
GitHub API（api.github.com）
```

该服务器充当 MCP 客户端与 GitHub REST API之间的桥梁。每个工具映射到一个或多个 GitHub API端点。身份验证通过 `GITHUB_TOKEN`环境变量传递的个人访问令牌处理。

## 工具详情

### search_repos

使用与 GitHub搜索栏相同的查询语法搜索仓库。结果按星标数排序。

**参数：**
- `query`（字符串，必需）——搜索查询
- `limit`（数字，可选）——最大结果数，范围为 1—100，默认值为 10

### list_issues

列出指定仓库中的 Issue。GitHub API会在 Issue列表中返回拉取请求；这是 GitHub的标准行为。

**参数：**
- `owner`（字符串，必需）——仓库所有者
- `repo`（字符串，必需）——仓库名称
- `state`（字符串，可选）——“open”“closed”或“all”（默认：“open”）

### create_issue

创建一个新 Issue。您的令牌必须具有目标仓库的写入权限。

**参数：**
- `owner`（字符串，必需）——仓库所有者
- `repo`（字符串，必需）——仓库名称
- `title`（字符串，必需）——Issue 标题
- `body`（字符串，可选）——Markdown格式的 Issue正文

### read_file

读取并解码仓库中的单个文件。支持最大 1MB的文本文件（GitHub API限制）。

**参数：**
- `owner`（字符串，必需）——仓库所有者
- `repo`（字符串，必需）——仓库名称
- `path`（字符串，必需）——相对于仓库根目录的文件路径
- `branch`（字符串，可选）——分支或引用（默认使用仓库的默认分支）

### list_pull_requests

列出拉取请求，并支持按状态筛选。

**参数：**
- `owner`（字符串，必需）——仓库所有者
- `repo`（字符串，必需）——仓库名称
- `state`（字符串，可选）——“open”“closed”或“all”（默认：“open”）

### get_pr_diff

获取拉取请求的统一差异输出。

**参数：**
- `owner`（字符串，必需）——仓库所有者
- `repo`（字符串，必需）——仓库名称
- `pr_number`（数字，必需）——拉取请求编号

## 错误处理

服务器会妥善处理常见的 GitHub API错误：

- **401 Unauthorized**——令牌无效或已过期
- **403 Forbidden**——权限不足或超过速率限制（包含重置时间）
- **404 Not Found**——仓库、文件或 PR不存在
- **其他错误**——返回状态码和 GitHub的错误消息

## 安全说明

- 请勿将 `.env`文件或令牌提交到版本控制系统
- 尽可能使用具有最小必要权限范围的细粒度令牌
- `create_issue`工具需要写入权限；如果只需读取操作，请考虑使用只读令牌

## 许可证

MIT
