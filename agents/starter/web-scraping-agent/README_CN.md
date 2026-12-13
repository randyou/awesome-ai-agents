# Web Scraping Agent（网页抓取代理）

> 一个接收任意 URL 和通俗英文描述的所需数据、抓取网页并返回干净结构化 JSON 的代理——无需选择器，无需解析代码，只需描述你的需求。

## 你将构建什么

一个使用 AI 从任意公开网页提取结构化数据的 CLI 工具。你只需提供 URL 并说明需要的数据（例如，“提取所有产品名称和价格”），它就会返回干净的 JSON。输出会写入 stdout，因此你可以将它传给文件或其他工具。

## 你将学到什么

- 如何使用单提示模式从 HTML 中提取结构化数据
- 如何编写系统提示，以稳定生成有效的 JSON 输出
- 如何使用逼真的浏览器请求头进行网页抓取，避免被拦截
- 如何为 HTTP 请求和 LLM API 调用实现重试逻辑
- 如何将 stdout（数据）与 stderr（状态日志）分离，以构建可管道化的 CLI 工具

## 架构

```
用户提供 URL 和提取目标（通俗英文）
    ↓
使用类似浏览器的请求头抓取网页
（User-Agent、Accept、重定向、对 5xx 错误重试）
    ↓
将原始 HTML 和提取目标发送给 Claude
（系统提示强制要求只输出 JSON）
    ↓
Claude 分析 HTML 结构：
    -> 识别匹配的数据元素
    -> 设计合适的 JSON 架构
    -> 提取所有匹配项
    ↓
验证 JSON 输出（无效时重试）
    ↓
输出：干净的 JSON 数组或对象到 stdout
        状态日志到 stderr
```

## 前置要求

