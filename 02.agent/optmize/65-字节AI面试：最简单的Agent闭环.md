# 65. 最简单的 Agent：观察、决策、行动、再观察

> **场景引入**：扫地机器人发现障碍，转向后再次观察；若转向后不看结果，就不知道是否仍被挡住。Agent 的最小结构也是如此。

> 对应[原始材料](../origanl/65-字节AI面试：最简单的Agent闭环.md)。视频标题中的公司面试场景未核验，本文只讨论概念。

---

## 🎯 一句话定位

**有目标的 Agent 要能观察环境、选择动作、读取反馈，并判断继续还是结束。**

---

## 💎 核心要点概览

| 环节 | 关键问题 |
| --- | --- |
| 目标 | 完成什么，有哪些限制 |
| 观察 | 当前事实是什么 |
| 行动 | 执行哪个允许的动作 |
| 反馈 | 动作有没有改变状态 |
| 结束 | 何时成功、失败或预算耗尽 |

---

## 🚀 核心总结

> **Agent 不是单次回答，而是有反馈和终止条件的目标执行循环。**

---

## 一、最小闭环

一个 Agent 在目标约束下观察环境，决定下一步动作，执行后再观察变化，并判断是否继续。关键不在框架名，而在**动作是否带来新观察，以及系统怎样结束**。工具、记忆、规划可以增强这个闭环，但并非每个简单 Agent 都必须拥有全部能力。

```mermaid
flowchart TB
    A[目标与约束] --> B[观察当前状态]
    B --> C{目标已达成或预算耗尽?}
    C -->|是| F[结束并报告]
    C -->|否| D[选择动作]
    D --> E[执行并取得反馈]
    E --> B
```

## 二、一个不依赖大模型的例子

扫地机器人检测前方障碍，选择转向，转向后再次读取传感器。它符合观察、行动、反馈循环。反过来，一个固定的“接收问题→调用一次模型→直接返回”更像单次推理。是否称为 Agent 在行业里并无绝对统一边界；工程上更重要的是讲清系统是否能根据反馈调整下一步。

## 三、把闭环写成可靠程序

每轮记录目标、观察、动作、结果和耗时；定义最大步数与超时；动作前检查权限与参数；结束时用外部状态验证目标。对于不可逆动作，模型或策略只提出意图，业务系统负责审批与执行。没有停止条件的 while 循环是故障，不是自主性。

**面试口述：**“最小 Agent 是有目标的反馈循环：观察、决策、行动、再观察。工具和记忆是可选增强。工程实现还要有预算、终止条件、权限和完成验证。”

**自检：**执行一次工具后不看结果就宣布成功，闭环缺少哪一步？

---

## 四、实践 Checklist

### 立即可做（5 分钟内）

- [ ] 每轮都有可观察的状态变化或错误信息。
- [ ] 工具执行权限由程序控制。

### 本周实践

- [ ] 有步数、时间和费用上限。
- [ ] 最终完成声明有外部证据支持。
- [ ] 对照 [134-别纠结框架！AI Agent四大核心](./134-别纠结框架！AI Agent四大核心.md) 标出闭环里哪些是必选、哪些是增强。

### 进阶挑战

- [ ] 加入 checkpoint，让闭环崩溃后从稳定点恢复（见本库 61 篇）。
- [ ] 对照 [246-Agent和Workflow到底有啥区别](./246-Agent和Workflow到底有啥区别.md)，说明何时该退化成固定流程。

### 最小可运行骨架（伪代码）

```python
def run_agent(goal, observe, decide, act, verify, max_steps=10):
    for step in range(max_steps):
        state = observe()                       # 观察：读真实环境
        if verify(state, goal):                 # 完成验证靠外部证据
            return "done", state
        action = decide(goal, state, step)      # 决策：模型或规则
        act(action)                             # 行动：权限由程序校验
    return "stopped: budget exhausted", state   # 无停止条件的 while 是故障
```

生活比喻：闭环像开车——看路（观察）→ 打方向（行动）→ 再看路（反馈），停车看的是到达目的地，不是仪表盘说「到了」。

## 五、总结（一句话带走）

> **行动之后必须看反馈，才能谈下一步或完成。**

## 🔍 深度追问

**Q1：最小闭环的四步是什么？为什么反馈不能省？**
回答要点：观察 → 决策 → 行动 → 再观察，外加目标与终止条件。反馈是「ground truth」：不看结果，系统只是在按自己的假设往前走。扫地机器人转向后不测传感器，就不知道是否还被挡。

**Q2：Anthropic 官方怎么描述这个循环？**
回答要点：《Building effective agents》定义了 Workflow / Agent；《Effective context engineering》（2025-09）给出简化说法「LLM 在循环中自主使用工具」；Claude Code 团队把循环定义为「重复工作直到满足停止条件」。核心一致：循环 + 停止条件。

**Q3：工具、记忆、规划是必需的吗？**
回答要点：不是。它们是增强项。最小 Agent 只需要目标、观察、行动、反馈、终止。原文已说明「工具、记忆、规划可以增强这个闭环，但并非每个简单 Agent 都必须拥有全部能力」。

**Q4：不可逆动作怎么处理？**
回答要点：模型 / 策略只提出意图，业务系统负责审批与执行；权限检查在动作前完成。OWASP 2026 ASI02 Tool Misuse、ASI03 Identity & Privilege Abuse 正是这类风险。Anthropic 2026-04 的 Plan Mode 是「先看整体计划再执行」的官方实践。

## ⚠️ 常见误区

1. **执行一次工具就宣布成功**：缺了「再观察」，闭环没闭合。
2. **没有停止条件的 while 循环**：这是故障不是自主性，必须有步数 / 时间 / 费用上限。
3. **把工具、记忆、规划当入场券**：最小闭环不需要全副武装，先跑通再加。

## ⏰ 时效更新（2026-11）

- Anthropic 2025-09 把 agent 简化为「LLM 在循环中自主使用工具」，并强调混合策略与「简单优先」。
- Anthropic 2026-04《Trustworthy agents in practice》给出 Plan Mode、子代理协调等人在回路实践。
- OWASP 2026 Agentic Top 10 为工具误用与身份权限滥用提供风险分类。

## 📚 来源与边界

- [Building effective agents（Anthropic, 2024-12-19）](https://www.anthropic.com/engineering/building-effective-agents) —— B 官方厂商博客：Workflow / Agent 区分与 augmented LLM 基块。
- [Effective context engineering for AI agents（Anthropic, 2025-09-29）](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) —— B 官方厂商博客：「循环中自主使用工具」的简化定义。
- [Trustworthy agents in practice（Anthropic, 2026-04-09）](https://www.anthropic.com/news/trustworthy-agents) —— B 官方厂商博客：人在回路、Plan Mode 与权限配置。
- [OWASP Top 10 for Agentic Applications 2026 · ASI02/ASI03](https://genai.owasp.org/top-10-for-agentic-applications-2026/) —— A 规范：工具误用与身份权限滥用风险。
- [134-别纠结框架！AI Agent四大核心](./134-别纠结框架！AI Agent四大核心.md)、[246-Agent和Workflow到底有啥区别](./246-Agent和Workflow到底有啥区别.md) —— D 本库互链。
- 伪代码骨架与扫地机器人比喻为 **D 本库归纳**；四步闭环为 **C 工程共识**。
