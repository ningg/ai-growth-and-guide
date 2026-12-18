# MCP（Model Context Protocol）是什么？

**MCP 是一种标准化协议，用于让 AI 模型连接外部工具、系统、数据源，并在需要时调用它们。**

可理解为：给 AI 提供一套标准化接口，让 AI 不仅能思考、生成文本，还能访问外部世界、执行操作。

例如，原本 AI 只能回答「Redis 如何查询数据？」；接入 MCP 后，可以进一步：

- 直接查询真实 Redis / 数据库业务数据
- 搜索 GitHub 仓库代码、读取本地文件
- 调用内部 HTTP 接口
- 执行任务，甚至修改数据（在权限允许时）

---

## 1. 为什么需要 MCP？

### 传统模式：每个 AI 单独对接每个系统

假设有 3 个 AI 应用、4 个外部系统：每个 AI 都要独立编写对接代码，重复建设。

成本可抽象为 \(N \times M\)（\(N\) = AI 应用数，\(M\) = 外部系统数）。

### MCP 模式：统一协议

外部系统只需实现标准 MCP Server；支持 MCP 的 AI 应用按统一协议接入。定制化集成 → 标准化集成。

```
AI 应用（Host）  ──MCP 协议──►  GitHub / DB / Redis / FS 等 MCP Server
```

---

## 2. 核心架构：三个角色

### Host：宿主应用

用户与 AI 交互的入口，管理对话、模型、上下文以及 MCP 连接。

例：ChatGPT、Claude Desktop、Cursor、Claude Code、其他支持 MCP 的 Agent。

Host 通常管理多个 MCP Client。

### Client：客户端

Host 内部负责 MCP 通信的组件。职责：

- 与 MCP Server 建立连接、协议通信
- 获取 Server 提供的工具和资源定义
- 将工具能力提供给模型，传递调用请求与结果

通常一个 Client 对应一个 Server 连接。

### Server：服务端

把某个外部系统或能力封装成 MCP 标准接口。

| MCP Server     | 能力示例                 |
| -------------- | ------------------------ |
| GitHub MCP     | 搜索仓库、查看 Issue、提交代码 |
| MySQL / Redis  | 查询数据库 / 缓存            |
| Filesystem MCP | 读写文件                   |
| Browser MCP    | 浏览网页                   |
| 自定义业务 MCP   | 调用内部业务 API             |

Server 可以是本地进程，也可以是远程服务。

---

## 3. 工作流程

用户：「查询 Redis 中用户 10086 的会员信息，分析为什么优惠券没发放。」

假设已接入 Redis MCP + 数据库 MCP。

```
用户 → AI 模型（决定调工具）→ MCP Client → MCP Server → Redis/DB → 结果回传 → AI 继续分析
```

若 Server 提供：

```json
{
  "name": "get_user_info",
  "description": "查询用户会员信息",
  "inputSchema": { "user_id": "string" }
}
```

模型生成调用意图：

```json
{
  "name": "get_user_info",
  "arguments": { "user_id": "10086" }
}
```

关键点：**AI 不必自带 Redis 连接能力，而是通过 MCP Server 提供的标准工具完成查询。**

---

## 4. Server 三类核心能力

### Tools：工具（最重要）

让 AI 执行具体操作，可能有副作用。AI 根据任务选择调用。

例（营销业务）：`query_campaign`、`get_user_tags`、`query_coupon`、`send_message`、`create_campaign`、`pause_campaign`。

价值：AI 可组织多步工具调用，而不只是生成答案。

### Resources：资源

向 AI 提供数据与上下文（文档、Schema、规则、日志、配置等），减少每次手动粘贴进 Prompt。

例：`marketing://campaign/rules`、`marketing://coupon/distribution-policy`。

| 对比         | Tools              | Resources                |
| ------------ | ------------------ | ------------------------ |
| 核心目的     | 执行动作           | 获取上下文、数据         |
| 典型操作     | 查询、创建、更新、发送 | 读取文档、数据、配置     |
| 副作用       | 可能有             | 通常偏读取               |
| 谁决定使用   | AI 按任务选择      | Host/AI 按上下文使用     |

注意：Resources 典型偏只读，但不是协议上的绝对限制。

### Prompts：提示模板

Server 提供可复用任务指令模板（如 `analyze_campaign_performance`），减少重复编写 Prompt。

