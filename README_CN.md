<p align="center">
  <h1 align="center">awesome-ai-agents</h1>
  <p align="center">
    可直接克隆并在 5 分钟内运行的生产级 AI 智能体示例。
    <br />
    每个示例均提供 Python 和 TypeScript 版本。没有冗余内容，只有可运行的代码。
  </p>
</p>

<p align="center">
  <a href="#-快速开始">快速开始</a> &bull;
  <a href="#-示例">示例</a> &bull;
  <a href="#-参与贡献">参与贡献</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="许可证：MIT"></a>
  <a href="#-示例"><img src="https://img.shields.io/badge/examples-48-orange.svg" alt="示例：48"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="欢迎提交 PR"></a>
</p>

---

## 快速开始

```bash
git clone https://github.com/vakra-dev/awesome-ai-agents.git
cd awesome-ai-agents
```

选择一个示例并按照其 README 操作即可。无需配置单体仓库、无需共享依赖，也无需构建步骤。

## 仓库结构

```
awesome-ai-agents/
  agents/
    starter/       -- 入门智能体。每个示例简单、聚焦于一个概念。
    advanced/      -- 生产级模式。包含多步骤、并行和复杂流程。
  multi-agent/     -- 协同工作的智能体团队。
  rag/             -- 检索增强生成模式。
  mcp/             -- 模型上下文协议服务器与客户端。
  memory/          -- 持久化智能体记忆模式。
  voice/           -- 语音与实时智能体。
  frameworks/      -- 特定框架的快速入门。
  patterns/        -- 可复用的智能体模式（流式处理、重试、人在回路等）。
```

每个示例的结构相同：

```
example-name/
  README.md           -- 功能说明、设置方法和工作原理
  python/
    main.py           -- 运行方式：python main.py
    requirements.txt  -- pip install -r requirements.txt
    .env.example      -- 复制为 .env 并添加 API 密钥
  typescript/
    index.ts          -- 运行方式：npx tsx index.ts
    package.json      -- npm install
    .env.example      -- 复制为 .env 并添加 API 密钥
```

## 示例

### AI 智能体——入门

