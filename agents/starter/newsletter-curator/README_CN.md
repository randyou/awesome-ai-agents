# 新闻简报策划器

一个读取多篇博客文章和网页、分析其内容，并从中筛选出最有价值内容以生成精美新闻简报摘要的智能体。

## 您将学到的内容

- 使用 Reader 批量读取 URL，实现并行内容抓取
- 两阶段 AI 流程：逐篇提取，随后跨文章策划
- 使用相关性评分和排序筛选最佳内容
- 利用大语言模型生成结构化 JSON，以支持中间处理

## 架构

```
用户提供 URL 列表（通过命令行参数或文件）
    |
    v
阶段 1——并行抓取（Reader）：
    URL --> Reader API (api.reader.dev/v1/read) --> 每个页面的干净 Markdown
    （通过 asyncio.gather / Promise.all 并发抓取）
    |
    v
阶段 2——提取与排序（OpenAI，并行）：
    对每篇文章：
        --> 提取标题、要点和摘要
        --> 评分相关性（1–10 分）
        --> 分类（科技、商业、科学等）
    按相关性得分排序
    |
    v
阶段 3——策划（OpenAI，单次提示）：
    优先文章 --> 生成包含以下内容的新闻简报：
        主题行、引言、5–7 条内容摘要、结语
    |
    v
输出：格式化新闻简报摘要（Markdown）
```

## 前置要求

- Python 3.11+ / Node.js 20+
- OpenAI API 密钥——获取地址：[platform.openai.com](https://platform.openai.com/api-keys)
- 来自 [reader.dev](https://reader.dev) 的 Reader API 密钥——注册后即可获取密钥

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加 OpenAI 和 Reader API 密钥
python main.py "https://simonwillison.net" "https://blog.pragmaticengineer.com" "https://martinfowler.com"
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加 OpenAI 和 Reader API 密钥
npx tsx index.ts "https://simonwillison.net" "https://blog.pragmaticengineer.com" "https://martinfowler.com"
```

## 工作原理

该智能体包含三个阶段。首先，它通过 Reader API（`api.reader.dev/v1/read`）抓取所有提供的 URL，并将任意网页转换为干净且适合大语言模型处理的 Markdown。此过程以并行方式执行——所有 URL 同时抓取，因此抓取 10 个 URL 所需的时间与抓取 1 个 URL 大致相同。Reader 会自动处理 JavaScript 渲染、Cookie 横幅和混乱的 HTML。

其次，智能体将每篇文章的内容发送给 OpenAI，以提取结构化信息。模型会识别标题、提取 3–5 个关键要点、撰写简要摘要，并赋予 1–10 分的相关性得分。此阶段也以并行方式运行，每篇文章独立分析。如果设置了 `--topic` 参数，模型会让相关性得分偏向与该主题匹配的文章。

最后，智能体会汇总所有已分析的文章（按相关性排序），并进行一次策划调用。该提示词要求模型选择最佳的 5–7 条内容，并将它们组成一份新闻简报，包括吸引人的主题行、引言、附有“为何重要”背景说明的逐项摘要，以及结束语和号召性用语。两阶段设计很重要：提取过程可高度并行且可使用较便宜的模型，而策划需要完整信息才能作出合理的编辑决策。

失败的 URL 会得到妥善处理。如果 Reader 无法抓取页面（例如超时或 404），该文章会被跳过，并在输出中注明。策划阶段只会看到已成功抓取和分析的文章。

## 配置

| 变量 | 必需 | 描述 |
| --- | --- | --- |
| `OPENAI_API_KEY` | 是 | 您的 OpenAI API 密钥 |
| `READER_API_KEY` | 是 | 您的 Reader API 密钥——获取地址：[reader.dev](https://reader.dev) |
| `MODEL` | 否 | 覆盖模型（默认：`gpt-4o-mini`） |

## 关键文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | 入口点、CLI 参数解析和三阶段流程 |
| -- | `fetch_all_urls` / `fetchAllUrls`：并行抓取 Reader URL |
| -- | `extract_all` / `extractAll`：并行进行 AI 分析 |
| -- | `curate_newsletter` / `curateNewsletter`：生成最终摘要 |

## CLI 用法

```bash
# 直接通过参数传入 URL
python main.py "https://example.com/post1" "https://example.com/post2" "https://example.com/post3"

# 从文件加载 URL（每行一个 URL，支持 # 注释）
python main.py --urls urls.txt

# 设置新闻简报主题以聚焦策划范围
python main.py --urls urls.txt --topic "AI 和机器学习"

# 将输出保存到文件
python main.py --urls urls.txt --output digest.md

# 合并使用所有参数
python main.py "https://extra-url.com" --urls urls.txt --topic "DevOps" --output newsletter.md
```

### TypeScript

```bash
# 使用相同的接口，只需改用 npx tsx
npx tsx index.ts "https://example.com/post1" "https://example.com/post2"

# 使用所有参数
npx tsx index.ts --urls urls.txt --topic "AI" --output digest.md
```

### URL 文件格式

创建一个 `urls.txt` 文件，每行包含一个 URL。以 `#` 开头的行会被视为注释。

```
# 科技博客
https://simonwillison.net
https://blog.pragmaticengineer.com
https://martinfowler.com

# AI/ML 来源
https://lilianweng.github.io
https://karpathy.github.io
```

## 示例输出

```
🚀 正在启动新闻简报策划器...
📋 正在处理 8 个 URL
🏷️ 主题：AI 和机器学习
🤖 模型：gpt-4o-mini

📡 正在通过 Reader 抓取 8 个 URL...
✅ 成功抓取 7 个页面
⚠️  1 个页面抓取失败：https://broken-link.example.com

🔍 正在使用 AI 分析文章...
    [9/10] Transformer 架构的新突破
    [8/10] 开源大语言模型微调指南
    [8/10] 2025 年 AI 基础设施现状
    [7/10] 构建生产级 RAG 系统
    [6/10] 每周汇总：科技行业新闻
    [4/10] 公司推出新的营销平台
    [0/10] https://broken-link.example.com

📝 正在策划新闻简报摘要...

============================================================
✅ 新闻简报已准备好！

# AI 与机器学习周刊：Transformer 突破与开源推动

欢迎阅读本周最重要的发展动态汇总……

## Transformer 架构的新突破
……的研究人员宣布了一种新的注意力机制，该机制可将
计算需求降低 40%，同时保持准确性……

**为何重要：**这可能会显著降低大型模型的训练和
运行成本，使规模较小的团队更容易使用 AI。

[阅读更多](https://example.com/transformers)

……

## 结语
本周摘要到此结束。如有特别关注的内容，欢迎回复分享；
也欢迎转发给可能感兴趣的同事。
```

## 扩展此示例

- **添加邮件发送**——集成 SendGrid 或 Resend，将新闻简报直接发送给订阅者
- **使用 cron 调度**——将此功能封装为 cron 作业或 GitHub Action，根据固定 URL 列表自动策划每周摘要
- **添加 RSS 源支持**——解析 RSS/Atom 源，从常用来源自动发现新文章
- **自定义评分**——除 AI 得分外，还可添加自己的相关性标准（例如优先近期文章、提高特定域名的权重）

## 相关示例

- [研究智能体](../research-agent)——使用网页搜索深入研究某个主题
- [内容改编器](../content-repurposer)——将单篇内容转换为多种格式
- [事实核查智能体](../fact-checker)——根据多个来源核实文章中的说法
