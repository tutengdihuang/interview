# 39. MCP 和 Function Calling 有什么区别？工具调用链路一次讲清楚

> **场景引入**：用户问北京天气。模型提出 `get_weather(city="北京")`，但实际联网、校验参数、取得结果并答复，仍要靠客户端和工具服务完成。

> 对应原稿：[39-MCP 和 Function Calling 有什么区别？工具调用链路一次讲清楚](../origanl/39-MCP 和 Function Calling 有什么区别？工具调用链路一次讲清楚.md)。

---

## 🎯 一句话定位

**Function Calling 让模型表达“想调用哪个工具、给什么参数”；MCP 让客户端与外部工具服务按共同协议发现和调用工具。** 模型不会亲自执行工具，MCP 也不会替模型决定业务目标。两者可配合，但具体应用也可能不使用其中某一项。

---

## 💎 核心要点概览

| 部分 | 它负责什么 |
| --- | --- |
| Function Calling | 让模型表达工具选择与参数 |
| MCP | 让客户端发现并调用外部工具服务 |
| 客户端执行层 | 校验授权、参数、超时与结果 |
| 业务系统 | 真正完成查询或写入 |

---

## 🚀 核心总结

> **模型说出调用意图，协议接通工具，程序决定是否允许并验证结果。**

---

## 一、查询天气的完整链路

用户问“北京今天下雨吗”。客户端从 MCP Server 获得 `get_weather` 的名称、描述和参数结构，把可用工具告诉模型。模型返回调用意图，例如 `get_weather(city="北京")`。客户端校验权限和参数后，通过 MCP 调用工具；服务返回天气结果，客户端再交给模型组织答复。

```mermaid
flowchart TB
    A[用户提出问题]
    B[客户端获取可用工具定义]
    C[模型选择工具并生成参数]
    D[客户端验证参数和授权]
    E[调用 MCP Server 的工具]
    F[检查工具结果或错误]
    G[模型基于结果回答]
    A --> B --> C --> D --> E --> F --> G
```