- **Python 3.11+** 或 **Node.js 20+**
- **Anthropic API 密钥**——可在 [console.anthropic.com](https://console.anthropic.com/settings/keys) 获取
  - 免费套餐包含 5 美元额度
- **预估成本：**每次提取约 0.005-0.03 美元（取决于网页大小）

## 快速开始

### Python

1. 进入 Python 目录：
   ```bash
   cd python
   ```

2. 安装依赖：
   ```bash
   pip install -r requirements.txt
   ```

3. 配置环境：
   ```bash
   cp .env.example .env
   ```

4. 打开 `.env` 并添加 Anthropic API 密钥。

5. 运行代理：
   ```bash
   python main.py "https://news.ycombinator.com" "Extract all story titles, links, and points"
   ```

### TypeScript

1. 进入 TypeScript 目录：
   ```bash
   cd typescript
   ```

2. 安装依赖：
   ```bash
   npm install
   ```

3. 配置环境：
   ```bash
   cp .env.example .env
   ```

4. 打开 `.env` 并添加 Anthropic API 密钥。

5. 运行代理：
   ```bash
   npx tsx index.ts "https://news.ycombinator.com" "Extract all story titles, links, and points"
   ```

## 工作原理

此代理使用**单提示提取模式**。网页抓取不像需要多步骤工具调用的代理那样复杂，它分为两步：抓取 HTML，然后让 Claude 从中提取数据。整个提取过程只需一次 API 调用，因此成本较低且延迟较短。

抓取层使用逼真的浏览器请求头（Chrome User-Agent 和标准 Accept 请求头），以避免基本的反爬虫拦截。它会跟随重定向、处理超时，并在遇到 5xx 服务器错误时使用指数退避进行重试。遇到 403 或 404 时，会返回清晰的错误信息，说明具体原因。

系统提示是核心。它要求 Claude **只输出有效的 JSON**，不包含 Markdown 或说明文字。它指定了约定：键使用 snake_case，缺失字段使用 null，数据应干净（不包含 HTML 标签、URL 已标准化、日期使用 ISO 格式）。提示还处理边界情况：如果没有匹配的数据，Claude 会返回空数组，并通过 `_note` 说明原因，而不会臆造数据。

输出被刻意分流：JSON 写入 stdout，状态消息写入 stderr。这意味着你可以直接将输出传给 `jq`、重定向到文件，或与其他工具串联：`python main.py "url" "goal" | jq '.[] | .title'`。如果 Claude 尽管受到提示约束仍返回无效 JSON，代理最多会重试 3 次，之后再回退到原始输出。

## 配置

| 变量 | 是否必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | 是 | -- | 你的 Anthropic API 密钥 |
| `MODEL` | 否 | `claude-sonnet-4-20250514` | 指定使用的 Claude 模型 |

## 主要文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 入口：CLI 参数解析、网页抓取和提取编排 |
| `.env.example` | 必需环境变量模板 |

## CLI 用法

```bash
# 从 Hacker News 提取数据
python main.py "https://news.ycombinator.com" "Extract all story titles, links, points, and comment counts"

# 从产品页面提取数据并保存到文件
python main.py "https://example.com/products" "Extract product names and prices" --output products.json

# 交互模式——提示输入 URL 和目标
python main.py

# 将 JSON 输出传给 jq
python main.py "https://example.com" "Extract all links" | jq '.[0]'
```

**示例输出：**

```json
[
  {
    "title": "Show HN: I built a tool to...",
    "url": "https://example.com/show-hn",
    "points": 142,
    "comment_count": 58
  },
  {
    "title": "Why Rust is the future of...",
    "url": "https://blog.example.com/rust",
    "points": 89,
    "comment_count": 34
  }
]
```

## 常见问题与故障排查

**“Access denied (403 Forbidden)”**
- 网站正在拦截自动化请求。有些网站会强力拦截非浏览器流量。
- 尝试该站点上的其他页面，或检查该网站是否提供公开 API。

**“Page is large... Trimming”**
- 为适配 Claude 的上下文窗口，代理会将 HTML 截断为 12 万字符。
- 对于非常大的页面，截断可能会漏掉底部的数据。请尝试使用更具体的 URL（例如，使用单个分类页面，而不是首页）。

**“Model returned invalid JSON”**
- 当 Claude 生成无效 JSON 时，代理最多会自动重试 3 次。
- 如果问题仍然存在，请将提取目标改得更具体、更简单。

**结果为空 `[]`**
- 页面可能通过 JavaScript 动态加载内容。此代理只抓取原始 HTML。
- 检查目标数据是否出现在页面源代码中（在浏览器中使用“查看源代码”）。
- 对于由 JavaScript 渲染的页面，可以考虑使用 Reader（reader.dev），该工具会渲染 JavaScript。

**“Rate limit”错误**
- 代理会使用指数退避自动重试。
- 如果仍然失败，请等待一分钟后再试。

## 扩展此示例

- **添加 JavaScript 渲染**——集成 Reader（reader.dev）或 Playwright，以处理通过 JavaScript 动态加载内容的页面
- **添加 `--schema` 标志**——允许用户提供 JSON Schema，以便 Claude 根据它验证提取的数据
- **批量模式**——接收一个 URL 文件（每行一个），逐个提取数据并合并结果
- **添加 `--selector` 提示**——允许用户提供可选的 CSS 选择器，以缩小发送给 Claude 的 HTML 范围（对于大型页面更便宜、更准确）
- **差异模式**——按计划抓取同一个 URL，对比结果，并在内容变化时发出提醒

## 相关示例

- [Code Review Agent（代码审查代理）](../code-review-agent)——同样使用 Claude 的单提示模式，但用于代码分析
- [Research Agent（研究代理）](../research-agent)——使用多步骤工具调用进行网络研究（搜索和阅读，而不是提取）
- [Lead Enrichment Agent（潜客信息增强代理）](../../advanced/lead-enrichment)——高级版本，可抓取多个页面并合并数据，生成结构化的公司档案
