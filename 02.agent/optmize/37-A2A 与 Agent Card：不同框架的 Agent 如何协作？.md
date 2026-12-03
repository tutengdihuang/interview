# 37. A2A 与 Agent Card：不同框架的 Agent 如何协作？

> **场景引入**：主 Agent 想把数据分析交给外部 Agent。仅拿到一个 HTTP 地址，不知道对方能做什么、接受什么格式，也不知道任务是否完成。

> 对应原稿：[37-A2A 与 Agent Card：不同框架的 Agent 如何协作？](../origanl/37-A2A 与 Agent Card：不同框架的 Agent 如何协作？.md)。协议细节以 [A2A 官方规范](https://a2a-protocol.org/v1.0.1/specification/)为准。

---

## 🎯 一句话定位

**跨框架协作要解决三件事：发现对方能做什么、按共同格式交付任务、持续跟踪任务状态。** A2A 提供互操作约定，Agent Card 描述能力与连接方式；身份认证、授权和信任校验仍要按部署环境正确实现。

---

## 💎 核心要点概览

| 环节 | 需要解决的问题 |
| --- | --- |
| 发现 | Agent Card 描述能力、入口与交互方式 |
| 委托 | 按协议提交任务和必要输入 |
| 跟踪 | 查询进行中、完成、失败等状态 |
| 信任 | 身份、权限和敏感数据范围独立校验 |

---

## 🚀 核心总结

> **A2A 让 Agent 能按共同协议交接任务，不能替业务自动建立信任。**

---

## 一、用“跨公司外包任务”理解

主 Agent 想把数据分析交给另一个团队的 Agent。它需要先看对方的“服务名片”，知道能否做分析、接受什么格式、在哪里接入；之后给任务编号，等待进行中、完成或失败的状态；最后检查结果。只知道一个 HTTP 地址，远远不够。

```mermaid
flowchart TB
    A[获取对方的 Agent Card]
    B[核对能力、接口与安全要求]
    C[完成身份认证和授权]
    D[发送带任务标识的请求]
    E[轮询、订阅或接收状态更新]
    F[验收结果并保存追踪记录]
    A --> B --> C --> D --> E --> F
```

A2A 的任务可以异步执行；返回 Task 后，客户端可按服务支持的方式获取后续状态。官方规范还要求客户端根据 Agent Card 声明的可选能力判断是否能使用流式更新等功能。

## 二、Agent Card 的信任边界

原稿把“签名卡片”写成必备条件，这过于绝对。A2A 规范讨论了 Agent Card 签名机制，但不意味着每张卡都默认必须签名。跨组织使用时应验证服务来源，并按实际安全策略使用认证、授权与必要的签名或可信分发渠道。**卡片内容可读，不等于发布者可信；能访问服务，也不等于有权执行敏感任务。**

## 三、与 MCP 的分工

A2A 聚焦 Agent 之间的任务交付和状态跟踪；MCP 常用于客户端接入工具、资源与提示。两种协议可以同时出现在一个系统里：主 Agent 通过 A2A 委托分析，远端 Agent 再通过 MCP 使用自己获准的工具。

## 四、面试口述版

> 不同框架的 Agent 可以通过共同的 A2A 协议协作。调用方先获取 Agent Card，了解能力、接口和安全要求，再认证授权、提交任务并用任务 ID 跟踪状态。跨组织时还要校验服务身份、数据权限和结果来源。Agent Card 签名是可用于增强信任的机制，不能简单说所有卡片都必须签名；互操作协议也不自动解决业务授权。

**自测：**为什么拿到 Agent Card 还不能直接发送敏感数据？远端任务需要十分钟，调用方应如何跟踪？

**一句话带走：协作协议让 Agent 说同一种任务语言，信任和授权仍须认真建立。**

---

## 五、落地 Checklist

- [ ] 核对远端 Agent 的能力、入口、版本与身份。
- [ ] 委托任务只携带完成该任务所需的数据。
- [ ] 长任务有状态查询、取消与超时处理。
- [ ] 结果进入本地业务流程前再次校验。

### 立即可做（5 分钟内）

- [ ] 拉一张远端 Agent Card 下来，对着看三件事：**入口在哪（`supportedInterfaces[].url`）、用哪种绑定（`protocolBinding`）、协议版本（`protocolVersion`）**。三者对不上就别急着发请求。
- [ ] 检查客户端的卡片获取逻辑：**先按 `supportedInterfaces` 挑一个自己支持的绑定**，不要默认拿第一条的 URL 就发——官方明确要求"若没有任何一条同时匹配，就停下来报不兼容，而不是硬发请求"。
- [ ] 确认卡片里的 `securitySchemes` / `securityRequirements` 已经被读懂并用上：**读懂卡片 ≠ 拿到授权**，凭证要走带外（out-of-band）获取。
- [ ] 给长任务定一条跟踪路径：轮询 `Get Task`、还是订阅 `Subscribe to Task`、还是配 push notification webhook——**先定一条，别三条都留**。
- [ ] 在卡片被信任之前，确认它来自**你信任的通道**（域名、注册表还是直接配置），而不是"谁给的链接就用谁的"。

### 本周实践

- [ ] 用**最小卡片**跑通一次端到端：`name` / `description` / `version` / `supportedInterfaces` / `capabilities` / `defaultInputModes` / `defaultOutputModes` / `skills` 这 8 个是 v1.0 的必填字段，**缺一个就不合规**——把它做成 CI 里的校验项。
- [ ] 给每个 skill 补齐 `id` / `name` / `description` / `tags`，并按需加 `examples`、`inputModes`、`outputModes`：**tags 是注册表检索的依据**，写空了等于这个 Agent 在目录里搜不到。
- [ ] 实现**接口选择逻辑**：一张卡可能同时暴露 JSONRPC 与 GRPC，客户端要按自己支持的绑定和协议版本选，并**连同该条目的 URL 和 tenant 一起取用**。
- [ ] 把任务状态处理写成**显式分支**：`TASK_STATE_SUBMITTED` / `WORKING` 是进行中，`INPUT_REQUIRED` / `AUTH_REQUIRED` 是**被卡住等你**，`COMPLETED` / `FAILED` / `CANCELED` / `REJECTED` 是终态——**终态不可重启**，后续动作要另起任务。
- [ ] 给卡片端点加上 `Cache-Control` 与 `ETag`：卡片很少变，客户端应该用条件请求（`If-None-Match`）而不是每次全量重拉。

### 进阶挑战

- [ ] 实现**签名校验闭环**：如果你的组织要求卡片签名，就按 **RFC 8785 规范化 → JWS 签名（RFC 7515）→ 客户端验至少一个签名**的完整流程做，并处理**密钥轮换**（`signatures` 可以有多条）和**过期/吊销密钥不得使用**。
- [ ] 接入 **Extended Agent Card**：让公开卡片保持最小，通过 `capabilities.extendedAgentCard` + `GetExtendedAgentCard` 在**认证会话内**取更完整的卡片，客户端**应当用它替换掉缓存的公开卡片**——这是"公开信息 vs 内部能力"分离的标准做法。
- [ ] 给**注册表选择性披露**做实验：注册表按客户端身份返回不同的卡片，验证"同一个 Agent 对不同调用方暴露不同技能与入口"这条链路能跑通。
- [ ] 做一次**协议版本协商演练**：远端同时暴露 `protocolVersion` 为 1.0 与其它版本的多个接口，验证你的客户端**按接口选版本**而不是按卡片顶层选版本。

## 六、总结（一句话带走）

> **能互通不等于可完全信任；协议、权限和验收要一起设计。**

---

## 🔍 深度追问

1. **Agent Card 到底有哪些必填字段？漏一个会怎样？**
   → 要点：**v1.0 的必填字段一共 8 个**：`name`、`description`、`version`、`supportedInterfaces`、`capabilities`、`defaultInputModes`、`defaultOutputModes`、`skills`。**可选项**包括 `provider`、`documentationUrl`、`iconUrl`、`securitySchemes`、`securityRequirements`、`signatures`。**为什么必填 `supportedInterfaces` 而不是 `url`**：v1.0 把原来的 `preferredTransport` 与 `additionalInterfaces` 合并成了 `supportedInterfaces[]` 数组，主端点现在是 `supportedInterfaces[0].url`，每条接口自带 `url` + `protocolBinding` + `protocolVersion`。**漏字段的后果不是"少点信息"，而是"没法握手"**——客户端拿不到入口、拿不到媒体类型，就只能报不兼容。

2. **客户端拿到卡片，怎么决定用哪个接口？**
   → 要点：**按"自己支持的绑定 + 自己支持的协议版本"筛，筛不出来就停**。官方 Agent Card 文档举了个很具体的例子：如果第一条接口是 GRPC、第二条是 JSONRPC，那么**只支持 JSONRPC 的客户端只能选第二条**，而且必须**同时满足该条目的协议版本**；如果没有任何一条同时匹配，就**停下来报告接口不兼容，而不是发送请求**。**还有一个容易漏的细节**：URL 和 tenant 必须**从选中的那一条接口里取**，不能"抄首选接口的 URL 再改传输方式"。官方文档专门把这个错误模式点名了。

3. **卡片能不能只靠一个 URL 拿到？三种发现方式各自的代价是什么？"
   → 要点：**规范列了三种来源**：① **Well-known URI**——`https://{server_domain}/.well-known/agent-card.json`，遵循 RFC 8615，适合公开 Agent 或域内可控的发现；② **注册表 / 目录**——按 skill、tag 等条件检索，适合企业内治理与公共市场，**但当前 A2A 规范并没有规定标准注册表 API**；③ **直接配置**——客户端预置卡片 URL 或内容本身，适合紧耦合与开发期，代价是对动态发现不友好、卡片一变就得重配客户端。**安全上有个明确警告**：卡片里可能含内部受限 Agent 的 URL 和敏感技能描述，**任何含敏感数据的卡片都必须用认证与授权保护**；官方强烈建议**使用带外动态凭证，而不是把静态密钥写进卡片**。

4. **任务状态有哪几种？`input-required` 和 `failed` 是一回事吗？"
   → 要点：**完全不是一回事，这是任务跟踪最容易写错的地方**。A2A v1.0 里任务处于八个状态之一：`TASK_STATE_SUBMITTED`（已提交并被确认）、`TASK_STATE_WORKING`（处理中）、`TASK_STATE_INPUT_REQUIRED`（**需要更多输入**）、`TASK_STATE_AUTH_REQUIRED`（**需要认证**）——这两个属于 **Interrupted（被打断）**；`TASK_STATE_COMPLETED`、`TASK_STATE_FAILED`、`TASK_STATE_CANCELED`、`TASK_STATE_REJECTED` 属于 **Terminal（终态）**。另有 `TASK_STATE_UNSPECIFIED` 表示状态未知，**不属于正常生命周期**。**规则**：任务一旦进入终态**不能重启**；要修改或追加，就**在同一个 `contextId` 下另起一个新任务**；向终态任务再发消息会返回 `UnsupportedOperationError`。

5. **客户端要拿到长任务的结果，该怎么交互？**
   → 要点：**三种机制，规范都支持，用途不同**。① **Request/Response（轮询）**——发请求、拿响应，长任务靠周期性轮询服务器；② **SSE 流式**——客户端打开 HTTP 连接，接收实时增量结果或状态更新；③ **Push 通知**——服务器在任务有重要更新时调用客户端提供的 webhook，适合超长任务或已断连的客户端。**关键细节**：v1.0 把 `tasks/resubscribe` 更名为 **`SubscribeToTask`**，并**明确了流式订阅的生命周期**、**任务到达终态时的流关闭行为**，以及**支持同一任务上的多个并发订阅**。**另一条硬规则**：客户端**不直接创建任务**——它用 `Send Message`（或 `SendStreamingMessage`）发消息，**由 Agent 决定**回一个 `Task` 还是回一条 `Message`；消息里如果带 `taskId`，**必须指向已存在的任务**，否则 Agent 返回 `TaskNotFoundError`。

---

## ⚠️ 常见误区

1. **"拿到 Agent Card 就等于拿到访问权限了。"** 卡片里有 `securitySchemes`（支持五种：**API key、HTTP authentication、OAuth 2.0、OpenID Connect、mTLS**）和 `securityRequirements`（声明客户端必须满足哪些方案与哪些 scope），但**凭证必须带外获取**（典型是走一次 OAuth 2.0 流程），然后**放在协议约定的 HTTP 头里**——**A2A 的凭证不放在协议消息体内**。官方发现文档写得很直白：**任何含敏感数据的卡片都必须有认证与授权机制保护**。**读懂卡片 ≠ 有权调用。**

2. **"Agent Card 必须签名才算合法。"** 原文第二节已经指出这是"过于绝对"的说法，这里再补一条硬事实：**签名在 v1.0 里是"应该"而不是"必须"**——官方文档的措辞是客户端 **SHOULD verify at least one signature before trusting a card**（信任一张卡之前**至少**验一个签名），并且**允许多条签名共存以支持密钥轮换**，**过期或被吊销的密钥 MUST NOT 被使用**。所以正确的说法是：**签名是增强信任的手段，不是接入的前提**；真正该做的是按部署环境组合认证、授权与可信分发渠道。

3. **"卡片就是一张静态 JSON，缓存下来一直用就行。"** 官方文档专门有一节讲**缓存注意事项**：Agent Card 描述的是能力，**通常变化不频繁**（加了技能、改了认证要求才会变），因此应当套用标准 HTTP 缓存——服务端在响应里带 `Cache-Control` 的 `max-age`，并带一个由卡片 `version` 字段或内容哈希派生出来的 **`ETag`**；客户端过期后**用条件请求**（`If-None-Match` / `If-Modified-Since`）而不是无条件全量重拉；服务端没给缓存头时，客户端可以自定一个合理的默认缓存时长。**一句话**：卡片要缓存，但要用**能失效**的方式缓存。

4. **"任务失败了，重试一下就行。"** 要看是哪种"失败"。**终态里有三种失败语义完全不同**：`FAILED` 是执行出错，可以重试；`CANCELED` 是被取消，重试前要先问清为什么被取消；**`REJECTED` 是 Agent 主动决定不做**（在创建时或后续决定），**重试毫无意义**——它不是技术故障，是业务判断。**另外，被打断的两个状态（`INPUT_REQUIRED` / `AUTH_REQUIRED`）根本不是失败**，正确做法是**补齐输入或凭证后，继续推进同一个任务**（带着同一个 `taskId` 和 `contextId` 发新消息）。

---

## 📚 来源与边界

**A 规范 / 官方文档硬性要求**

- [A2A 协议规范 v1.0.1](https://a2a-protocol.org/v1.0.1/specification/) —— 官方规范原文，本篇 Agent Card 与 Task 结论的规范依据：`spec/a2a.proto` 是**唯一权威的规范化定义**，分层为规范化数据模型 / 抽象操作 / 协议绑定；核心操作含 `Get Task`、`List Tasks`、`Cancel Task`、`Subscribe to Task`、`Get Agent Card`；`Get Task` 的 `tenant` 参数**必须与所选 `AgentInterface` 中的 `tenant` 一致**；`List Tasks` 的 `pageSize` **未指定时最多返回 50 条，最小 1、最大 100**；`includeArtifacts` 默认 false，此时 artifacts 字段**必须整个省略**（不能返回空数组或 null）；规范并明确**变更与弃用生命周期**（弃用名不得早于下一个大版本移除）。
- [A2A 官方文档 — What's New in v1.0](https://a2a-protocol.org/v1.0.0/whats-new-v1/) —— 官方版本变更清单，本篇时效更新的主要依据：任务状态枚举改为 `TASK_STATE_` 前缀的 SCREAMING_SNAKE_CASE、**时间戳改为 ISO 8601 UTC 毫秒精度**；`preferredTransport` 与 `additionalInterfaces` 合并为 `supportedInterfaces[]`；**`protocolVersion` 从 AgentCard 下移到各 `AgentInterface`**；`supportsAuthenticatedExtendedCard` 移入 `capabilities.extendedAgentCard`；`agent/getAuthenticatedExtendedCard` 更名 **`GetExtendedAgentCard`**；`tasks/resubscribe` 更名 **`SubscribeToTask`**；消息与流的 `kind` 判别字段**被移除**（改用成员判别）；Agent Card 签名明确采用 **RFC 8785 规范化 + RFC 7515 JWS**。

**B 官方厂商文档**

- [A2A 官方文档 — Agent Card: Structure, Discovery, and Signing](https://agent2agent.info/docs/concepts/agentcard/) —— 官方概念页，本篇 Agent Card 字段与签名的直接来源：**A2A 服务器 MUST 提供一张 Agent Card**；v1.0 必填 8 字段与可选字段清单；**接口选择规则**（挑不出匹配接口就报告不兼容，且 URL 与 tenant 必须取自选中的条目）；签名流程——**先用 RFC 8785 规范化（规范化前移除持有默认值的字段，但必填或标记为 `optional` 的除外），`signatures` 字段本身不参与签名**，再用 JWS 签名，protected header 至少含 `alg` 与 `kid`、`typ` 应为 `JOSE`，可含 `jku`）。
- [A2A 官方文档 — Agent Discovery in A2A](https://a2a-protocol.org/latest/topics/agent-discovery/) —— 官方发现页，本篇三种发现方式与缓存建议的来源：Well-known URI（`https://{agent-server-domain}/.well-known/agent-card.json`，遵循 RFC 8615）、Curated Registries（**规范目前不规定标准注册表 API**）、Direct Configuration；以及**保护机制**（认证的扩展卡片、mTLS / 网络限制 / OAuth 2.0 保护卡片端点、注册表选择性披露）与**缓存建议**（`Cache-Control` + `ETag` + 条件请求）。
- [A2A 官方文档 — Core Concepts and Components](https://a2a-protocol.org/latest/topics/key-concepts/) —— 官方概念页，本篇交互机制与数据对象的来源：Agent Card / Task / Message / Part / Artifact 五个基本元素的定义；**Part 必须且只能包含 `text`、`raw`（内联二进制）、`url`、`data` 四者之一**，可附带 `mediaType`、`filename`、`metadata`；Artifact 有唯一 `artifactId`、可读名称与一个或多个 Part；三种交互机制（Request/Response 轮询、SSE 流式、Push 通知）；`contextId` 由服务器生成，用于归组相关 Task 并跨交互携带上下文；**凭证通常通过 HTTP 头传递，与 A2A 协议消息分离**。
- [A2A 官方社区文档 — Task: Lifecycle, States, and Operations](https://agent2agent.info/docs/concepts/task/) —— 官方任务页，本篇状态机结论的来源：八个状态及 Active / Interrupted / Terminal 分类；**终态不可重启，后续动作在同 `contextId` 下另起新任务**；**客户端不直接创建任务**，而是发消息由 Agent 决定回 Task 还是回 Message；消息带 `taskId` 必须指向已存在任务，否则返回 `TaskNotFoundError`。

**C 工程共识**

- "卡片校验做成 CI 项""接口选择逻辑抽成公共组件""终态与被打断状态分别处理""按能力边界决定是否引入 A2A"属于**工程共识**：规范规定了字段与语义，但没有规定你的工程该怎么做。

**D 本库归纳**

- 本文把 Agent Card 的使用整理成"**取卡 → 选接口 → 备凭证 → 交任务 → 跟状态 → 验收**"六步链路，属于**本库归纳**的讲解顺序；官方文档是按字段与章节组织的，没有这条叙事线。

---

## ⚠️ 时效更新（2026-11）

- **原文引用的规范地址仍在，但 A2A 已经进入 v1.x 并有官方 v1.0 变更清单可对照。** 原文用的 `a2a-protocol.org/v1.0.1/specification/` 有效；官方文档站 `a2a-protocol.org/latest/` 的规范页显示**最新发布版本为 1.0.0**（另有 0.3.0 / 0.2.6 / 0.1.0 等历史版本，变更见 GitHub Releases）。**A2A v1.0.0 发布于 2026-03-12，v1.0.1 是 2026-05-28 的 bug-fix 版本**；协议版本**只按 `Major.Minor` 标识**，补丁版本不影响兼容性。**项目归属也可以答**：A2A 由 Google 发起并捐赠给 Linux Foundation，现为 **Agentic AI Foundation（AAIF）** 下的 Growth Stage 项目，由技术指导委员会（TSC）维护，Apache 2.0 许可。

- **v1.0 有一批会打断旧实现的破坏性变更，接入前必须核对对方版本。** 最容易踩的四个：① 任务状态枚举从小写改为 **`TASK_STATE_` 前缀**（`"submitted"` → `"TASK_STATE_SUBMITTED"`），**解析器不兼容会直接全量失败**；② **`preferredTransport` / `additionalInterfaces` 合并为 `supportedInterfaces[]`**，主端点挪到了 `supportedInterfaces[0].url`；③ **`protocolVersion` 从卡片顶层下移到每个 `AgentInterface`**——这其实正是"一个 Agent 可以同时支持多个协议版本"的实现方式；④ 消息与流的 **`kind` 判别字段被移除**，改用成员判别。原文第一句"官方规范还要求客户端根据 Agent Card 声明的可选能力判断是否能使用流式更新等功能"——**这句话依然成立，而且现在有更硬的依据**：`capabilities` 里的 `streaming`、`pushNotifications`、`extendedAgentCard` 就是这些开关。

- **签名的技术细节被官方明确下来了，可以照着实现。** v1.0 把 Agent Card 签名的规范化写清楚了：**RFC 8785（JSON Canonicalization Scheme）+ RFC 7515（JWS）**；规范化前**要先移除持有默认值的字段**（必填或标记 `optional` 的除外），并且 **`signatures` 字段本身不参与签名内容**；每条签名含 base64url 的 `protected` 与 `signature`、可选的 unprotected `header`，protected header **至少要有 `alg` 和 `kid`**、`typ` 应为 `JOSE`，可含 `jku`。客户端 **SHOULD 验至少一个签名**，支持**多签名并存以做密钥轮换**，**过期或被吊销的密钥 MUST NOT 使用**。这让原文第二节"签名机制不意味着每张卡都必须签名"的判断更站得住——**它是可选项，但一旦要做就有明确规范可循。**

- **发现与缓存这两块，官方补了工程细节。** ① **注册表仍没有标准 API**：官方文档明确写 "The current A2A specification does not prescribe a standard API for curated registries"——**所以做企业级发现，要么接受自建目录，要么等规范补齐**，别在面试里说"A2A 定义了注册表接口"。② **卡片缓存**：服务端应带 `Cache-Control` 的 `max-age` 和由 `version` 字段或内容哈希派生的 `ETag`；客户端过期后用 `If-None-Match` / `If-Modified-Since` 做条件请求；没有缓存头时客户端可自定默认时长。**这直接对应原文第五节 Checklist 的第一项"核对远端 Agent 的能力、入口、版本与身份"——核对的前提是你得真的把卡片拉下来并且它没过期。**

- **任务状态的表达在 v1.0 变了，客户端解析代码要改。** 除枚举值改为 `TASK_STATE_` 前缀外，**`timestamp` 现在明确是 ISO 8601 UTC 毫秒精度**（`YYYY-MM-DDTHH:MM:SS.sssZ`）。另外 v1.0 对 `SubscribeToTask` 补了三件事：**流式订阅生命周期的正式规定**、**任务到达终态时的流关闭行为**、**支持同一任务上的多个并发订阅**——原文"轮询、订阅或接收状态更新"里的"订阅"，现在有明确的规范语义可依赖了。

- **跨 Agent 的信任边界，OWASP 2026 版给了更硬的依据。** **LLM03:2026 Excessive Agency**（2025 版排第 6，2026 版升到**第 3**）明确把根因定为 **excessive functionality / excessive permissions / excessive autonomy** 三条，缓解手段里写着 **"Execute tools in user's context"**——在委托式或多 Agent 工作流中**要保留原始用户的上下文与授权范围**，而不是只依赖调用方 Agent 或服务身份自身的权限；另有 **Complete Mediation**（授权写在代码里，**不交给 LLM 判断**）与分级执行（审计 → 告警 → 阻断 → 升级）。**这正好支撑原文第二节的结论**："卡片内容可读，不等于发布者可信；能访问服务，也不等于有权执行敏感任务。"
