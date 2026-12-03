# 35. Agent 越用越乱？先理清项目、对话、子 Agent 和 Worktree 四层边界

> **场景引入**：同一项目开了多段对话，两段会话同时改同一个文件。分开聊天避免了上下文混乱，却仍可能互相覆盖代码。

> 对应原稿：[35-Agent越用越乱？先理清项目、对话、子Agent和Worktree四层边界](../origanl/35-Agent越用越乱？先理清项目、对话、子Agent和Worktree四层边界.md)。

---

## 🎯 一句话定位

**项目、对话、子 Agent 和 Worktree 解决的是四种不同的混乱。** 项目保存长期资产，对话承载当前阶段，子 Agent 隔离资料处理的上下文，Worktree 隔离并行修改的文件。用错层，换模型通常也解决不了问题。

| 层 | 主要作用 | 什么时候用 |
| --- | --- | --- |
| 项目 | 规则、环境和产物长期归档 | 一项工作要持续多次推进 |
| 对话 | 承载一个阶段的上下文 | 阶段清楚、任务目标相近 |
| 子 Agent | 独立处理可分割的信息任务 | 大量资料需单独阅读和归纳 |
| Worktree | 给并行代码修改独立目录 | 多条分支同时改同一仓库 |

---

## 💎 核心要点概览

| 层 | 主要隔离对象 |
| --- | --- |
| 项目 | 规则、环境和长期产物 |
| 对话 | 一个阶段的目标与上下文 |
| 子 Agent | 可拆分的信息处理任务 |
| Worktree | 并行代码修改的文件状态 |

---

## 🚀 核心总结

> **先判断混乱发生在信息、任务还是文件，再选相应的隔离机制。**

---

## 一、用办公室作比喻

项目像办公室，放长期使用的规范和设备；对话像桌上正在处理的一份文件，做完一个阶段就归档交接；子 Agent 像请同事去另一个房间调查资料，只把结论和证据带回来；Worktree 像两位同事各拿一份代码副本修改，之后再合并。

这些层不能互相替代。开两个对话却共用同一工作目录，仍可能互相覆盖文件；用了 Worktree 却不做阶段交接，仍会忘掉关键约束。

```mermaid
flowchart TB
    A[建立长期项目与规范]
    B[为当前阶段开启对话]
    C[必要时委派可独立验收的资料任务]
    D[并行改代码时使用独立 Worktree]
    E[核对产出、合并文件和阶段交接]
    A --> B --> C --> D --> E
```

## 二、两个最容易混淆的边界

**对话压缩不等于任务状态保存。** 摘要可能丢失约束，所以阶段交接至少记录已完成事项、确认过的决定、未解决问题和下一步。对支付、审批等业务状态，还要查权威系统。

**Worktree 隔离不等于自动合并。** 两个目录可以安全并行修改，最后仍要审查差异、解决冲突并运行必要验证。串行任务通常无需为每次新对话都建 Worktree。

子 Agent 也不是免费加速：拆解、沟通、汇总和验收都有成本。任务边界清楚、结果可独立核查时才值得使用。

## 三、面试口述版

> 我会先看混乱发生在哪一层。长期规范找不到，就建项目沉淀；对话过长导致约束丢失，就做阶段交接；大量资料污染主上下文，才把独立分析交给子 Agent；并行代码修改互相覆盖，就用 Worktree 隔离文件。最后仍要核对交接内容、合并差异和验证结果，而不是指望某一层自动解决全部问题。

**自测：**两段对话同时改同一文件，分开对话足够吗？新开对话后，哪四类信息必须交接？

**一句话带走：先找到混乱所在的层，再用对应的隔离与交接机制。**

---

## 🔍 深度追问

**Q1：项目层到底存什么？和会话记忆有什么区别？**

