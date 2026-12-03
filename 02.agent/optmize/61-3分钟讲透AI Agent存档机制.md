# 61. Agent Checkpoint：能恢复什么，不能恢复什么

> **场景引入**：Agent 发出付款请求后进程崩溃。重启加载上一份存档，不能直接重发付款；外部系统可能已扣款。

> 对应[原始材料](../origanl/61-3分钟讲透AI%20Agent存档机制.md)。原稿引用多个产品的内部存档细节，未逐项核验；这里讲通用设计。

---

## 🎯 一句话定位

Checkpoint 是“从某个稳定点继续运行”所需的状态记录，不等于聊天记录，也不等于把整个操作系统冻结。先明确要恢复的是**对话、任务进度、工作文件还是外部业务副作用**；不同层需要不同机制。

```mermaid
flowchart TB
    A[任务到达稳定点] --> B[保存任务状态与版本]
    B --> C[保存工具调用记录]
    C --> D[记录文件或业务变更引用]
    D --> E[故障后加载状态]
    E --> F[核对外部真实状态]
    F --> G[继续、补偿或人工处理]
```

---

## 💎 核心要点概览

| 要恢复什么 | 应保存或核对什么 |
| --- | --- |
| 对话目标 | 当前目标、约束和已确认决定 |
| 任务进度 | 步骤状态、版本和工具调用 ID |
| 工作文件 | 提交、快照或变更记录 |
| 外部动作 | 向权威系统查询，再决定继续或补偿 |

---

## 🚀 核心总结

> **Checkpoint 保存可恢复的任务状态；外部世界的结果必须单独对账。**

---

## 一、应保存哪些信息

至少有任务 ID、目标、已完成步骤、待执行步骤、关键输入、工具调用 ID 和结果、模型及提示版本、时间戳。文件改动可以用 Git commit/diff、工作区快照或对象存储引用管理。外部支付、邮件发送等副作用不能靠恢复进程内存撤销，必须记录业务流水号并查询实际状态。

状态快照便于快速恢复，事件日志便于解释“为什么到这里”。二者可结合：定期快照，期间记录有序事件。重放事件时要区分纯计算与外部写操作，后者不能盲目重放。

## 二、例子：改代码时进程崩溃

恢复前先检查当前工作区文件、Git 状态和测试结果，再读取上次 checkpoint 的计划与工具记录。如果文件已经写成功但记录没落盘，直接重复写可能覆盖用户改动。使用文件版本或内容哈希检测差异；冲突时暂停交给人处理。

**面试口述：**“我把 Agent 状态、文件状态和外部业务状态分开。Checkpoint 保存任务进度与调用记录；恢复时先和真实环境对账，对写操作用幂等或补偿，不能把恢复对话等同于回滚世界。”

**自检：**Agent 已发出付款请求后崩溃，恢复时为什么不能直接重发？

---

## 三、恢复 Checklist

### 立即可做（5 分钟内）

- [ ] 任务 ID、步骤版本和工具调用记录可追溯。
- [ ] 文件状态有提交或快照，不能只依赖聊天存档。

### 本周实践

- [ ] 恢复前查询外部支付或审批的真实状态。
- [ ] 重试写操作有幂等键或人工接管路径。
- [ ] 用一个「写文件后崩溃」的脚本，验证恢复不会重复写。

### 进阶挑战

- [ ] 对比快照 + 事件日志两种方案，测恢复时间与存储成本。
- [ ] 给长会话设置 checkpoint 保留策略，避免无限增长。

## 四、总结（一句话带走）

> **存档能恢复 Agent 的进度，不能自动撤销或重现外部世界。**

## 🔍 深度追问

**Q1：Checkpoint 和 Memory / Store 的区别？**
回答要点：Checkpoint 存单个 thread 的图状态快照，管会话连续性、time travel 和容错；Store 存跨 thread 的长期数据（用户偏好、事实）。生活比喻：Checkpoint 是游戏存档，Store 是通关图鉴。LangGraph 官方文档明确两者互补，多数应用同时使用。

**Q2：恢复后为什么不能直接重放工具调用？**
回答要点：要区分纯计算与外部写操作。付款、发邮件这类副作用重放会造成重复扣款 / 骚扰。做法是记录业务流水号，恢复时先向权威系统查询真实状态，再用幂等键或补偿操作；冲突交人工。

**Q3：快照和事件日志怎么选？**
回答要点：快照恢复快、体积固定，但解释不了「为什么到这」；事件日志可完整重放与审计，但越长越慢。工程共识是混合：定期快照 + 期间有序事件。LangGraph 文档提醒 checkpoint 长期积累会增加延迟和存储成本，需要保留策略。

**Q4：时间旅行（time travel）在生产里有什么用？**
回答要点：它让你从历史 checkpoint 分叉重跑，用于调试、A/B 对比和「回到出错前一步」。注意它只回滚 Agent 状态，不会回滚外部世界——这是最容易被误解的地方。

## ⚠️ 常见误区

1. **把聊天记录当存档**：工具结果、文件版本、业务流水号才是恢复关键，只有对话文本不够。
2. **以为恢复 = 回滚**：进程状态能回滚，已经发生的扣款 / 邮件不能靠加载存档撤销。
3. **用内存 checkpointer 上生产**：LangGraph 官方明确 MemorySaver / InMemorySaver 重启即丢，生产要用 PostgresSaver / SqliteSaver 等持久化实现。

## ⏰ 时效更新（2026-11）

- LangGraph 官方文档把持久化拆成 Checkpointers（短期、thread 内）与 Stores（长期、跨 thread）两套系统，并新增 Agent Server 自动托管持久化。
- 文档列出常见问题：`PostgresSaver` 的 `thread_id` 需保持在 255 字符内；checkpoint 无节制增长需定期裁剪；子图有独立 checkpoint 命名空间，跨图共享数据要走 Store。

## 📚 来源与边界

- [Persistence - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/persistence) —— B 官方文档：Checkpointer vs Store 对照表、thread_id 长度限制、checkpoint 增长裁剪建议。
- [Checkpointers - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/checkpointers) —— B 官方文档：checkpoint 是每个 super-step 的图状态快照、threads、durability 模式与 time travel。
- [Effective context engineering for AI agents（Anthropic, 2025-09-29）](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) —— B 官方厂商博客：长程任务的 compaction 与结构化笔记，佐证「存档 ≠ 原文全留」。
- [OWASP Top 10 for Agentic Applications 2026 · ASI08 Cascading Failures](https://genai.owasp.org/top-10-for-agentic-applications-2026/) —— A 规范：故障级联与恢复需要可控边界。
- 「快照 + 事件日志混合」「写操作幂等键」属 **C 工程共识**；本文的「三层恢复分类」为 **D 本库归纳**。
