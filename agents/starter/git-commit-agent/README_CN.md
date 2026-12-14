# Git 提交智能体

> 一个读取 Git 差异并生成 Conventional Commits 提交信息的智能体，就像有一位资深工程师帮助你命名提交一样。

## 您将构建的内容

一个读取暂存（或未暂存）Git 更改的 CLI 工具，将差异发送给 Claude 分析，并输出符合 Conventional Commits 规范的提交信息。使用 `--apply` 参数时，它会自动执行提交。完成后，您将拥有一个可在 shell 中创建别名并重复使用的提交信息生成器。

## 您将学到的内容

- 如何使用 Anthropic Claude SDK进行单次提示词分析
- 如何通过 subprocess/execSync 从智能体与 Git交互
- 如何设计系统提示词，以生成一致、格式化的输出
- 如何使用指数退避实现重试逻辑，提高 API 弹性
- 如何构建包含可选副作用的 CLI 智能体（`--apply` 参数模式）

## 架构

```
用户在 Git 仓库中运行智能体
    ┌──────────────────────────────────────────┐
    │  python main.py                          │
    │  python main.py --apply                  │
    └─────────────────┬────────────────────────┘
                      ↓
              读取 Git 差异
              （优先读取暂存更改，再读取未暂存更改）
                      ↓
              收集仓库上下文
              （远程名称、最近的提交）
                      ↓
              将差异和上下文连同 Conventional Commits
              提示词发送给 Claude
                      ↓
              Claude 生成提交信息：
              → type(scope): subject line
              → 可选正文
                      ↓
              将提交信息输出到终端
              （或在使用 --apply 时通过 git commit 应用）
```

## 前置要求

- **Python 3.11+** 或 **Node.js 20+**
- 已安装 **git**，且可通过 PATH 调用
- **Anthropic API 密钥**——获取地址：[console.anthropic.com](https://console.anthropic.com/settings/keys)
  - 免费套餐包含 5 美元额度
- **预计成本：**每条提交信息约 0.001–0.005 美元（取决于差异大小）

## 快速开始

### Python

1. 进入 Python目录：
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

4. 打开 `.env` 并添加您的 Anthropic API 密钥（可通过上面的链接获取）。

5. 在具有更改的任意 Git 仓库中运行智能体：
   ```bash
   python main.py
   ```

### TypeScript

1. 进入 TypeScript目录：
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

4. 打开 `.env` 并添加您的 Anthropic API 密钥。

5.运行智能体：
   ```bash
   npx tsx index.ts
   ```

## 工作原理

智能体首先检查暂存更改（`git diff --cached`）。如果没有暂存内容，则回退到未暂存更改（`git diff`）。这意味着您既可以使用 `git add` 暂存特定文件，以便生成聚焦的提交信息，也可以让智能体查看您更改的全部内容。如果完全没有更改，智能体会退出并显示友好提示。

调用 Claude 之前，智能体会收集上下文：从 Git远程地址获取仓库名称，以及最近 5 条提交信息。这些上下文可帮助 Claude 匹配项目的提交风格。如果近期提交使用 `feat(api):` 等作用域，Claude 会遵循该模式。差异统计信息（更改的文件数、新增行数、删除行数）也会包含在内，以便 Claude 判断更改范围。

系统提示词会严格遵循 Conventional Commits规范，并设定以下规则：祈使语气、小写主题、不带句号结尾、长度限制为 50–72 个字符。它要求 Claude仅输出提交信息，不添加说明或 Markdown。这意味着输出可以直接传给 `git commit -m`，无需任何解析。

`--apply` 参数会执行实际的副作用，即运行 `git commit`。提交前，它会再次确认存在暂存更改（未暂存的更改必须先暂存才能提交）。这是一道安全检查；如果智能体处理的是未暂存更改，则需先执行 `git add`，再应用提交。

## 配置

| 变量 | 必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | 是 | -- | 您的 Anthropic API 密钥 |
| `MODEL` | 否 | `claude-sonnet-4-20250514` | 覆盖 Claude 模型 |

## 关键文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 入口点：CLI 参数解析、Git交互和提交信息生成 |
| `.env.example` | 所需环境变量模板 |

## CLI 用法

```bash
# 生成提交信息（读取暂存或未暂存的更改）
python main.py

# 生成并自动应用提交
python main.py --apply

# 显示帮助
python main.py --help
```

**示例输出：**

```
🚀 正在启动 Git 提交智能体...
🤖 模型：claude-sonnet-4-20250514

📋 正在使用暂存更改（git diff --cached）
📊 差异大小：47 行

🔍 正在分析更改...

💬 建议的提交信息：

────────────────────────────────────────────────────────────
feat(auth): add JWT token refresh endpoint

Add a new /auth/refresh endpoint that accepts a valid refresh
token and returns a new access token. This prevents users from
being logged out when their short-lived access token expires.
────────────────────────────────────────────────────────────

💡 要应用此提交，请再次使用 --apply 运行
💡 或复制提交信息并运行：git commit -m "<message>"
```

## 常见问题与故障排除

**“Missing environment variables: ANTHROPIC_API_KEY”**
- 确保已将 `.env.example` 复制为 `.env`：`cp .env.example .env`
- 打开 `.env`，用实际密钥替换 `your-anthropic-api-key-here`
- 您的密钥应以 `sk-ant-` 开头

**“Not a git repository or git error”**
- 请在 Git 仓库内部运行智能体
- 确保 Git已安装：`git --version`

**“No changes detected”**
- 修改已跟踪文件，或使用 `git add` 暂存新文件
- 未跟踪文件不会出现在 `git diff` 中，需要先使用 `git add`

**使用 --apply 时出现“No staged changes to commit”**
- `--apply` 参数要求存在暂存更改。请先运行 `git add <files>`
- 智能体可能显示了未暂存更改，但 `git commit` 需要暂存更改

## 扩展此示例

- **添加交互式确认**——在提交前提示用户接受、编辑或重新生成
- **添加 `--type` 参数**——强制指定提交类型（例如 `--type fix`），覆盖 Claude 的分类结果
- **Shell 别名**——在 shell 配置文件中添加 `alias gc="python /path/to/main.py --apply"`，实现一条命令提交
- **预提交钩子**——集成 Git钩子，在每次提交时建议提交信息
- **多模型比较**——使用两个模型生成提交信息，让用户选择

## 相关示例

- [代码审查智能体](../code-review-agent)——同样使用 Anthropic Claude进行代码分析，但会生成完整的质量报告
- [深度研究智能体](../../advanced/deep-research-agent)——演示需要多个提示词时的多步骤工具调用模式
