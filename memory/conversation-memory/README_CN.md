# 对话记忆

> 一个使用 SQLite持久化存储，使智能体能够跨会话记住对话内容的示例。

## 您将学到的内容

- 使用 SQLite进行持久化记忆存储与检索
- 使用会话管理隔离对话，同时支持跨会话回忆
- 使用记忆摘要压缩长历史记录，以适应上下文窗口
- 在启动时将相关记忆注入系统提示词

## 架构

```
用户输入
    |
    v
+-------------------+      +-----------+
| ConversationAgent | <--> | SQLite数据库|
|  （聊天循环）      |      | memory.db |
+-------------------+      +-----------+
    |
    v
OpenAI API（gpt-4o-mini）
```

**数据库结构：**

```sql
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('user', 'assistant', 'system')),
    content TEXT NOT NULL,
    timestamp TEXT NOT NULL DEFAULT (datetime('now'))
);
```

## 前置要求

- Python 3.10+ 或 Node.js 18+
- 一个 OpenAI API密钥——获取地址：https://platform.openai.com/api-keys

## 快速开始

### Python

```bash
cd python
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # 然后添加您的 OpenAI API密钥
python main.py
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加您的 OpenAI API密钥
npx tsx index.ts
```

## 工作原理

智能体每次启动时都会创建一个具有唯一 ID的新会话。聊天过程中，每条用户消息和助手回复都会立即写入本地 SQLite数据库。这意味着即使进程重启、发生崩溃或系统重启，对话历史也不会丢失。

启动时，智能体会从数据库加载最近 3个会话。如果任意会话记录超过 2000个字符，智能体会使用大语言模型将其摘要为紧凑形式，以保留关键事实、姓名和决策。原始记忆或摘要记忆随后会被注入系统提示词，使模型能够自然地引用过去的对话。

`MemoryDB`类负责处理所有数据库操作：保存消息、查询过去的会话以及统计存储的数据量。`ConversationAgent`类负责管理聊天循环、系统提示词构建和 API调用。摘要步骤使用一次单独的低温度 API调用，并通过明确指令保留事实内容。

`--reset`参数会删除 messages表中的所有行，从而清除所有已存储的记忆。这适用于测试或重新开始，而无需手动删除数据库文件。

## 配置

| 变量 | 必需 | 描述 |
|----------|----------|-------------|
| `OPENAI_API_KEY` | 是 | 您的 OpenAI API密钥 |
| `MODEL` | 否 | 覆盖默认模型（默认：`gpt-4o-mini`） |

## 关键文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | 入口点、聊天循环和智能体编排 |
| `memory.db` | 运行时创建的 SQLite数据库（已加入 gitignore） |

## 示例会话

**第 1个会话：**

```
[*] 14:30:00 会话：a1b2c3d4...
[*] 14:30:00 未找到过去的对话记忆。重新开始。

对话记忆智能体
输入您的消息，或输入 "quit"退出。

您：我叫 Alex，正在做一个机器人项目。

助手：很高兴认识您，Alex！机器人项目听起来很有趣。
您正在做哪种机器人项目？

您：quit
[+] 14:32:15 会话已结束。总记忆：1个会话中共有 2条消息。
```

**第 2个会话（稍后）：**

```
[*] 16:00:00 会话：e5f6g7h8...
[+] 16:00:01 已加载 1个过去会话中的 2条消息

对话记忆智能体
输入您的消息，或输入 "quit"退出。

您：你还记得我什么信息？

助手：我记得您！您的名字是 Alex，您告诉我正在做一个
机器人项目。您还没有说明具体是什么类型的机器人。
项目进展如何？
```

## 记忆摘要

过去的会话包含较长对话时，将完整记录注入系统提示词会占用过多 Token。智能体会检测会话记录是否超过 2000个字符，并在注入前自动生成摘要。

摘要提示词要求模型保留关键信息、姓名、偏好和决策，同时将摘要控制在 500个字符以内。这意味着智能体可以从长对话中回忆重要细节，而不会在冗长的来回交流中浪费上下文窗口空间。

您可以通过修改源代码中的 `MAX_CONTEXT_CHARS`来调整阈值。较低的值会产生更激进的摘要；较高的值会保留更多原始细节，但会增加 Token使用量。

## 扩展此示例

- 使用嵌入向量对过去的消息进行语义搜索，而不是加载最近会话
- 实现 `--search`参数，在不启动聊天会话的情况下查询记忆
- 添加主题标签，以便智能体按主题检索对话
- 将对话摘要存储在单独的表中，以加快启动速度
- 添加一个 Web界面，在聊天旁展示记忆时间线

## 相关示例

- [实体记忆](../entity-memory)——跨对话跟踪人物、项目和关系
- [客户支持智能体](../../agents/starter/customer-support-agent)——使用 RAG检索知识，并保留会话内记忆
