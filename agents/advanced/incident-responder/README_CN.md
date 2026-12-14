# 事件响应智能体

> 一个接收告警描述和系统上下文，然后生成结构化事件响应计划的智能体，计划包含分诊评估、调查步骤、沟通模板和升级标准。

## 您将学到的内容

- 如何使用高度专业化的系统提示词构建领域专家智能体
- 如何组织复杂输出（包含多个章节的事件响应计划）
- 如何同时支持 CLI 参数和交互式输入模式
- 如何使用 OpenAI 的聊天补全 API进行单轮专家推理

## 架构

```
用户提供告警及可选上下文
    |
    v
整合所有可用上下文并构建提示词：
    -> 告警描述（必填）
    -> 严重级别（可选，省略时自动检测）
    -> 受影响的服务名称（可选）
    -> Runbook URL（可选）
    |
    v
将提示词连同事件指挥官系统提示词发送给 GPT-4o
    |
    v
输出：结构化事件响应计划
    -> 分诊评估
    -> 严重性分类
    -> 立即采取的措施（前 15 分钟）
    -> 包含命令的调查步骤
    -> 按概率排序的可能根因
    -> 缓解方案
    -> 沟通模板（Slack、状态页、升级）
    -> 升级标准
    -> 事后检查清单
```

## 前置要求

- **Python 3.11+** 或 **Node.js 20+**
- **OpenAI API 密钥**——获取地址：[platform.openai.com](https://platform.openai.com/api-keys)
- **预计成本：**每份响应计划约 0.02—0.05 美元

## 快速开始

### Python

```bash
cd python
pip install -r requirements.txt
cp .env.example .env   # 然后添加您的 API 密钥
python main.py "api-prod-01 CPU 使用率持续 15 分钟达到 98%" --severity high --service "API Gateway"
```

### TypeScript

```bash
cd typescript
npm install
cp .env.example .env   # 然后添加您的 API 密钥
npx tsx index.ts "api-prod-01 CPU 使用率持续 15 分钟达到 98%" --severity high --service "API Gateway"
```

## 工作原理

该智能体围绕一个高度专业化的系统提示词构建，其中包含了经验丰富的事件指挥官所需的知识。与使用工具调用或多轮对话的智能体不同，该智能体一次性生成全部输出。输出质量主要来自提示词工程，而非复杂编排。

系统提示词定义了包含九个章节的严格输出格式。每个章节都服务于事件响应中的特定目的：分诊（正在发生什么）、调查（如何查找原因）、缓解（如何立即降低影响）和沟通（向哪些人传达什么）。提示词要求模型提供实际命令、查询和运行手册式步骤，而不是泛泛而谈。

CLI 支持两种模式。直接模式将告警描述作为位置参数，并支持可选的 `--severity`、`--service` 和 `--runbook` 参数。交互模式在未提供参数时会逐项提示输入相关字段。这使其既适用于自动化场景（从告警系统管道接收数据），也适用于实时事件处理（工程师输入告警描述）。

`severity` 参数是可选的，因为智能体会根据告警描述自行推荐严重性分类。提供已有的严重性可让智能体了解告警最初的分诊情况，但智能体仍可能建议升级或降级。

## 配置

| 变量 | 必需 | 默认值 | 描述 |
|----------|----------|---------|-------------|
| `OPENAI_API_KEY` | 是 | -- | 您的 OpenAI API 密钥 |
| `MODEL` | 否 | `gpt-4o` | 覆盖模型 |

## 关键文件

| 文件 | 用途 |
|------|---------|
| `main.py` / `index.ts` | CLI 入口、参数解析、交互模式和 OpenAI API 调用 |
| `.env.example` | 所需环境变量模板 |

## CLI 用法

```bash
# 在包含完整上下文的情况下快速生成事件响应计划
python main.py "数据库连接池耗尽，当前可用连接数为 0" \
  --severity critical \
  --service "User Database" \
  --runbook "https://wiki.internal/runbooks/db-pool"

# 最精简模式——仅提供告警
python main.py "结账服务的 5xx 错误率达到 15%"

# 交互模式（逐项提示输入相关字段）
python main.py

# 显示帮助
python main.py --help
```

**可尝试的告警示例：**

- `"api-prod-01 的 CPU 使用率持续 15 分钟达到 98%" --severity high`
- `"payments topic 的 Kafka 消费者积压持续增长，落后 5 万条消息" --service "Payment Processor"`
- `"api.example.com 的 SSL 证书将在 2 小时后过期" --severity critical`
- `"工作节点的内存使用率达到 95%，并观察到 OOM 终止"
- `"v2.3.1 部署失败，5 个 Pod 中有 3 个处于 CrashLoopBackOff" --service "Order Service"`

## 常见问题与故障排除

**响应计划似乎过于笼统**
- 在告警描述中提供更具体的细节，包括主机名、指标值、持续时间和受影响的端点。提供的上下文越多，响应计划就越具体。

**响应计划中的命令不适用于我的技术栈**
- 智能体会根据告警描述推断技术栈。请明确提及具体技术（例如“Kubernetes”“PostgreSQL”“Redis”），以获得相关命令。

**希望使用其他模型**
- 设置 `MODEL` 环境变量。GPT-4o 通常能得到最佳结果，但对于不太复杂的事件，GPT-4o-mini 成本更低。

## 扩展此示例

- 直接通过 PagerDuty、OpsGenie 或 Datadog Webhook 管道接收告警
- 自动将响应计划保存到 Notion 或 Confluence 页面
- 添加 `--output plan.md`，将计划保存到文件以便共享
- 与日志分析器智能体串联：先分析日志，再将分析结果作为上下文提供给事件响应智能体
- 添加后续跟进模式：接收最新进展并随事件演变更新计划

## 相关示例

- [日志分析器](../log-analyzer)——分析日志文件以发现触发事件的异常
- [代码审查智能体](../../starter/code-review-agent)——审查可能导致事件的代码变更
- [深度研究智能体](../deep-research-agent)——将类似的专家推理模式应用于研究