要点：**项目层存"人写的规则"，自动记忆存"模型自己学的偏好"，两者写者和作用域都不同。**
- Claude Code 官方把这两者明确分开：**CLAUDE.md 文件由你写**，装的是**指令与规则**（编码标准、工作流、项目架构）；**auto memory 由 Claude 写**，装的是**学习到的模式与偏好**（你的偏好、给它的纠正、代码里读不出来的项目上下文）。**两者的作用域也不同**：CLAUDE.md 是**项目级 / 用户级 / 组织级**，auto memory 是**按仓库、跨 worktree 共享**。
- 加载方式也不同：CLAUDE.md **每个会话都加载**；auto memory 只有**开启 auto memory 的会话**才加载，且**最多加载 MEMORY.md 的前 200 行或 25KB（以先到者为准）**。
- **CLAUDE.md 的作用域是有层级的**（官方按从宽到窄的加载顺序列出）：**Managed policy**（如 macOS 的 `/Library/Application Support/ClaudeCode/CLAUDE.md`，由 IT/运维管理）→ **User instructions**（`~/.claude/CLAUDE.md`，个人偏好）→ **Project instructions**（`./CLAUDE.md` 或 `./.claude/CLAUDE.md`，团队共享）→ **Local instructions**（`./CLAUDE.local.md`，个人在本项目的偏好，通常加入 `.gitignore`）。**越具体的越后加载、优先级越高。**
- 这正好落到原稿的"项目像办公室"：**办公室里有两种东西——单位规定（组织级/项目级规范）和个人习惯（个人偏好），前者要版本化共享，后者要能覆盖但不入库。**
- **一个必须记住的边界**：官方明确「**Claude 把 CLAUDE.md 与 auto memory 当作上下文，而不是被强制执行的配置**；要无条件阻止某个动作，**应该用 PreToolUse hook**」。**所以"我写进 CLAUDE.md 了"不等于"它一定会遵守"**——这是原稿「项目保存长期资产」这一层最容易被误解的地方。

**Q2：对话层的新建与恢复，边界到底在哪？**

要点：**"新开对话"是新的上下文窗口，"恢复"是加载旧 transcript，两者都不是"状态保存"。**
- 官方对恢复的定义很具体：`claude --continue` / `claude --resume` 会**在同一个 session ID 下重新打开对话并追加新消息**；`--fork-session` 或 `/branch` 则**把历史复制到一个新的 session ID，原会话保持不变**。**"分支"和"恢复"是两件事**：恢复继续写同一个会话，分支才是并行开一条线。
- **恢复会还原什么**，官方列得很细：对话历史（如果上次发生过压缩，就从 `Conversation compacted` 那一行继续，**上次压缩掉的原始消息不再加载**）、**上次进程崩溃时仍在运行的工具调用不会被重新执行**、模型、Agent（保留其工具限制与模型）、**权限模式**（会还原成上次所在的模式）、活跃的 goal、会话级定时任务。
- **恢复不会还原什么**，同样关键：官方明确「**MCP servers（`--mcp-config`）、Plugins（`--plugin-dir`）、目录（`--add-dir`）、额外设置（`--settings`）、fallback model 等启动参数不会自动恢复，需要再次传入**」；**后台 Bash 与 monitor 任务不恢复**；后台子 Agent / workflow 若上次没跑完，**只在恢复后的 transcript 里显示一条"未完成"的记录，Claude 不会自动替你续跑**，要靠你下一条 prompt 提示它。
- **这正是原稿「对话压缩不等于任务状态保存」的官方依据**：**上下文会被压缩并丢弃原始消息；有些能力靠启动参数、不靠 transcript。** 所以阶段交接必须**显式写出**（已完成事项、确认过的决定、未解决问题、下一步），**不能指望"新开对话它就记得"**。
- **面试可用的判据**：问一句"**新会话要重新传哪些参数？**"——答不出，说明还没搞清 transcript 与运行时状态的边界。

**Q3：子 Agent 隔离的是什么？为什么不是"再开一个对话"？**

