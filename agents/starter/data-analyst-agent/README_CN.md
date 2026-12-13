# Data Analyst Agent（数据分析代理）

> 一个接收 CSV 文件和自然语言问题、编写 Python 分析代码、在沙箱中运行并解释结果的代理——就像随时有数据科学家为你效劳。

## 你将构建什么

一个 CLI 工具，让你能够用通俗的语言询问任意 CSV 文件中的数据。代理会检查数据、编写 pandas 代码来回答问题，在沙箱子进程中执行代码，并解释结果。它可以生成图表（保存为 PNG 文件），还可以在代码出错时读取 traceback 并使用修正后的代码重试。

## 你将学到什么

- 如何构建代码解释器代理（编写代码、执行代码、解读结果）
- 如何使用带超时的 subprocess 沙箱来运行代码
- 如何在生成的代码运行失败时实现重试循环（代理读取错误并修复代码）
- 如何使用 OpenAI 函数调用为代理提供可执行工具
- 如何构建支持多轮对话的交互式 CLI

## 架构

```
用户提供 CSV 文件和问题
    ↓
代理检查 CSV（列、类型、5 行样例数据）
    ↓
代理编写 Python 代码（pandas + matplotlib）
    ↓
run_analysis_code 工具在子进程中执行代码：
    -> 30 秒超时
    -> 捕获 stdout + stderr
    -> 检查是否保存了图表文件
    ↓
如果代码运行失败（退出码 != 0）：
    -> 将错误反馈给代理
    -> 代理读取 traceback 并编写修正后的代码
    -> 重试（最多 3 次）
    ↓
如果代码运行成功：
    -> 将 stdout 和图表路径返回给代理
    ↓
代理用通俗语言解读结果
    ↓
输出：自然语言回答 + 保存到 output/ 的图表
```

## 前置要求

