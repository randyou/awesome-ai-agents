# Code Review Agent（代码审查代理）

> 一个可以审查本地文件、GitHub URL 或粘贴内容中的代码，并生成带严重程度分级发现的结构化质量报告的代理——相当于让资深工程师在几秒内审查你的 PR。

## 你将构建什么

一个 CLI 工具，可以接收任意代码（本地文件、公开 GitHub URL 或管道输入的 stdin），将其发送给 Claude 进行多维度分析，并输出包含总体评分、严重安全问题、警告和风格建议的结构化审查报告。完成后，你将获得一个可复用的代码审查工具，可以直接融入任意工作流程。

## 你将学到什么

- 如何使用 Anthropic Claude SDK 进行单提示结构化分析（无需工具调用）
- 如何在 CLI 代理中处理多种输入来源（文件、URL、stdin）
- 如何编写详细的系统提示，以生成一致且结构化的输出
- 如何使用指数退避实现重试逻辑，提高 API 弹性
- 如何根据文件扩展名和代码内容检测编程语言

## 架构

```
用户通过以下三种输入方式之一提供代码：
    ┌─────────────────────────────────────────────┐
    │  --file ./app.py                            │
    │  --url github.com/user/repo/blob/main/app.py│
    │  cat app.py | python main.py                │
    └─────────────────┬───────────────────────────┘
                      ↓
              语言检测
              （文件扩展名 + 启发式规则）
                      ↓
              使用结构化系统提示
              将代码发送给 Claude，并定义审查格式
                      ↓
              Claude 从多个维度进行分析：
              → 安全漏洞
              → 缺陷和错误处理
              → 性能问题
              → 代码风格和最佳实践
                      ↓
              结构化输出：
              → 总体评分（1-10）
              → 🔴 严重问题
              → 🟡 警告
              → 🟢 建议
              → 💡 摘要
```

## 前置要求

- **Python 3.11+** 或 **Node.js 20+**
- **Anthropic API 密钥**——可在 [console.anthropic.com](https://console.anthropic.com/settings/keys) 获取
  - 免费套餐包含 5 美元额度
- **预估成本：**每次审查约 0.003-0.01 美元（取决于文件大小）

## 快速开始

### Python

1.进入 Python 目录：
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

4. 打开 `.env` 并添加 Anthropic API 密钥（可通过上面的链接获取）。

5. 运行代理：
   ```bash
   # 审查本地文件
   python main.py --file ./mycode.py

   # 或交互式粘贴代码
   python main.py
   ```

### TypeScript

1.进入 TypeScript 目录：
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
   # 审查本地文件
   npx tsx index.ts --file ./mycode.py

   # 或交互式粘贴代码
   npx tsx index.ts
   ```

## 工作原理

与使用循环工具调用的 Research Agent 不同，Code Review Agent 使用**单提示模式**。无需多步推理——我们会在一次请求中，将完整代码连同精心设计的结构化系统提示一起发送给 Claude，Claude 会返回完整的审查报告。这是最简单的代理模式：结构化输入 + 详细提示 = 结构化输出。

系统提示是此代理的核心。它定义了三个严重程度级别（严重、警告、建议），明确指定需要检查的内容（注入漏洞、竞态条件、资源泄漏、N+1 查询等），并强制要求严格的输出格式。提示还包含安全约束：“不要臆造行号”和“每条批评都必须包含修复方案”。正是这些约束使输出真正有用，而不是泛泛而谈。

输入处理支持三种模式。`--file` 标志会从磁盘读取文件，并针对文件缺失和权限错误进行适当处理。`--url` 标志会解析 GitHub blob URL，将其转换为 raw.githubusercontent.com URL，并获取内容（适用于任意公开仓库，无需身份验证）。stdin 模式支持管道输入（`cat file.py | python main.py`）和交互式粘贴（检测 TTY 后显示提示）。这三种方式最终都会汇聚为发送给 Claude 的同一段代码字符串。

代理使用指数退避重试逻辑，处理临时性 API 错误（速率限制、服务器过载）。最多重试 3 次，延迟分别为 2/4/8 秒。语言检测优先使用文件扩展名（支持 25 种以上的语言），对于 stdin 输入则回退到内容启发式规则。检测到的语言会传给 Claude，以便它应用特定语言的最佳实践（Python 使用 PEP 8、Go 使用 Go 约定等）。

## 配置

| 变量 | 是否必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | 是 | -- | 你的 Anthropic API 密钥 |
| `MODEL` | 否 | `claude-sonnet-4-20250514` | 指定使用的 Claude 模型 |

## 主要文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 入口：CLI 参数解析、输入处理和审查编排 |
| `.env.example` | 必需环境变量模板 |

## CLI 用法

```bash
# 审查本地文件
python main.py --file ./mycode.py

# 从公开 GitHub URL 审查
python main.py --url https://github.com/user/repo/blob/main/src/index.ts

# 通过 stdin 管道传入代码
cat mycode.py | python main.py

# 交互模式——粘贴代码后按 Ctrl+D 提交
python main.py

# 显示帮助
python main.py --help
```

**示例输出：**

```
🚀 Starting code review agent...
🤖 Model: claude-sonnet-4-20250514

📄 Reviewing: mycode.py
🔎 Detected: Python, 142 lines

🔍 Analyzing...

📊 Code Review Results
═══════════════════════

File: mycode.py (Python, 142 lines)

Overall Score: 6.5/10

🔴 Critical (1)
  Line 45: SQL injection vulnerability
  → User input is interpolated directly into SQL query string
  → Fix: Use parameterized queries: cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))

