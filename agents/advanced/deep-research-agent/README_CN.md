# 深度研究智能体

> 一个多步骤研究智能体，可分解复杂问题，并行搜索网络，评估来源可信度，识别知识缺口，并生成带引用和成本跟踪的全面报告。

## 您将构建的内容

一个接收研究主题并生成 2000—4000 字研究报告的 CLI 工具。与入门版研究智能体不同，此智能体采用规划、并行研究、后续跟进（缺口分析）和综合四阶段流程。它使用两种模型（Sonnet 用于推理，Haiku 用于提取）以优化成本，并全程跟踪 Token 使用情况。

## 您将学到的内容

- 如何构建多阶段智能体流程（规划、执行、评估、综合）
- 如何运行并行异步操作以加快研究速度（`asyncio.gather` / `Promise.all`）
- 如何针对不同任务使用不同模型（使用昂贵模型进行推理，使用便宜模型进行提取）
- 如何跟踪多次 API 调用中的 Token 使用量并估算成本
- 如何实现缺口分析和后续研究轮次

## 架构

```
用户提供研究主题
    ↓
阶段 1——规划（Sonnet）：
    → 分解为 5—8 个子问题
    ↓
阶段 2——研究（并行，使用 Haiku 提取）：
    → 对每个子问题（并行）：
        → 通过 Tavily 搜索网络
        → 阅读排名靠前的 3 个页面
        → 提取发现及可信度评分
    ↓
阶段 3——后续跟进（Sonnet + Haiku）：
    → 分析研究中的缺口
    → 生成 2—3 个后续问题
    → 并行研究后续问题
    →最多重复 2 轮
    ↓
阶段 4——综合（Sonnet）：
    → 按主题而非子问题组织内容
    → 解决矛盾之处
    → 生成带行内引用的报告
    → 添加参考文献
    ↓
输出：Markdown 报告（2000—4000 字）
        + Token 使用量摘要 + 成本估算
```

## 前置要求

- **Python 3.11+** 或 **Node.js 20+**
- **Anthropic API 密钥**——获取地址：[console.anthropic.com](https://console.anthropic.com/settings/keys)
- **Tavily API 密钥**——获取地址：[tavily.com](https://tavily.com)（提供免费套餐）
- **预计成本：**每次深度研究约 0.05—0.15 美元（因主题复杂度而异）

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

3. 设置环境：
   ```bash
   cp .env.example .env
   ```

4. 打开 `.env` 并添加两个 API 密钥。

5.运行深度研究：
   ```bash
   python main.py "Impact of AI on drug discovery"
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

3. 设置环境：
   ```bash
   cp .env.example .env
   ```

4. 打开 `.env` 并添加两个 API 密钥。

5.运行深度研究：
   ```bash
   npx tsx index.ts "Impact of AI on drug discovery"
   ```

## 工作原理

关键思想是**针对不同认知任务使用不同模型**。推理任务（规划、缺口分析、综合）使用 Sonnet——它更擅长复杂思考。提取任务（从网页中提取事实）使用 Haiku——它便宜 4 倍且执行结构化提取的速度足够快。这种双模型方法相比所有环节都使用 Sonnet，可降低约 60% 的成本。

阶段 2（研究）使用 `asyncio.gather`（Python）或 `Promise.all`（TypeScript）**并行**运行所有子问题。每个子问题都会触发一次 Tavily 搜索，并发读取排名靠前的 3 个页面，并提取研究发现。这意味着处理 5 个子问题的耗时不会是处理 1 个的 5 倍，而大致等于最慢的单个查询所需的时间。

后续跟进阶段使它成为真正的“深度”研究智能体。初步研究完成后，Sonnet 会分析研究发现并识别缺口——即未充分回答的问题。它会生成 2—3 个后续查询，并行研究这些问题，然后整合结果。此过程最多执行 2 轮；若未发现缺口，则提前结束。

综合阶段会**按主题而不是按子问题**组织研究发现。这比逐个堆叠子问题更容易形成自然的报告结构。来源之间的矛盾会被明确指出。所有来源都会通过行内引用（如 [1]、[2]）标注，并在末尾提供完整参考文献。成本跟踪器会报告每个模型的精确 Token 使用量和估算成本，因此您始终能够了解一次研究运行的费用。

## 配置

| 变量 | 必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | 是 | -- | 您的 Anthropic API 密钥 |
| `TAVILY_API_KEY` | 是 | -- | 用于网络搜索的 Tavily API 密钥 |
| `REASONING_MODEL` | 否 | `claude-sonnet-4-20250514` | 用于规划和综合的模型 |
| `EXTRACTION_MODEL` | 否 | `claude-haiku-4-5-20251001` | 用于提取研究发现的模型 |
| `MAX_SOURCES_PER_QUESTION` | 否 | `5` | 每个子问题最多使用的搜索结果数 |
| `MAX_FOLLOW_UP_ROUNDS` | 否 | `2` | 后续研究的最大轮数 |

## 关键文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 完整流程：规划、并行研究、缺口分析、综合 |
| `.env.example` | 所需环境变量模板 |

## CLI 用法

```bash
# 针对某个主题进行深度研究
python main.py "Impact of AI on drug discovery"

# 将报告保存到文件
python main.py "Future of quantum computing" --output report.md

# 交互模式
python main.py
```

## 常见问题与故障排除

**每次运行成本较高**
- 将 `MAX_FOLLOW_UP_ROUNDS` 限制为 1 或 0
- 将 `MAX_SOURCES_PER_QUESTION` 限制为 3
- 将 `REASONING_MODEL` 切换为 Haiku，以降低综合成本，但会牺牲部分质量

**研究速度较慢**
- 并行阶段通常较快（5—10 秒）。综合阶段是瓶颈（上下文较大）。
- 使用更具体的主题，减少子问题数量。

**出现“Search failed”警告**
- Tavily 免费套餐有速率限制，请稍等片刻后重试。
- 某些小众查询可能没有结果。智能体会妥善处理这种情况。

**报告质量较差**
- 尝试使用更具体的主题。“AI”过于宽泛，“AI 在放射学诊断中的应用”则更合适。
- 增加 `MAX_FOLLOW_UP_ROUNDS`，以获得更全面的覆盖。

## 扩展此示例

- **添加来源缓存**——缓存页面内容，避免跨子问题重复抓取同一 URL
- **添加流式输出**——流式输出综合阶段，使报告逐步呈现
- **添加比较模式**——研究争议双方并生成平衡分析
- **导出格式**——添加 `--format html` 或 `--format pdf` 输出选项
- **成本预算**——添加 `--max-cost` 参数，在达到预算时停止研究

## 相关示例

- [研究智能体](../../starter/research-agent)——更简单的版本：单次研究，不包含并行执行或后续跟进
- [内容生产流水线](../../../multi-agent/content-pipeline)——将研究作为内容创作流程之一的多智能体流水线
- [事实核查智能体](../../starter/fact-checker)——使用网络研究核实说法，而不是生成报告
