# 流式智能体

> 一个能够实时流式传输文本和工具调用响应，并在生成内容时立即展示的智能体。

## 您将学到的内容

- 如何处理 Anthropic API的流式事件
- 如何在工具调用智能体中处理 `text_delta`和 `input_json_delta`事件
- 如何将流式传输的工具调用参数缓冲为完整 JSON，以便执行
- 如何构建逐字符显示输出的响应式 CLI

## 架构

```
用户消息
    |
    v
Claude API（流式传输）
    |
    +--> text_delta事件 -->立即打印到标准输出
    |
    +--> content_block_start（tool_use）-->显示工具名称
    |
    +--> input_json_delta事件 -->流式显示参数
    |
    +--> content_block_stop -->解析完整 JSON并执行工具
    |
    +--> message_delta（stop_reason）-->结束当前轮次或继续
         |
         v
    如果 stop_reason == "tool_use"：
         将结果反馈回去，并再次开始流式请求
    否则：
         当前轮次完成
```

## 前置要求

- Python 3.11+ / Node.js 20+
- Anthropic API密钥——获取地址：[console.anthropic.com](https://console.anthropic.com)

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env  # 然后添加您的 API密钥
python main.py
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env  # 然后添加您的 API密钥
npx tsx index.ts
```

## 工作原理

智能体使用 Anthropic的流式 API（`client.messages.stream()`），将响应接收为一系列服务器发送事件，而不是等待完整响应生成完毕。智能体会在每个事件到达时立即处理，并立刻写出输出。

有两类重要的流式事件。**文本增量**包含模型文本响应的片段；每个增量可能是一个单词或几个字符。智能体使用 `flush=True`（Python）或 `process.stdout.write()`（TypeScript）立即打印这些片段，以形成“正在输入”的效果。**输入 JSON增量**包含模型在生成工具调用参数时产生的片段。这些部分 JSON字符串会累积到缓冲区，直到触发 `content_block_stop`事件；此时会解析完整 JSON并执行工具。

棘手的部分是处理多轮循环。当模型的停止原因为 `tool_use`时，智能体会执行所请求的工具，将工具结果追加到对话中，并发起新的流式请求。该循环会一直持续到模型生成最终文本响应，并将停止原因设为 `end_turn`。每轮迭代都会实时流式输出，因此即使涉及多个工具调用，用户仍能看到持续的进度。

一个重要细节：完整内容块（文本和 tool_use）必须按照 API预期的结构准确保存到 messages数组中。流式事件是临时数据，您需要根据累计增量重建完整消息结构，以维护对话历史。

## 配置

| 变量 | 必需 | 描述 |
| ----------------- | -------- | ---------------------------------------------------- |
| `ANTHROPIC_API_KEY` | 是 | 您的 Anthropic API密钥 |
| `MODEL` | 否 | 覆盖默认模型（默认：claude-sonnet-4-20250514） |

## 关键文件

| 文件 | 用途 |
| ----------------------- | ------------------------------------------------ |
| `main.py` / `index.ts` | 入口点、流式循环和事件处理 |

## 流式事件参考

| 事件类型 |触发时机 | 包含内容 |
| ---------------------- | -------------------------------------- | --------------------------- |
| `content_block_start` |新的文本或 tool_use块开始时 | 块类型、工具名称/ID |
| `text_delta` |生成文本片段时 | 部分文本字符串 |
| `input_json_delta` |生成工具参数片段时 | 部分 JSON字符串 |
| `content_block_stop` |块已完成时 | 无（仅作为信号） |
| `message_delta` |消息元数据更新时 | 停止原因、使用量统计 |

## 缓冲策略

在流式传输工具调用参数时，有两种选择：

1. **累积并解析**（本示例采用）：将所有 `input_json_delta`片段缓冲为一个字符串，在块停止时使用 `JSON.parse()`解析。简单且可靠。

2. **增量解析**：使用流式 JSON解析器，在字段到达时提取字段。当工具参数较大且您希望展示进度（例如流式传输一段长代码作为参数）时，这种方式很有用，但实现更复杂。

对于大多数智能体而言，方案 1是正确选择。只有工具参数有数百个 Token时，方案 2才真正必要。

## 扩展此示例

- 添加进度旋转动画，在等待第一个 Token时显示
- 为大型工具参数实现增量 JSON解析
- 添加 Token使用量跟踪，并显示每次响应的成本
- 通过服务器发送事件（SSE）将流式内容传输到 Web前端
- 添加取消支持（在流式传输期间按 Ctrl+C可中止请求）

## 相关示例

- [人在回路](../human-in-the-loop)——为流式工具调用添加审批关卡
- [重试与回退](../retry-fallback)——在流式传输期间处理 API错误并切换模型