要点：**隔离的是上下文窗口 + 工具权限 + 系统提示词，不是文件。**
- 官方定义：每个子 Agent **在自己的上下文窗口里运行**，带**自己的系统提示词、特定的工具访问权限和独立的权限**；它**只把结论返回主对话**。官方给出的判断标准很直接：**当一个侧任务会用搜索结果、日志或文件内容淹掉你的主对话、而你之后不会再引用这些内容时，就该用子 Agent**。
- **工具即约束**：内置 **Explore** 与 **Plan** 都是**只读工具、Write 和 Edit 被拒绝**。**这是"隔离"最实质的一层**——它不是"我们希望它别改"，而是"它没有改的能力"。**这与 [234｜Agent 调用工具的安全风险](./234-Agent调用工具的安全风险.md) 里"权限靠工具白名单而不是靠提示词约束"是同一件事。**
- **子 Agent 也有自己的代价**：官方明确「**它自己的请求也计入与主对话相同的用量限制**」，而且**所有子 Agent 的 description 都会占用主上下文**——官方给的阈值是：**除内置子 Agent 外，所有自定义子 Agent 的 description 合计超过 15,000 token，Claude Code 会在启动时警告并显示总数**；官方建议「**把细节移到子 Agent 的系统提示词里，那部分只在它运行时才加载**」。**description 是常驻成本，system prompt 是按需成本。**
- **子 Agent 不是"更快的对话"**：官方对它的定位是"**在同一个会话内拆分工作**"。要跑"多个互相独立的会话"，那是另一套机制（agent view / agent teams / dynamic workflows），官方明确把它们与子 Agent 分开列。
- **注意工作区不隔离**：**子 Agent 默认仍在当前工作目录**，想让它也拥有独立的文件副本，需要显式开启 `isolation: worktree`（见下一问）。**"子 Agent 隔离上下文" ≠ "子 Agent 隔离文件"。**

**Q4：Worktree 到底隔离了什么？它的边界在哪儿？**

要点：**隔离的是"文件编辑的位置"，并且是通过规则强制的，不只是"大家约定别动同一文件"。**
- git 的定义是基础：**一个仓库可以有多个工作树（worktree），每个有自己的文件与分支，但共享同一份仓库历史与远端**；与主工作树相对的那份叫 **linked worktree**，用完要用 `git worktree remove` 移除。
- Claude Code 的 `--worktree` / `-w` 会在仓库根下创建 `.claude/worktrees/<name>/`，并在名为 `worktree-<name>` 的新分支上检出。官方还提醒**把 `.claude/worktrees/` 加进 `.gitignore`**，否则主检出里会看到一堆未跟踪文件。
- **隔离是被强制的，官方列了四类检查**：① **文件编辑**——`Edit` / `Write` / `NotebookEdit` 指向主检出的路径会被**阻断**；② **命令工作目录**——工作目录解析到主检出、或无法验证留在 worktree 之外的 Bash/PowerShell/Monitor 命令会被阻断；③ **Git 重定向**——通过 `git -C`、`--git-dir`、`GIT_DIR`、`GIT_WORK_TREE` 或 `cd` 把 git 操作指向主检出会被阻断；④ **命令形态**——**无法从命令文本里验证 git 一定留在 worktree 内**时（如命令名在运行时计算、语法无法解析、含 `${!name}` 这类展开）同样被阻断，而且**这个检查无法关闭**。
- **但它有明确的盲区，面试时必须说清楚**：官方明确「**这些检查不跟踪 shell 命令写了哪些文件**，所以**没有在主检出里运行 git、但把文件写进去的命令**（例如 `cp` 或 shell 重定向）**不会被这些检查拦住**」。**也就是说 worktree 隔离是"编辑与 git 路径级"的，不是"系统调用级"的沙箱。**
- **另一个真实细节**：**hook 的路径不跟着 worktree 走**——`${CLAUDE_PROJECT_DIR}` 仍然指向会话启动时的项目根，hook 脚本仍在主检出里执行；只有 hook 输入 JSON 里的 `cwd` 跟着 worktree 走。**这意味着"在 worktree 里跑测试"和"hook 在主检出里跑检查"可能检查的不是同一份代码。**
- **补充**：子 Agent 想要独立副本，同样要显式加 `isolation: worktree`；并且官方说明**子 Agent 的 worktree 与 `--worktree` 使用同一个 base branch**（默认从仓库默认分支切出，除非设置 `worktree.baseRef` 为 `"head"`）；**子 Agent 的指令文件取自主对话而不是它自己的 worktree**，且当 worktree 位于默认的 `.claude/worktrees/` 下时，**子 Agent 不加载该 worktree 根目录下的 `CLAUDE.md` 与 `.claude/rules/`**——**这条很容易被忽略：换了 worktree，可能就换了一套规则。**

**Q5：什么时候该用子 Agent，什么时候该用 Worktree？两者能叠加吗？**