---

## 5. 与 Function Calling 的关系

**不是竞争，是不同层次。**

| 层次              | 解决什么                                       |
| ----------------- | ---------------------------------------------- |
| Function Calling  | 模型如何表达「我要调某个工具」                 |
| MCP               | 如何用统一协议发现、描述、连接、调用外部能力 |
| 真实 API/SDK/DB   | 真正完成业务操作                               |

Function Calling 未统一解决：工具在哪、如何发现/连接、如何获取描述、如何管理多系统连接。

支持 MCP 的应用内部仍可用 Function Calling：

```
用户 → LLM ──Function Calling──► Host ──MCP──► Client → Server → 业务系统
```

---

## 6. 通信方式

### stdio：本地进程

Host 启动本地 MCP Server（如 `npx my-mcp-server`），经 stdin/stdout 传消息。

- 无需部署、无需开端口；通信成本低
- 适合本地工具：文件系统、代码仓库、开发环境

### Streamable HTTP：网络

经 HTTPS 连接远程 MCP（如 `https://mcp.company.com`）。

- 可集中部署、多 Agent 共享
- 可接认证、授权、审计
- 适合企业内统一 AI Tool 平台

---

## 7. Java 后端视角的类比

MCP ≈ **面向 AI 的标准化服务接入协议**（现有系统上的 AI 能力适配层，不替代 REST/Dubbo/DAO）。

| 传统后端     | MCP 对应               |
| ------------ | ---------------------- |
| REST API     | MCP Tool               |
| API 描述     | Tool Schema            |
| API 服务     | MCP Server             |
| API Client   | MCP Client             |
| 服务发现     | MCP 能力发现           |
| OpenAPI      | 工具能力描述机制（非同协议） |
| HTTP / RPC   | MCP 通信载体之一       |
| RPC 调用     | MCP Tool Call          |
| 业务服务/DAO | Server 内部真实逻辑    |

已有 `CouponService` 时，可包装为 Coupon MCP Server，暴露 Tools（`get_coupon` 等）+ Resources（策略/文档/规则），任何支持 MCP 的 Host 都能统一接入。

---

## 8. 营销业务落地思路

```
AI Agent（LLM + Planning + Context + Memory）
        │
        ▼
Marketing MCP Server（Tools + Resources）
        │
        ▼
活动 / 用户权益 / 消息 / 风控 / Redis / MySQL / MQ
```

### 示例 Tools

| Tool                       | 说明           |
| -------------------------- | -------------- |
| `query_campaign`           | 查询活动配置   |
| `query_campaign_metrics`   | 查询活动效果   |
| `query_user_profile`       | 查询用户画像   |
| `query_user_benefits`      | 查询用户权益   |
| `query_message_status`     | 查询消息发送状态 |
| `trace_user_journey`       | 追踪用户链路   |
| `analyze_campaign_failure` | 分析活动失败原因 |
| `check_compliance`         | 检查文案合规   |

### 有价值场景

> 为什么昨天某活动有 10 万用户符合条件，但最终只有 8 万人收到消息？

Agent 可串联：查活动配置 → 参与人数 → 权益发放 → 消息发送 → 各环节漏损 → 日志根因。

写操作（发消息、补发权益、改配置）必须加：**权限校验、操作确认、幂等、审计**——不能因接了 MCP 就直接放开执行。

---

## 9. 本质：能力演进层次

| 阶段 | 能力 |
| ---- | ---- |
| 1. LLM | 理解、推理、生成文本 |
| 2. Function Calling | 按任务表达工具调用意图 |
| 3. MCP | 标准协议接入外部工具/数据/系统 |
| 4. Agent | 规划 + 记忆 + 工具调用 + 执行 + 反馈，完成多步任务 |

这些是可组合的不同层次，不是严格替代关系。

**一句话**：MCP 为 AI 建立统一的外部能力接入标准，让 AI 能标准化地发现工具、获取数据、调用服务——从只会生成内容，变成能与真实业务系统交互的智能体。

对后端工程师而言，更值得关注的是：它可能成为 **AI 与企业内部业务系统之间的标准化能力接口层**。

---



## 附录 A：Tool 与 Function Calling

**Function Calling 和 Tool 不是同一个概念，但关系非常紧密。**

