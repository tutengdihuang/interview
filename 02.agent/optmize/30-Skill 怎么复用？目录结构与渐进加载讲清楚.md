# 30. Skill 怎么复用？目录结构与渐进加载讲清楚

> **场景引入**：这次规划上海行程，下次规划北京行程。城市不同，但查开放时间、排路线、核算预算和验收结果的做法可以复用。

> 对应原稿：[30-Skill 怎么复用？目录结构与渐进加载讲清楚](../origanl/30-Skill 怎么复用？目录结构与渐进加载讲清楚.md)。

---

## 🎯 一句话定位

**Skill 保存的是同类任务中稳定的做法，不是某一次对话的完整记录。** 入口说明写触发条件与步骤，参考资料和脚本按需放在旁边；系统能否识别这些文件，取决于具体平台的规范。

---

## 💎 核心要点概览

| 内容 | 放在哪里 | 为什么 |
| --- | --- | --- |
| 稳定流程和触发条件 | Skill 入口 | 方便选择和复用 |
| 本次城市、日期和预算 | 当前任务输入 | 避免把个案写死 |
| 大量背景资料 | 按需引用的文件 | 减少无关上下文 |
| 确定性计算 | 可运行脚本或程序 | 便于复现和验证 |

---

## 🚀 核心总结

> **把稳定方法留下，把每次任务的可变参数放在输入里，按需加载必要资料。**

---

## 一、用旅游攻略作例子

这次去上海，下次去北京。城市、日期、同行人数是可变输入；“先查开放时间、再规划路线、最后核算预算并输出表格”是稳定流程。把稳定部分沉淀为 Skill，比每次复制整段旧对话更容易维护。

```text
travel-plan/
  SKILL.md          # 适用场景、步骤、限制、输出格式
  references/       # 可选：样例与说明
  scripts/          # 可选：预算核算脚本
```

文件夹名称和元数据写法应符合所用平台的要求；`references` 和 `scripts` 不是所有技能的必需项。脚本适合做确定性计算，模型适合解释需求和组织方案。脚本要实际运行，不能只在说明里写“请计算预算”。

## 二、渐进加载怎样工作

```mermaid
flowchart TB
    A[看到技能名称与简短描述]
    B[判断任务是否匹配]
    C[读取对应 SKILL.md]
    D[按步骤读取参考资料]
    E[按权限运行脚本或工具]
    F[检查结果是否符合要求]
    A --> B --> C --> D --> E --> F
```

开始时只读简介，减少无关技能占用上下文；真正选中后，完整说明和必要资源仍要消耗读取与执行成本。加载不是免费，也不代表脚本一定有运行权限。

## 三、写好之后怎么验收

先把一类任务手动跑通，再把稳定步骤提炼成 Skill。新开一次对话，把“上海”换成“北京”测试：系统是否正确选择这个技能；读取了哪些资料；预算脚本是否真的运行；输出是否包含费用、路线和来源。再测一个不适用的请求，看它会不会误触发。

常见失败是把所有资料塞进主文档、描述太宽导致误选、把预算交给模型口算、只看到文件创建成功就宣布技能可用。解决办法是分清稳定规则与可变输入，保留最小入口，并用实际运行结果验证。

## 四、面试口述版

> 我会先找到一类重复且结果可检查的任务，把稳定的步骤、边界和输出格式放到 Skill 入口，把长参考资料和确定性脚本按需分开。运行时先用简短描述做路由，匹配后再加载完整说明和必要资源。做完要用不同输入和负例验证正确触发、工具执行与最终质量，不能只看目录已经建好。

**自测：**城市从上海换成北京时，哪些内容应留在 Skill，哪些应作为本次输入？预算脚本文件存在却没运行，算不算完成？

**一句话带走：复用的是稳定方法，是否有效要靠真实执行证明。**

---

## 🔍 深度追问

**Q1：渐进加载到底分几层？每层大概占多少上下文？**