要点：**先看"要不要改同一批文件"，再看"要不要隔离上下文"。**
- 官方给了一张对照表（Claude Code 的五种并行方式），关键的两问是：**谁来做协调？工人之间需要互相通信吗？任务是否触及同一批文件？**
- **官方对"触及同一批文件"的建议非常直接**：「**用 worktree 隔离**。**Agent teams 不会为队友分配 worktree，所以要通过划分工作来避免文件冲突**（每个队友负责不同的一组文件）。」**这说明"隔离"的层次是：子 Agent 靠 worktree 隔离文件，agent team 靠分工隔离文件。**
- **可以叠加**：官方在 Worktree 页面给出「**让子 Agent 各自使用 worktree**」的做法——在 `.claude/agents/` 里写 `isolation: worktree`，该子 Agent 就**始终在自己的 worktree 里运行**，它的 Bash/PowerShell 命令也跑在那个 worktree 内。子 Agent 完成后，若 worktree 里有改动文件、未跟踪文件或新提交，Claude Code 会**保留**该 worktree，否则可以立即清理。
- **子 Agent 隔离 + worktree 隔离 = 上下文与文件都隔离**，这是并行改同一仓库时最稳的组合；但**代价是合并**：worktree 只是分开改，**最后仍要审查差异、解决冲突并运行验证**——**这正是原稿「Worktree 隔离不等于自动合并」的准确含义**。
- **官方也提醒了成本**：「**同时跑多个会话或多个子 Agent 会成倍放大 token 用量**。」**子 Agent 不是免费加速**——原文这句判断在官方口径下完全成立。

---

## ⚠️ 常见误区

**误区一：「只要项目里有 CLAUDE.md，规则就一定会被遵守。」**
**CLAUDE.md 是上下文，不是强制配置。** 官方文档写得很明确：「**Claude 把 CLAUDE.md 文件和 auto memory 当作上下文对待，而不是被强制执行的配置**。要无条件阻止某个动作，无论 Claude 如何决定，**应该用 PreToolUse hook**。」而且 CLAUDE.md 自身还有失效机制——**auto memory 只加载前 200 行或 25KB**，超出的部分根本进不了上下文；**子 Agent 在默认 worktree 下不加载该 worktree 根目录的 CLAUDE.md**。**"我写进项目文件了"是必要条件，不是充分条件。**

**误区二：「多开几个对话就等于多 Agent 并行，互不干扰。」**
**对话隔离的是上下文，不是文件，更不是运行时状态。** 两个对话在同一个工作目录里改同一个文件照样互相覆盖；而且恢复会话时**很多启动参数不会自动恢复**（`--mcp-config`、`--plugin-dir`、`--add-dir`、`--settings`），**后台任务也不恢复**。**这正是原稿「开两个对话却共用同一工作目录，仍可能互相覆盖文件」的场景**，也是为什么需要 Worktree 这层。

**误区三：「子 Agent 就是更快的对话，跑起来就行。」**
子 Agent 的收益**不是速度，是上下文与权限**。官方给的使用条件很明确：**侧任务会淹掉主对话、而你之后不会再引用那些内容**。同时它有真实成本：**自己的请求照样计入用量限制**、**description 常驻占用主上下文（合计超 15,000 token 会告警）**、**默认仍在同一个工作目录**（需要 `isolation: worktree` 才有独立文件副本）。**"拆得越多越快"是本主题最常见的误判。**

**误区四：「Worktree 隔离 = 代码沙箱，安全的。」**
**它隔离的是编辑位置与 git 路径，不是系统调用。** 官方明确：这些检查**不跟踪 shell 命令写了哪些文件**，因此**没有在主检出里运行 git 但把文件写进去的命令不会被拦**。加上两个易漏的细节：**hook 的 `${CLAUDE_PROJECT_DIR}` 仍指向主检出**（hook 在主检出的代码上执行），以及**子 Agent 的 worktree 默认分支与 `--worktree` 相同、且不加载该 worktree 根的 CLAUDE.md**。**把 worktree 当沙箱，是安全模型上的高估。**

**误区五：「隔离做完了，剩下的交给模型合并就行。」**
**Worktree 隔离不等于自动合并**（原稿原话），而且**合并的判断依据是人工审查 + 测试**。子 Agent 完成后，Claude Code 的处理是机械的：**有改动/未跟踪文件/新提交就保留 worktree，否则清理**——**它按"有没有产物"决定留不留，不按"内容对不对"决定**。子 Agent 报告的结论也需要你独立核查——**官方对子 Agent 的定义就是"在独立上下文里工作并返回总结"，它不会替你验收。**

---

## 四、落地 Checklist

## ✅ Checklist

### 立即可做（5 分钟内）