简单、专注的智能体示例，每个示例介绍一个概念，非常适合学习基础知识。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 1 | [研究智能体](agents/starter/research-agent) | 在线研究并生成结构化 Markdown 报告 | OpenAI |
| 2 | [代码审查智能体](agents/starter/code-review-agent) | 支持多种输入并按严重程度评估代码 | Anthropic |
| 3 | [数据分析智能体](agents/starter/data-analyst-agent) | 分析 CSV，生成并执行代码 | OpenAI |
| 4 | [网页抓取智能体](agents/starter/web-scraping-agent) | 从任意 URL 提取结构化数据 | Anthropic |
| 5 | [客户支持智能体](agents/starter/customer-support-agent) | 基于 RAG 提供支持并包含升级处理逻辑 | OpenAI |
| 6 | [论文摘要生成器](agents/starter/paper-summarizer) | 通过 [Reader](https://reader.dev) 总结研究论文 | OpenAI + Reader |
| 7 | [内容改编器](agents/starter/content-repurposer) | 将博客文章改写为推文、领英帖子和邮件 | Anthropic + Reader |
| 8 | [新闻简报策划器](agents/starter/newsletter-curator) | 阅读多个博客并策划新闻简报摘要 | OpenAI + Reader |
| 9 | [事实核查智能体](agents/starter/fact-checker) | 根据网络来源核实说法并给出结论 | Anthropic + Reader |
| 10 | [Git 提交信息智能体](agents/starter/git-commit-agent) | 根据差异生成符合 Conventional Commits 规范的提交信息 | Anthropic |
| 11 | [正则表达式生成器](agents/starter/regex-generator) | 将自然语言转换为经过测试的正则表达式 | OpenAI |
| 12 | [Cron 表达式转换器](agents/starter/cron-translator) | 双向转换 Cron 表达式 | OpenAI |
| 13 | [Dockerfile 生成器](agents/starter/dockerfile-generator) | 读取项目并生成优化后的 Dockerfile | Anthropic |
| 14 | [SQL 智能体](agents/starter/sql-agent) | 使用自然语言查询 SQLite | OpenAI |
| 15 | [JSON 转换器](agents/starter/json-transformer) | 根据自然语言指令转换 JSON | OpenAI |
| 16 | [邮件草拟器](agents/starter/email-drafter) | 可控制语气，起草专业邮件 | Anthropic |
| 17 | [依赖项审计](agents/starter/dependency-audit) | 检查依赖项是否存在已知漏洞 | OpenAI |
| 18 | [密钥扫描器](agents/starter/secret-scanner) | 扫描代码库中泄露的凭据 | Anthropic |
| 19 | [每日站会摘要生成器](agents/starter/standup-summarizer) | 根据 git log 生成站会更新 | OpenAI |

### AI 智能体——进阶

生产级智能体，包含多步骤处理、并行执行和复杂编排。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 20 | [深度研究智能体](agents/advanced/deep-research-agent) | 多步骤研究，支持并行搜索和成本跟踪 | Anthropic |
| 21 | [编程智能体](agents/advanced/coding-agent) | 规划、编码、测试、修复循环，并使用文件系统工具 | Anthropic |
| 22 | [计算机操作智能体](agents/advanced/computer-use-agent) | 通过截图和 Playwright 控制浏览器 | Anthropic |
| 23 | [竞争对手监控器](agents/advanced/competitor-monitor) | 通过 [Reader](https://reader.dev) 持续跟踪竞争对手网站的变化 | Anthropic + Reader |
| 24 | [潜在客户信息补全](agents/advanced/lead-enrichment) | 通过 [Reader](https://reader.dev) 从网站提取结构化公司信息 | Anthropic + Reader |
| 25 | [SEO 审计智能体](agents/advanced/seo-audit) | 通过 [Reader](https://reader.dev) 抓取并分析网站 SEO 问题 | OpenAI + Reader |
| 26 | [PR 审查智能体](agents/advanced/pr-review-agent) | 获取 GitHub PR 差异并以资深工程师的方式进行审查 | Anthropic |
| 27 | [日志分析器](agents/advanced/log-analyzer) | 在日志文件中查找异常和根本原因 | Anthropic |
| 28 | [事件响应智能体](agents/advanced/incident-responder) | 对警报进行分诊并制定事件响应计划 | OpenAI |
| 29 | [API 测试生成器](agents/advanced/api-test-generator) | 根据 OpenAPI 规范生成测试套件 | Anthropic |
| 30 | [提示词优化器](agents/advanced/prompt-optimizer) | 使用测试用例迭代改进提示词 | OpenAI |
| 31 | [评测运行器](agents/advanced/eval-runner) | 在同一任务上比较多个模型 | 多模型 |
| 32 | [微调数据生成器](agents/advanced/finetune-data-gen) | 为模型微调生成合成训练数据 | Anthropic |

### 多智能体团队

多个智能体通过交接和反馈循环，在工作流中协同工作。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 33 | [软件开发团队](multi-agent/software-dev-team) | 产品经理、架构师、开发者和审查者组成的工作流 | OpenAI |
| 34 | [内容生产流水线](multi-agent/content-pipeline) | 研究员、作者和编辑协同工作，并支持修订循环 | Anthropic |

### RAG（检索增强生成）

使用向量搜索和检索，让 LLM 的回答基于真实数据。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 35 | [PDF 聊天机器人](rag/pdf-chatbot) | 上传 PDF 并以对话方式提问 | OpenAI |
| 36 | [代码库 RAG](rag/codebase-rag) | 使用适配代码的分块方式索引并查询代码库 | Anthropic |
| 37 | [智能体式 RAG](rag/agentic-rag) | 智能路由：检索、回答或澄清 | OpenAI |
| 38 | [文档问答](rag/docs-qa) | 通过 [Reader](https://reader.dev) 抓取任意文档网站、构建 RAG 索引并回答问题 | OpenAI + Reader |

### MCP（模型上下文协议）

用于基于工具的集成的 MCP 服务器与客户端。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 39 | [MCP Postgres 服务器](mcp/mcp-postgres-server) | 将 PostgreSQL 封装为 MCP 工具 | -- |
| 40 | [MCP GitHub 服务器](mcp/mcp-github-server) | 将 GitHub 操作封装为 MCP 工具 | -- |
| 41 | [MCP 客户端智能体](mcp/mcp-client-agent) | 支持工具路由的多服务器 MCP 客户端 | OpenAI |

### 记忆

让智能体在不同会话和对话之间持久保存记忆。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 42 | [对话记忆](memory/conversation-memory) | 使用 SQLite 跨会话记住对话内容 | OpenAI |
| 43 | [实体记忆](memory/entity-memory) | 持续跟踪实体及其关系 | Anthropic |

### 语音

实时语音与音频智能体。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 44 | [实时语音智能体](voice/realtime-voice-agent) | 通过 OpenAI Realtime API 进行实时对话 | OpenAI Realtime |

### 框架

特定框架的快速入门与示例。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 45 | [OpenAI Agents SDK](frameworks/openai-agents-sdk-quickstart) | 5 个子示例：基础、工具、交接、防护机制和完整示例 | OpenAI |

### 模式

可直接用于任意项目的可复用智能体模式。

| # | 示例 | 功能 | 模型 |
|---|---------|-------------|--------|
| 46 | [人在回路](patterns/human-in-the-loop) | 在执行高风险操作前暂停并等待批准 | OpenAI |
| 47 | [流式处理](patterns/streaming) | 实时流式传输文本和工具调用 | Anthropic |
| 48 | [重试与回退](patterns/retry-fallback) | 使用指数退避和模型回退机制 | 多模型 |

## 所需 API 密钥

大多数示例需要一个或多个 API 密钥。以下是完整列表：

| 提供商 | 密钥 | 使用该密钥的示例 | 获取地址 |
|----------|-----|---------|---------|
| OpenAI | `OPENAI_API_KEY` | 25 个以上示例 | [platform.openai.com](https://platform.openai.com/api-keys) |
| Anthropic | `ANTHROPIC_API_KEY` | 20 个以上示例 | [console.anthropic.com](https://console.anthropic.com/settings/keys) |
| Reader | `READER_API_KEY` | 8 个示例（网页阅读） | [reader.dev](https://reader.dev) |
| Tavily | `TAVILY_API_KEY` | 5 个示例（网页搜索） | [tavily.com](https://tavily.com) |
| GitHub | `GITHUB_TOKEN` | 3 个示例（GitHub API） | [github.com/settings/tokens](https://github.com/settings/tokens) |

## 参与贡献

欢迎参与贡献！提交 PR 前，请先阅读[贡献指南](CONTRIBUTING.md)。

每个新示例都必须：
- 同时提供 Python 和 TypeScript 实现
- 遵循[示例模板](CONTRIBUTING.md#example-structure)
- 在 5 分钟内运行完成
- 按照模板提供 README

## 许可证

MIT——详情请参阅 [LICENSE](LICENSE)。

---

> 给这个仓库点个 Star，及时了解新示例！
