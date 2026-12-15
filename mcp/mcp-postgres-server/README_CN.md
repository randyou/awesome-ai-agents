# MCP PostgreSQL 服务器

一个 MCP（Model Context Protocol，模型上下文协议）服务器，可将 PostgreSQL 数据库作为工具暴露给 AI 智能体。提供 TypeScript 和 Python 两种实现。

## 概述

该服务器允许 AI 智能体通过标准化 MCP 接口与 PostgreSQL 数据库交互。智能体可以列出表、检查模式、运行只读查询，并通过安全的参数化操作插入行。

## 架构

```
+------------+       stdio        +------------------+       TCP        +------------+
| MCP 客户端 | <----------------> | MCP PostgreSQL   | <--------------> | PostgreSQL |
|（Claude、  |   基于 stdin/stdout| 服务器           |   参数化查询     | 数据库     |
|  智能体）  |   的 JSON-RPC     |（TS 或 Python）  |                  |            |
+------------+                    +------------------+                  +------------+
```

该服务器充当兼容 MCP 的 AI 客户端与 PostgreSQL 数据库之间的桥梁。与客户端的所有通信均通过 stdio传输使用 MCP协议进行；所有数据库访问均使用参数化查询。

## 功能特性

- **只读查询**：仅执行 SELECT语句，并自动阻止变更关键字，以安全方式运行查询
- **表列表**：发现 public模式中的所有表
- **模式检查**：获取任意表的详细列、约束和索引信息
- **安全插入行**：使用参数化查询插入行，防止 SQL 注入
- **MCP资源**：通过 MCP资源访问表模式
- **连接池**：高效管理数据库连接

## 工具

| 工具 | 描述 | 参数 |
|------|-------------|------------|
| `query` | 执行只读 SQL（仅 SELECT） | `sql`（字符串） |
| `list_tables` | 列出 public模式中的所有表 | 无 |
| `describe_table` | 显示列、类型、约束和索引 | `table_name`（字符串） |
| `insert_row` | 使用参数化查询插入行 | `table`（字符串）、`data`（对象） |

## 前置要求

- Docker 和 Docker Compose（用于示例数据库）
- Node.js 18+（用于 TypeScript 实现）
- Python 3.11+（用于 Python 实现）

## 快速开始

### 1.启动示例数据库

```bash
docker compose up -d
```

此命令会启动 PostgreSQL 16 实例，并通过 `seed.sql`预加载示例 `products`和 `orders`表。

### 2a.运行 TypeScript服务器

```bash
cd typescript
cp .env.example .env
npm install
npx tsx index.ts
```

### 2b.运行 Python服务器

```bash
cd python
cp .env.example .env
pip install -r requirements.txt
python main.py
```

## 配置

两种实现都只使用一个环境变量：

| 变量 | 描述 | 默认值 |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL连接字符串 | （必需） |

示例：`postgresql://user:password@localhost:5432/mydb`

## Claude Desktop 集成

将以下内容添加到 Claude Desktop 的 MCP 配置文件（`claude_desktop_config.json`）中：

### TypeScript

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/typescript/index.ts"],
      "env": {
        "DATABASE_URL": "postgresql://user:password@localhost:5432/mydb"
      }
    }
  }
}
```

### Python

```json
{
  "mcpServers": {
    "postgres": {
      "command": "python",
      "args": ["/absolute/path/to/python/main.py"],
      "env": {
        "DATABASE_URL": "postgresql://user:password@localhost:5432/mydb"
      }
    }
  }
}
```

## SQL 注入防护

该服务器使用多层保护机制防止 SQL 注入：

1. **只读查询验证**：`query`工具会剥离字符串字面量，并按完整单词匹配检查变更关键字（`INSERT`、`UPDATE`、`DELETE`、`DROP`、`ALTER`、`TRUNCATE`、`CREATE`、`GRANT`、`REVOKE`、`COPY`、`EXECUTE`）。只有 `SELECT`查询能通过。

2. **参数化查询**：`insert_row`工具使用 `$1`、`$2` 等占位符，并将值与 SQL 分开传递给数据库驱动程序。值不会直接出现在 SQL 字符串中。

3. **标识符验证**：表名和列名在用于 SQL 前会根据严格的正则表达式（`^[a-zA-Z_][a-zA-Z0-9_]*$`）进行验证。这可以防止通过无法使用参数化占位符的标识符位置进行注入。

## 示例数据

`seed.sql`文件会创建两个表：

**products**（15行）
- `id`（SERIAL主键）
- `name`（VARCHAR）
- `price`（DECIMAL）
- `category`（VARCHAR）
- `in_stock`（BOOLEAN）

**orders**（12行）
- `id`（SERIAL主键）
- `product_id`（INTEGER，外键关联 products）
- `quantity`（INTEGER，检查值大于 0）
- `customer_email`（VARCHAR）
- `created_at`（TIMESTAMP）

## 项目结构

```
mcp-postgres-server/
  docker-compose.yml      # 示例 PostgreSQL数据库
  seed.sql                # 示例模式和数据
  README.md
  typescript/
    index.ts              # TypeScript MCP服务器
    package.json
    tsconfig.json
    .env.example
  python/
    main.py               # Python MCP服务器
    requirements.txt
    .env.example
```

## 开发

### 构建 TypeScript版本

```bash
cd typescript
npm install
npm run build        # 编译到 dist/
npm start            #运行编译后的版本
```

### 手动测试工具

您可以通过 stdin发送 JSON-RPC消息来测试服务器。例如，调用 `list_tables`：

```json
{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "list_tables", "arguments": {}}}
```

## 许可证

MIT