- [ ] 列出你正在用的四层机制：项目级规则文件在哪、当前对话/子会话怎么划分、资料任务是否已委派、并行改代码是否已隔离工作树。
- [ ] 检查你的项目规则文件里**有没有写"每次都要做"的事**——如果有，确认它是用**上下文**写的还是用**hook/权限规则**写的。
- [ ] 确认**当前两个并行会话是否在同一个工作目录**（是的话，就是原稿说的"互相覆盖"场景）。

### 本周实践

- [ ] 长期规则与产物归项目，不依赖单一会话记忆。
- [ ] 新对话交接当前目标、状态、关键证据和未完成项。
- [ ] 子任务有独立输入、输出与验收方式。
- [ ] 并行改代码时使用隔离工作树并核对合并差异。
- [ ] 按官方口径把规则文件**分层**：组织级（Managed policy）/ 用户级（`~/.claude/CLAUDE.md`）/ 项目级（`./CLAUDE.md` 或 `./.claude/CLAUDE.md`）/ 本地级（`./CLAUDE.local.md`，入 `.gitignore`），**明确哪条规则该放哪一层**。
- [ ] 给**阶段交接**写一个固定模板（已完成 / 已确认决定 / 未解决问题 / 下一步 / 相关文件与产物 ID），**不要依赖会话压缩后的摘要**。
- [ ] 写**"恢复会话要重新传哪些参数"的清单**（MCP 配置、插件目录、附加目录、额外设置、fallback model），避免"恢复后能力凭空少了一半"。
- [ ] 子 Agent 的**description 控制在简短范围**（细节写进它的 system prompt），并检查**所有自定义子 Agent 的 description 总量是否接近 15,000 token 上限**。
- [ ] 子 Agent 的**工具权限按需最小化**（只读任务就不给 Write/Edit），并确认它**是否需要 `isolation: worktree`**。
- [ ] 并行修改时**确认 worktree 的隔离是否真的生效**：检查是否有指向主检出的编辑被拒绝、`.claude/worktrees/` 是否已加入 `.gitignore`、依赖安装是否在 worktree 内完成。

### 进阶挑战

- [ ] 建立**四层的显式登记**：项目规则索引、活跃会话清单、子 Agent 目录（用途/工具/模型/是否 worktree 隔离）、worktree 生命周期（谁负责清理、何时清理）。
- [ ] 把**"需要强制执行的规则"从上下文里搬出来**：能用 hook / 权限规则约束的不写在提示词里，**并区分"引导"与"阻断"两类约束**。
- [ ] 给子 Agent 设计**可独立验收的输出契约**（结论 + 证据定位 + 建议动作），而不是让它"返回一个总结"。
- [ ] 为并行分支定义**合并前的验证清单**（diff 审查、冲突解决、测试通过、生成物一致），把"隔离"闭环到"交付"。
- [ ] 做一次**上下文/文件双隔离演练**：子 Agent 用 `isolation: worktree`，跑完后核对它是否真的没碰主检出、规则是否按预期加载（注意 worktree 根目录的 CLAUDE.md 可能不加载）。
- [ ] 给会话**建立成本与生命周期的度量**：子 Agent 数量、description 占用 token、worktree 数量与残留、每次并行任务的 token 放大倍数——**隔离机制本身也是要还的债**。

---

## 📚 来源与边界

### 原始来源（原稿保留）

- 对应[原始材料](../origanl/35-Agent越用越乱？先理清项目、对话、子Agent和Worktree四层边界.md) —— 本文的论点骨架来自原稿；原文主张**保留不动**。
- 原稿「项目/对话/子 Agent/Worktree 解决四种不同的混乱」「对话压缩不等于任务状态保存」「Worktree 隔离不等于自动合并」「子 Agent 不是免费加速」四个判断，本次富化把它们**锚定到 Claude Code 官方文档的对应机制**上（CLAUDE.md 分层与"上下文非强制配置"、resume/fork 的还原边界、子 Agent 的上下文与工具权限、worktree 的四类强制检查与盲区、并行方式选择表）。

### 一手权威源（本次富化补充，均为实际访问）

**核心 6 条**

