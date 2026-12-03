# 45. Responses API 与 Chat Completions：做 Agent 时怎么选

> **场景引入**：应用要让模型选择工具、执行数据库查询、把结果送回模型，再生成最终答复。API 能表达调用流程，但数据库仍由应用执行。

> 对应[原始材料](../origanl/45-Agent%20时代为什么需要%20Responses%20API？三大区别讲清楚.md)。本篇按 [OpenAI 官方迁移文档](https://developers.openai.com/api/docs/guides/migrate-to-responses) 与 [Function Calling 文档](https://developers.openai.com/api/docs/guides/function-calling) 校正原稿中的误述。

---

## 🎯 一句话定位

Responses API 提供更适合工具和多模态任务的类型化 `input`/`output`、可选的服务端会话衔接和 OpenAI 内置工具。它适合新建的复杂 Agent 工作流；简单聊天或已有 Chat Completions 应用也可以继续使用。**自定义函数仍由你的应用执行**，不能认为把函数声明放进请求后，服务端就会替你完成业务动作。

```mermaid
flowchart TB
    A[应用提交 input 与工具定义] --> B[模型返回 output Items]
    B --> C{有自定义 function_call?}
    C -->|是| D[应用校验参数和权限]
    D --> E[应用执行函数]
    E --> F[以 call_id 回传结果]
    F --> B
    C -->|否| G[读取最终消息或其他结果]
```

---

## 💎 核心要点概览

| 选型维度 | 要核对什么 |
| --- | --- |
| 输入输出 | 是否需要类型化的工具、多模态内容 |
| 会话衔接 | 是否使用服务端状态，如何记录调用链 |
| 工具执行 | 内置工具与应用自定义函数的边界 |
| 迁移代价 | 现有代码、质量、时延与费用 |

---

## 🚀 核心总结

> **Responses API 提供更多编排能力，业务工具的执行与授权仍在应用侧。**

---

## 一、三处关键差异

### 1. 数据结构

Chat Completions 以 `messages` 为中心；Responses 把普通消息、`function_call`、`function_call_output` 等表示为不同的 Item。处理 Agent 结果时，不能只读取 `output_text` 后忽略工具调用。`reasoning` Item 也不等于能拿到模型完整、原始的内部思维链，需按官方可见字段与数据策略理解。

### 2. 会话状态

Responses 可用 `previous_response_id` 衔接先前响应，也可由应用自行传回历史 Items，还可使用 Conversations API。选择哪一种取决于隐私、可控性与管理需要。`previous_response_id` 简化了客户端传输与状态维护，**不代表历史上下文自动免费**；应按实际账单与 token 用量评估。顶层 `instructions` 需要按官方要求在后续请求中重新提供。

### 3. 工具集成

Responses 可配置 OpenAI 托管的内置工具，例如 web search 或 file search；这些工具的运行方式与自定义函数不同。自定义 `function_call` 出现后，应用仍需读取参数、执行业务函数、回传与 `call_id` 对应的结果，并控制超时、幂等和权限。Chat Completions 也支持函数调用，因此差异不能概括成“旧接口不能做 Agent”。

## 二、选型与迁移提示

新项目若要组合内置工具、类型化输出和服务端状态，可优先试 Responses；存量项目若只做简单问答，迁移收益可能不大。迁移时逐项检查输入格式、输出解析、工具循环、会话策略和计费。结构化输出也不是 Responses 独有能力，不应以“必须输出 JSON”为唯一迁移理由。

**面试口述：**“Responses 的主要变化是类型化 Items、可选状态衔接和内置工具。自定义函数仍在应用侧执行，结果要按 call ID 回传。迁移收益要结合现有代码、工具需求与实际 token 成本判断。”

**自检：**模型返回 `function_call` 要查询客户余额时，谁执行数据库查询？谁负责权限校验？

---

## 🔍 深度追问

**Q1：Responses 和 Chat Completions 到底差在哪一层？为什么 2026 年官方推荐新项目用 Responses？**

要点：**差在"编排原语"这一层——不是换了参数名，而是把工具调用、多轮状态和内置工具变成了 API 的一等公民。**

- **官方的定位原话**：「**Responses API 是我们的新 API 原语，是 Chat Completions 的演进，带来了更简洁的接口和强大的 agentic 原语**」「**Chat Completions 仍然受支持，但 Responses 推荐用于所有新项目**」。**注意措辞：不是"旧接口要下线"。**
- **数据结构换了抽象**：Chat Completions 用 `messages` 同时表达输入和输出，Responses 改成**类型化的 `input` / `output` Items**——`message` 是一种 Item，`reasoning`、`function_call`、`function_call_output` 各是独立类型。官方对照表写得很清楚：「**与 Chat Completions Message 里许多关注点被揉在一个对象里不同，Items 彼此独立，更好地代表了模型上下文的基本单位**」。**这就是"不能只读 `output_text`"的结构性原因。**
- **三条硬性收益（都是官方内部评测口径，不要当成普适比例）**：
  - **推理模型更强**：「**使用 GPT-5 这类推理模型时，Responses 会带来更好的模型智能，内部评测显示在相同提示与设置下 SWE-bench 提升了 3%**」。
  - **缓存利用率更高**：「**成本更低，相比 Chat Completions 缓存利用率提升 40% 到 80%（内部测试）**」——这一点要连着本库 [26｜多 Agent 缓存复用](./26-多Agent缓存复用：KV前缀与结果缓存要分清.md) 读：**前缀一变，缓存直接击穿**，接口层的 Items 化本身就是缓存友好设计。
  - **Agentic loop 默认开启**：「**模型可以在一次 API 请求内调用多个工具，比如 `web_search`、`image_generation`、`file_search`、`code_interpreter`、远程 MCP 服务器以及你自己的自定义函数**」。
- **一条容易被忽略的硬约束**：官方在 Reasoning 文档里写得很明确——「**函数调用请使用 Responses API。Chat Completions 不支持 GPT-6 Astra 或 GPT-6.1 Sol 的函数调用**」；Function calling 文档同样写：「**GPT-6 Astra 和 GPT-6.1 Sol 的工具调用要求使用 Responses API**」，并且「**从 GPT-5.4 开始，Chat Completions 在 `reasoning_effort` 非 `none` 时不再支持工具调用**」。**这不是"新接口更好"，而是"老接口在部分新模型上直接不可用"。**
- **一句话可用的答法**："差异不在参数风格，而在编排原语：Responses 把工具调用、多轮状态、内置工具做进了协议层，所以推理模型表现和缓存命中都更好；但它不替你执行自定义函数，授权和业务校验仍在你这边。"

**Q2：会话状态到底有哪几种做法？`previous_response_id` 是不是"免费"？**

要点：**三种做法（手工管理 / `previous_response_id` / Conversations API），选哪种是隐私与可控性的权衡；`previous_response_id` 省的是传输，不是账单。**

- **三种做法（官方迁移文档原话）**：
  - **手工管理**：把上一次响应的 `output` Items 逐条回放进下一次请求的 `input`。**Chat Completions 只能这样**——官方原话：「**在 Chat Completions 中，会话状态必须手工管理**」。
  - **`previous_response_id`**：让 OpenAI 维护前序响应上下文，可串成链（chain）或分叉（fork）。
  - **Conversations API**：需要持久会话对象时使用。
- **`previous_response_id` 不等于免费**：官方明确写：「**即使使用 `previous_response_id`，链中所有前序输入 token 仍按输入 token 计费**」——迁移清单里还把它列为常见错误之一：「**以为 `previous_response_id` 能免掉前序上下文的费用**」。**省的是客户端带宽和状态维护，不是 token。**
- **两条"上下文放哪儿"的规则容易踩坑**：
  - **常驻规则用 `developer` 消息，单轮指令用顶层 `instructions`**。官方原话：「**把常驻规则放在 `input` 的第一条 `developer` 消息里，用顶层 `instructions` 放只作用于当前轮次的指引**」。**关键细节：`previous_response_id` 链里，后续请求会继承那条 `developer` 消息；而顶层 `instructions` 不会自动继承，需要在后续请求中重新提供。**
  - **手工回放时不要丢 Item**。官方迁移清单列出的常见错误包括：「**手工把上下文搬到下一轮时，丢掉 reasoning、function call 或 function call output 这些 Item**」。**`reasoning` Item 尤其容易被漏掉——它会影响后续推理的连贯性。**
- **合规场景要单独设计**：有 ZDR（零数据保留）要求的组织**不能用有状态的 Responses**。官方给的解法是「**加密推理项**」：设 `store: false`，**保留并回放每一个返回的 reasoning item**（默认带 `encrypted_content`），API 在内存中解密、用完即弃。**这给了一句可直接用的架构结论：合规敏感场景走"无状态 + 全量回放"，而不是"有状态"。**
- **一句话可用的答法**："状态有三种：手工回放、`previous_response_id`、Conversations API。我按隐私和可控性选——ZDR 场景只能无状态全量回放；`previous_response_id` 省传输不省 token，前序 token 照样计费；常驻规则放 `developer` 消息，单轮指令放 `instructions` 且要自己重传。"

**Q3：内置工具和自定义函数的边界在哪？`call_id` 错了会怎样？**

要点：**内置工具由 OpenAI 托管执行，自定义函数由你的应用执行；两者的结果回传口径不同，而 `call_id` 是配对的核心。**

- **边界的官方描述**：Function calling 文档把工具分成三类——**function**（由 JSON Schema 定义，**让模型把数据传给你的应用，由你的代码执行动作**）、**custom tool**（自由文本输入输出）、**built-in tools**（**OpenAI 平台托管**，让模型能搜网、跑代码、访问 MCP 服务器等）。**Chat Completions 用不了托管内置工具**——官方原话：「**在 Chat Completions 中，你无法原生使用 OpenAI 托管的工具，必须自己写工具集成**」。**这才是"为什么做 Agent 需要 Responses"最实际的一条理由。**
- **自定义函数的责任链在应用侧**：官方把工具调用流程拆成五步——① 带工具发请求 → ② 收到 tool call → ③ **在应用侧执行代码** → ④ 把工具输出发回模型 → ⑤ 收到最终响应。**你的应用必须自己控制超时、幂等和权限**，这与本库 [39｜MCP 与 Function Calling](./39-MCP%20和%20Function%20Calling%20有什么区别？工具调用链路一次讲清楚.md) 的"执行层"是同一件事。
- **`call_id` 是配对键**：官方原话——「**工具调用输出应当包含对某个具体工具调用的引用（在示例中由 `call_id` 引用）**」；迁移文档强调「**工具调用及其输出是两种不同的 Item 类型，用 `call_id` 关联**」，并把「**发送函数结果时没带匹配的 `call_id`**」列为常见迁移错误。**Responses 是"内部标签（internally tagged）"结构，Chat Completions 是"外部标签（externally tagged）"结构**——**这是两者在函数定义上的真实差异之一**。
- **严格模式的默认值也变了**：官方迁移文档写明——「**在 Chat Completions 中函数默认是非严格的；在 Responses 中省略 `strict` 会尝试启用严格模式，如果 schema 无法兼容，会回退到非严格的尽力调用，并返回 `strict: false` 的工具**」。**也就是说" Responses 默认更严"不是绝对——回退是静默发生的，你要检查返回的工具定义里 `strict` 到底是什么。**
- **工具太多时的新解法**：官方文档提到「**如果你的应用有很多函数或很大的 schema，可以把函数调用和 tool search 配对使用，把少用的工具延迟加载，只在模型需要时才载入**」，但同时限定「**只有 `gpt-5.4` 及更新模型支持 `tool_search`**」。**这与本库 [30｜Skill 渐进加载](./30-Skill%20怎么复用？目录结构与渐进加载讲清楚.md) 是同一个思路：工具定义也是要花 token 的上下文。**

**Q4：长任务和多轮工作流怎么做？Background mode 有什么坑？**

要点：**后台模式解决"请求跑很久、客户端不该一直挂着"的问题，但它引入了临时存储、webhook 去重和缓存隔离三类新坑。**

- **三种完成窗口（官方价目表）**：`soonest`（默认，无折扣，适合有人等着看结果）、`2h`（**比 Standard 低 30%**，适合上午的工单、下午的分诊会）、`8h`（**比 Standard 低 40%**，适合通宵批处理）。用 `background: true` + `background_options.completion_window` 设置。**折扣是真实存在的官方机制，但适用模型与 Beta 状态要现查官方文档**（官方写明「**折扣完成窗口在 GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Terra 和 GPT-6 Luna 上公测**」，且「**折扣窗口要求 Standard 处理，`service_tier` 设为 `default`；用 `auto` 时只有 API 选中 Standard 才算**」）。
- **坑一：后台模式会临时存储数据，即使你设了 `store: false`**。官方原话：「**后台模式会临时存储响应数据，即使你把 `store` 设为 `false` 或使用零数据保留（ZDR）**」，并说明「**API 会把这些临时存储的请求内容静态加密**」。**这是合规评审时必须显式交代的一条——"我们不存数据"在后台模式下不成立。**
- **坑二：webhook 会重复投递，也要防串号**。官方给的流程是：① 校验签名；② 接受事件后立刻返回 `2xx`，长任务交给后台 worker；③ 对 `response.completed` 用 `event.data.id` 取回响应。**关键是去重与校验**——官方在后台文档里明确写：「**用 `webhook-id` 头去重投递；确认 `event.data.id` 与你保存的 response ID 相符后再继续**」。**只校验签名不够——签名证明"来自 OpenAI"，不证明"是这一次请求"。**
- **坑三：后台窗口的缓存和普通请求不互通**。官方原话：「**折扣窗口之外的标准请求无法复用 `2h` 或 `8h` 后台请求创建的 prompt 缓存条目，即使提示完全相同**」。**反过来说，把请求切到后台窗口可能"更便宜但更慢"，这在算 SLO 时要一起算。**
- **坑四：限流口径变了**。「**带 `2h` 或 `8h` 完成窗口的请求与 Batch API 作业共享 Batch/Background 速率限制**」，而默认 `soonest` 走常规请求与 token 限制。**批量任务突然变慢，先查是不是被 Batch 限流卡住了。**
- **其他细节**：取消是**幂等**的（重复取消返回最终 Response 对象）；轮询时「**状态为 `queued` 或 `in_progress` 就继续轮询，到终态就停**」；流式中断可用最后一个事件的 `sequence_number` 作为 `starting_after` 续传；后台请求的**首字延迟通常高于同步请求**。**另外 `2h`/`8h` 下不要开 `stream`，要流式只能用默认 `soonest`。**

**Q5：迁移要花多少成本？怎么证明迁移是划算的？**

要点：**官方给的是增量迁移路径和固定验收项，但"值不值得"只能靠你自己的评测集回答。**

- **官方建议的是"一条流一条流迁"**：「**Chat Completions 仍然受支持，所以你可以一次迁一个用户流**」，并给出固定顺序：先迁一个文本生成流 → 改端点、请求体与输出处理 → 决定状态策略 → 无状态或 ZDR 场景设 `store: false` 并回放加密推理项 → 迁函数定义并校验 `call_id` → 结构化输出从 `response_format` 迁到 `text.format` → 改流式消费者按类型分支 → 能用托管工具的地方换成托管工具 → **对比行为、延迟、token 用量和错误率之后再把更多流量切到 Responses**。
- **官方列的常见迁移错误清单（这就是你的 code review checklist，共 7 条）**：读 `choices[0].message.content` 而不读 `response.output_text` / `response.output`；把每个 `output` 条目都当成 message；手工搬上下文时丢掉 reasoning / function call / function call output Item；发函数结果时不带匹配的 `call_id`；在 Responses 请求里用 `response_format` 而不是 `text.format`；沿用 Chat Completions 的 chunk 处理器；以为 `previous_response_id` 能免前序 token 费用。
- **结构化输出的迁移是机械的**：「**在 Responses 中，结构化输出定义从 `response_format` 移到了 `text.format`**」——但要注意原稿那句判断是对的：**结构化输出不是 Responses 独有的能力，Chat Completions 也有**，「**不应以『必须输出 JSON』为唯一迁移理由**」。
- **怎么证明划算**：跑同一套评测集，比**行为正确率、延迟、token 用量、错误率**四项。**注意基座模型的换代会污染对比**——OpenAI 官方 2026 年的弃用表显示 `gpt-4.1-nano` 已在 2026-10-23 关停、`gpt-4.1` / `gpt-4.1-mini` 于 2027-01-14 进入弃用、`gpt-4o` 同样在 2027-01-14 弃用。**做 A/B 时固定模型版本，否则你测出来的是模型升级而不是接口升级。**
- **一句话可用的答法**："迁移不是一次性重写，官方建议按用户流增量迁。我用同一套评测集对比行为、延迟、token 和错误率四项，并且固定模型版本做对照，因为同期基座模型换代会污染结论。"

---

## ⚠️ 常见误区

**误区一：「Responses 是新接口，Chat Completions 马上要下线了，所以必须立刻迁移。」**
**这是把"官方推荐用于新项目"误读成"旧接口要废弃"。** 官方原话是「**Chat Completions 仍然受支持，但 Responses 推荐用于所有新项目**」；在 2026 年的弃用表里，`/v1/chat/completions` **没有列出任何关停日期**。**真正被关停的是别的**：**Assistants API 已于 2026-08-26 正式下线且不再可用**，`/v1/prompts` 与可复用 prompt 对象、**Agent Builder 都在 2026-11-30 关停**。**判断标准应该是"你的需求用哪个接口能最短路径实现"，不是"哪个更新"。** 简单问答、自己管历史的存量服务，继续用 Chat Completions 完全合理。

**误区二：「用了 `previous_response_id`，上下文就不用客户端维护、也不用付 token 了。」**
**前半句对，后半句错。** `previous_response_id` 确实简化了客户端传输与状态维护，但官方明确写：「**即使使用 `previous_response_id`，链中所有前序输入 token 仍按输入 token 计费**」——**迁移清单还专门把这条列为常见错误**。**更隐蔽的坑是规则放错位置**：顶层 `instructions` **不会随链自动继承**，需要在后续请求中重新提供；而常驻规则应该放在第一条 `developer` 消息里，它才会被链继承。**还有一个合规前提：有 ZDR 要求的组织不能用有状态的 Responses，只能 `store: false` + 全量回放加密推理项。**

**误区三：「把函数声明写进请求，服务端就会替我执行。」**
**这是本篇最核心、也最容易在面试里答错的一点。** 自定义函数**永远由你的应用执行**：官方把工具调用流程写成五步，其中第三步就是「**在应用侧执行代码**」；`function_call` 出现后，你的应用要**校验参数与权限、执行函数、用 `call_id` 对应的结果回传**，并自行控制超时与幂等。**真正"服务端替你跑"的是内置工具**（web search、file search、code interpreter、computer use、remote MCP），而**Chat Completions 原生用不了这些托管工具**——**这才是 Responses 不可替代的地方**。**一句话：内置工具是"平台代跑"，自定义函数是"你代跑"。**

**误区四：「迁到 Responses 就更贵或更省，取决于我少传点参数。」**
**成本差异主要来自缓存，而缓存差异来自上下文结构。** 官方给出的口径是「**缓存利用率提升 40% 到 80%（内部测试）**」——**这是内部评测口径，不是你的账单保证**。**真正会咬人的是后台模式**：官方的完成窗口价目表给出 `2h` 折扣 30%、`8h` 折扣 40%，但同时写明「**标准请求无法复用 `2h`/`8h` 后台请求创建的 prompt 缓存条目，即使提示完全相同**」——**把请求切到后台窗口，等于用缓存命中率换折扣，必须一起算账。** 另外别忘了后台模式「**即使 `store: false` 或 ZDR 也会临时存储响应数据**」这条合规成本。

---

## 三、迁移 Checklist

## ✅ Checklist

### 立即可做（5 分钟内）

- [ ] 明确需要哪些内置或自定义工具能力。
- [ ] 自定义函数的执行、授权和结果回传由应用负责。
- [ ] 旧调用与新调用在同一评测集上比较行为。
- [ ] 记录 API、模型、工具 Schema 和成本变化。
- [ ] **写下一句判据**："我这个场景到底需不需要服务端状态、内置工具、多轮 Items？"——三个都不需要，**就别为迁移而迁移**。

### 本周实践

- [ ] 迁移一个用户流：改端点 → 改请求体（`input`/`output` Items）→ 改输出解析 → 改流式消费者按事件 `type` 分支。
- [ ] **逐条对照官方常见迁移错误清单自查**：有没有还在读 `choices[0].message.content`？有没有把 `output` 条目一律当 message？有没有丢 `reasoning` / `function_call` / `function_call_output` Item？有没有不带 `call_id` 就发结果？
- [ ] **确定状态策略**（手工回放 / `previous_response_id` / Conversations API），并把规则**常驻规则放 `developer` 消息、单轮指令放 `instructions`** 落实到位。
- [ ] **检查函数定义**：`strict` 是否符合预期（Responses 省略 `strict` 会尝试严格模式，**不兼容时静默回退为 `strict: false`**）；**校验返回的工具定义里 `strict` 的实际值**。
- [ ] **把结构化输出从 `response_format` 迁到 `text.format`**，并确认没有把"能输出 JSON"当成迁移理由。
- [ ] 确认合规口径：是否触发 ZDR 约束？是否用了后台模式（**后台模式会临时存储数据**）？

### 进阶挑战

- [ ] **为工具执行加幂等与确认**：写操作走 `call_id` 关联 + 幂等键 + 超时控制；**这与本库 [39｜MCP 与 Function Calling](./39-MCP%20和%20Function%20Calling%20有什么区别？工具调用链路一次讲清楚.md) 的"执行层校验"是同一件事**。
- [ ] **接入可观测性**：默认开启的 tracing 会把 LLM 输入输出、函数输入输出写进 span——**官方明确 `trace_include_sensitive_data` 默认为 `True`**，敏感场景必须显式关闭；**注意 ZDR 组织无法使用 tracing**。
- [ ] **实现 webhook 去重与防串号**：用 `webhook-id` 头去重，并**校验 `event.data.id` 等于你保存的 response ID** 后再处理。
- [ ] **量化缓存收益**：记录迁移前后**缓存命中率、输入 token 总量、端到端延迟**三项，验证"40%–80% 缓存利用率提升"在你自己流量上到底兑现了多少。
- [ ] **固定基座模型做 A/B**：把模型版本、提示模板、评测集三者一起冻结，否则分不清是接口升级还是模型换代带来的收益。

---

## 📚 来源与边界

### 原始来源（原稿保留）

- 对应[原始材料](../origanl/45-Agent%20时代为什么需要%20Responses%20API？三大区别讲清楚.md) —— 本文的论点骨架来自原稿；原文主张**保留不动**。
- 原稿「Responses API 提供更适合工具和多模态任务的类型化 `input`/`output`、可选的服务端会话衔接和 OpenAI 内置工具」「自定义函数仍由你的应用执行，不能认为把函数声明放进请求后服务端就会替你完成业务动作」「Responses 可用 `previous_response_id` 衔接，也可由应用自行传回历史 Items，或使用 Conversations API」「`previous_response_id` 不代表历史上下文自动免费，应按实际账单与 token 用量评估」「顶层 `instructions` 需在后续请求中重新提供」「Chat Completions 也支持函数调用，差异不能概括成『旧接口不能做 Agent』」「结构化输出不是 Responses 独有能力，不应以『必须输出 JSON』为唯一迁移理由」「选择 API 看任务需要，不把模型返回的函数调用当作已执行的业务结果」等判断，本次富化把它们**锚定到 OpenAI 官方文档原文上**，并补上 2026 年的时效性事实。

### 一手权威源（本次富化补充，均为实际访问）

**核心 6 条**

1. [OpenAI 官方开发者文档：Migrate to the Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses) —— **厂商官方文档**：支撑「**Chat Completions 仍然受支持，但 Responses 推荐用于所有新项目**」「**使用推理模型时 SWE-bench 提升 3%（内部评测）**」「**缓存利用率提升 40%–80%（内部测试）**」「**agentic loop 默认开启，一次请求内可调用多个工具**」「**用 `store: true` 保持轮次间状态**」「**Messages ↔ Items 对照表、`developer` 消息用于常驻规则、顶层 `instructions` 用于单轮指引**」「**即使使用 `previous_response_id`，链中所有前序输入 token 仍按输入 token 计费**」「**Chat Completions 函数默认非严格，Responses 省略 `strict` 会尝试严格模式，不兼容时回退并返回 `strict: false`**」「**结构化输出从 `response_format` 迁到 `text.format`**」「**流式改为类型化 SSE 事件**」「**官方列出的七类常见迁移错误**」「**Assistants API 已于 2026-08-26 正式下线**」——**本文 Q1/Q2/Q5 与误区一、误区二的核心依据**。
2. [OpenAI 官方开发者文档：Function calling](https://developers.openai.com/api/docs/guides/function-calling) —— **厂商官方文档**：支撑「**函数定义由 JSON Schema 定义，让模型把数据传给应用，由你的代码执行动作**」「**工具调用输出应包含对具体调用的引用（`call_id`）**」「**五步工具调用流程，第三步是在应用侧执行代码**」「**在 Chat Completions 中你无法原生使用 OpenAI 托管的工具，必须自己写集成**」「**GPT-6 Astra 和 GPT-6.1 Sol 的工具调用要求使用 Responses API**」「**只有 `gpt-5.4` 及更新模型支持 `tool_search`，可延迟加载少用工具**」——**本文 Q3 与误区三的直接依据**。
3. [OpenAI 官方开发者文档：Conversation state](https://developers.openai.com/api/docs/guides/conversation-state) —— **厂商官方文档**：支撑「**每次文本生成请求本身是独立、无状态的，多轮靠追加消息实现**」「**手工分享上下文要把上一次响应的 output 作为 input 回传**」「**无状态推理模型请求要保留响应 `output` 数组中的每一个 Item（Responses 默认返回加密推理项），完整回放才能保持推理项与 `phase` 值完整**」「**支持 `reasoning.context: "all_turns"` 把前几轮推理渲染进下一次采样**」——**本文 Q2 与误区二"规则放哪儿"的依据**。
4. [OpenAI 官方开发者文档：Background mode](https://developers.openai.com/api/docs/guides/background) —— **厂商官方文档**：支撑「**完成窗口 `soonest`（默认）/ `2h`（低 30%）/ `8h`（低 40%）**」「**后台模式即使 `store: false` 或 ZDR 也会临时存储响应数据，并静态加密**」「**用 `webhook-id` 头去重投递，并确认 `event.data.id` 与保存的 response ID 一致**」「**`2h`/`8h` 请求与 Batch API 共享 Batch/Background 速率限制**」「**标准请求无法复用 `2h`/`8h` 后台请求创建的 prompt 缓存条目**」「**取消是幂等的**」「**`queued`/`in_progress` 时继续轮询**」「**流中断可用 `sequence_number` + `starting_after` 续传**」——**本文 Q4 与误区四的依据**。
5. [OpenAI 官方开发者文档：Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) —— **厂商官方文档**：支撑「**推理模型在 Responses API 上表现更好**」「**函数调用请用 Responses API，Chat Completions 不支持 GPT-6 Astra 或 GPT-6.1 Sol 的函数调用**」「**`reasoning.effort` 取值 none/minimal/low/medium/high/xhigh/max，且部分模型拒绝 `none`（会返回 HTTP 400）**」「**推理 token 虽不可见，但占上下文窗口并按输出 token 计费**」「**触达 `max_output_tokens` 时响应 `status` 为 `incomplete`，官方建议起步为推理与输出预留至少 25,000 token**」——**本文 Q1 与"上下文预算"这一节的依据**。
6. [OpenAI 官方开发者文档：Deprecations（弃用时间表）](https://developers.openai.com/api/docs/deprecations) —— **厂商官方文档**：支撑「**`/v1/prompts` 与可复用 prompt 对象、Evals 面板/API/graders、Agent Builder 均于 2026-11-30 关停（Evals 为只读）**」「**自助微调任务创建收紧至 2026-12-15**」「**`gpt-4.1-nano` 已于 2026-10-23 关停，`gpt-4.1`/`gpt-4.1-mini`/`gpt-4o` 于 2027-01-14 弃用**」「**`/v1/chat/completions` 在表中没有任何关停日期**」——**本文误区一与 Q5"固定模型版本做 A/B"的时效性依据**。

**补充来源（正文中已就地引用）**

- [OpenAI Agents SDK 官方文档：Tracing](https://openai.github.io/openai-agents-python/tracing/) —— 官方文档：支撑「**Tracing 默认开启**」「**`generation_span()` 存 LLM 生成输入输出、`function_span()` 存函数调用输入输出，可能含敏感数据**」「**`RunConfig.trace_include_sensitive_data` 默认为 `True`，可用环境变量 `OPENAI_AGENTS_TRACE_INCLUDE_SENSITIVE_DATA` 或 `OPENAI_AGENTS_DISABLE_TRACING` 调整**」「**ZDR 组织无法使用 tracing**」——**本文进阶 Checklist 的可观测性依据**。
- [OpenAI Agents SDK 官方文档首页：Agents SDK or Responses API?](https://openai.github.io/openai-agents-python/) —— 官方文档：支撑「**想自己掌控循环、工具分发与状态管理，或工作流短命只求返回模型响应 → 直接用 Responses API**」「**希望运行时管理轮次、工具执行、护栏、handoff 或会话，或 Agent 要产出制品、跨多步协同 → 用 Agents SDK**」「**很多应用两者混用：托管工作流用 SDK，低层路径直接调 Responses API**」——**本文"选型看边界而不是看新旧"这一判断的第二来源**。
- [Anthropic 官方工程博客：Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) —— 厂商官方博客：支撑「**最成功的实现用的是简单、可组合的模式，而不是复杂框架**」「**Workflows 是 LLM 与工具通过预定义代码路径编排；Agents 是 LLM 动态决定自己的流程与工具使用**」——**本文"不要为框架而框架"的通用判据**。
- 本库同题各篇：**[39｜MCP 与 Function Calling](./39-MCP%20和%20Function%20Calling%20有什么区别？工具调用链路一次讲清楚.md)**（工具调用链路与执行层职责）、**[26｜多 Agent 缓存复用](./26-多Agent缓存复用：KV前缀与结果缓存要分清.md)**（前缀与缓存命中）、**[30｜Skill 渐进加载](./30-Skill%20怎么复用？目录结构与渐进加载讲清楚.md)**（工具定义也是上下文成本）、**[43｜从 0 落地智能体项目](./43-AI面试总翻车？从0落地智能体项目.md)**（最小可交付与证据准备）、**[183｜Agent 评测别被单一成功率指标坑了](./183-Agent评测：别被单一成功率指标坑了.md)**（评测口径设计）。

### 结论的规范性质说明

- **厂商官方文档中的硬性事实（可引用）**：Responses 的定位与"推荐用于所有新项目"、**SWE-bench 提升 3%** 与 **缓存利用率提升 40%–80%**（**注意官方原文标注为内部评测/内部测试**）、内置工具清单、**`previous_response_id` 不免前序 token 费用**、`developer` 消息 vs 顶层 `instructions` 的继承规则、`store: false` 与加密推理项、**Responses 省略 `strict` 会尝试严格模式且可能静默回退**、`text.format` 取代 `response_format`、类型化流式事件名、**Chat Completions 不支持 GPT-6 Astra / GPT-6.1 Sol 的函数调用**、**`tool_search` 仅 `gpt-5.4` 及更新模型支持**、后台完成窗口与折扣档位、**后台模式会临时存储数据**、**webhook 用 `webhook-id` 去重并校验 `event.data.id`**、**取消幂等**、**`2h`/`8h` 与 Batch 共用限流**、**标准请求不复用后台窗口创建的 prompt 缓存**、**Assistants API 于 2026-08-26 下线**、**2026 年的弃用与关停日期表**、**tracing 默认开启且 `trace_include_sensitive_data` 默认 True、ZDR 组织不可用 tracing**。
- **社区共识框架（非强制规范）**："Responses 是 Agent 的默认入口""工具定义属于上下文成本""`call_id` 是配对键"等，属于**行业通行实践共识**——本文给出官方文档支撑句，**不把某一家厂商的实现细节当行业标准**。
- **本库作者的归纳（非任何来源原话）**："内置工具 = 平台代跑 / 自定义函数 = 你代跑"这一对照说法、"省传输不省账单"的概括、"静默回退要检查返回的 `strict`"的提醒、"把请求切到后台窗口等于用缓存命中率换折扣"的推论、"固定模型版本做 A/B 否则分不清接口升级与模型换代"的方法论提醒等，为**本库基于上述文档的工程化提炼**。
- **不确定项 / 引用注意**：
  - **百分比是官方内部评测口径**——SWE-bench 的 3%、缓存利用率的 40%–80% **都不是你业务上的保证**；本文引用时已标明"内部评测/内部测试"，**不要改写成"Responses 能提升 3% 准确率"这类绝对表述**。
  - **折扣窗口是 Beta 且有模型与处理档位限制**——`2h`/`8h` 折扣需 Standard 处理（`service_tier: default`），用 `auto` 时**只有 API 选中 Standard 才算**；**公测模型清单与适用性请以官方 background 文档现况为准**。
  - **模型与端点的时间敏感项请现查官方弃用表**：本文记录的截止点是 **2026-11-28**；**Assistants API 已下线、Evals 与 Agent Builder 于 2026-11-30 关停、自助微调任务创建收紧至 2026-12-15、多个 4.x/4.1 基座在 2026-10 至 2027-01 陆续关停**——**引用前请以官方 [deprecations 页面](https://developers.openai.com/api/docs/deprecations) 为准**。
  - **`/v1/chat/completions` 目前没有公布关停日期**——本文只说"官方推荐用于新项目"，**不要写成"即将废弃"**。
  - **本文未给出任何"迁移能省 X% 成本"或"迁移需 N 人日"的数字**——**这类数字缺可核查依据，本次富化继续保留不写的处理**。

---

## 四、总结（一句话带走）

## 💡 一句话带走

> **选择 API 看任务需要，不把模型返回的函数调用当作已执行的业务结果。**
