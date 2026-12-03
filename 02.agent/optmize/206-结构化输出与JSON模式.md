# 206｜结构化输出与 JSON mode 的区别

> **场景引入**：模型给出合法 JSON，却漏了必填字段。能解析不等于符合结构契约，更不等于金额真实。

> 对应[原始材料](../origanl/206-结构化输出与JSON模式.md)。概念以 [OpenAI Structured Outputs 文档](https://developers.openai.com/api/docs/guides/structured-outputs) 为例；其他服务商支持范围需另查。

---

## 🎯 一句话定位

JSON mode 主要保证语法可解析；结构化输出约束字段形状；业务事实仍需服务端校验。

## 💎 核心要点概览

| 层次 | 保证范围 |
| --- | --- |
| JSON mode | 可解析的 JSON |
| Schema 约束 | 字段、类型和枚举 |
| 业务校验 | 金额、权限和真实状态 |

## 🚀 核心总结

> 格式正确只是第一关，业务正确性要查权威系统。

---

## 一、JSON 合法不代表符合业务契约

JSON mode 主要保证可解析为 JSON，但可能缺字段、字段类型不对或枚举值越界。Structured Outputs 用受支持的 JSON Schema 约束结构。两者都不保证字段里的事实真实，也不代替服务端业务校验。

```mermaid
flowchart TB
    A[定义字段、类型和枚举] --> B[选择支持的结构化输出模式]
    B --> C[模型生成或拒绝]
    C --> D[解析并校验 Schema]
    D --> E[校验业务规则和权限]
    E --> F[入库或调用后续流程]
```

例如输出 `{ "amount": 100, "currency": "CNY" }`，Schema 可保证 `amount` 是数字、`currency` 属于允许枚举；但“100 元是否应退”要靠订单与政策核验。还要处理拒绝、截断、不完整输出和服务端不支持某些 Schema 特性的情况。工具调用场景应使用对应的函数/工具接口契约，而非把任意 JSON 文本当作授权动作。

### 概念速查：三层保证

| 概念 | 大白话解释 | 生活比喻 | 一句话记忆 |
| --- | --- | --- | --- |
| JSON mode | 输出能解析成 JSON | 写着“表格”的纸 | 只管格式 |
| Schema strict | 字段、类型、枚举受约束 | 表格模板不能乱填 | 管形状 |
| 业务校验 | 事实与权限由系统确认 | 财务盖章才生效 | 管真假 |

OpenAI 官方帮助中心明确：JSON mode 只保证有效且可无错解析，**不保证符合任何特定 schema**；要让参数符合模式，需在函数定义中使用受支持 JSON Schema 子集并设置 `strict: true`，不合规模式会被拒绝。Structured Outputs 文档也强调应用仍需处理拒绝、不完整响应与 API 错误，并校验 schema 无法表达的业务规则。这些是 A/B 类官方口径。

**面试表达：**“JSON mode 解决语法可解析，结构化输出约束字段形状；业务正确性还需后端验证。”

---

## 二、落地 Checklist

- [ ] 定义字段、类型、枚举和拒绝处理方式。
- [ ] 解析后做 Schema 与业务权限校验。
- [ ] 处理截断、不完整输出和服务端不支持的特性。

---

## 🔍 深度追问

**Q1：JSON mode 和 Structured Outputs 一句话区别？**
回答要点：JSON mode 保证“能解析为 JSON”；Structured Outputs 约束“字段/类型/枚举符合给定 schema”。前者是格式，后者是契约。

**Q2：schema 校验通过就能入库吗？**
回答要点：不能。金额、权限、真实状态等业务规则 schema 表达不了，必须由服务端校验；官方也明确应用要处理拒绝与不完整响应。

**Q3：解析失败怎么重试才合理？**
回答要点：先区分截断、拒绝、格式错误和 schema 不合规；用有限次数重试 + 原始错误反馈，并将失败记录到可观测日志。不要无限重试，也不要把失败输出当成功。

**Q4：schema 版本演进怎么不打断线上？**
回答要点：新增字段设为可选、保留旧字段读取兼容，服务端按版本路由校验；删除/改类型要灰度并双写过渡。这是工程共识，不是 API 硬性规定。

---

## ⚠️ 常见误区

1. **“合法 JSON = 符合业务契约”**：错。可能缺必填字段、类型不对、枚举越界。
2. **“结构化输出保证事实正确”**：错。模型可以生成一个格式完美但金额错误的退款对象。
3. **“工具调用就是让模型输出一段 JSON”**：错。应使用官方函数/工具接口契约，JSON 文本本身不构成授权动作。

---

## ⏰ 时效更新（2026-11）

OpenAI 帮助中心显示：截至 2025-03-11 已有 Responses API、工具（Web Search、File Search、Computer Use）与带 Tracing 的 Agents SDK；Chat Completions 的 JSON mode 用 `response_format: {"type":"json_object"}`，Responses API 用 `text.format`，且要求消息中出现 “json” 字样。调用前请核对所用模型与 API 路径的当前支持情况，不要照搬旧示例。

---

## ✅ Checklist（分层行动清单）

### 立即可做（5 分钟内）
- [ ] 检查你的 JSON mode 请求消息里是否含 “json” 字样。
- [ ] 列出输出 schema 中所有必填字段与枚举值。

### 本周实践
- [ ] 给解析失败加有限重试并记录错误类型。
- [ ] 在服务端补一条 schema 表达不了的业务规则校验。

### 进阶挑战
- [ ] 设计 schema 版本兼容策略（新增可选字段、灰度切换）。
- [ ] 用拒绝/截断/越界枚举三类失败样例做回归测试。

---

## 📚 来源与边界

- [OpenAI API 中的函数调用（官方帮助中心，中文）](https://help.openai.com/zh-hans-cn/articles/8555517-function-calling-in-the-openai-api) —— A；`strict: true`、JSON mode 前提与“不保证 schema”的官方说明。
- [Structured model outputs（OpenAI 官方开发者文档）](https://developers.openai.com/api/docs/guides/structured-outputs) —— A；Schema adherence、拒绝处理、业务规则仍需应用校验。
- [MCP Tools 规范 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) —— A；工具调用的结构化内容与输出 schema 约定。
- schema 版本演进与重试策略属**工程共识/本库归纳**；具体支持的 JSON Schema 子集以所用服务商当前文档为准。

---

## 三、总结（一句话带走）

> **结构约束管形状，业务系统管事实。**