要点：**规范给的是三层，且给了明确的量级建议。**
- **第一层：Metadata（约 100 token）** —— `name` 与 `description` 在**启动时对所有技能加载**。这是路由信息，所以描述质量直接决定技能会不会被选中。
- **第二层：Instructions（建议 < 5000 token）** —— `SKILL.md` 正文在**技能被激活时**整体加载。规范原文提醒得很直接：「**注意，Agent 一旦决定激活某个技能，就会加载整个文件**」，因此正文要长就该拆到被引用文件里。
- **第三层：Resources（按需）** —— `scripts/`、`references/`、`assets/` 里的文件**只在需要时加载**。规范还给了量化建议：**保持主 `SKILL.md` 在 500 行以内**，把详细参考材料移到独立文件。
- **补充约束**：**文件引用保持一层深**，用**相对于 skill 根目录的相对路径**（如 `references/REFERENCE.md`、`scripts/extract.py`），并**避免深层嵌套的引用链**——因为每次引用都可能是一次额外的读取与判断。
- **面试可用的判据**：问一句"**你的 SKILL.md 有多少行？description 有多少 token？**"——说不出来，就说明渐进加载只是口号，没有真正设计过。

**Q2：`description` 到底该怎么写？写不好会怎样？**

要点：**description 是唯一进入上下文的"路由键"，写不好 = 技能永远不被选中或总是误选。**
- 规范要求 `description` **必须 1–1024 字符**，且**必须同时说明"这个技能做什么"和"什么时候该用它"**。
- 规范给的**反例**非常直白：`description: Helps with PDFs.` —— 这样的描述既没说做什么，也没有任何触发关键词，Agent 没有理由选它。
- **正例的写法**（规范原文）：`Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.` —— 结构是「**能力描述 + 触发场景 + 具体关键词**」。
- **失败模式有两个方向**：写得太宽 → **误触发**（这正是原稿「描述太宽导致误选」所指的）；写得太窄 → **永不触发**。所以描述里要**显式列出用户可能的说法与关键词**，而不只是写一个抽象名词。
- **与缓存的关系**（进阶）：`name` + `description` 常驻上下文的每一轮都要被重新处理，**description 的长度直接影响每次请求的固定开销**。规范给的 ~100 token 就是这个成本基线。

**Q3：`name` 写错了会怎样？有哪些硬性命名规则？**

要点：**命名规则是机器校验的，写错会直接被拒或静默失效。**
- `name` **必填**，**1–64 字符**，只允许**小写字母、数字和连字符**；**不能以连字符开头或结尾**，**不能有连续连字符**（`pdf--processing` 是非法示例）；**必须与父目录名一致**。
- 规范推荐用 `skills-ref` 参考库做校验：`skills-ref validate ./my-skill`，它会检查 **frontmatter 是否有效、是否遵循全部命名约定**。这与 [29｜Harness 插件怎么开发](./29-Harness%20插件怎么开发？从接口对齐到验证维护.md) 里"清单字段拼错会被静默忽略"是同一类问题的两面——**能用工具校验的，就不要靠肉眼**。
- **目录名与 `name` 必须一致**这一条尤其值得记：它是**跨平台复用的硬前提**——你要把这个 skill 搬到另一个只认目录名的宿主去，名字不一致就会直接断掉。
- 其它可选字段（规范原文）：`license`（许可证名或随包许可证文件名）、`compatibility`（**最长 500 字符**，说明环境要求，如目标产品、必需的系统包、是否需要联网）、`metadata`（**字符串键 → 字符串值**的映射，客户端可存自定义属性，规范建议**键名起得独特一些以避免冲突**）、`allowed-tools`（**空格分隔**的预批准工具字符串，如 `Bash(git:*) Bash(jq:*) Read`，官方标注为 **Experimental，各家实现支持程度不一**）。

**Q4：`references/`、`scripts/`、`assets/` 三个可选目录各自该怎么用？**

