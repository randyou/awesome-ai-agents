# 事实核查智能体

> 通过搜索网络、使用 Reader 阅读来源，并生成包含证据和来源可信度评估的结构化结论，以核实各类说法。

## 您将学到的内容

- 多步骤智能体流程（搜索、阅读、分析、判定）
- 使用 Reader 将网页抓取为干净的 Markdown，供大语言模型分析
- 使用 asyncio.gather / Promise.allSettled 并行读取来源
- 使用结论和置信度评分解析结构化输出
- 来源可信度评估

## 架构

```
用户提供需要核实的说法
    |
    v
生成搜索查询（Claude）
    |
    v
搜索网络（Tavily API，2–3 个查询）
    |
    v
并行阅读前 5 个来源（Reader API：api.reader.dev/v1/read）
    |
    v
分析全部证据（Claude）
    |
    v
输出：结构化事实核查报告
    - 结论：TRUE / FALSE / PARTIALLY TRUE / UNVERIFIABLE
    - 置信度：HIGH / MEDIUM / LOW
    - 支持性和反驳性证据
    - 来源可信度评级
```

## 前置要求

- Python 3.11+ / Node.js 20+
- Anthropic API 密钥，获取地址：[console.anthropic.com](https://console.anthropic.com)
- Tavily API 密钥，获取地址：[tavily.com](https://tavily.com)（提供免费套餐）
- Reader API 密钥，获取地址：[reader.dev](https://reader.dev)

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加 API 密钥
python main.py "The Great Wall of China is visible from space"
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加 API 密钥
npx tsx index.ts "The Great Wall of China is visible from space"
```

## 工作原理

该智能体遵循四个步骤的流程来核实说法。首先，它将说法发送给 Claude，由 Claude 生成 2–3 个有针对性的搜索查询。例如，“中国的长城肉眼可从太空看到”可能会生成有关宇航员观测、卫星影像以及长城常见误解的查询。这一步扩展查询十分重要，因为单次搜索很少能涵盖完整事实核查所需的所有角度。

接下来，智能体使用 Tavily 搜索 API 执行这些查询，并收集所有查询结果中的不重复条目。然后，它通过 Reader API（`api.reader.dev/v1/read`）并行读取前 5 个来源，并将每个网页转换为干净的 Markdown。这样比向大语言模型发送原始 HTML 更好，因为 Reader 会移除导航栏、广告和模板内容，只保留 Claude 能够有效分析的文章正文。

最后，智能体将所有来源内容连同原始说法发送给 Claude 进行分析。Claude 会评估每个来源的可信度和相关性，权衡支持性证据与反驳性证据，并生成结构化结论。输出不仅包含简单的是/否答案，还包含来自各来源的具体证据点。如果来源不足，或存在无法调和的冲突，智能体会诚实地返回 UNVERIFIABLE，而不会进行猜测。

整个流程大约需要 10–15 秒。Reader 调用以并行方式执行（Python 中使用 `asyncio.gather`，TypeScript 中使用 `Promise.allSettled`），因此读取 5 个页面所需的时间与读取 1 个页面大致相同。每次事实核查的近似成本约为 0.01–0.03 美元，具体取决于来源篇幅。

## 配置

| 变量 | 必需 | 描述 |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | 是 | 您的 Anthropic API 密钥 |
| `TAVILY_API_KEY` | 是 | 用于网络搜索的 Tavily API 密钥 |
| `READER_API_KEY` | 是 | 您的 Reader API 密钥——获取地址：[reader.dev](https://reader.dev) |
| `MODEL` | 否 | 覆盖模型（默认：`claude-sonnet-4-20250514`） |

## 关键文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | 入口点、CLI 参数解析和流程编排 |
| - | 搜索、读取和分析步骤均以内联方式定义 |

## CLI 用法

```bash
# 交互模式（提示输入说法）
python main.py

# 直接模式（将说法作为参数传入）
python main.py "Humans only use 10% of their brains"

# 将报告保存到文件
python main.py "Coffee stunts your growth" --output report.txt
```

## 示例输出

```
🚀 正在启动事实核查智能体...
📋 说法：“中国的长城肉眼可从太空看到”
🤖 模型：claude-sonnet-4-20250514

🧠 正在为该说法生成搜索查询...
🔍 搜索查询：["Great Wall of China visible from space", "can astronauts see Great Wall from orbit"]
    找到 8 个不重复来源
📖 正在通过 Reader 读取 5 个来源...
    [read] en.wikipedia.org
    [read] www.nasa.gov
    [read] www.scientificamerican.com
    [read] www.snopes.com
    [read] www.space.com
🧪 正在分析来源并确定结论...

================================================================
  事实核查报告
================================================================

  说法：“中国的长城肉眼可从太空看到”

  结论：    ❌ FALSE
  置信度：███████████ HIGH

----------------------------------------------------------------
  摘要
----------------------------------------------------------------
  “中国的长城肉眼可从太空看到”这一说法
  是一个长期流传的误解。多位宇航员和 NASA 都确认，
  在近地轨道上肉眼无法看到长城。

----------------------------------------------------------------
  支持性证据
----------------------------------------------------------------
  （无）

----------------------------------------------------------------
  反驳性证据
----------------------------------------------------------------
  1. NASA 表示，在没有辅助工具的情况下无法从太空看到长城
  2. 宇航员克里斯·哈德菲尔德确认，他在国际空间站上看不到长城
  3. 长城宽约 15 英尺，从轨道上来说过窄，难以分辨

----------------------------------------------------------------
  来源
----------------------------------------------------------------
  [1] Great Wall of China - Wikipedia（可信度：MEDIUM）
      https://en.wikipedia.org/wiki/Great_Wall_of_China
  [2] Is the Great Wall Visible from Space? - NASA（可信度：HIGH）
      https://www.nasa.gov/...
  [3] The Great Wall of China Visibility Myth（可信度：HIGH）
      https://www.scientificamerican.com/...

================================================================
```

## Reader 的作用

Reader API（`api.reader.dev/v1/read`）可将任意网页转换为干净且适合大语言模型处理的 Markdown。您无需解析原始 HTML，也无需处理由 JavaScript 渲染的内容，只需向 Reader API 提交 URL，即可获得仅包含文章正文、表格和标题的内容。请在 [reader.dev](https://reader.dev) 获取 API 密钥。

这对事实核查很重要，因为来源质量取决于实际阅读内容，而不只是阅读摘要片段。搜索 API 通常只返回一两句预览，但要找到具体数据点、引用和上下文，必须阅读完整文章。Reader 可以让智能体访问完整页面，同时过滤广告、导航栏和 Cookie 横幅等可能干扰大语言模型的噪声。

## 局限性

- 智能体依赖网络搜索结果，因此最新或小众说法可能缺乏足够的资料
- 来源可信度由大语言模型启发式评估，而非通过精选数据库判断
- 每个说法最多检查 5 个来源，可能遗漏重要的反证材料
- 涉及医学或法律等专业领域的说法，应由合格专业人员核实

## 扩展此示例

- 添加**多说法模式**，支持从文件中读取说法列表并批量处理
- 集成**偏见检测器**，标记具有政治或情绪倾向的来源
- 添加**历史跟踪**功能，用于比较随着新来源出现而变化的说法结论
- 使用 Claude 的工具调用 API，让模型决定在给出结论前是否需要更多来源
- 将 Reader 的搜索端点（`s.reader.dev`）接入，作为 Tavily 的替代方案

## 相关示例

- [研究智能体](../research-agent)——开放式研究，并生成结构化报告
- [网页抓取智能体](../web-scraping-agent)——从网页提取结构化数据
