# 130. MCP 传输：stdio 还是 Streamable HTTP

> **场景引入**：本地编辑器要启动一个文件工具；团队又想让多个远程客户端共用同一服务。两种部署位置通常对应不同传输选择。

> 对应[原始材料](../origanl/130-MCP开发：stdio和HTTP怎么选.md)。协议版本会变化，部署前以 [MCP SDK 传输文档](https://php.sdk.modelcontextprotocol.io/run/) 为准。

---

## 🎯 一句话定位

本机宿主启动子进程常用 `stdio`，远程共享服务常用 Streamable HTTP；选型还要看安全和运维边界。

## 💎 核心要点概览

| 维度 | stdio | Streamable HTTP |
| --- | --- | --- |
| 部署 | 本地子进程 | 远程独立服务 |
| 通信 | 标准输入输出 | HTTP 请求与响应 |
| 重点 | 进程权限、stdout 纯净 | TLS、鉴权、限流与扩容 |

## 🚀 核心总结

> 先确定工具在哪运行、由谁启动、谁能访问，再选传输。

---

## 一、结论

客户端在本机启动工具子进程，选 `stdio` 往往最简单；多个远程客户端访问同一个服务，选 Streamable HTTP。两者承载同类 MCP 能力，主要差在部署、身份认证、运维和连接生命周期。

```mermaid
flowchart TB
    A[工具部署在哪里?] -->|客户端本机| B[stdio]
    A -->|远程服务器| C[Streamable HTTP]
    B --> D[管理子进程与标准流]
    C --> E[管理认证、网络与扩容]
```

`stdio` 通过标准输入输出交换协议消息，调试日志应走 stderr，避免污染协议流；本地权限由启动进程继承，因此仍要限制文件访问。HTTP 适合远程共享与独立部署，要处理 TLS、鉴权、Origin/Host 校验、限流和可观测。是否有会话、怎样扩容还取决于使用的 MCP 协议版本与 SDK，不应笼统说“HTTP 一定有状态”。

**面试口述：**“本地由宿主启动的工具用 stdio，远程共享服务用 Streamable HTTP。选型看部署与安全边界，HTTP 还要考虑版本兼容、认证和容量。”

**自检：**本地 stdio 服务把调试日志打印到 stdout，会发生什么？

---

## 二、落地 Checklist

- [ ] 明确本地或远程部署及客户端数量。
- [ ] stdio 日志写 stderr，并限制子进程权限。
- [ ] HTTP 配置 TLS、鉴权、Origin/Host 校验和容量监控。

### 立即可做（5 分钟内）

- [ ] 打开 MCP 服务器的启动命令，确认 **stdout 没有被日志污染**——所有调试输出改走 stderr。
- [ ] 在 HTTP 端点前挂一次 `curl -i -X POST`，确认请求里带了 `MCP-Protocol-Version`、`Mcp-Method`、`Mcp-Name` 三个头（缺一个会被服务端按规范拒绝）。
- [ ] 数一下自己的服务有几个客户端会连：只有本机一个 → stdio；超过一个或跨机器 → HTTP。

### 本周实践

- [ ] 给 stdio 服务做一次「异常退出」演练：手动 kill 进程，确认客户端会重启它并且在途请求可以直接重发。
- [ ] 给 HTTP 服务补上 Origin 校验与本地端口只绑 `127.0.0.1`，避免 DNS rebinding 打穿本地服务。
- [ ] 用 `server/discover` 探一次你的服务端，确认它返回的 `supportedVersions` 与你客户端要用的版本对得上。
- [ ] 把「日志打 stdout 就污染协议流」写进团队的 MCP 服务开发规范。

### 进阶挑战

- [ ] 做一个双传输对照实验：同一个工具同时暴露 stdio 与 HTTP，测两者的首字节延迟、错误传播路径和可观测性差异。
- [ ] 压测 HTTP 端点在并发下的表现，特别关注**断流后重发**带来的重复调用（因为 2026-07-28 起断流不可续传）。
- [ ] 给 HTTP 服务做一次「反向代理 + 网关」演练，验证 `Mcp-Method` / `Mcp-Name` 头能在不解析 body 的前提下被网关路由。
- [ ] 把 `x-mcp-header` 用起来：把租户 ID 这类参数映射成 HTTP 头，让下游审计能读到，而不必解析 body。

## 三、总结（一句话带走）

> **传输选择取决于部署与权限边界，不能只看接口写法。**

---

## 🔍 深度追问

1. **同一个工具既要支持本地编辑器，又要支持远程团队调用，你怎么做？**
   → 要点：**核心逻辑与传输解耦**。工具实现写成独立的一份核心库（或同一个容器镜像的两种入口），外面套两层薄壳：`stdio` 壳负责进程生命周期与标准流，HTTP 壳负责认证、路由与限流。**不要写两套业务逻辑**——两份实现迟早会漂移。真正的差别只在外围：stdio 的"会话"就是进程本身，HTTP 的"会话"在 2026-07-28 之后已经不存在了（见「时效更新」）。

2. **为什么 stdio 一定要坚持「stdout 只写协议消息」？**
   → 要点：**stdout 是唯一的协议信道**。规范里写得很硬：服务器 **MUST NOT** 把任何不是合法 MCP 消息的内容写到 stdout。日志、进度条、`print()` 调试、第三方库自带的 banner，只要有一个字节混进去，客户端的按行 JSON 解析就会失败。而且 stdio 的消息是**换行分隔且 MUST NOT 含嵌入换行**，多行日志会直接把一条消息劈成两半。**结论：日志一律走 stderr，且客户端 SHOULD NOT 把 stderr 输出当作错误信号**——服务器写日志不代表出错。

3. **HTTP 端点要暴露给远程客户端，安全上最少做哪几件事？**
   → 要点：**四件套**：① 校验 `Origin` 头，非法就返回 403（防 DNS rebinding）；② 本地运行时只绑 `127.0.0.1` 而不是 `0.0.0.0`；③ 实现真正的鉴权；④ 限制请求体积与并发。规范把 Origin 校验写成 **MUST**，本地绑地址和鉴权写成 **SHOULD**。这四条之外再加一条工程共识：**服务端要在每个请求上重新鉴权**，不要相信客户端在头里自报的租户。

4. **stdio 服务进程崩了，客户端要怎么办？HTTP 断流了又要怎么办？**
   → 要点：**两者都是"重发"，但机制不同**。stdio 进程意外退出时，客户端 **SHOULD** 重启它——因为协议已无状态，在途请求直接丢失、可以对新进程重试；`subscriptions/listen` 这类长连接则需要重新建立。HTTP 侧更狠：**2026-07-28 起断流不可续传**，`Last-Event-ID` 已被移除，客户端 **MUST** 用新的 request ID 重新发起。**这带来一个直接后果：重发必须幂等**（业务维度上用 `task_id + step_id` 之类的键），否则一次网络抖动就变成重复扣款。

5. **为什么 2026 年之后「HTTP 一定有状态」这句话是错的？**
   → 要点：**协议级会话已被彻底移除**。`Mcp-Session-Id` 头没了，Streamable HTTP 的 GET 流端点也没了，列表接口（`tools/list` 等）不再随连接变化。需要跨调用状态的服务，改用**服务器生成的显式 handle**，作为普通工具参数传递。**所以现在的差别不是"stdio 无状态 / HTTP 有状态"，而是"stdio 的生命周期绑定进程，HTTP 的每次请求自带全部上下文"**——两边都是无状态的，只是状态载体不同。

---

## ⚠️ 常见误区

1. **「stdio 简单，HTTP 复杂，所以能选 stdio 就选 stdio。」** 这是把**部署便利**当成了全部成本。stdio 意味着**谁来管理进程生命周期、谁负责升级、谁保证它常驻**；远程场景下你还得自己写一套「拉起子进程 + 转发 stdio」的代理，等于把 HTTP 那套事又干了一遍，还多了一层管道。

2. **「HTTP 有状态，所以适合长任务；stdio 做不了长任务。」** 2026-07-28 起这个前提没了。**协议层没有会话**，长任务靠的是 **Tasks 扩展**（`io.modelcontextprotocol/tasks`）而不是"保持一条连接"。stdio 和 HTTP 在任务能力上是对等的。

3. **「SSE 断线了可以带 `Last-Event-ID` 重连，服务端会把没发完的消息补给你。」** 这个行为**已经被移除**。现在断流 = 在途请求丢失，客户端必须用新 request ID 重发。**照着旧文档写重连逻辑的代码，在新版本上会静默丢消息。**

4. **「开发时把日志打到 stdout，方便调试。」** 调试完忘了改，上线后客户端解析失败，报错信息还会误导人以为是协议版本问题——因为真正的原因是**你的第一行日志把 JSON 解析器干趴了**。

---

## 📚 来源与边界

**A 规范 / 官方文档硬性要求**

- [MCP 2026-07-28 规范 — stdio 传输](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) —— 官方规范原文，明确：**消息按换行分隔且 MUST NOT 含嵌入换行**；服务器 **MUST NOT** 向 stdout 写任何非 MCP 消息；**MAY** 写 UTF-8 日志到 stderr，且客户端 **SHOULD NOT** 把 stderr 输出当作错误信号；取消必须由客户端发 `notifications/cancelled`；进程意外退出后客户端 **SHOULD** 重启它并重试在途请求。
- [MCP 2026-07-28 规范 — Streamable HTTP 传输](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) —— 官方规范原文：**单一 MCP 端点只接受 POST**；每个请求各自一个响应流（JSON 或 request-scoped SSE）；服务器 **MUST** 校验 `Origin` 头否则返回 403，本地运行 **SHOULD** 只绑 `127.0.0.1`，**SHOULD** 实现鉴权；**关闭 SSE 响应流本身即视为取消**；2026-07-28 修订**移除了 GET 流端点与协议级会话**。
- [MCP 2026-07-28 规范 Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) —— 官方变更清单，本次选型结论中"会话已移除""断流不可续传""HTTP+SSE 传输被重新归类为 Deprecated"均出自此处。

**B 官方 SDK / 厂商文档**

- [MCP TypeScript SDK（官方仓库）](https://github.com/modelcontextprotocol/typescript-sdk) —— 官方 SDK 仓库，stdio 与 Streamable HTTP 两种传输在同一套 `Server` / `Client` 上实现，是"传输与业务解耦"最直接的工程参照；Tier 1 SDK（TypeScript / Python / Go / C#）均已支持 2026-07-28 版本。

**C 工程共识**

- "HTTP 侧要按业务维度做幂等键""stdio 侧用进程级沙箱限制文件访问""HTTP 侧把服务做成无状态 + 显式 handle"属于**工程共识**：规范只规定了协议行为，幂等键的具体构造、限流阈值、代理层设计都要按自己的业务定。

**D 本库归纳**

- 本文「先确定工具在哪运行、由谁启动、谁能访问，再选传输」的**选型顺序是本库归纳**，规范没有提供选型算法；把它讲成"规范要求"是不准确的。

---

## ⚠️ 时效更新（2026-11）

- **最大的变化：HTTP 不再有"会话"了。** 2026-07-28 修订移除了协议级会话与 `Mcp-Session-Id` 头，`tools/list` / `resources/list` / `prompts/list` **不再随连接变化**；需要跨调用状态的服务改用**服务器生成的显式 handle**，作为普通工具参数传给客户端。**原文"是否有会话……不应笼统说 HTTP 一定有状态"这句提醒仍然正确，但 2026 年之后可以直接给结论：两种传输在协议层都是无状态的。**

- **stdio 侧新增了一个必做动作：兼容性探测。** 规范建议同时支持新旧版本的客户端，在发送任何其它请求**之前**先用 `server/discover` 探一次：返回 `DiscoverResult` → 服务器是新版；返回 `UnsupportedProtocolVersionError` → 是新版但版本不支持，从它给的 `supportedVersions` 里挑；**返回其它错误或超时 → 才回退到旧的 `initialize` 握手**。而且明确写了：**回退不能绑定某一个错误码**，因为老服务器可能返回 `-32601`、`-32602` 或者干脆不响应。

- **断流不可续传，这是重试逻辑的硬约束。** `Last-Event-ID` 与 SSE 事件 ID 都被移除，断掉的响应流会**丢失在途请求**，客户端 **MUST** 用**新的 request ID** 重新发起。**推论：任何非幂等的工具调用都必须自带业务幂等键**，否则「网络抖动 → 重发 → 重复扣款」是必然事故。

- **Streamable HTTP 新增了两个强制请求头。** 从 2026-07-28 起，POST 请求 **MUST** 带 `MCP-Protocol-Version`（值必须与 body 里 `_meta` 的 `io.modelcontextprotocol/protocolVersion` 一致，否则返回 400 + `HeaderMismatch`）、`Mcp-Method`，且 `tools/call` / `resources/read` / `prompts/get` 还 **MUST** 带 `Mcp-Name`。这让网关和可观测组件**不用解析 body 就能路由**——是这次修订里对运维最友好的改动。同时新增了 `x-mcp-header` 扩展：客户端 **MUST** 支持把工具参数镜像成 `Mcp-Param-{name}` 形式的 HTTP 头。

- **HTTP+SSE 传输被正式标记为 Deprecated。** 它在 `2025-03-26` 就已弃用，2026-07-28 修订按特性生命周期策略重新归类为 Deprecated，官方给出的迁移目标是 Streamable HTTP。**新项目不要再基于 2024-11-05 那套双端点 SSE 写代码了。**

- **取消语义在两种传输下不一样，选型时会影响你的错误处理。** Streamable HTTP 下**关闭 SSE 响应流本身即视为取消**，服务器不需要也不期望收到 `notifications/cancelled`；stdio 因为是单一双向信道、没有"每请求一条流"，**客户端 MUST 发送 `notifications/cancelled`**。此外取消是**协作式**的：服务器确认取消意图，但**没有义务真的停下工作**。