要点：**按"确定性"和"是否进上下文"两个维度分工。**
- **`scripts/`（可执行代码）** —— 放**确定性计算**。规范要求脚本应：**自包含或清楚声明依赖**、**给出有用的错误信息**、**妥善处理边界情况**。支持的语言取决于宿主实现，常见为 Python、Bash、JavaScript。这正对应原稿「脚本适合做确定性计算，模型适合解释需求和组织方案」——**预算核算交给脚本，而不是让模型口算**。
- **`references/`（按需读取的文档）** —— 放详细技术参考、表单模板或结构化数据格式（如 `REFERENCE.md`、`FORMS.md`、领域文件如 `finance.md`/`legal.md`）。规范的关键提示：**保持每个引用文件聚焦**；因为**Agent 是按需加载的，文件越小占用的上下文越少**。
- **`assets/`（静态资源）** —— 放模板（文档模板、配置模板）、图片（图表、示例）、数据文件（查找表、schema）。注意 `assets/` 与 `references/` 的区别：**assets 是"要用的东西"（模板/资源），references 是"要读的东西"（说明/知识）**。
- **判断归属的简单问法**：**"这个东西是要被模型阅读理解，还是要被程序读取使用？"** 前者进 `references/`，后者进 `scripts/` 或 `assets/`。
- **与原表的对应**：原稿表格里「大量背景资料 → 按需引用的文件」「确定性计算 → 可运行脚本或程序」正是这三个目录的分工，规范只是把它标准化成了目录名。

**Q5：Skill 写完了怎么验证它真的能被复用？**

要点：**要同时验证"选得对、读得对、跑得对、不乱触发"四件事。**
- **选得对（路由）**：用**不同输入**验证会选中同一技能——原稿的做法是把"上海"换成"北京"，**因为方法相同、参数不同**，这恰好是"复用"的核心检验。
- **读得对（渐进披露）**：验证**只读了该读的文件**，没有一上来就把所有 references 灌进上下文。
- **跑得对（执行）**：脚本**真的运行了**，产出可检查——原稿明确「脚本要实际运行，不能只在说明里写『请计算预算』」。
- **不乱触发（负例）**：测一个**不适用的请求**，确认它**不会误触发**——这是原稿「常见失败」里明确列出的「描述太宽导致误选」。
- **可用官方校验器补一层**：`skills-ref validate` 能验 frontmatter 与命名，但**验不了语义质量**（描述是否够具体、步骤是否可执行、输出是否可验收）——**语义质量仍然只能靠真实运行来验**。
- **面试可用的判据**：**"你的 Skill 有负例测试吗？"**——只测正例的 Skill 复用质量通常是靠运气。

---

## ⚠️ 常见误区

**误区一：「把所有资料都写进 SKILL.md，模型一次性读完最省事。」**
这恰好**违背了渐进加载的设计目的**。规范明确：正文只在技能被激活时整体加载，且一旦决定激活就**加载整个文件**；并建议**主 `SKILL.md` 保持在 500 行以内**、**把详细参考材料移到独立文件**。把所有东西塞进主文件的后果是：**未激活时它占着 description 的路由成本；激活时它一次性吃掉大量上下文**——既拖慢又挤占真正需要推理的空间。**"按需加载"的价值恰恰在于"不该读的不读"。**

**误区二：「`description` 写清楚这个技能是干什么的就行。」**
**远远不够**——描述必须同时包含**「做什么」和「什么时候用」**，规范还特别要求**包含具体关键词来帮助 Agent 识别相关任务**。只写"处理 PDF"会得到 `Helps with PDFs.` 这种规范明列为**反例**的描述。**描述是唯一常驻上下文的路由键**，它既是省钱的关键（控制固定开销），也是准不准的关键（触发质量）。

**误区三：「Skill 就是一份写好的提示词 / 一段可复制的对话。」**
这正是原稿要纠正的核心误区。**Skill 保存的是同类任务中稳定的做法**，而不是某一次对话的完整记录——城市、日期、同行人数是**本次输入**，而"先查开放时间、再规划路线、最后核算预算并输出表格"才是**Skill**。把个案（上海、某次预算）写死进 Skill，就从"可复用的方法"退化成"一份用了一次就过时的记录"。

**误区四：「Skill 里写了脚本，模型自然会用脚本。」**
**声明 ≠ 执行 ≠ 有权限**。原稿已经点明：「加载不是免费，也不代表脚本一定有运行权限」。三个独立的失败点：**脚本可能没被读取**（描述不清，模型不知道有脚本）、**脚本可能没被运行**（模型自己口算了，原稿的失败清单里明确列了「把预算交给模型口算」）、**脚本可能没有执行权限**（宿主侧的权限模型，`allowed-tools` 目前还是 Experimental 且各家支持不一）。**验收必须看真实运行产出，而不是看脚本文件存在。**