1. [Claude Code 官方文档：How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) —— **厂商官方文档**：支撑「Claude Code 自动加入的上下文包括**你的 CLAUDE.md 文件**、输出风格的指令、以及**"我刚编辑过的文件已在磁盘上发生变化"的提示**」「会话可 `--continue` / `--resume` 恢复（**同一 session ID 追加消息**），可 `--fork-session` 或 `/branch` **复制历史到新 session ID 而原会话不变**」「**checkpoints 可以撤销文件改动**，权限模式控制 Claude 未经询问能做什么」——本文"对话层边界"的框架来源。
2. [Claude Code 官方文档：Manage Claude's memory](https://code.claude.com/docs/en/memory) —— **厂商官方文档（本文项目层的核心一手源）**：支撑「**CLAUDE.md 由你写、装指令与规则；auto memory 由 Claude 写、装学习与模式**」「CLAUDE.md 作用域=项目/用户/组织，auto memory = **按仓库、跨 worktree 共享**」「auto memory **最多加载 MEMORY.md 前 200 行或 25KB（以先到者为准）**」「CLAUDE.md 四个作用域按加载顺序：**Managed policy → User（`~/.claude/CLAUDE.md`）→ Project（`./CLAUDE.md` 或 `./.claude/CLAUDE.md`）→ Local（`./CLAUDE.local.md`，加进 `.gitignore`）**，**越具体越后加载、优先级越高**」「目录层级中位于工作目录之上的 CLAUDE.md 在启动时加载，子目录里的按需加载」「**CLAUDE.md 与 auto memory 是上下文，不是被强制执行的配置；要无条件阻止动作请用 PreToolUse hook**」——本文 Q1 与误区一的直接依据。
3. [Claude Code 官方文档：Create custom subagents](https://code.claude.com/docs/en/sub-agents) —— **厂商官方文档**：支撑「**每个子 Agent 在自己的上下文窗口运行，带自定义系统提示词、特定的工具访问权限与独立权限，只返回总结**」「使用条件：**侧任务会用搜索结果、日志或文件内容淹掉主对话，且你之后不会再引用它们**」「**Explore 与 Plan 的 Write 和 Edit 被拒绝，只读工具**」「**子 Agent 自己的请求也计入与主对话相同的用量限制**」「**所有自定义子 Agent 的 description 合计超过 15,000 token 会在启动时警告并显示总数**，细节应移到只在运行时加载的 system prompt」「**子 Agent 工作在同一个会话内**；要跑多个独立会话应改用 agent view / agent teams / 跨会话消息」——本文 Q3 与误区三的直接依据。
4. [Claude Code 官方文档：Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees) —— **厂商官方文档（本文 Worktree 层的核心一手源）**：支撑「`--worktree` / `-w` 在 **`.claude/worktrees/<name>/`** 创建，**分支名 `worktree-<name>`**；**建议把 `.claude/worktrees/` 加进 `.gitignore`**」「**隔离的四类强制检查**：编辑指向主检出被阻断、工作目录解析到主检出被阻断、git 重定向（`git -C`/`--git-dir`/`GIT_DIR`/`GIT_WORK_TREE`/`cd`）被阻断、**命令形态无法验证时被阻断且不可关闭**」「**这些检查不跟踪 shell 命令写了哪些文件**，因此 `cp` 或 shell 重定向写入主检出**不会被拦**」「**hook 的 `${CLAUDE_PROJECT_DIR}` 留在启动时的项目根**，`cwd` 才跟随 worktree」「子 Agent 加 `isolation: worktree` 后**始终在自己的 worktree 运行**；完成后**有改动/未跟踪文件/新提交则保留** worktree；子 Agent worktree **默认从仓库默认分支切出**（除非 `worktree.baseRef="head"`）；**子 Agent 的指令文件取自主对话**，且**不加载该 worktree 根目录的 CLAUDE.md 与 `.claude/rules/`**」「`permissions.blockWritesOutsideWorkingDirectories` 开启时 **`EnterWorktree` / `ExitWorktree` 工具会被移除或调用被拒**」——本文 Q4、误区四的直接依据。
5. [git 官方文档：git-worktree](https://git-scm.com/docs/git-worktree) —— **项目一手官方文档**：支撑「**一个仓库可以同时检出多个分支**」「与主工作树相对的叫 **linked worktree**，共享同一份仓库历史与远端」「用完以 `git worktree remove` 移除；**有锁时需先 `git worktree unlock`**」「`git worktree list` 列出所有工作树」「`git worktree add` 默认以路径最后一段作为新分支名」——本文"Worktree = 独立目录 + 共享历史"这一技术底座的权威定义。
6. [Claude Code 官方文档：Run agents in parallel](https://code.claude.com/docs/en/agents) —— **厂商官方文档**：支撑「**五种并行方式**：subagents / agent view / agent teams / dynamic workflows / projects，以及三个辅助工具 worktrees / cross-session messaging / `/batch`」「**关键三问**：谁协调？工人之间需要互相通信吗？**任务是否触及同一批文件？**」「**触及同一批文件就用 worktree 隔离**；**agent teams 不为队友分配 worktree，因此要通过划分工作来避免文件冲突**」「**同时跑多个会话或子 Agent 会成倍放大 token 用量**」——本文 Q5 的决策框架来源。

**补充来源（正文中已就地引用）**

- [Claude Code 官方文档：Manage sessions（resume / branch）](https://code.claude.com/docs/en/sessions) —— 厂商官方文档：支撑「**resume 会还原**：对话历史（压缩过的会话从 `Conversation compacted` 行继续，**被压缩掉的原始消息不再加载**）、**崩溃时仍在运行的工具调用不会被重跑**、模型、Agent（保留工具限制与模型）、**权限模式**、活跃 goal、会话级定时任务」「**resume 不会还原**：`--mcp-config`、`--plugin-dir`、`--add-dir`、`--settings`、`--fallback-model` 等启动参数需再次传入；**后台 Bash 与 monitor 任务不恢复**；**后台子 Agent / workflow 只显示一条"未完成"记录，不会自动续跑**」——本文 Q2 的逐条依据。

### 结论的规范性质说明

- **厂商官方文档中的硬性事实（可引用）**：CLAUDE.md 的四个作用域与加载顺序；auto memory 的 200 行 / 25KB 上限；"CLAUDE.md 与 auto memory 是上下文而非强制配置，需用 PreToolUse hook 强制"；子 Agent 独立上下文窗口与独立工具权限；Explore/Plan 为只读；自定义子 Agent description 合计 15,000 token 告警阈值；worktree 的默认路径 `.claude/worktrees/<name>/` 与分支命名 `worktree-<name>`；worktree 的四类强制检查与其盲区；`isolation: worktree` 的子 Agent 行为与"不加载该 worktree 根的 CLAUDE.md"；git worktree 的 linked worktree 定义与 `remove`/`unlock` 命令。
- **社区共识框架（非强制规范）**：把"上下文隔离 / 权限隔离 / 文件隔离 / 运行时状态隔离"四类隔离分开讨论；阶段交接模板字段（已完成 / 已确认决定 / 未解决问题 / 下一步）；子 Agent 输出契约（结论 + 证据 + 建议）；先判断"谁协调 / 是否通信 / 是否同文件"再选机制的决策顺序——这些是**行业通行做法**，与官方文档口径一致，但官方并未把"四层边界"写成规范条目。
- **本库作者的归纳（非任何来源原话）**：原稿的"办公室比喻"与四层划分、"先判断混乱发生在信息、任务还是文件再选隔离机制"、"对话隔离信息，Worktree 隔离文件"的对照句，以及本文对"引导 vs 阻断"两类约束的区分、隔离机制本身是"要还的债"的成本视角——均为**本库作者的归纳**。
- **不确定项 / 引用注意**：
  - **本主题时效性变化大**：Claude Code 的 worktree 能力、`isolation: worktree`、`EnterWorktree` / `ExitWorktree` 工具、`worktree.baseRef` / `worktree.bgIsolation` 等设置项均在 2026 年内持续演进，文档中还记录了「**Before v2.1.212，非交互式 resume 会停留在启动目录**」这类版本差异。**引用具体行为前应核对当期版本号。**
  - **权限模式与模型别名在文中出现过多个版本差异**（例如 Explore 在不同平台上跟随 Fable 或 Opus 的差异），**不要把某个平台的观察当成通用结论**。
  - **git worktree 的行为是 git 官方语义，Claude Code 的隔离检查则是 Claude Code 的实现策略**，两者不能互相推导——**git 本身不会阻止你写主检出的文件**。
  - **官方文档中大量条目带有"仅交互式 / 需开启某开关 / 某版本起生效"的限定**，引用时必须连同限定条件一起给出。

---

## 五、总结（一句话带走）

## 💡 一句话带走

> **对话隔离信息，Worktree 隔离文件；两者不能互相替代。**