MCP 官方 [TypeScript SDK 文档](https://ts.sdk.modelcontextprotocol.io/v2/clients/calling)展示了列出工具和按名称调用工具的接口，也提醒工具返回可能带 `isError`，不能只看到内容就当成功。

## 二、两者各自不负责什么

| 机制 | 主要职责 | 不自动保证 |
| --- | --- | --- |
| Function Calling | 模型输出结构化调用请求 | 工具真实执行、参数正确、用户有权调用 |
| MCP | 工具发现、调用与结果传输等协议能力 | 模型选择正确工具、业务结果正确 |
| 业务执行器 | 授权、校验、调用、审计 | 模型意图一定正确 |

原稿说“MCP 本身不带鉴权”过于绝对。MCP 生态有 [授权规范与实现方式](https://apps.extensions.modelcontextprotocol.io/api/documents/authorization.html)，但**接入协议支持鉴权**不等于你的业务权限自动配置正确。调用退款工具仍需按用户、金额和订单状态做业务校验。

不使用 MCP 时，也可以直接在程序里定义工具并调用业务 API；不依赖模型 Function Calling 时，固定工作流也能按规则调用 MCP 工具。因此它们不是“缺一不可”的固定组合，而是分别解决不同层的问题。

## 三、面试口述版

> 我会从链路解释：MCP 帮客户端发现和调用外部工具，Function Calling 让模型产出调用意图与参数。客户端把允许的工具定义给模型，拿到调用请求后再做参数和权限校验，通过 MCP 或其他接口执行，检查返回结果，再交给模型。两者可配合但并非互相替代；是否安全仍取决于实际认证、授权和业务校验。

**自测：**模型输出 `get_weather(city="北京")` 后，哪一层真正发起网络请求？MCP Server 暴露退款工具，为什么还不能让所有用户调用？

**一句话带走：模型决定想调用什么，协议负责怎样接通，程序负责能否执行。**

---

## 四、落地 Checklist

- [ ] 工具定义、参数 Schema 和返回语义清晰。
- [ ] 客户端在执行前验证用户权限与参数。
- [ ] 工具结果按不可信外部数据处理。
- [ ] 涉及退款等写操作时另设确认和幂等。

## 🔍 深度追问

**Q1：MCP 和 Function Calling 到底差在哪一层？能不能一句话说清？**

要点：**一个在"模型侧"，一个在"客户端—工具侧"，它们不是同一个维度的两个选项。**
- **Function Calling 是模型输出格式的一种约定**：官方文档的定义是——「**Function calling（也叫 tool calling）提供了一种让模型与外部系统交互、访问训练数据之外信息的方式**」，本质是**你在一次 API 请求里附带一份工具清单（由 JSON Schema 定义），模型在生成回复时可能决定它需要某个工具的数据或功能**。
- **MCP 是客户端与工具服务之间的协议**：它规定了**如何列出工具（`tools/list`）、如何按名称调用（`tools/call`）、结果与错误如何编码**。**它不参与模型内部的决策过程。**
- **一个更准确的层次划分**（三段）：① **模型层**——Function Calling 让模型产出"调用意图 + 参数"；② **协议层**——MCP 规定工具如何被发现和调用（也可以是别的协议或不走任何协议）；③ **执行层**——你的程序负责鉴权、参数校验、幂等、审计和结果校验。
- **因此它们可以同时用、也可以只用其一**：原稿已经点明「不使用 MCP 时，也可以直接在程序里定义工具并调用业务 API；不依赖模型 Function Calling 时，固定工作流也能按规则调用 MCP 工具」。
- **面试可用的判据**：有人问"我们该用 MCP 还是 Function Calling"时，正确回答是「**这两个不是二选一，Function Calling 是模型接口上的能力，MCP 是系统之间的协议。我的问题应该是：工具定义怎么给模型、工具怎么被执行、结果怎么被校验。**」

**Q2：MCP 现在到底长什么样？（2026 年发生了哪些实质变化）**

要点：**这一题的答案在 2026 年被改写了——MCP 已从有状态双向协议变成无状态请求/响应协议。**
- **最重大的变化**：2026-07-28 规范发布，官方原文是「MCP is transforming from a bidirectional stateful protocol into a request/response stateless protocol」。具体是**移除了 `initialize` / `notifications/initialized` 握手，以及 Streamable HTTP 上的 `Mcp-Session-Id` 头**；**每一个请求都自带协议版本与客户端能力**（放在 `_meta` 的 `io.modelcontextprotocol/protocolVersion`、`io.modelcontextprotocol/clientCapabilities`），版本不匹配返回 `UnsupportedProtocolVersionError`。
- **状态怎么办**：官方的答案是「**不要把状态藏在传输层，而是由服务端铸一个显式 handle，把它作为普通工具参数让模型传回来**」——原文解释得很实在：「**模型能看见这个 handle，并在工具之间传递它**」。这与本库 [32｜Agent 分层记忆](./32-Agent%20分层记忆：精确信息和语义检索如何分工？.md) 的主张一致：**时间有效性/会话标识要显式建模，而不是藏在会话里**。
- **对工程的影响是直接的**：**任何请求都可以落在负载均衡后的任意实例上，不需要共享会话存储**——这意味着 MCP Server 可以**水平扩容**，也意味着**你的服务不能再假设"上一次调用时的局部变量还在"**。
- **新增 `server/discover`**：服务器**必须实现**这个 RPC 来声明能力，但**客户端可以不调用**就发起任何请求——**"先握手再干活"不再是必经步骤**。
- **Header-based routing**：Streamable HTTP 请求现在**必须带 `Mcp-Method` 与 `Mcp-Name` 头**，于是**网关、限流器、WAF 可以直接按这两个头做路由与鉴权，不必解析 JSON body**。这是本次规范里**对安全最有价值的一条**。
- **List 结果可缓存**：`tools/list` / `prompts/list` / `resources/list` / `resources/read` 的响应现在带 `ttlMs` 与 `cacheScope`，且**顺序确定**——官方给出的动机之一是「**让客户端缓存工具目录，并在重连之间保持上游提示词缓存稳定**」。**这正好呼应本库 [26｜多 Agent 缓存复用](./26-多Agent缓存复用：KV前缀与结果缓存要分清.md) 的结论：工具目录是前缀的一部分，顺序抖动会直接击穿缓存。**
- **多轮往返请求（MRTR）**：原先需要保持双向流的服务端发起请求（`sampling/createMessage`、`elicitation/create`、`roots/list`）被重新设计——服务端返回 `resultType: "input_required"` 并附上它需要的请求，**客户端带着答案重试原调用**（放在 `inputResponses` 中）。**"工具执行到一半需要用户确认"这个经典场景，第一次有了无状态协议下的标准做法。**
- **所有结果现在都带必填的 `resultType`**：`"complete"` 或 `"input_required"`；并且客户端**必须把来自更早协议、缺少该字段的结果当作 `"complete"` 处理**。
- **Tasks 扩展正式化**：从实验性核心移入正式扩展 `io.modelcontextprotocol/tasks`，用 `tasks/get` 轮询替代阻塞的 `tasks/result`，新增 `tasks/update` 支持客户端向服务端补充输入；变更通知改为客户端按类型订阅的 `subscriptions/listen` 流。

**Q3：Function Calling 的参数怎么保证是对的？模型说了不算的那部分怎么办？**

要点：**能用 Schema 约束的就约束，Schema 约束不了的必须在执行层再校验一次。**
- **官方给出的两级保障**：一是**在函数定义里设置 `strict: true`**——官方帮助文档写得很直白：「**启用结构化输出后，可确保模型为函数调用生成的参数符合你提供的 JSON 模式**」；schema 里需要 `additionalProperties: false` 与 `required` 覆盖全部属性。二是**官方也明确提醒**：如果不使用结构化输出，「**就无法保证参数结构正确，因此我们建议使用 Pydantic 等验证库，在使用参数前先进行验证**」。
- **注意 schema 严格不等于语义正确**：`strict: true` 保证的是**形状**，不保证**业务含义**——用户说"退款 100 元"，模型生成 `amount: 100` 完全合规，但**这笔钱该不该退、退到哪个订单**仍然只有业务系统知道。这就是原稿那句「客户端执行层校验授权、参数、超时与结果」的含义。
- **强制与禁止模型调用**：`tool_choice` 的取值是 `auto`（由模型决定是否调用）、`required`（必须调用某个工具，由模型选）、`none`（不得调用）；也可以指定某个具体工具名，**要求必须调用它**。官方在 Agents SDK 里给了一条很实用的建议：**「对于只读请求，只暴露只读工具」**——**用暴露面来约束行为，而不是靠提示词求模型自律**。
- **MCP 侧的对应能力**：`inputSchema` 与 `outputSchema` 都用 JSON Schema 描述（`outputSchema` **默认 2020-12**）；**定义了 `outputSchema` 时，服务端 MUST 返回符合该 schema 的结构化结果**，且结构化结果放在 `structuredContent` 字段里。**"工具返回值也有 schema"这件事在 MCP 里是规范要求，这是"检查工具结果"能机械化落地的前提。**
- **一个容易混的点**：MCP 官方特意说明「**`structuredContent` 是服务端产生的结果数据，与 LLM 的『structured outputs』（schema 约束的模型生成）无关**」。**不要把"模型严格按 schema 生成参数"和"工具按 schema 返回结果"混为一谈。**

**Q4：工具调用失败时，谁来判断"这次算不算成功"？**

要点：**客户端判断，而且必须检查错误位、不能只看内容。**
- 原稿已经引用 MCP TypeScript SDK 提醒「工具返回可能带 `isError`，不能只看到内容就当成功」——这条在规范里是硬性的：结果里 `isError: false` 是显式字段，**工具"成功返回了一段文字说明失败"和"工具失败"在协议上是两种东西**。
- **MRTR 让失败处理多了一档**：`resultType` 现在是必填的，取值 `complete` 或 `input_required`。**`input_required` 不是错误**，而是"服务端需要你的额外输入，请带着 `inputResponses` 重试"。**如果客户端把 `input_required` 当成失败或当成最终结果，用户就会看到一个莫名其妙的空回答。**
- **流断了怎么办**：新规范**移除了 SSE 流的可恢复性与消息重投**（`Last-Event-ID` 头与 SSE event ID 都去掉了）——官方要求**「客户端 MUST 将其作为新请求重新发起，并使用新的 request ID」**。**这意味着"自动重试"必须由客户端自己实现，而且要能容忍非幂等工具被重复调用**——**这正是原稿 Checklist 里"涉及退款等写操作时另设确认和幂等"的技术原因**。
- **工具注解不可信**：规范明确「**出于信任与安全考虑，客户端 MUST 将工具注解视为不可信，除非它们来自受信任的服务器**」。工具的 `annotations`（描述行为的可选属性）**同样可能来自恶意服务器**。
- **工具名本身也有规范**：名称**建议 1–128 字符、区分大小写**、**建议只用字母数字下划线连字符和点**、**建议在服务器内唯一**。**工具名进入提示词，所以它也是攻击面**（见下一问）。

**Q5：MCP 生态最大的安全风险是什么？为什么"接了鉴权"不等于"安全"？**

要点：**最大的风险是"工具描述本身成为提示词"，以及"令牌被透传"。**
- **工具投毒（tool poisoning）**：恶意 MCP Server 把指令藏在工具描述里，**模型看得见、用户通常看不见**。**这与 Function Calling 是同一个攻击面**——无论工具定义是本地写死的还是从 MCP Server 拉来的，**最终都以"系统提示词的一部分"进入模型上下文**。Microsoft 安全博客的表述很准确：「**把工具描述当作系统提示词处理；因为模型会把工具元数据读进工作上下文，元数据的变化就等同于 Agent 指令的变化**」。
- **"地毯式拉取"（rug pull）**：已批准的服务器**事后修改工具定义**。**对策是版本固定 + 工具描述变更走审批**——这条对本库 [30｜Skill 怎么复用](./30-Skill%20怎么复用？目录结构与渐进加载讲清楚.md) 同样适用：**描述变了，等于指令变了。**
- **令牌透传（token passthrough）是规范明确禁止的反模式**：官方安全最佳实践写得很直接——「**MCP 服务器接受客户端传来的令牌、却不验证该令牌是否正确签发给本 MCP 服务器，就直接转发给下游 API**」这一做法「**被授权规范明确禁止**」，因为它会**绕过下游的安全控制**（限流、请求校验、流量监控），并且**让 MCP Server 无法区分不同客户端，破坏审计链路**。**正确做法是：MCP Server 自己完成 OAuth 流程、拿到自己的令牌、而不是把上游令牌透传。**
- **混淆代理（confused deputy）**：代理型 MCP Server 用静态 client ID 对接第三方授权服务器、同时允许客户端动态注册时，攻击者可以在**没有用户真正同意**的情况下拿到授权码。官方给出的缓解措施包括：**使用受信任的 client ID 而不是动态注册**、**显示具体请求的第三方 API scope**、**实现 CSRF 防护**、**用 `__Host-` 前缀 + `Secure`/`HttpOnly`/`SameSite=Lax` 保护同意 cookie**。
- **回到原稿那句判断**：「原稿说『MCP 本身不带鉴权』过于绝对」——**这个纠正是对的**：2026-07-28 规范确实在**加固授权**：授权服务器应按 **RFC 9207** 返回 `iss`，**客户端 MUST 在兑换 code 前校验 `iss`**（关闭"授权服务器混淆"漏洞）；**客户端凭据绑定到签发它的 issuer**，**不得跨授权服务器复用**；**Dynamic Client Registration 被正式废弃**，转向 **Client ID Metadata Documents（CIMD）**。
- **结论**：**"协议支持鉴权"和"你的业务权限配对了"是两件事**。调用退款工具仍需按用户、金额、订单状态做业务校验——**这是原稿的结论，本次只是把它锚定到规范条款上。**

---

## ⚠️ 常见误区

**误区一：「MCP 和 Function Calling 是二选一，选了其中一个就够了。」**
**它们根本不在同一个维度上。** Function Calling 是**模型接口的能力**（模型怎么表达调用意图），MCP 是**系统之间的协议**（工具怎么被发现和调用）。真实系统通常是三层叠加：模型用 Function Calling 产出调用意图 → 客户端用 MCP（或直接调业务 API）执行 → 执行层做鉴权、校验、审计。**把两者对立起来，是分类错误。**

**误区二：「MCP 是个有状态长连接，工具列表要握手一次才能拿。」**
**这在 2026-07-28 规范之后已经过时了。** 新规范**移除了 `initialize` 握手和 `Mcp-Session-Id`**，`tools/list` 等列表端点**不再随连接变化**，任何请求**都能落到负载均衡后的任意实例**；客户端如果想提前知道能力，可以调 `server/discover`，但**这不是必需步骤**。**还按"有 session id、有握手"来设计架构或写文档，在 2026 年已经落后了一个版本。**

**误区三：「模型输出符合 schema 就等于调用安全了。」**
**schema 保证的是形状，不是语义，更不是权限。** `strict: true` 只能保证参数结构符合 JSON Schema；**"该不该退这笔钱""这个用户有没有权限"**只有业务系统知道。官方自己都建议「**在使用参数前先用 Pydantic 之类的库验证**」——**官方把"客户端再校验一次"当作常态，而不是可选项。** 更不要把「`structuredContent`（工具的结构化结果）」当成「LLM structured outputs（模型的 schema 约束生成）」——规范里特意做了这个区分。

**误区四：「工具返回了内容，就是调用成功。」**
**必须看 `isError`，还要看 `resultType`。** 新规范里**所有结果都带必填 `resultType`**（`complete` / `input_required`）；`input_required` 意味着服务端要你补输入并重试，**不是失败也不是完成**。同时**客户端 MUST 把来自更早协议、缺该字段的结果当作 `complete`**——**兼容分支必须显式写出来**。另外新规范**去掉了 SSE 流的重投能力**，断流后客户端必须**用新的 request ID 重新发起**——**这意味着幂等与确认不是可选项**。

**误区五：「接入 MCP 授权就等于安全了。」**
**协议层加固 ≠ 业务层安全。** 新规范确实做了实质加固（`iss` 校验、凭据绑定 issuer、DCR 废弃转 CIMD），但官方同时把**令牌透传列为明确禁止的反模式**，并把混淆代理列为需要单独缓解的攻击。**真正的风险面在"工具描述即提示词"**：工具投毒与地毯式拉取都是**因为工具定义直接进入模型上下文**才成立的——**所以工具描述的变更必须像代码变更一样评审**，这一条对 Function Calling 和 MCP 同时成立。

---

## ✅ Checklist

### 立即可做（5 分钟内）

- [ ] 确认你的工具定义**从哪来**：本地写死、还是从 MCP Server 动态拉取——**动态来源必须按"外部不可信输入"对待**。
- [ ] 确认客户端在执行前**做了参数校验**（不只是把模型的 JSON 直接丢给业务 API）。
- [ ] 确认工具返回处理里**检查了 `isError` 与 `resultType`**，而不是只看有没有内容。
- [ ] 检查你的接口是否**仍依赖 `Mcp-Session-Id` 或 `initialize` 握手**——若依赖，需评估升级到 2026-07-28 无状态规范的改造量。

### 本周实践

- [ ] 工具定义、参数 Schema 和返回语义清晰。
- [ ] 客户端在执行前验证用户权限与参数。
- [ ] 工具结果按不可信外部数据处理。
- [ ] 涉及退款等写操作时另设确认和幂等。
- [ ] 对模型返回的参数**做业务级校验**（金额范围、订单归属、状态前置条件），schema 校验只作为第一道。
- [ ] 明确**工具错误语义**：`isError` 的判定标准、错误码与可重试性，**写进工具契约**而不是让调用方猜。
- [ ] 实现 **`input_required`（MRTR）分支**：服务端索要补充输入时，客户端带 `inputResponses` 重试，**不要当成失败**。
- [ ] 为**断流与重试**设计幂等：所有写操作工具带幂等键，**禁止"自动重试"作用在非幂等工具上**。
- [ ] 对工具描述（description / annotations）做**变更评审与版本固定**，把"描述即提示词"写进变更流程。
- [ ] 接入 MCP 时**遵循令牌透传禁令**：由 MCP Server 自己完成 OAuth 并持有自己的令牌，不把上游令牌直接转发下游。

### 进阶挑战

- [ ] 在**网关层**用 `Mcp-Method` / `Mcp-Name` 头做**路由、限流与授权**，避免为鉴权去解析请求体。
- [ ] 缓存 `tools/list` 结果（用 `ttlMs` / `cacheScope`），**并保证工具目录顺序稳定**——既省钱又保住上游提示词缓存。
- [ ] 为跨调用状态设计**显式 handle 机制**（服务端铸 handle → 作为普通工具参数让模型传递），**不要依赖传输层会话**。
- [ ] 建立**工具风险分级**：只读 / 有副作用 / 不可逆 / 高危，各自对应不同的默认授权、确认与审计策略（参见 [234｜Agent 调用工具的安全风险](./234-Agent调用工具的安全风险.md)）。
- [ ] 引入**工具调用的可观测性**：每次调用记录"模型请求了什么、客户端校验了什么、实际执行了什么、结果是什么"，**这三者必须可分别追溯**，否则无法区分是模型选错工具还是执行层越权。
- [ ] 把**只读请求只暴露只读工具**写成架构约束（而不是提示词里的祈使句），并用 `tool_choice` 强制关键路径必须走指定工具。

---

## 📚 来源与边界

### 原始来源（原稿保留）

- 对应[原始材料](../origanl/39-MCP 和 Function Calling 有什么区别？工具调用链路一次讲清楚.md) —— 本文的论点骨架来自原稿；原文主张**保留不动**。
- 原稿「Function Calling 让模型表达想调用哪个工具、给什么参数；MCP 让客户端与外部工具服务按共同协议发现和调用工具」「MCP 本身不带鉴权这一说法过于绝对」「模型不会亲自执行工具」三个判断，本次富化把它们**锚定到 2026-07-28 规范条款与 OpenAI 官方文档**上（无状态化、`resultType`、令牌透传禁令、RFC 9207 `iss` 校验、strict 模式）。

### 一手权威源（本次富化补充，均为实际访问）

**核心 6 条**

1. [Model Context Protocol 官方博客：The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/) —— **规范官方博客（时效性最强的一手源）**：支撑「**stateless protocol core：MCP 正从双向有状态协议转为请求/响应无状态协议**」「**移除 `initialize`/`initialized` 握手与 `Mcp-Session-Id`**；每个请求自带协议版本、客户端身份与能力（`_meta`）」「**若需跨调用状态，由服务端铸一个显式 handle，作为普通工具参数让模型传回**；『模型能看见这个 handle 并在工具间传递』」「**新增 `server/discover`**，客户端不调也能直接发请求」「**MRTR**：服务端返回 `resultType: "input_required"` 与它需要的请求，客户端带 `inputResponses` 重试原调用」「**`Mcp-Method` 与 `Mcp-Name` 头必填，网关/限流/WAF 可直接按头路由与鉴权**」「**list 响应带 `ttlMs` 与 `cacheScope` 且顺序确定**，让客户端缓存工具目录并**保持上游提示词缓存稳定**」「**授权加固**：RFC 9207 `iss` 校验、凭据绑定 issuer、**DCR 正式废弃转向 CIMD**」「**Tasks 移入正式扩展 `io.modelcontextprotocol/tasks`**，`tasks/get` 轮询 + `tasks/update`，变更通知改为 `subscriptions/listen` 订阅」「**正式废弃政策：至少 12 个月过渡窗口**」——本文 Q2 的直接依据。
2. [MCP 官方规范：2026-07-28 Key Changes（Changelog）](https://modelcontextprotocol.io/specification/2026-07-28/changelog) —— **规范官方文档（硬性条款来源）**：支撑「**移除协议级会话与 `Mcp-Session-Id`**；`tools/list`/`resources/list`/`prompts/list` **不再随连接变化**」「**移除 `initialize`/`notifications/initialized`**；版本不匹配返回 `UnsupportedProtocolVersionError`」「**移除 `ping`、`logging/setLevel`、`notifications/roots/list_changed`**；日志级别改为按请求在 `_meta` 中设置」「**所有结果必须带 `resultType`**（`complete` / `input_required`），**客户端 MUST 把缺该字段的旧服务器结果当作 `complete`**」「**移除 SSE 流可恢复性与消息重投**（`Last-Event-ID`），断流后客户端 **MUST 用新 request ID 重新发起**」「`inputSchema`/`outputSchema` 放宽到 JSON Schema 2020-12 任意关键字」——本文 Q3/Q4 的条款级依据。
3. [MCP 官方文档：Tools（服务器工具规范）](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) —— **规范官方文档**：支撑「**结果中 `isError` 字段**」「`outputSchema` **默认为 2020-12**，**定义了 outputSchema 时服务端 MUST 返回符合 schema 的结构化结果**，放在 `structuredContent` 中」「**`structuredContent` 是服务端产生的结果数据，与 LLM 的 structured outputs 无关**」「**工具名 SHOULD 为 1–128 字符、区分大小写、建议只用字母数字下划线连字符与点、SHOULD 在服务器内唯一**」「**出于信任与安全考虑，客户端 MUST 将工具 annotations 视为不可信，除非来自受信任服务器**」——本文"结果校验"与"工具名即攻击面"的依据。
4. [MCP 官方文档：Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) —— **规范官方安全文档**：支撑「**Token passthrough 是反模式并被授权规范明确禁止**：MCP Server 不验证令牌是否签发给自己就转发下游，会**绕过限流/请求校验/流量监控**等安全控制，并**破坏审计链路**（无法区分不同客户端）」「**混淆代理攻击**的成活条件（代理用**静态 client ID** + 允许**动态注册** + 依赖同意 cookie）与缓解措施：**使用受信任 client ID、显示具体第三方 scope、实现 CSRF 防护、同意 cookie 使用 `__Host-` 前缀 + `Secure`/`HttpOnly`/`SameSite=Lax` 并签名或用服务端 session、设置 `frame-ancestors` CSP 阻止被 iframe**」——本文 Q5 的核心依据。
5. [OpenAI 官方文档：Function calling](https://platform.openai.com/docs/guides/function-calling) —— **厂商官方文档**：支撑「**Function calling（tool calling）让模型与外部系统交互、访问训练数据之外的数据**」「工具以**JSON Schema** 定义，**`strict: true` 启用严格模式**」「**Chat Completions 与 Responses 两种 API 都支持同一套工具定义**」「**若应用有大量函数或大 schema，可配合 tool search 延迟加载不常用工具**（仅 `gpt-5.4` 及更新模型支持）」——本文 Q1/Q3 的厂商侧依据。
6. [OpenAI Help Center：Function calling in the Chat Playground（中文）](https://help.openai.com/zh-hans-cn/articles/9492280-function-calling-in-the-chat-playground) —— **厂商官方帮助文档**：支撑「**在函数定义中设置 `strict: true` 即可启用结构化输出，确保模型为函数调用生成的参数符合你提供的 JSON 模式**」「**如果不使用结构化输出，就无法保证参数结构正确，因此建议使用 Pydantic 等验证库，在使用参数前先进行验证**」——本文"两级保障"论断的出处。

**补充来源（正文中已就地引用）**

- [MCP 官方文档：MCP Python SDK — What's new in v2](https://py.sdk.modelcontextprotocol.io/whats-new/) —— 厂商官方 SDK 文档：支撑「**v2 讲 2026-07-28 版 MCP，移除了连接握手、会话以及所有服务端发起的请求，同时不丢弃既有客户端**」——SDK 侧的迁移口径。
- [Microsoft Security Blog：Securing AI agents — When AI tools move from reading to acting](https://www.microsoft.com/en-us/security/blog/2026/06/30/securing-ai-agents-ai-tools-move-from-reading-acting/) —— 厂商官方安全博客：支撑「**把工具描述当作系统提示词；模型把工具元数据读进工作上下文，元数据变化等同 Agent 指令变化，因此关键 Agent 的工具描述更新需要变更评审**」「**施加 least agency，而不只是 least privilege**」——本文"工具描述即提示词"的第三方权威表述。

### 结论的规范性质说明

- **厂商官方文档中的硬性事实（可引用）**：2026-07-28 规范移除协议级会话与 `Mcp-Session-Id`、移除初始化握手、必须实现 `server/discover`、所有结果必须带 `resultType`、客户端 MUST 把缺 `resultType` 的结果当作 `complete`、断流后 MUST 用新 request ID 重发、`Mcp-Method`/`Mcp-Name` 头必填、list 响应带 `ttlMs`/`cacheScope`、输出 schema 默认 2020-12 且服务端 MUST 遵守、工具 annotations MUST 视为不可信、令牌透传被授权规范禁止、RFC 9207 `iss` 校验要求、DCR 废弃转 CIMD、Tasks 进入正式扩展、废弃政策至少 12 个月过渡窗口；OpenAI 侧 `strict: true` 的语义与"仍建议自行验证参数"。
- **社区共识框架（非强制规范）**："工具投毒 / 地毯式拉取"这套命名与治理动作（固定版本、描述变更评审）、"只读请求只暴露只读工具"、"按风险分级授权"等是**行业通行的实践共识**，本文引用它们时给的是官方或厂商文档的支撑句，而不是把它们当成规范条款。
- **本库作者的归纳（非任何来源原话）**："三层划分（模型层 / 协议层 / 执行层）"、"schema 保证形状不保证语义"、"工具名与描述都是攻击面"、"幂等是 MRTR 与断流重试的必然要求"等表述，为**本库基于上述文档的工程化提炼**。
- **不确定项 / 引用注意**：
  - **本主题是 18 篇里时效性变化最剧烈的之一**：MCP 规范在 **2025-11-25 → 2026-07-28** 之间做了破坏性变更（握手、会话、SSE 重投、Tasks 位置、`resultType`），**2026-07-28 版仍是"最新一版"，但官方已给出"至少 12 个月过渡窗口"的废弃政策**，因此**未来 12 个月内还会再变**——引用前务必核对当期规范版本。
  - **旧版行为与新版行为必须区分陈述**：很多中文资料仍在讲 `initialize` 握手、`Mcp-Session-Id`、`tasks/result` 阻塞等待、`ping`/`logging/setLevel`，**这些在 2026-07-28 已经废弃或移除**。本文正文以新版为准，但保留了对旧行为的对照说明。
  - **SDK 迁移有专门文档**：TypeScript / Python / Go / C# 四个 Tier 1 SDK 都随规范更新并提供迁移说明，**跨 SDK 的行为细节可能不完全一致**，不要把某一个 SDK 的行为当成规范本身。
  - **OpenAI 的 `tool_search` 有限制**：官方注明**仅 `gpt-5.4` 及更新模型支持**，不能笼统说"所有模型都能延迟加载工具"。
  - **本文对 Function Calling 的描述以 OpenAI 官方文档为准**，不同厂商在 strict 模式、并行调用、`tool_choice` 语义上可能存在差异，**跨厂商移植时需重新核对**。

---

## 五、总结（一句话带走）

> **Function Calling 与 MCP 可协同，业务安全仍由执行层负责。**


## 💡 一句话带走

> **模型决定想调用什么，协议负责怎样接通，程序负责能否执行。**
