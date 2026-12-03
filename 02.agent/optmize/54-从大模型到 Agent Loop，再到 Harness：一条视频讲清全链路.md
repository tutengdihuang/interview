# 54. 从 LLM 到 Agent Loop，再到 Harness

> **场景引入**：用户问手机订单能否退款。模型不知道这笔订单的实时状态，也不能自己决定谁有权退款；应用必须提供数据、工具与执行边界。

> 对应[原始材料](../origanl/54-从大模型到%20Agent%20Loop，再到%20Harness：一条视频讲清全链路.md)。

> **本篇视角**：全链路分层（LLM→Context→Tool→Loop→Harness）。Harness 的官方选型分类在 [68](./68-智能体框架怎么选？.md)，四核心部件的另一种拆法在 [134](./134-别纠结框架！AI Agent四大核心.md)。

---

## 🎯 一句话定位

**LLM 负责判断与生成，Agent Loop 负责多步反馈，Harness 负责上下文、工具、权限、验证与恢复。**

---

## 💎 核心要点概览

| 层 | 主要职责 |
| --- | --- |
| LLM | 根据输入提出下一步或答案 |
| Context | 提供当前目标与可信事实 |
| Tool | 查询或改变外部系统 |
| Agent Loop | 观察结果后继续、结束或求助 |
| Harness | 控制权限、预算、状态与验收 |

---

## 🚀 核心总结

> **从会回答到会办事，需要受控动作和真实反馈，不只是多调用几次模型。**

---

## 一、用退款问题串起全链路

用户问：“我的手机订单能退款吗？”模型本身没有这笔订单的状态，也未必知道当前企业规则。要给出可靠答案，应用需要提供任务指令、订单工具、规则资料，并在执行中验证结果。这条链路正好解释 LLM、Context、Tool、Agent Loop 与 Harness 的关系。

```mermaid
flowchart TB
    A[用户请求] --> B[Harness 组装 Context]
    B --> C[LLM 判断下一步]
    C --> D{需要外部事实?}
    D -->|是| E[调用受控 Tool]
    E --> F[结果写回 Context]
    F --> C
    D -->|否| G[验证答案与来源]
    G --> H[返回用户]
```

## 二、概念逐层理解

- **Token**：模型的输入输出计量单位。汉字与 token 没有固定比例，应以模型的 tokenizer 或 API 用量为准。
- **Prompt**：任务要求和指令；**Context**：这次请求模型能看到的全部内容，包括提示、对话、工具定义及结果。
- **Tool**：由应用提供的具体能力，如 `get_order`。模型提出调用，实际查询由应用或托管工具执行，业务权限仍在服务端校验。
- **MCP**：连接工具和数据的协议之一。一个普通函数也能是工具，不必为了使用工具强制引入 MCP。
- **Agent Loop**：模型根据结果继续决定是否调用下一步工具，直到达到目标或触发预算限制。
- **Skill**：把一类任务的步骤、知识或资源打包复用；具体实现因平台而异。
- **Harness**：管理上下文、工具、权限、验证和故障恢复的运行层。

## 三、设计这个售后 Agent

先让 `get_order` 返回签收时间、商品类型、订单状态，再检索生效中的退款规则。若缺订单号，先请用户提供；若规则与订单信息冲突，转人工。若用户只是问“能否退款”，不得直接发起退款。回复里说明结论来自哪个规则版本以及哪些订单事实。

**面试口述：**“LLM 负责判断与表达，Context 提供当轮事实，Tool 访问外部系统，Agent Loop 处理多步任务，Harness 约束并验证整个过程。业务权限与成功标准不交给模型自定。”

**自检：**模型生成了 `refund_order` 调用，是否意味着退款已发生？

### 每层的权威出处与边界

生活比喻：全链路像公司报销——员工（LLM）填单，附件（Context）证明事由，财务系统（Tool）查到账，主管审批（Harness）管权限，钱是否到账看银行回单（外部结果）。每层各有官方出处，别混为一谈：

