# 内容改编器

> 接收博客文章 URL，并一次性将其转换为多种内容格式，包括 Twitter 主题帖、LinkedIn 帖子、电子邮件简报和核心要点。

## 您将学到的内容

- 使用 Reader 将任意网页转换为适合大语言模型处理的干净 Markdown
- 在一个提示词中跨多种格式和语气生成内容
- 设计支持格式选择和文件输出的 CLI
- 使用 Anthropic 的 Claude API 完成创意写作任务

## 架构

```
用户提供博客文章 URL
    |
    v
Reader API (api.reader.dev/v1/read) 将文章获取为干净的 Markdown
    |
    v
Claude 将文章改编为所选格式：
    -> Twitter/X 主题帖（5–10 条推文）
    -> LinkedIn 帖子（专业语气）
    -> 电子邮件简报摘录
    -> 核心要点（项目符号列表）
    |
    v
输出：在一个结构化响应中包含所有格式
```

## 前置要求

- Python 3.11+ / Node.js 20+
- Anthropic API 密钥——获取地址：[console.anthropic.com](https://console.anthropic.com/)
- 来自 [reader.dev](https://reader.dev) 的 Reader API 密钥——注册后即可获取密钥

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加 Anthropic 和 Reader API 密钥
python main.py "https://example.com/blog-post"
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加 Anthropic 和 Reader API 密钥
npx tsx index.ts "https://example.com/blog-post"
```

## 工作原理

该智能体分为两个步骤：**读取**和**改编**。首先，它会将 URL 发送到 Reader API（`api.reader.dev/v1/read`）。Reader 会移除导航栏、广告和模板内容，仅返回干净的文章正文 Markdown。这样比直接将原始 HTML 输入大语言模型要好得多——输入更小、更干净，因而能生成更高质量的输出。

其次，智能体会将 Markdown 连同精心设计的结构化系统提示词发送给 Claude。它不再为每种格式分别调用 API，而是在单个请求中生成所有格式。这不仅更快，而且更便宜。系统提示词为每种格式设置了具体约束，例如推文字符限制、LinkedIn 字数目标和电子邮件简报结构，因此 Claude 无需多轮调用即可生成符合平台特点的内容。

通过 `--format` 参数，您可以仅请求所需格式。如果只想要 Twitter 主题帖，就无需支付生成另外三种格式的费用。智能体会根据所选格式动态构建系统提示词，使提示更加聚焦，输出更加相关。

长文章在发送给 Claude 前会被截断到 50,000 个字符，以保持成本可预测并避免上下文窗口问题。对于大多数篇幅不足 5,000 字的博客文章，全文都会被发送，不会被截断。

为什么使用 Claude 执行此任务？内容改编需要理解语气、受众和平台惯例，而 Claude 在这些方面表现出色。温度参数设置为 0.7，使模型具有足够的创意自由度，为每个平台调整写作风格，同时忠实于原始材料。通常一次博客文章改编运行的成本约为 0.01 至 0.03 美元。

## 配置

| 变量 | 必需 | 描述 |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | 是 | 您的 Anthropic API 密钥 |
| `READER_API_KEY` | 是 | 您的 Reader API 密钥——获取地址：[reader.dev](https://reader.dev) |
| `MODEL` | 否 | 覆盖模型（默认：`claude-sonnet-4-20250514`） |

## 关键文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | 入口点、CLI 参数解析和流程编排 |
| -- | `fetch_article` / `fetchArticle` 通过 Reader 读取 URL |
| -- | `repurpose_content` / `repurposeContent` 将 Markdown 发送给 Claude |
| -- | `build_system_prompt` / `buildSystemPrompt` 构建特定格式的指令 |

## CLI 用法

```bash
# 改编为所有格式（默认）
python main.py "https://example.com/blog-post"

# 仅请求指定格式
python main.py "https://example.com/blog-post" --format twitter,linkedin

# 将输出保存到文件
python main.py "https://example.com/blog-post" --output repurposed.md

# 合并使用参数
python main.py "https://example.com/blog-post" --format email,takeaways --output newsletter.md

# 交互模式（提示输入 URL）
python main.py
```

## 示例输出

```
🚀 正在启动内容改编器...
🔗 源 URL：https://example.com/future-of-remote-work
🤖 模型：claude-sonnet-4-20250514
📋 格式：Twitter/X 主题帖、LinkedIn 帖子、电子邮件简报、核心要点

📖 正在通过 Reader 获取文章：https://example.com/future-of-remote-work
✅ 已获取文章：约 2340 个字

🤖 正在发送给 Claude（claude-sonnet-4-20250514）进行改编...
📝 请求的格式：twitter、linkedin、email、takeaways
📊 使用的 Token：输入 3,821 / 输出 1,456

============================================================

✅ 内容改编成功！

## TWITTER THREAD

1/ 远程工作并未消亡，而是在不断演进。

要求员工全面回归办公室的公司正在流失最优秀人才，他们的竞争对手
已经摸索出异步优先的企业文化。以下是数据揭示的情况：

2/ 一项斯坦福研究发现，混合办公员工的生产力比
全职办公室员工高 25%。关键在于对深入工作时间拥有自主权。

3/ ...

## LINKEDIN POST

工作的未来不取决于你坐在哪里，而取决于你如何思考。

在分析了 2023 年转向远程优先的 50 多家公司后，一个模式
尤为突出：成功者都在工具之前投资了异步沟通。

...

#RemoteWork #FutureOfWork #Leadership #AsyncFirst #Productivity

## EMAIL NEWSLETTER

**主题行：** 远程办公之争忽略了重点
**预览文本：** 问题从未是办公室本身，而是那些真正重要的因素。

远程办公与办公室办公的争论持续发酵，但大多数公司提出了
错误的问题……

...

## KEY TAKEAWAYS

- 🏠 混合办公员工的生产力比全职办公室员工高 25%
- 💬 异步优先沟通比任何特定工具选择都更重要
- 📊 拥有明确远程办公政策的公司员工流失率低 40%
- 🛠️ 在强制远程办公之前投资异步工具至关重要
- 🧠 深入工作时间安排的自主权是知识工作者满意度的首要驱动因素
- ...

============================================================

🎯 源文：https://example.com/future-of-remote-work
📄 已生成 4 种格式：twitter、linkedin、email、takeaways
```

## 扩展此示例

- **增加更多格式**——添加播客脚本大纲、YouTube 描述或 Reddit 帖子格式
- **批量处理**——接收 URL 列表并批量改编，每篇保存到独立文件
- **语气定制**——添加 `--tone` 参数（随意、专业、学术），调整所有格式

## 相关示例

- [研究智能体](../research-agent)——利用网络搜索和网页阅读，对某个主题进行深度研究
- [网页抓取智能体](../web-scraping-agent)——从网页提取结构化数据
- [新闻简报策划器](../newsletter-curator)——将多篇文章策划并摘要为一份新闻简报
