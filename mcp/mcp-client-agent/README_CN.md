# MCP 客户端智能体

一个可连接多个 MCP服务器的智能体，会在启动时发现各服务器提供的工具，并动态将工具调用路由到正确的服务器。该示例展示了构建智能体时组合独立服务能力所需的核心 MCP客户端模式。

## 您将学到的内容

- 如何构建可发现多个服务器中工具的 MCP客户端
- 如何根据工具名称到服务器的映射动态路由工具调用
- 如何在一次智能体响应中组合多个数据源的结果
- MCP客户端/服务器架构，以及工具的暴露和使用方式

## 架构

```
用户提出问题
    |
智能体接收合并后的统一工具列表（来自所有服务器）
    |
大语言模型决定调用哪些工具
    |
MCP 客户端将每个工具调用路由到正确的服务器：
    +---> 数据库服务器 --> query_db、list_tables
    +---> GitHub服务器 --> search_repos、list_issues
    |
智能体将所有服务器的结果合成为一个响应
```

## 前置要求

- Python 3.11+ / Node.js 20+
- OpenAI API密钥——获取地址：[platform.openai.com](https://platform.openai.com/api-keys)

不需要外部 MCP服务器。本示例使用进程内模拟服务器，以提高可移植性。

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加您的 API密钥
python main.py
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加您的 API密钥
npx tsx index.ts
```

## 工作原理

该智能体遵循 MCP客户端模式。启动时，`MCPClient`类会连接每个服务器并调用其 `tools()`方法，以发现可用操作。它会建立工具名称到服务器的映射，因此当大语言模型调用工具时，客户端能够准确知道应将调用路由到哪里。

每个模拟服务器都是一个自包含的类，包含自己的数据和工具实现。`DatabaseServer`在包含用户、项目和任务的内存项目管理数据库中暴露 `query_db`和 `list_tables`。`GitHubServer`则根据示例仓库和 Issue数据暴露 `search_repos`和 `list_issues`。在生产环境中，这些服务器将是通过 stdio或 SSE使用 MCP协议通信的独立进程。

智能体循环会将合并后的工具列表发送给 OpenAI。当模型决定调用工具时，客户端会将调用路由到对应服务器，获取结果并反馈回去。模型可以按顺序调用不同服务器上的工具，以回答横跨多个数据源的复杂问题，例如：“查找 GitHub中与数据库相关的所有 Issue，并检查 users表中哪些管理员提交了这些 Issue。”

关注点分离正是 MCP的关键思想：服务器是独立、可复用的工具提供方。客户端负责发现和路由。您可以在不修改任何现有代码的情况下添加新的服务器。

### 工具发现

客户端连接服务器时，会以标准 OpenAI函数调用格式获取工具定义列表。每个定义都包含工具名称、描述以及参数的 JSON模式。客户端将这些工具合并为一个列表，并全部传递给大语言模型。从模型角度来看，它只会看到一个扁平化的可用工具列表，无需了解哪个服务器提供了哪个工具。

### 路由

客户端维护一个内部 `tool_to_server`映射。当模型调用 `query_db`时，客户端会查找该工具名称，确认它属于 `DatabaseServer`，并将调用转发过去。当它调用 `search_repos`时，客户端会路由到 `GitHubServer`。此查找操作为 O(1)，并且会透明执行。

### 跨服务器组合

这种模式最强大的部分在于跨服务器查询。当您提出“数据库中的管理员有哪些，以及他们提交了哪些 GitHub Issue？”时，模型会先调用 `query_db`查找管理员用户，再根据数据库结果中的信息，在 GitHub服务器上调用 `list_issues`或 `search_repos`。智能体会根据两个数据源组合出最终答案。

### 模拟服务器与真实服务器

本示例使用进程内类模拟 MCP服务器。要连接真实 MCP服务器，需要将每个类替换为通过 stdio使用 MCP协议通信的子进程连接。`MCPServer`接口保持不变：使用 `tools()`进行发现，使用 `execute()`执行调用。`@modelcontextprotocol/sdk`（TypeScript）和 `mcp`（Python）包负责处理协议细节。

## 配置

| 变量 | 必需 | 描述 |
| --- | --- | --- |
| `OPENAI_API_KEY` | 是 | 您的 OpenAI API密钥 |
| `MODEL` | 否 | 覆盖模型（默认：`gpt-4o-mini`） |

## 关键文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | MCP客户端、模拟服务器、智能体循环和 CLI |
| -- | `MCPServer`基类定义服务器接口 |
| -- | `MCPClient`类负责发现和路由 |
| -- | `DatabaseServer`和 `GitHubServer`是模拟工具提供方 |

## 示例数据

模拟服务器包含可供查询的真实感示例数据：

**数据库表：**
- `users`——5个用户，具有角色（admin、editor、viewer）
- `projects`——4个项目，包含状态和预算
- `tasks`——6个任务，与项目和用户关联

**GitHub数据：**
- `acme-corp`下的 5个仓库
- `web-platform`、`ml-pipeline`和 `api-gateway`的 Issue

## CLI 用法

```bash
# 启动交互式聊天
python main.py

# 可以尝试的示例查询：
#   "数据库中有哪些表？"
#   "显示 acme-corp/web-platform中的所有未解决 Issue"
#   "查找与 'api'相关的仓库，并列出其中的未解决 Issue"
#   "管理员有哪些，以及他们提交了哪些 GitHub Issue？"
#   "所有活跃项目的总预算是多少？"
```

## 预期输出

```
🚀 正在启动 MCP客户端智能体...
🤖 模型：gpt-4o-mini

🔌 已连接到 'database'服务器——工具：query_db、list_tables
🔌 已连接到 'github'服务器——工具：search_repos、list_issues
📦 可用工具总数：来自 2个服务器的 4个工具

============================================================
  MCP客户端智能体
  输入您的问题。智能体可以使用多个服务器中的工具
  来回答问题。输入 'quit'或 'exit'停止。
============================================================

您：查找与 "api"相关的仓库，并列出其中的未解决 Issue

🛠️ 正在调用工具：search_repos({"query":"api"})
🔀 正在将 'search_repos'路由到 'github'服务器
🛠️ 正在调用工具：list_issues({"owner":"acme-corp","repo":"api-gateway","state":"open"})
🔀 正在将 'list_issues'路由到 'github'服务器

助手：我找到 1个与 "api"匹配的仓库：**api-gateway**（Go，201颗星）。
以下是它的 3个未解决 Issue：
1. #89 Rate limiter not respecting per-user quotas [critical]
2. #85 Add health check endpoint
3. #80 TLS certificate rotation automation
```

## 扩展此示例

- **连接真实 MCP服务器**——使用 `@modelcontextprotocol/sdk`或 Python的 `mcp`包，将模拟服务器替换为基于子进程的连接。请参阅仓库中的 [MCP PostgreSQL服务器](../mcp-postgres-server)和 [MCP GitHub服务器](../mcp-github-server)示例。
- **添加更多服务器**——添加文件系统服务器、Slack服务器或任何其他兼容 MCP的工具提供方。客户端会自动处理发现。
- **并行工具执行**——当模型在一次回合中调用多个工具时，使用 `asyncio.gather` / `Promise.all`并发执行，而不是顺序执行。
- **服务器健康检查**——为长时间运行的智能体会话添加连接监控和自动重连。

## 相关示例

- [MCP PostgreSQL服务器](../mcp-postgres-server)——将 PostgreSQL暴露为工具的真实 MCP服务器
- [MCP GitHub服务器](../mcp-github-server)——用于 GitHub操作的真实 MCP服务器
- [客户支持智能体](../../agents/starter/customer-support-agent)——使用 RAG工具进行知识库搜索