- **LLM 与 Loop**：Anthropic 官方文章把 Agent 定义为“模型动态决定过程与工具使用”，而 workflow 是代码预定义路径；Claude Agent SDK 文章描述典型循环“收集上下文→行动→验证→重复”。
- **Context**：官方上下文工程文章把它定义为推理时“策展与维护最优 token 集合”，不只是提示词。
- **Tool**：OpenAI function calling 与 Claude tool use 文档都写明模型产出结构化调用请求，由应用执行并回传结果；权限在服务端。
- **Harness**：LangChain 官方公式 “Agent = Model + Harness”，Harness 是模型外围的提示、工具、中间件与运行规则；LangGraph 提供持久化/流式/人在回路这些运行时能力。

一句话记住边界：模型提动作，Harness 管动作，外部结果定成败——`refund_order` 调用只是“请求”，退款是否发生看订单系统回执。

### ⏰ 时效更新（2026-11）

“Harness” 在 2026 年已成官方术语（LangChain 的 Agent = Model + Harness、Anthropic 的长任务 harness 文章）；2024 年的 effective agents 文章已注明工具生态更新。MCP 当前规范版本为 2026-07-28（无状态核心、授权加固），但它只是工具连接协议，普通函数照样能做工具，别为“新协议”强改。

---

## 四、落地 Checklist

- [ ] 当前订单与用户身份来自可信系统。
- [ ] 退款规则能引用现行条款。
- [ ] 写操作前校验权限、参数和确认。
- [ ] 完成状态来自工具实际结果并可追溯。

## 五、总结（一句话带走）

> **模型提出动作，Harness 管住动作，外部结果决定任务是否完成。**

## 🔍 深度追问

1. **Prompt 和 Context 有什么区别？** 要点：Prompt 是任务指令，Context 是模型当轮能看到的全部内容（提示+对话+工具定义及结果）；官方上下文工程文章把策展 Context 视为核心工作。
2. **MCP 是必须的吗？** 要点：不是；MCP 是连接工具与数据的协议，普通函数也能做工具，按集成需要选择。
3. **模型生成 `refund_order` 调用后要做什么？** 要点：应用执行前校验权限/参数/确认，执行后以系统回执为准，不能把调用请求当成功。
4. **Harness 具体管什么？** 要点：上下文组装、工具注册、权限与预算、验证、状态与故障恢复；对应官方 Agent = Model + Harness 的外围部分。
5. **Loop 如何避免无限循环？** 要点：设步数/时间/成本预算与终止条件，无新证据即停转人工。

## ⚠️ 常见误区

- **把工具调用当业务结果**：像填完报销单就当钱到账；结果以外部系统回执为准。
- **把所有东西塞进 Context**：上下文不是越大越好，官方强调策展最优 token。
- **为用 MCP 而引入 MCP**：普通函数即工具，协议按需引入，别增加无谓复杂度。

## ✅ Checklist

**立即可做（5 分钟内）**
- [ ] 用一句话写出五层各自的职责边界。
- [ ] 判断你的工具用普通函数还是 MCP，并说出理由。
- [ ] 写出“生成调用≠执行完成”的一句验证断言。

**本周实践**
- [ ] 画一遍退款问题的完整链路，标出权限与确认位置。
- [ ] 给 Loop 加预算与终止条件，验证超时能停。
- [ ] 检查回复是否引用了规则版本与订单事实。

**进阶挑战**
- [ ] 核对 MCP 现行规范版本与授权要求，写一份集成边界说明。
- [ ] 对照官方 Agent = Model + Harness 公式复盘你的项目分层。

## 📚 来源与边界

- [Building effective agents（Anthropic）](https://www.anthropic.com/engineering/building-effective-agents) —— B：workflow/agent 定义，支撑 LLM 与 Loop 层。
- [Building agents with the Claude Agent SDK（Anthropic）](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) —— B：收集上下文→行动→验证循环，支撑 Loop 描述。
- [Effective context engineering for AI agents（Anthropic）](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) —— B：Context 是推理时策展的最优 token 集合，支撑 Context 层。
- [LangChain overview（Agent = Model + Harness）](https://docs.langchain.com/oss/python/langchain/overview) —— B：Harness 定义，支撑 Harness 层。
- [MCP 基础规范（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic) —— A：现行协议版本与授权，支撑 MCP 时效说明。
- 本库归纳：报销比喻与退款链路是教学整理，非官方流程。
