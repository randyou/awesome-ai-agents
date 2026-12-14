# JSON 转换智能体

> 一个根据自然语言指令转换 JSON 数据的智能体——只需描述需要的更改，智能体就会生成转换后的结果。

## 您将构建的内容

一个命令行工具，可接收输入 JSON（来自文件或通过 stdin 管道传入）和自然语言转换描述，将两者发送给大语言模型，并输出转换后的 JSON。该工具适用于重命名字段、展平结构、筛选数组、转换格式，以及任何可以用文字描述的 JSON 操作。

## 您将学到的内容

- 如何使用 OpenAI 的 Chat API进行结构化数据转换
- 如何验证输入和输出 JSON，以提高可靠性
- 如何在 CLI 工具中处理多种输入来源（文件和 stdin 管道）
- 如何移除大语言模型输出中不需要的 Markdown代码围栏
- 如何设计系统提示词，强制要求严格的输出格式（仅 JSON，不包含说明文字）

## 架构

```
用户提供 JSON 和转换指令
    ┌─────────────────────────────────────────────┐
    │  --input data.json "Flatten nested objects" │
    │  cat data.json | python main.py "Add IDs"   │
    └─────────────────┬───────────────────────────┘
                      ↓
              验证输入是否为有效 JSON
                      ↓
              使用强制要求仅输出 JSON 的
              系统提示词发送给 OpenAI
                      ↓
              大语言模型生成转换后的 JSON
                      ↓
              验证输出是否为有效 JSON
              使用统一缩进重新格式化
                      ↓
              输出到 stdout 或保存到文件
```

## 前置要求

- **Python 3.11+** 或 **Node.js 20+**
- **OpenAI API 密钥**——获取地址：[platform.openai.com](https://platform.openai.com/api-keys)
- **预计成本：**每次转换约 0.001–0.005 美元（gpt-4o-mini 非常便宜）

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

4. 打开 `.env` 并添加您的 OpenAI API 密钥（可通过上面的链接获取）。

5.运行智能体：
   ```bash
   # 从文件转换
   python main.py --input data.json "Flatten nested objects and rename 'firstName' to 'first_name'"

   # 通过 stdin 管道传入 JSON
   echo '[{"name": "Alice", "age": 30}]' | python main.py "Add an 'id' field to each object"

   # 将输出保存到文件
   python main.py --input data.json --output result.json "Convert to snake_case keys"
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

4. 打开 `.env` 并添加您的 OpenAI API 密钥。

5.运行智能体：
   ```bash
   # 从文件转换
   npx tsx index.ts --input data.json "Flatten nested objects"

   # 通过 stdin 管道传入 JSON
   echo '[{"name": "Alice"}]' | npx tsx index.ts "Add an email field"

   # 将输出保存到文件
   npx tsx index.ts --input data.json --output result.json "Convert to snake_case keys"
   ```

## 工作原理

JSON 转换器使用**单次提示词模式**：它在一次请求中将输入 JSON 和转换指令发送给 OpenAI，并直接获得转换后的 JSON。无需工具调用或多步骤推理，因为大语言模型可以直接在响应中完成转换。

可靠输出的关键在于系统提示词。它要求模型仅输出有效 JSON，不添加 Markdown代码围栏、不包含说明，也不输出额外文本。它还规定了保留数据类型、处理边界情况（空数组、null 值）以及不得虚构数据等规则。尽管有这些指令，部分模型偶尔仍会用 Markdown代码围栏包裹输出，因此代码会在检测到围栏时将其移除。

输入处理支持两种模式：`--input FILE` 从磁盘读取，stdin 管道模式则可使用 `cat data.json | python main.py "instructions"`。这两种方式都会在发送到 API 前验证输入是否为有效 JSON。收到响应后，输出同样会被验证，并使用统一的两空格缩进重新格式化。如果输出不是有效 JSON（使用良好的系统提示词时这种情况很少），程序会显示警告，同时仍展示原始输出。

温度参数设置为 0.1，以实现确定性转换。这意味着同一转换运行两次会得到相同的输出。采用指数退避的重试逻辑可处理临时 API 错误（如速率限制、服务器过载）。

## 配置

| 变量 | 必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `OPENAI_API_KEY` | 是 | -- | 您的 OpenAI API 密钥 |
| `MODEL` | 否 | `gpt-4o-mini` | 覆盖 OpenAI 模型 |

## 关键文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 入口点：CLI 参数解析、JSON 验证、转换和输出 |
| `.env.example` | 所需环境变量模板 |

## CLI 用法

```bash
# 从文件转换
python main.py --input data.json "Flatten nested objects"

# 通过 stdin 管道传入
cat data.json | python main.py "Sort by date descending"

# 保存到文件
python main.py --input data.json --output result.json "Remove null values"

# 显示帮助
python main.py --help
```

**示例输出：**

```
🚀 正在启动 JSON 转换智能体...
🤖 模型：gpt-4o-mini

📄 正在读取：users.json
📊 输入：包含 3 个项目的 JSON 数组
🔄 转换：将 'firstName' 重命名为 'first_name'，将 'lastName' 重命名为 'last_name'

⚡ 正在转换...

[
  {
    "first_name": "Alice",
    "last_name": "Johnson",
    "email": "alice@example.com"
  },
  {
    "first_name": "Bob",
    "last_name": "Smith",
    "email": "bob@example.com"
  },
  {
    "first_name": "Carol",
    "last_name": "Williams",
    "email": "carol@example.com"
  }
]

✅ 完成！
```

## 常见问题与故障排除

**“Missing environment variables: OPENAI_API_KEY”**
- 确保已将 `.env.example` 复制为 `.env`：`cp .env.example .env`
- 打开 `.env`，用实际密钥替换 `your-openai-api-key-here`
- 您的密钥应以 `sk-` 开头

**“Invalid JSON in input”**
- 确保输入文件包含有效 JSON
- 使用 `python -m json.tool data.json` 验证 JSON 文件
- 常见问题：JSON 不允许尾随逗号

**“No input JSON provided”**
- 使用 `--input FILE` 指定文件，或通过 stdin 管道传入：`cat file.json | python main.py "..."`
- 智能体无法读取交互式输入，只能接收文件或管道输入

**输出不是有效 JSON**
-这种情况很少见，但遇到非常复杂的转换时可能发生
- 尝试在指令中提供更具体的要求
- 尝试使用能力更强的模型：`MODEL=gpt-4o python main.py ...`

**出现“Rate limit”或“overloaded”错误**
- 智能体会使用指数退避最多自动重试 3 次
- 如果仍然失败，请等待一分钟后再试

**大型 JSON 文件超时**
- 智能体将输入上限设为 200K 字符
- 对于非常大的文件，请考虑拆分后分批转换

## 扩展此示例

- **添加 `--schema` 参数**——提供目标 JSON Schema，并让智能体将输入准确转换为该结构
- **添加批量模式**——接收一个包含 JSON 文件的目录，并使用相同指令全部转换
- **添加 `--diff` 模式**——展示转换前后的差异，便于审查更改
- **链式转换**——支持使用 `|` 分隔多个指令，并按顺序应用
- **添加 Schema 验证**——使用 JSON Schema 或 zod 验证输出是否符合预期结构

## 相关示例

- [代码审查智能体](../code-review-agent)——同样采用单次提示词模式，但用于代码分析而不是数据转换
- [网页抓取智能体](../web-scraping-agent)——使用类似方法从 HTML 页面提取结构化 JSON
- [SQL 智能体](../sql-agent)——将自然语言转换为 SQL 查询，是一种相关的“语言转结构化输出”模式