- **Python 3.11+** 和 **Node.js 20+**
- **Python 包：**pandas、matplotlib（供生成的分析代码使用）
- **OpenAI API 密钥**——可在 [platform.openai.com](https://platform.openai.com/api-keys) 获取
- **预估成本：**每个问题约 0.005-0.02 美元（gpt-4o-mini 的成本很低）

**重要：**Python 和 TypeScript 版本都会生成 Python 脚本进行分析（pandas 是数据处理领域的标准工具）。请确保系统已安装 `python3`、`pandas` 和 `matplotlib`。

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

4. 打开 `.env` 并添加 OpenAI API 密钥。

5. 使用附带的示例数据运行代理：
   ```bash
   python main.py --file ../sample_data/sales.csv "What is the total revenue by region?"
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

3. 确保已安装 Python 分析依赖：
   ```bash
   pip install pandas matplotlib
   ```

4. 配置环境：
   ```bash
   cp .env.example .env
   ```

5. 打开 `.env` 并添加 OpenAI API 密钥。

6. 运行代理：
   ```bash
   npx tsx index.ts --file ../sample_data/sales.csv "What is the total revenue by region?"
   ```

## 工作原理

此代理使用**代码解释器模式**——它不会尝试直接回答数据问题（LLM 不擅长这类任务），而是编写代码来计算答案。代理会在系统提示中获取 CSV 结构摘要（列、类型、样例行），然后通过 OpenAI 函数调用执行 `run_analysis_code` 工具，在子进程中运行 Python 代码。

子进程沙箱简单但有效。生成的代码会在独立的 Python 进程中运行，并设置 30 秒超时。代码会获得两个预定义变量：`CSV_PATH`（数据文件路径）和 `OUTPUT_DIR`（图表保存位置）。stdout 会被捕获并返回给代理。如果进程以非零代码退出，stderr（traceback）会反馈给代理，由代理读取错误并编写修正后的代码。此重试循环最多运行 3 次。

CSV 检查步骤对于获得良好结果至关重要。在代理编写代码之前，它会先看到列名、推断出的类型（数值或字符串）、行数和 5 行样例数据。这些上下文通常足以让模型首次就写出正确的 pandas 代码。缺少这些上下文时，模型只能猜测列名和类型，因而容易频繁出错。

图表由代理使用 matplotlib 绘制，并保存到 `OUTPUT_DIR`。代码执行后，工具会检查该目录中是否有新生成的 PNG/JPG/SVG 文件，并将它们报告给代理。随后，代理会在回答中提及已保存的图表。所有图表都会保存到相对于示例根目录的 `output/` 目录中。

## 配置

| 变量 | 是否必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `OPENAI_API_KEY` | 是 | -- | 你的 OpenAI API 密钥 |
| `MODEL` | 否 | `gpt-4o-mini` | 指定使用的 OpenAI 模型 |

## 主要文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 入口：CLI、CSV 检查、代理循环和代码执行 |
| `../sample_data/sales.csv` | 用于测试的示例销售数据，共 100 行 |
| `../output/` | 生成的图表保存位置（自动创建） |
| `.env.example` | 必需环境变量模板 |

## CLI 用法

```bash
# 使用附带的示例数据提出单次问题
python main.py --file ../sample_data/sales.csv "What is the total revenue by region?"

# 生成图表
python main.py --file ../sample_data/sales.csv "Create a bar chart of monthly revenue"

# 交互模式（持续提问）
python main.py --file ../sample_data/sales.csv

# 未指定 --file 时，自动使用 sample_data/sales.csv
python main.py "What product has the highest revenue?"
```

**示例输出：**

```
🚀 正在启动数据分析代理...
🤖 模型：gpt-4o-mini
📄 CSV：sales.csv

📊 数据摘要：
   CSV 文件：sales.csv
   行数：100
   列数：6
   列详情：
     1. date (string)
     2. product (string)
     3. region (string)
     4. revenue (numeric)

💻 正在运行分析代码（第 1 次尝试）...
✓ 代码执行成功

根据分析，各地区的总收入如下：

| 地区 | 总收入 |
|--------|--------------|
| East   | $41,670.95   |
| North  | $45,822.80   |
| South  | $32,822.70   |
| West   | $42,961.45   |

北部地区总收入最高，为 $45,822.80；南部地区最低，为 $32,822.70。
```

## 常见问题与故障排查

**“ModuleNotFoundError: No module named 'pandas'”**
- 生成的分析代码需要在系统环境（或当前激活的虚拟环境）中安装 pandas。
- 运行：`pip install pandas matplotlib`

**“Code execution timed out after 30 seconds”**
- 生成的代码运行时间过长，通常是因为处理的数据过多或陷入循环。
- 尝试提出更具体的问题，或使用较小的 CSV 文件。

**代码运行失败并显示 traceback**
- 代理会自动重试最多 3 次，并读取错误信息来修复代码。
- 如果仍然失败，请尝试将问题改写得更具体。

**图表没有显示**
- 图表会保存到 `output/` 目录（自动创建在 `sample_data/` 旁边）。
- 确认已安装 matplotlib：`pip install matplotlib`
- 在无头服务器上，matplotlib 默认使用 Agg 后端（无需显示设备）。

**TypeScript 版本提示“python3 not found”**
- TypeScript 版本会通过 `python3` 运行生成的 Python 脚本。请确认 Python 已加入 PATH。

## 扩展此示例

- **添加 seaborn 支持**——安装 seaborn，并告知代理可以使用它生成更美观的统计图表
- **多文件分析**——支持多个 CSV 文件，并让代理使用 pandas 对它们进行连接/合并
- **导出结果**——添加 `--output` 标志，将代理的分析结果保存为 Markdown 或 HTML 报告
- **添加记忆功能**——记住先前的问题和结果，让代理能够基于之前的分析继续工作
- **加强安全性**——在 Docker 容器中运行子进程，或使用 RestrictedPython 实现更严格的沙箱

## 相关示例

- [SQL Agent（SQL 代理）](../sql-agent)——模式类似，但查询的是 SQLite 数据库，而不是 CSV 文件
- [Research Agent（研究代理）](../research-agent)——使用相同的 OpenAI 工具调用循环进行网络研究，而不是数据分析
- [PDF Chatbot（PDF 聊天机器人）](../../../rag/pdf-chatbot)——基于 RAG 对文档进行问答，而不是处理结构化数据