**误区五：「所有宿主都认同一套 Skill 规范，写一份到处能跑。」**
规范确实在走向标准化（agentskills.io 有公开的 **Agent Skills specification**），但**实现差异是真实存在的**。Claude Code 自己的 Skill frontmatter 支持字段就比通用规范多出一大截（`when_to_use`、`argument-hint`、`arguments`、`disable-model-invocation`、`user-invocable`、`disallowed-tools`、`model`、`effort`、`context`、`agent`、`background`、`hooks`、`paths`、`shell` 等），而其中一部分在别的宿主上**不生效**。反过来说，**通用规范里的 `allowed-tools` 标注为 Experimental**。所以正确的心态是：**按通用规范写"最小公约数"，宿主特有能力当作"增强项"隔离在适配层**，并在发布说明里写清各宿主的支持差异。

---

## 五、实践 Checklist

## ✅ Checklist

### 立即可做（5 分钟内）

- [ ] 检查 `name` 是否 1–64 字符、只含小写字母/数字/连字符、不以 `-` 开头结尾、无连续 `--`，且**与父目录名一致**。
- [ ] 检查 `description` 是否**同时**写清"做什么"和"什么时候用"，并含具体触发关键词。
- [ ] 统计 `SKILL.md` 行数与 description 长度，对照 **500 行 / ~100 token** 的基线。

### 本周实践

- [ ] 入口说明明确适用与不适用场景。
- [ ] 稳定步骤与本次输入参数分开。
- [ ] 辅助资料只在需要时加载。
- [ ] 脚本真正运行，产出用正例和反例验收。
- [ ] 用 `skills-ref validate ./<skill-dir>` 跑一遍规范校验，把校验**接进 CI** 而不是靠人肉检查。
- [ ] 把长内容拆到 `references/`、确定性逻辑拆到 `scripts/`、模板与资源拆到 `assets/`，并**保持文件引用只有一层深**。
- [ ] 写一组**正例**（同方法不同参数，如上海→北京）与一组**负例**（不应触发该技能），确认路由准确率。
- [ ] 脚本补齐**依赖声明、错误信息与边界处理**，并确认失败时给出可读报错而不是静默返回空结果。
- [ ] 用一个**全新会话**验证：技能被发现、description 路由正确、需要的 reference 被读、脚本被执行、输出满足验收标准。

### 进阶挑战

- [ ] 建立**分层预算**：description 控制在路由所需的最小信息量；`SKILL.md` 正文控制在 500 行 / 5000 token 内；细节全部下沉到引用文件。
- [ ] 做**跨宿主适配层**：把宿主特有 frontmatter 字段隔离到适配文件，核心 Skill 保持符合通用规范的最小公约数；在发布说明里列出各宿主的支持差异。
- [ ] 为 Skill 配套**可执行的验收脚本**：给定一组输入，断言触发正确、引用文件正确读取、脚本产出符合预期——让复用质量可回归，而不是靠一次演示。
- [ ] 引入**上下文成本观测**：记录每次任务因该 Skill 产生的 token 开销，比较拆分前后，验证"渐进加载"确实省了钱。
- [ ] 设计**版本化与兼容策略**：用 `metadata` 字段记录 `version` 与 `author`（规范建议键名起得独特以避免冲突），并把宿主版本作为兼容契约的一部分声明。

---

## 📚 来源与边界

### 原始来源（原稿保留）

- 对应[原始材料](../origanl/30-Skill 怎么复用？目录结构与渐进加载讲清楚.md) —— 本文的论点骨架来自原稿；原文主张**保留不动**。
- 原稿「Skill 保存稳定做法而非一次对话」「脚本要实际运行而非只写说明」「渐进加载不是免费的」三个判断，本次富化把它们**锚定到 Agent Skills 官方规范的具体条款**上（三层加载与 token 量级、命名规则、三类可选目录、`skills-ref validate` 校验器）。

### 一手权威源（本次富化补充，均为实际访问）