- **Tool（工具）**：可被 AI 使用的外部能力，例如查询数据库、搜索网页、发送短信。
- **Function Calling（函数调用）**：大模型决定使用某个 Tool，并通过结构化数据表达调用意图的机制。

> Tool 是被调用的对象，Function Calling 是发起调用的机制。

实践中 `Tool Calling` 与 `Function Calling` 常被混用，多数场景指同一类机制。

### A.1 Tool 是什么

Tool 本质是外部能力。例如 Java 方法：

```java
public User getUserInfo(Long userId) {
    return userService.getUserInfo(userId);
}
```

可封装为 Tool 定义：

```json
{
  "name": "get_user_info",
  "description": "查询用户信息",
  "parameters": {
    "user_id": "用户ID"
  }
}
```

| Tool            | 能力         |
| --------------- | ------------ |
| `get_user_info` | 查询用户信息 |
| `query_order`   | 查询订单     |
| `search_web`    | 搜索互联网   |
| `send_message`  | 发送消息     |
| `execute_sql`   | 执行 SQL     |
| `read_file`     | 读取文件     |

Tool 不一定是 Java 方法或 Function，也可以是：HTTP API、RPC、数据库查询、Shell 命令、MCP Server 提供的能力等。



### A.2 Function Calling 是什么

大模型能力：判断需要外部工具时，输出**结构化调用请求**，而不是直接给自然语言答案。

用户：「帮我查询用户 ID 为 10086 的信息。」

提供 Tool Schema 后，LLM 可能输出：

```json
{
  "name": "get_user_info",
  "arguments": { "user_id": 10086 }
}
```

此时 **LLM 并未真正执行方法或查库**，只是表达：「需要调用 `get_user_info`，参数是 `10086`。」真正执行的是外部 AI 应用。

```
用户 → AI Application → LLM
                         │ Tool Call: get_user_info(10086)
                         ▼
              AI Application 执行 Tool → 返回 Result → LLM 生成最终回答
```

因此 Function Calling 是完整机制：模型生成调用意图 → 应用执行工具 → 结果回传模型；不只是一段 JSON 输出。



### A.3 Tool、Function Calling、MCP 三者区别

| 概念               | 本质           | 解决的问题                         |
| ------------------ | -------------- | ---------------------------------- |
| Tool               | 外部能力       | AI 可以使用什么？                  |
| Function Calling   | 模型工具调用机制 | AI 如何表达要使用哪个工具？        |
| MCP                | 标准化协议     | AI 应用如何发现、连接和调用外部工具？ |

**没有 MCP**：每个 AI Application 自己定义 Tool、注册 Function、传 Schema、解析调用、调 Java Service、回传结果——换 Agent 往往要重做一套集成。

**有 MCP**：营销系统提供 Marketing MCP Server（暴露 `query_campaign` 等 Tools）→ Client 发现并转成模型支持的 Schema → LLM 仍用 Function Calling 决定调用 → Client 转发到 Server 真正执行。

```
MCP Server 暴露 Tool
    → Client / App 发现并转成 Tool Schema
    → LLM Function Calling 决定调用
    → Client 转发
    → Server 执行并返回
```

### A.4 最容易混淆的地方

同一段 JSON 定义可出现在不同层、扮演不同角色：

```json
{
  "name": "query_campaign",
  "description": "查询营销活动",
  "inputSchema": { "campaign_id": "string" }
}
```

| 环节                         | 角色                         |
| ---------------------------- | ---------------------------- |
| MCP Server 中                | MCP Tool 定义                |
| 发给 LLM 的请求中            | Function / Tool Definition   |
| LLM 返回调用请求时           | Function Call / Tool Call    |
| AI 应用真正执行时            | Tool Execution               |

一个 Tool 可被 Function Calling 选中，再经 MCP 协议被应用调用执行。

学 Agent 架构时，建议把 **Tool、Function Calling、MCP、Agent Loop** 放在一起理解，就能串起现代 Agent 的工具调用体系。

---

## 关联资料

- [Cursor Docs: What is MCP](https://cursor.com/docs/mcp#what-is-mcp)

---

## 关联资料

- [Cursor Docs: What is MCP](https://cursor.com/docs/mcp#what-is-mcp)

---

## 下一步（可选）

用 Java Spring Boot 实现一个 MCP Server：协议层、代码结构、Tool 注册、MCP Client 调用。
