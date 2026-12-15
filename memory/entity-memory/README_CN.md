# 🧠 实体记忆智能体

> 一个用于跟踪人物、项目、公司、技术等实体及其随时间变化关系的智能体，可以通过自然对话构建持久化知识图谱。

## 您将学到的内容

- 使用大语言模型作为解析器，从非结构化对话中提取实体
- 使用 SQLite 邻接表构建图状记忆（无需图数据库）
- 按时间跟踪实体首次和最近一次被提及的情况
- 使用实体感知检索，通过累计的知识丰富智能体的回答

## 架构

```
用户消息
    |
    v
实体提取（Claude）
    |  提取名称、类型、属性和关系
    v
SQLite 实体存储
    |  entities 表和 relationships 表（邻接表）
    v
实体检索
    |  查找当前消息中提及的实体
    v
上下文增强回答（Claude）
    |  系统提示词中包含相关实体上下文
    v
同样从回答中提取实体
    |
    v
更新实体存储
```

## 前置要求

- Python 3.11+ / Node.js 20+
- Anthropic API 密钥——获取地址：[console.anthropic.com](https://console.anthropic.com/)

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加您的 API 密钥
python main.py
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加您的 API 密钥
npx tsx index.ts
```

## 工作原理

该智能体采用**两阶段提取模式**。每收到一条用户消息，会通过一次独立的 Claude 调用分析文本，并提取结构化实体数据：名称、类型（人物、公司、项目、技术）、属性，以及实体之间的关系。提取出的数据会使用邻接表模式存储到 SQLite 中，通过关系边构建图状结构，无需专门的图数据库。

生成回答前，智能体会查询实体存储，以查找当前消息中提及的实体。它会构建包含实体详情和关系数据的上下文块，并将其注入系统提示词。这意味着智能体能够引用对话中很早之前的事实，甚至是过去会话中的事实，因为实体存储会持久保存在磁盘上。

实体存储使用两个表：`entities`存储节点（使用 JSON 格式的 `attributes`列提供灵活的数据结构），`relationships`存储边（包含 `entity1_id`、`entity2_id`、`relationship_type`和 `context`）。`UNIQUE`约束可防止关系重复，`ON CONFLICT ... DO UPDATE`会使上下文保持最新。实体提及次数会被统计并记录时间戳，因此您可以查看哪些实体出现得最频繁，以及最近一次出现的时间。

智能体还会从自己的回答中提取实体。这样可以捕获模型综合或推断出的新信息，即使用户没有明确提及实体，实体图谱也能持续扩展。

## 数据库结构

实体存储使用两个表，共同构成简单的图结构：

```sql
-- 节点：每个实体都是一行，属性采用灵活的 JSON结构
CREATE TABLE entities (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    type TEXT NOT NULL DEFAULT 'other',        -- person、company、project、technology、other
    attributes TEXT NOT NULL DEFAULT '{}',      -- 用于灵活模式的 JSON数据
    first_mentioned TEXT NOT NULL,              -- ISO 时间戳
    last_mentioned TEXT NOT NULL,               -- ISO 时间戳
    mention_count INTEGER NOT NULL DEFAULT 1,   -- 该实体出现的次数
    UNIQUE(name COLLATE NOCASE)
);

-- 边：实体之间的关系（邻接表模式）
CREATE TABLE relationships (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    entity1_id INTEGER NOT NULL,
    entity2_id INTEGER NOT NULL,
    relationship_type TEXT NOT NULL,            -- works_at、founded、uses、manages 等
    context TEXT NOT NULL DEFAULT '',           -- 人类可读的关系描述
    created_at TEXT NOT NULL,
    FOREIGN KEY (entity1_id) REFERENCES entities(id),
    FOREIGN KEY (entity2_id) REFERENCES entities(id),
    UNIQUE(entity1_id, entity2_id, relationship_type)
);
```

这种邻接表方法无需专用图数据库，即可提供图遍历能力（查找与 X 相连的所有实体）。对于大多数智能体用例而言，这已经绰绰有余。

## 配置

| 变量 | 必需 | 描述 |
| ------------------- | -------- | --------------------------------------------------- |
| `ANTHROPIC_API_KEY` | 是 | 您的 Anthropic API 密钥 |
| `MODEL` | 否 | 模型覆盖（默认：claude-sonnet-4-20250514） |

## 关键文件

| 文件 | 用途 |
| ------------------------ | ------------------------------------ |
| `main.py` / `index.ts` | 入口点、聊天循环和 CLI 命令 |
| `entities.db` | SQLite 数据库（运行时创建） |

## 命令

智能体在聊天会话中支持以下斜杠命令：

| 命令 | 描述 |
| ------------------ | ----------------------------- |
| `/entities` | 列出所有已跟踪的实体 |
| `/find <name>` | 查找指定实体 |
| `/reset` | 清除所有实体记忆 |
| `/quit` 或 `/exit` | 退出智能体 |

您也可以通过 CLI 参数 `--reset` 在启动前清除实体存储。

## 示例对话

```
$ python main.py
🚀 正在启动实体记忆智能体...
🧠 正在使用模型：claude-sonnet-4-20250514
📊 实体存储：0 个实体，0 段关系

您：我正在与 Sarah Chen 一起负责 Meridian Labs 的 Atlas 项目。

🧠 已提取 3 个实体，2 段关系

助手：这听起来是一个很有趣的配置！请告诉我更多关于 Atlas
项目的信息，以及 Sarah 的具体职责。

您：Sarah 是首席工程师。Atlas 是一个使用 Rust 构建的数据管道工具。

🧠 已提取 2 个实体，1 段关系

助手：明白了！Sarah Chen 是 Atlas 项目的首席工程师，该项目是
一个由 Meridian Labs 开发、使用 Rust 构建的数据管道工具。
您正在使用它处理哪类数据？

您：你知道 Sarah 的哪些信息？

助手：以下是我所知道的 Sarah Chen 信息：
- 她是在 Meridian Labs 工作的人员
- 她是 Atlas 项目的首席工程师
- Atlas 是一个使用 Rust 构建的数据管道工具
- 我是在本次对话中第一次得知她的信息
```

请注意，实体数量会随着每条消息增长。智能体会从用户消息和自己的回答中提取实体，因此知识图谱会迅速建立。

退出并重启后，智能体仍会记住之前会话中的所有实体，因为 SQLite 数据库会持久保存在磁盘上。您可以使用 `/entities`查看目前跟踪的全部内容，或使用 `/find Sarah`查找特定实体及其所有关系。

## 扩展此示例

- 添加针对特定实体类型的提取提示词（例如，为公司提取融资金额，为项目提取技术栈）
- 使用 D3.js 或 graphviz 构建实体图可视化
- 添加 `/graph`命令，以 DOT 格式输出关系图
- 当同一实体以不同名称出现时实现实体合并（例如“Sarah”和“Sarah Chen”）
- 根据提及频率和新近程度添加重要性评分

## 成本估算

每条用户消息会触发两次 Claude API 调用：一次用于实体提取（约 200—400 个 Token），一次用于主要回答（约 500—1500 个 Token）。助手的回答也会触发一次提取调用。使用 claude-sonnet-4-20250514时，每轮对话的预计成本约为 0.01—0.03 美元。

## 相关示例

- [对话记忆](../conversation-memory/)——使用基于过去消息的向量搜索实现的更简单记忆模式