**核心 6 条**

1. [Agent Skills 官方规范（agentskills.io/specification）](https://agentskills.io/specification) —— **开放规范原文（本主题最核心一手源）**：支撑「**目录结构**：`SKILL.md`（必需）+ `scripts/` + `references/` + `assets/`」「**frontmatter 字段表**：`name` 必填（≤64 字符、小写字母数字与连字符、不以 `-` 开头结尾、不得连续 `--`、**必须与父目录名一致**）、`description` 必填（≤1024 字符、须同时说明做什么与何时用、须含具体关键词）、`license` / `compatibility`（≤500 字符）/ `metadata`（字符串键值映射、建议键名独特）/ `allowed-tools`（空格分隔、**Experimental、各实现支持不一**）」「**渐进披露三层**：Metadata ~100 token 启动即加载 / Instructions 建议 <5000 token 激活时整体加载 / Resources 按需加载；**主 SKILL.md 保持 500 行以内**」「**文件引用保持一层深**、用相对路径、避免深层嵌套引用链」「**`skills-ref validate`** 参考库校验 frontmatter 与命名约定」「规范给出的 description 反例 `Helps with PDFs.` 与正例写法」。
2. [Claude Code：Extend Claude with skills（官方使用文档）](https://code.claude.com/docs/en/skills) —— **厂商官方文档**：支撑「Skill 用 `SKILL.md` 定义指令，**Claude 在相关时使用技能，也可以用 `/skill-name` 直接调用**」「**适合在你反复粘贴同一段指令、检查清单或流程时创建技能**」——与原稿"沉淀稳定做法"的判据一致。
3. [Claude Code：Explore the .claude directory（Skill frontmatter 字段表）](https://code.claude.com/docs/en/claude-directory) —— **厂商官方文档**：支撑 Claude Code 的 Skill frontmatter 支持字段远多于通用规范：`name`、`description`、`when_to_use`、`argument-hint`、`arguments`、`disable-model-invocation`、`user-invocable`、`allowed-tools`、`disallowed-tools`、`model`、`effort`、`context`、`agent`、`background`、`hooks`、`paths`、`shell`、`metadata`、`license`、`compatibility`——**这是"跨宿主不可直接照搬"的直接证据**。
4. [Claude Code：Plugins reference（技能作为插件组件）](https://code.claude.com/docs/en/plugins-reference) —— **厂商官方文档**：支撑「插件可捆绑 skills，放在 `skills/` 或 `commands/` 目录（也可在插件根目录放单个 `SKILL.md`），并**创建 `/name` 快捷方式**供用户或 Claude 调用」——说明 Skill 是**可复用与可分发的最小单元**，与 [29｜Harness 插件怎么开发](./29-Harness%20插件怎么开发？从接口对齐到验证维护.md) 的组件模型衔接。
5. [Anthropic：Equipping agents for the real world with Agent Skills（官方博客）](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) —— **厂商官方博客**：支撑「Skill 最简形态就是**一个包含 `SKILL.md` 的目录**；`SKILL.md` 必须以含 `name` 与 `description` 的 YAML frontmatter 开头；**启动时 Agent 预加载元数据**，从而知道每个技能何时该用，而不必把全部内容载入上下文」。
6. [Anthropic：The Complete Guide to Building Skills for Claude（官方 PDF 指南）](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) —— **厂商官方指南**：支撑「渐进披露的**三层次级**表述：frontmatter 常驻系统提示词 → `SKILL.md` 正文在相关时加载 → 关联文件按需加载」「推荐目录含 `scripts/`（可执行代码）、`references/`（补充文档）、`assets/`（图片、模板等）」「`description` 建议包含**具体触发短语（specific trigger phrases）**」「可选 `allowed-tools` 可限制工具访问」。

**补充来源（正文中已就地引用）**

- [Anthropic：Agent Skills - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) —— 厂商官方文档：支撑「**Claude Code 只支持 Custom Skills**（文件系统目录式，无需 API 上传），放在 `~/.claude/skills/`（个人）或 `.claude/skills/`（项目）」「Agent Skills 的三段式层级：Level 1 元数据 / Level 2 指令（触发时加载）/ Level 3 关联文件」——并说明 **API 侧还有可上传的 Skill，与 Claude Code 的文件系统式不同**。
- [Claude Academy：Introduction to agent skills — Configuration and multi-file skills](https://academy.claude.com/courses/introduction-to-agent-skills/configuration-and-multi-file-skills) —— 厂商官方课程：支撑「渐进披露解决上下文问题；**保持关键指令在 SKILL.md、把详细参考材料放独立文件**；开放标准建议用 `scripts/` / `references/` / `assets/` 组织，并在 SKILL.md 中用**清晰指令说明何时加载**这些文件」。
- [Anthropic：Agent harness design — 3 patterns（2026-04-02）](https://claude.com/resources/articles/harnessing-claudes-intelligence) —— 厂商官方工程文章：支撑「**渐进披露本身就是保护提示词缓存的手段**」与「harness 编码的假设会随模型变强而过时」——解释为什么 Skill 形态本身就在演进（description 从"描述能力"扩展为"声明何时不该用"）。
- [Claude Code：Hooks reference](https://code.claude.com/docs/en/hooks) —— 厂商官方文档：支撑「Skill 的 frontmatter 可声明 `hooks`，用于在 Skill 目录内做目录级配置」——这是宿主特有的增强项，不属于通用规范。

### 结论的规范性质说明

- **开放规范中的硬性事实（可引用）**：`name` / `description` 的长度与字符约束、**必须与父目录名一致**、三层渐进披露与 **~100 / <5000 token** 与 **500 行** 的建议量级、三个可选目录的语义与用法、**文件引用一层深**的约定、`skills-ref validate` 校验器存在。**这些出自规范原文，引用时注明即可。**
- **厂商官方文档中的产品事实（可引用，但须限定为"该宿主行为"）**：Claude Code 的 Skill 发现位置（`~/.claude/skills/`、`.claude/skills/`）、`/skill-name` 直接调用方式、**Claude Code 支持的 frontmatter 字段清单远多于通用规范**、Skill 可作为插件组件分发。
- **实验性 / 实现相关（引用需明确限定）**：`allowed-tools` 在规范中标注为 **Experimental**，"各家 Agent 实现支持程度不一"；**Claude Code 的 `hooks` / `model` / `effort` 等字段在通用规范中不存在**，在其它宿主上不保证生效。
- **本库作者的归纳（非任何来源原话）**：「`references/` 放要读的、`assets/` 放要用的」这一区分法、「四件验收（选得对 / 读得对 / 跑得对 / 不乱触发）」的提法、「Skill 是可复用与可分发的最小单元」的定位、「跨宿主适配层 + 最小公约数」的做法、以及"渐进披露同时也是缓存保护手段"的推论，均为基于上述来源的工程化整理，**不是规范或官方文档的原话**。
- **不确定项 / 引用注意**：
  - **规范本身在演进**：agent skills 规范与 Claude Code 的字段支持都会继续变（Claude Code 已在通用规范之外扩展出二十余个字段）。**引用具体字段清单时务必注明宿主与版本**，并以当期官方文档为准。
  - **500 行 / 5000 token / ~100 token 是"建议"而非硬限制**：规范用的是 recommended / should，不是 must。**把它们当告警线而非验收红线更准确。**
  - **`skills-ref validate` 只覆盖 frontmatter 与命名**：它**不能**验证描述是否足以路由、步骤是否可执行、脚本是否正确运行——**语义质量仍需真实运行验证**，这一点规范本身没有覆盖。
  - **原文已声明**：「文件夹名称和元数据写法应符合所用平台的要求」——本文给出的是**通用规范的最小公约数**，跨宿主时**必须重新核对目标平台的规范**。

---

## 六、总结（一句话带走）

## 💡 一句话带走

> **Skill 复用的是经验证的做法，不是复制上一次对话。**


> ⚠️ **时效更新（2026-11）**：Agent Skills 规范、目录/frontmatter 字段与 `skills-ref validate` 的覆盖范围仍在演进；行数/token 建议并非硬限制。落地前请核对当期规范与目标宿主文档，并按真实运行验证描述与步骤可用性。