🟡 Warning (3)
  Line 12: Unused import 'os'
  → Imported but never referenced in the code
  → Fix: Remove the unused import

  Line 67: Bare except clause
  → `except:` catches all exceptions including SystemExit and KeyboardInterrupt
  → Fix: Use `except Exception:` or catch specific exception types

  Line 89: Hardcoded timeout value
  → Magic number 30 used as timeout with no explanation
  → Fix: Extract to a named constant: REQUEST_TIMEOUT = 30

🟢 Suggestions (2)
  Lines 1-10: Missing type hints
  → Function parameters and return types have no type annotations
  → Fix: Add type hints: def process_user(user_id: int) -> dict:

  Lines 100-120: Long function could be decomposed
  → process_all() is 20 lines with multiple responsibilities
  → Fix: Extract validation, processing, and reporting into separate functions

💡 Summary
  The code is functional but has a critical SQL injection vulnerability that must
  be fixed before deployment. Error handling needs improvement -- the bare except
  clause could mask important failures. Adding type hints would improve maintainability.
```

## 常见问题与故障排查

**“缺少环境变量：ANTHROPIC_API_KEY”**
- 确保你已将 `.env.example` 复制为 `.env`：`cp .env.example .env`
- 打开 `.env`，将 `your-anthropic-api-key-here` 替换为实际密钥
- 密钥应以 `sk-ant-` 开头

**使用 --file 时显示“File not found”**
- 使用相对或绝对路径：`--file ./src/app.py` 或 `--file /full/path/to/file.py`
- 确认文件存在：`ls -la ./src/app.py`

**“Invalid GitHub URL format”**
- URL 必须是 GitHub blob URL，例如：`https://github.com/user/repo/blob/main/src/file.py`
- 不直接支持原始 URL（`raw.githubusercontent.com`）——请使用 blob URL
- 不支持私有仓库（代理在获取内容时不会进行身份验证）

**“Rate limit”或“overloaded”错误**
- 代理会使用指数退避最多自动重试 3 次
- 如果仍然失败，请等待一分钟后再试
- 在 Anthropic 用量控制面板中检查配额限制

**审查结果似乎过于严格或宽松**
- Claude 会以建设性的方式校准输出。7/10 的评分实际上相当不错。
- 如果需要更严格的审查，可以修改代码中的系统提示
- 为保持一致性，`temperature` 已设为 0.2——提高该值可获得更多变化的审查结果

**Windows：交互模式中 Ctrl+D 无效**
- 请改用 Ctrl+Z 后按 Enter

## 扩展此示例

- **添加 `--severity` 过滤器**——仅显示严重问题，或仅显示警告及以上级别的问题，以减少大型审查中的噪音
- **添加 `--format json`**——将审查结果以结构化 JSON 输出，以便与 CI/CD 流水线或仪表盘集成
- **支持私有 GitHub 仓库**——添加 `GITHUB_TOKEN` 环境变量，并在获取内容时将其作为 Bearer Token 传入
- **批量审查**——接收目录路径并审查其中所有代码文件，生成合并报告
- **差异感知审查**——接收 git diff 而不是完整文件，使代理只关注变更行

## 相关示例

- [Web Scraping Agent（网页抓取代理）](../web-scraping-agent)——同样使用 Anthropic Claude 的单提示模式，但用于数据提取而不是代码分析
- [Deep Research Agent（深度研究代理）](../../advanced/deep-research-agent)——展示需要多步提示时的工具调用模式
- [PR Review Agent（PR 审查代理）](../../advanced/pr-review-agent)——高级版本，可从 GitHub 获取 PR diff 并像团队成员一样进行审查
