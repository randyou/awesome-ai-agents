# 实时语音智能体

> 一个用于演示 OpenAI实时 API WebSocket协议的文本模式示例，支持流式响应和函数调用。

## 您将学到的内容

- 如何通过 WebSocket连接 OpenAI实时 API
- 如何使用实时事件协议实现流式文本响应
- 如何在实时对话会话中进行函数调用
- 如何为模态、工具和指令配置会话
- 如何通过重连逻辑优雅地管理连接

## 架构

```
用户输入消息
    |
    v
RealtimeClient通过 WebSocket发送：
    1. conversation.item.create  （用户消息）
    2. response.create           （触发模型响应）
    |
    v
OpenAI实时 API（wss://api.openai.com/v1/realtime）
    |
    v
服务器流式返回事件：
    - response.text.delta        （实时打印的部分文本）
    - response.function_call_arguments.done  （工具调用）
    - response.done              （生成完成）
    |
    v
检测到工具调用时：
    -> 在本地执行（例如 get_weather）
    -> 发送 conversation.item.create（function_call_output）
    -> 发送 response.create（继续生成）
    |
    v
向用户显示最终文本
```

## 前置要求

- Python 3.11+ / Node.js 20+
- 具有实时 API访问权限的 OpenAI API密钥——获取地址：[platform.openai.com](https://platform.openai.com/api-keys)
- 已付费的 OpenAI套餐（免费套餐无法使用实时 API）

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

本示例通过**文本模式**演示 OpenAI实时 API，以保持配置简单且易于移植。发送文本或音频时，WebSocket协议是相同的——唯一的区别在于事件类型和有效载荷编码。这使它成为在增加音频 I/O复杂度之前学习该协议的理想方式。

客户端通过请求头中的 API密钥和 `OpenAI-Beta: realtime=v1`标志连接到 `wss://api.openai.com/v1/realtime`。连接成功后，它会发送 `session.update`事件来配置会话，包括将模态设置为仅文本、注册可用工具（天气查询函数），以及提供系统指令。

您输入消息时，客户端会按顺序发送两个事件：`conversation.item.create`将您的消息添加到对话中，随后发送 `response.create`触发模型回答。服务器会流式返回包含部分文本的 `response.text.delta`事件，客户端将这些文本实时输出到标准输出。当模型决定调用工具时，服务器会改为发送函数调用事件。客户端在本地执行工具，将结果作为 `function_call_output`发送回去，并触发另一次 `response.create`，让模型将工具结果纳入回答。

重连逻辑使用指数退避：如果初始 WebSocket连接失败，客户端最多会重试 5次，重试延迟依次增加（2秒、4秒、8秒等）。信号处理器可确保按 Ctrl+C时优雅关闭。用于生产环境时，还应处理对话中途断连并恢复会话的情况。

## 关键事件参考

实时 API通过 WebSocket使用双向事件协议。以下是本示例使用的事件：

### 客户端到服务器

| 事件 | 用途 |
| --- | --- |
| `session.update` | 配置模态、工具和指令 |
| `conversation.item.create` | 添加用户消息或函数调用输出 |
| `response.create` | 触发模型生成响应 |

### 服务器到客户端

| 事件 | 用途 |
| --- | --- |
| `session.created` | 确认会话已就绪 |
| `session.updated` | 确认会话配置已应用 |
| `response.text.delta` | 部分文本片段（流式传输） |
| `response.text.done` | 此项的文本生成已完成 |
| `response.function_call_arguments.done` | 工具调用已准备好执行 |
| `response.done` | 完整响应生成已完成 |
| `error` |发生了错误 |

完整事件参考请参阅[实时 API文档](https://platform.openai.com/docs/api-reference/realtime)。

## 添加真实语音 I/O

本演示使用文本输入/输出，以专注于协议本身。要添加真实语音功能：

**Python：**使用 `pyaudio`通过麦克风捕获 PCM音频，将其进行 base64编码，并通过 `input_audio_buffer.append`事件发送。播放时，解码 `response.audio.delta`事件，并通过扬声器播放。

**TypeScript（浏览器）：**使用 Web Audio API和 `getUserMedia()`访问麦克风。浏览器中的 WebSocket连接方式相同。

**TypeScript（Node.js）：**使用 `node-microphone`或 `sox`捕获音频，方法与 Python类似。

主要改动是将 `conversation.item.create`（文本）替换为 `input_audio_buffer.append`（音频），并监听 `response.audio.delta`而不是 `response.text.delta`。

## 配置

| 变量 | 必需 | 描述 |
| --- | --- | --- |
| `OPENAI_API_KEY` | 是 | 您的 OpenAI API密钥（需要付费套餐） |

## 关键文件

| 文件 | 用途 |
| --- | --- |
| `main.py` / `index.ts` | WebSocket客户端、事件处理和对话循环 |
| -- | 内联定义的天气工具，作为函数调用演示 |

## 成本说明

实时 API的定价与标准聊天 API不同。截至本文所述时间：

- **文本 Token：**与底层模型（gpt-4o-realtime-preview）采用相同定价
- **音频 Token：**输入和输出均按音频 Token计费
- **纯文本模式**（本演示使用的模式）可完全避免音频 Token成本

一次典型文本对话的成本大致与使用 gpt-4o的聊天补全 API相同。请查看 [OpenAI定价页面](https://openai.com/pricing)了解当前费率。

## CLI 用法

```bash
# 开始交互式对话
python main.py

# 示例会话：
# 您：东京的天气怎么样？
# 助手：让我为您查询一下……
# [工具调用：get_weather("Tokyo")]
# 助手：东京目前为 28°C（82°F），天气晴朗，湿度为 55%。

# 您：伦敦呢？
# 助手：伦敦目前为 19°C（66°F），部分多云，湿度为 72%。

# 您：quit
```

## 故障排除

**“Connection failed”或 403错误：**请确认您的 OpenAI API密钥可以访问实时 API。这要求使用付费套餐，免费套餐不包括实时 API访问权限。

**“Model not found”错误：**随着预览阶段变化，`gpt-4o-realtime-preview`模型名称可能会改变。请查看 [OpenAI文档](https://platform.openai.com/docs/models)获取当前模型 ID。

**对话中途关闭 WebSocket：**实时 API有空闲超时。如果消息之间暂停过长，服务器可能会关闭连接。发生这种情况时，客户端会通知您。

## 扩展此示例

- **添加语音 I/O**——使用 pyaudio（Python）或 Web Audio API（TypeScript）发送和接收真实音频
- **添加更多工具**——注册日历查询、记笔记或网络搜索等其他函数工具
- **构建语音助手**——结合唤醒词检测器（如 Porcupine、Snowboy）实现免提激活
- **添加对话持久化**——跨会话保存和重新加载对话历史
- **处理中断**——在语音模式中，使用 `input_audio_buffer.commit`和 `response.cancel`处理用户在回答过程中打断的情况

## 相关示例

- [客户支持智能体](../../agents/starter/customer-support-agent)——具有工具和对话记忆的文本智能体
- [对话记忆](../../memory/conversation-memory)——跨会话的持久化记忆
