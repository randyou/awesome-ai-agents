# 论文摘要生成器

> 一个通过 URL 阅读研究论文，并生成包含关键发现、研究方法和意义的结构化摘要的智能体。

## 您将学到的内容

- 使用 Reader（reader.dev）将任意网页转换为适合大语言模型处理的干净 Markdown
- 使用一致的输出章节进行结构化摘要生成
- 批量处理多篇论文，并包含错误处理和重试机制
- 构建同时支持直接模式和交互模式的 CLI 智能体

## 架构

```
用户提供论文 URL（arxiv、博客或任意 URL）
    |
    v
对于每个 URL：
    --> Reader API (api.reader.dev/v1/read) 将页面转换为 Markdown
    --> OpenAI 对 Markdown 内容进行摘要
    --> 生成包含 9 个章节的结构化摘要
    |
    v
输出：包含所有摘要的 Markdown 文档
```

## 前置要求

- Python 3.11+ / Node.js 20+
- OpenAI API 密钥——获取地址：[platform.openai.com](https://platform.openai.com/api-keys)
- **Reader API 密钥**——注册地址：[reader.dev](https://reader.dev)（用于网页读取）

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加 OpenAI 和 Reader API 密钥
python main.py "https://arxiv.org/abs/2401.02954"
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加 OpenAI 和 Reader API 密钥
npx tsx index.ts "https://arxiv.org/abs/2401.02954"
```

## 工作原理

该智能体分为两个阶段：获取与摘要生成。对于每个提供的 URL，它会调用 Reader API（`api.reader.dev/v1/read`）将网页转换为干净的 Markdown。关键在于：相比原始 HTML，大语言模型更擅长处理 Markdown。Reader 会处理渲染 JavaScript、移除导航栏和广告、提取文章正文等所有复杂工作，您无需编写任何 HTML 解析代码。

智能体获得干净的 Markdown 后，会通过结构化系统提示词将内容发送给 OpenAI，并指示模型提取九个指定章节：标题、作者、出版信息、研究问题、研究方法、主要发现、局限性、意义和相关工作。较低的温度参数（0.2）使输出保持事实性和一致性。

Reader 请求和 OpenAI 调用都包含采用指数退避的重试逻辑。如果 Reader 超时（部分页面渲染较慢），智能体最多会等待并重试 3 次；摘要生成调用也采用相同逻辑。批量处理多篇论文时，一篇论文处理失败不会阻塞其余论文——智能体会报告哪些论文成功、哪些论文失败。

输出为单个 Markdown 文档。处理单篇论文时，可直接获得摘要；处理多篇论文时，可获得一个合并文档，每篇论文对应一个章节。`--output` 参数可以将结果保存到文件，适合逐步建立摘要集合。

## 配置

| 变量 | 必需 | 描述 |
| --- | --- | --- |
| `OPENAI_API_KEY` | 是 | 您的 OpenAI API 密钥 |
| `READER_API_KEY` | 是 | 您的 Reader API 密钥——获取地址：[reader.dev](https://reader.dev) |
| `MODEL` | 否 | 覆盖模型（默认：`gpt-4o-mini`） |

## 关键文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | 入口点、CLI 参数解析和流程编排 |
| -- | `fetchPaper` / `fetch_paper` 通过 Reader 获取 Markdown |
| -- | `summarizeContent` / `summarize_content` 调用 OpenAI 生成结构化摘要 |

## CLI 用法

```bash
# 摘要一篇论文
python main.py "https://arxiv.org/abs/2401.02954"

# 摘要多篇论文
python main.py "https://arxiv.org/abs/2401.02954" "https://arxiv.org/abs/2312.00752"

# 将输出保存到文件
python main.py "https://arxiv.org/abs/2401.02954" --output summary.md

# 交互模式——提示输入 URL
python main.py
```

适用于任何包含文本内容的 URL，例如 arXiv 论文、博客文章、文档页面和新闻文章。

## 示例输出

```
🚀 正在启动论文摘要生成器...
📋 待摘要论文：1
🤖 模型：gpt-4o-mini

📄 [1/1] 正在获取：https://arxiv.org/abs/2401.02954
    [1/1] 已获取 42,381 个字符的 Markdown
🤖 [1/1] 正在生成摘要...
✅ [1/1] 完成

============================================================
✅ 完成！成功摘要 1 篇，失败 0 篇。

## 标题
Mixtral of Experts

## 作者
Albert Q. Jiang, Alexandre Sablayrolles, ...

## 研究问题
稀疏混合专家架构如何在保持较低推理成本的同时实现强性能？

## 主要发现
- 在大多数基准测试中，Mixtral 8x7B 与 Llama 2 70B 相当或更优
- 尽管模型共有 470 亿参数，但每个 token 仅激活 130 亿参数
- ...
```

## 成本估算

使用 gpt-4o-mini 摘要一篇论文的成本约为 0.003 至 0.008 美元，具体取决于论文篇幅。批量处理 10 篇论文的费用通常低于 0.05 美元。Reader API 定价详见 [reader.dev](https://reader.dev)。

如果切换到 gpt-4o 以获得更高质量的摘要，每篇论文的成本预计约为原来的 10 倍（约 0.03 至 0.08 美元）。对于大多数论文而言，gpt-4o-mini 可以生成准确且结构良好的摘要。

论文篇幅是主要影响因素。摘要一篇 5 页的研讨会论文可能只需 0.002 美元；一篇 50 页且包含大量相关工作的综述可能成本达到 0.01 美元以上。为了避免意外产生高额费用，该智能体会将内容截断到 80,000 个字符。

## 扩展此示例

- **阅读清单跟踪器**——将摘要存储在本地数据库中，并构建可搜索的阅读清单
- **引用提取**——增加第二轮大语言模型处理，以结构化参考文献的形式提取所有引用
- **比较模式**——将多篇论文摘要重新提供给大语言模型，以生成比较分析
- **Slack/Discord 机器人**——将智能体封装为机器人，在有人发布链接时自动摘要论文
- **自动分类**——为每篇摘要添加主题分类（如 NLP、CV、RL 等）

## Reader 的工作原理

Reader 是为此智能体提供网页读取能力的服务。调用 Reader API `api.reader.dev/v1/read` 时，Reader 会获取页面（包括通过 JavaScript 渲染的内容），移除导航栏、广告和模板内容，并仅以干净的 Markdown 返回文章正文。这很重要，因为：

1. **arXiv 页面**通过 JavaScript 渲染，并包含复杂的 LaTeX——Reader 可以同时处理这些内容
2. **博客文章**包含页眉、页脚、侧边栏和 Cookie 横幅——Reader 会将它们全部移除
3. **输出为 Markdown**，这正是大语言模型最容易理解的格式

请在 [reader.dev](https://reader.dev) 获取 API 密钥以获得完整访问权限。

## 故障排除

- **摘要为空**：某些页面会阻止自动化请求。请尝试其他 URL，或检查页面是否位于登录墙之后。
- **超时错误**：大型论文通过 Reader 处理可能需要 30 至 60 秒。智能体最多会自动重试 3 次。
- **内容被截断**：超过约 80,000 个字符的论文会在摘要生成前被截断。摘要会注明这一情况。
- **速率限制**：如果快速处理大量论文，可能会触发速率限制。请在论文之间添加短暂延迟，或升级 Reader 套餐。

## 相关示例

- [研究智能体](../research-agent)——根据主题搜索网络，并生成带引用的研究报告
- [网页抓取智能体](../web-scraping-agent)——从任意网页提取结构化数据
