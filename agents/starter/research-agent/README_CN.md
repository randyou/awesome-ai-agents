# Research Agent（研究代理）

一个接收研究主题、搜索网络、阅读相关网页，并生成包含引用来源的结构化研究报告的代理。

## 架构

```
用户提供主题
    ↓
代理制定研究计划（3-5 个子问题）
    ↓
对每个子问题执行：
    → 网络搜索（Tavily API）
    → 阅读排名靠前的结果
    → 提取关键发现
    ↓
综合所有发现并生成结构化报告
    ↓
输出：包含章节和引用来源的 Markdown 报告
```

## 前置要求

- Python 3.11+ / Node.js 20+
- OpenAI API 密钥 — 可在 [platform.openai.com](https://platform.openai.com/api-keys) 获取
- Tavily API 密钥 — 可在 [tavily.com](https://tavily.com) 获取（提供免费套餐）

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加你的 API 密钥
python main.py
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加你的 API 密钥
npx tsx index.ts
```

## 工作原理

该代理采用**先规划、后执行**的模式。当你提供一个主题时，它会先生成 3-5 个子问题，将主题拆分为适合研究的部分。这一点很重要，因为宽泛的主题往往会产生较差的搜索结果，而具体的子问题能够得到更准确的命中结果。

对于每个子问题，该代理会调用由 Tavily 搜索 API 支持的 `search_web` 工具，以查找相关网页。然后，它可以使用 `read_page` 获取有价值 URL 的完整内容，并根据相关性决定深入研究哪些结果。

研究完所有子问题后，代理会将所有信息综合成一份结构化的 Markdown 报告。它会处理来源之间的矛盾，将发现整理为逻辑清晰的章节，并添加行内引用。最终输出是一份真正可用的报告，而不只是一份搜索结果列表。

代理循环使用 OpenAI 的函数调用 API。模型会按需调用工具，我们将工具结果反馈给模型，直到它生成最终文本响应（即报告）。这是一个标准的代理循环模式，你会在此仓库的许多示例中看到这种模式。

## 配置

| 变量 | 是否必需 | 描述 |
| --- | --- | --- |
| `OPENAI_API_KEY` | 是 | 你的 OpenAI API 密钥 |
| `TAVILY_API_KEY` | 是 | 用于网络搜索的 Tavily API 密钥 |
| `MODEL` | 否 | 指定模型（默认：`gpt-4o-mini`） |

## 主要文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | 入口、CLI 参数解析和代理编排 |
| — | 工具（`search_web`、`read_page`）以内联方式定义 |

## CLI 用法

```bash
# 交互模式（默认）——提示输入主题
python main.py

# 直接模式——将主题作为参数传入
python main.py "History of quantum computing"

# 将报告保存到文件
python main.py "History of quantum computing" --output report.md
```

## 扩展此示例

- **添加更多工具**——使用 Semantic Scholar API 为研究论文添加 `search_academic` 工具
- **并行研究**——使用 `asyncio.gather` / `Promise.all` 并发运行子问题，以获得更快的结果
- **流式输出**——在报告生成过程中直接流式输出，而不是等待完整响应

## 相关示例

- [Deep Research Agent（深度研究代理）](../../advanced/deep-research-agent)——更高级的版本，支持并行搜索、来源可信度评分和后续研究
- [Customer Support Agent（客户支持代理）](../customer-support-agent)——使用 RAG 代替网络搜索，从知识库中回答问题
