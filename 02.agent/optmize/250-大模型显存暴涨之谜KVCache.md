# 250. 大模型显存暴涨之谜：KV Cache

> 视频：https://www.douyin.com/video/7659019290100423066
> 豆包来源：https://www.doubao.com/chat/38451732833947394
> 依据：独立会话两轮完整回复；未独立核验原片，不是经核实的视频逐字稿。

## 核心结论

长对话、高并发时吃掉显存的不是模型权重，而是 **KV Cache**。它的本质是“用显存（空间）换算力（时间）”：历史 token 的 K、V 在因果掩码下永远不变，可以缓存复用，新 token 只算自己这一步。代价是显存随上下文长度线性膨胀，并把推理瓶颈从算力推向显存带宽。

## 为什么需要 KV Cache

Decoder-only 模型是自回归生成：没有缓存时，每生成一个新 token 都要把整段历史重新跑一遍前向传播。

- 例子：提示词 3 个位置，生成 3 步分别处理 3、4、5 个位置，共 12 次位置计算，而真正新增的只有 3 个词。
- 放大到 1000 token prompt 生成 1000 token：朴素做法累计约 1,499,500 次位置计算，而只算该算的不到 2000 次，即 **99% 以上算力花在重算历史**。
- 自注意力单次复杂度是序列长度的平方，逐步重算全序列会让总计算量恶化为三次方级累加。

## 为什么历史可以缓存（复用依据）

关键不是“Transformer 没有循环隐状态所以不能只喂新词”，而是**因果掩码**：注意力矩阵右上三角被置为 −∞，每个位置只能看到自己和之前的词。

只要模型权重固定、前缀文本不变、位置编码规则确定，历史位置在每一层的输出就**具有时间不变性**，未来生成再多 token 也不会改变它。因此历史结果可以原样复用。

## 为什么只存 K、V，不存 Q

`Attention = softmax(QKᵀ/√d)V` 中三者职责不同：

- **Q**：当前位置发起的查询请求，只服务当前这一步，用完即抛；历史位置的 Q1/Q2/Q3 在各自生成时刻已完成使命，存下来只浪费显存。
- **K**：每个位置对外供匹配的标签；**V**：每个位置真正贡献的内容。新词的 Q 要与**全部历史 K** 打分、再对**全部历史 V** 加权，所以 K、V 是跨时间步被反复读取的资产。
- 也不能缓存注意力权重矩阵：换了新的 Q，点积结果整组不同，权重必须实时重算。

## Prefill 与 Decode 两阶段

| 阶段 | 输入规模 | 做什么 | 瓶颈 |
|---|---|---|---|
| Prefill | 整段 prompt（成百上千 token） | 并行算完，预测首个新词，并把每层 K/V 写入显存建立初始缓存 | 算力受限 Compute Bound |
| Decode | 每步 1 个 token | 只算该位置的 Q/K/V，K/V 追加到缓存末尾，用 Q 读全部历史 K/V，输出一词 | 访存带宽受限 Memory Bandwidth Bound |

有了 KV Cache，上例变成 1 次 prefill 处理 1000 位置 + 1000 步 × 1 位置 ≈ 2000 位置，计算量下降近三个数量级。

## 显存账（以 Llama2 70B 为例）

单 token 字节数 = 2 × 2 × 层数 × KV 头数 × 头维度（第一个 2 是每层存 K 和 V，第二个 2 是 FP16/BF16 每数 2 字节）。

- 标准多头：2×2×80×64×128 = 2,621,440 B ≈ **2.5 MB/token**。
- 4096 token 上下文 ≈ 10 GB；50 并发 ≈ 500 GB，仅 KV 就需要 7 张 80GB A100（不含权重）。
- 128k 上下文单用户可膨胀到约 320 GB。
- 正因如此，真实 Llama2 70B 用 **GQA**：每 8 个查询头共用一组 K/V，KV 头数 64→8，单 token 降到约 0.31 MB。

Decode 阶段每搬 1 字节约做 1 次计算，而 A100 需要约 150 次/字节才能喂饱计算单元，所以单卡本地推理“算力看着高、吐字上不去”，卡点是搬数据。

## 优化路线分层记忆

- 架构层：MQA / GQA 共享 K/V；DeepSeek MLA 低秩压缩。
- 系统层：PagedAttention（vLLM 核心），像 OS 内存分页那样把 KV Cache 切成块分配，减少碎片、提升并发吞吐。
- 算法层：KV 量化（FP16/BF16 → INT8/INT4）、FlashAttention/FlashDecoding、前缀缓存、滑动窗口注意力、投机采样。
- 目标统一：有限显存承载更长上下文、更多并发。

## 面试口述

自回归生成如果不用缓存，每步都要重算全部历史，位置计算量按长度平方级累加、总量退化成立方级，绝大部分算力浪费在重复劳动上。因果掩码保证历史位置各层输出永不改变，所以可以缓存复用。注意力的公式里 Q 只属于当前这一步、用完即抛，历史的 K 和 V 会被后续每一步反复读取，因此只缓存 K、V，叫 KV Cache；注意力权重也不能存，因为换了新 Q 权重就全变了。工程上分 Prefill 与 Decode：Prefill 并行建立缓存、算力受限；Decode 每步一个 token、要搬全部权重和 KV Cache，转为访存带宽受限。代价是显存随上下文线性增长，Llama2 70B 标准 MHA 约 2.5MB/token，4096 上下文就近 10GB，所以用 GQA/MQA/MLA 压缩头共享、PagedAttention 分页管理、KV 量化与投机采样来优化。一句话：KV Cache 是大模型推理的短期记忆，用显存换算力，是推理优化的共同出发点。

> **补充核算（据官方公式与公开 config 复算）**：单 token 字节数 = 2 × 层数 × KV 头数 × 头维度 × 精度字节数。以 Llama 2 70B 为例：hidden_size 8192、层数 80、查询头 64、KV 头 8（GQA）、头维度 128、FP16 2 字节 → 标准 MHA 为 2×80×(64×128)×2 = 2,621,440 B ≈ 2.5 MB/token；GQA 为 2×80×(8×128)×2 = 327,680 B ≈ 0.31 MB/token（恰为 H/G = 64/8 = 8 倍关系）。128k 上下文按标准 MHA 复算约 343.6 GB（原文「约 320 GB」为同量级的近似值）。

---

## 🔍 深度追问

> 前面八节把 KV Cache 的原理、显存账和优化路线铺开了。下面五问是**面试官围绕「显存暴涨」这个现象**最常追问的方向——他想确认的是：**你能不能把公式当场算出来，而不是只会背结论。**

**Q1：面试官问「KV Cache 到底怎么算显存？现场给我算一个。」**

要点：**先写公式，再代入数字，最后说清每个因子的来源。**
- NVIDIA 官方给出的公式是：**单 token 的 KV Cache 字节数 = 2 × (num_layers) × (num_heads × dim_head) × precision_in_bytes**；**第一个 2 表示 K 和 V 两份矩阵**。官方明确指出：**通常 (num_heads × dim_head) 就等于 transformer 的 hidden_size（d_model）**，这些属性**可以在 model card 或 config 文件里查到**。
- NVIDIA 给的**总量公式**是：**总字节数 = batch_size × sequence_length × 2 × num_layers × hidden_size × sizeof(FP16)**，并给了一个算例：**Llama 2 7B、16-bit、batch size = 1 时，KV Cache = 1 × 4096 × 2 × 32 × 4096 × 2 bytes ≈ 2 GB**。
- 现场演算 Llama 2 70B（本文正文已用这个模型）：**hidden_size = 8192、num_layers = 80、num_attention_heads = 64、head_dim = 128（8192 / 64 = 128）、FP16 = 2 bytes**：
  - **单 token = 2 × 80 × (64 × 128) × 2 = 2,621,440 B ≈ 2.5 MB/token**（与正文一致）。
  - **4096 token = 2,621,440 × 4096 ≈ 10.7 GB ≈ 10 GB**（正文一致）。
  - **50 并发 = 50 × 10.7 GB ≈ 537 GB**，**按 80GB A100 裸算需要 7 张**（正文一致）。
  - **128k token = 2,621,440 × 131,072 ≈ 343.6 GB**（正文说"约 320 GB"，**属同一量级但略有偏差，面试时按 343.6 GB 报更准**）。
- **必须补一句 GQA 的账**：Llama 2 70B 用 GQA，**num_key_value_heads = 8**（官方模型卡与 Ollama 元数据均可查：`head_count 64` / `attention.head_count_kv 8`）。**单 token = 2 × 80 × (8 × 128) × 2 = 327,680 B ≈ 0.3125 MB/token**——**正好是 MHA 的 1/8**，与正文"约 0.31 MB"一致。**GQA 的缩减倍数正是 H/G = 64/8 = 8。**
- **结尾一句**：**「所以显存账不需要神秘——四个数：层数、KV 头数、头维度、精度，乘以 2（K 和 V）。」**

**Q2：面试官问「为什么是『用显存换算力』？不缓存不行吗？」**

要点：**把「省了多少」和「代价是什么」都算出来。**
- **省的部分**：正文那个 1000 prompt + 1000 生成的例子——朴素做法累计 **1,499,500 次位置计算**（= 1+2+…+1000 加上后续每步的累加量级），**而带缓存后只需 1 次 prefill 处理 1000 位置 + 1000 步 × 1 位置 ≈ 2000 位置**，**下降近三个数量级**。**这就是"用显存换算力"的含义：把重复计算换成一次性的显存占用。**
- **为什么能省**：**因果掩码**（attention mask 上三角置 −∞，每个位置只能看到自己和之前的词）保证了**历史位置的输出具有时间不变性**——只要权重固定、前缀不变、位置编码规则确定，**历史 K/V 永远不变，可以原样复用**。
- **代价的部分**：**KV Cache 显存随 batch_size × sequence_length 线性增长**，而**模型权重是固定的**。所以**长上下文、高并发场景下，KV Cache 会超过权重成为显存主项**——这就是「显存暴涨之谜」的答案。
- **一个容易被追问的边界**：**为什么不能只存 K 不存 V？** 不行——**Attention = softmax(QKᵀ/√d)V，V 是被加权求和的内容项，必须保留**；同理 **Q 不能存**（只服务当前步，用完即抛），**注意力权重矩阵也不能存**（新 Q 一换，点积结果整组不同）。
- **加分点**：**「缓存的前提是『前缀不变』。如果前缀变了，缓存就失效了——这就是前缀缓存（prefix caching）能省显存、而『每轮重写系统提示』会白白浪费缓存的原因。」**

**Q3：面试官问「Decode 阶段为什么是带宽瓶颈，不是算力瓶颈？」**

要点：**用 roofline 的方式给出量级对比。**
- **NVIDIA A100 官方数据表（可查）**：**A100 80GB SXM 的 GPU Memory Bandwidth = 2,039 GB/s**（**40GB SXM / PCIe 为 1,555 GB/s**）；**Peak FP16 Tensor Core = 312 TF（开启结构化稀疏为 624 TF）**；**TF32 = 156 TF / 312 TF**。
- **换算成「算力/带宽」比**：**312 TFLOPS ÷ 2.039 TB/s ≈ 153 FLOP/byte**。**这正好解释了正文那句「A100 需要约 150 次/字节才能喂饱计算单元」——数字来源清楚了。** ⚠️ **注意这是把「峰值 FP16 张量算力」与「HBM 带宽」相比的粗略 roofline，正文那个「150 次/字节」应理解为这个量级估计，不是精确 roofline 上界**（真实可达算力会因 kernel 效率、非矩阵算子占比等低于峰值）。
- **机制解释**：Decode 每生成 1 个 token，**都要把全部模型权重 + 全部历史 KV Cache 从 HBM 读一遍**，但只做 1 个 token 的矩阵乘。**所以「搬的比算的多」，瓶颈必然在访存带宽。**
- **Prefill 对比**：**成百上千个 token 并行处理，算术强度高，是算力受限（Compute Bound）**；**Decode 每步 1 token，算术强度极低，是访存带宽受限（Memory Bandwidth Bound）**。**这正是「Prefill 快、Decode 慢」的物理原因，也是「TTFT 与 TPOT 要分开优化」的原因。**
- **工程含义**（加分点）：**带宽受限意味着「加大 batch 几乎不增加单 token 延迟，却能大幅提升整体吞吐」**——因为权重与 KV 是被多个请求**共享读取**的。**这就是 PagedAttention、continuous batching 这类系统的价值来源。**

**Q4：面试官问「PagedAttention 具体解决什么问题？跟普通分页有什么区别？」**

要点：**它解决的是「碎片化与预留过度」，不是「算法更优」。**
- **vLLM 官方博客给出的问题诊断**（可直接引用）：
  - **KV Cache 很大**：**LLaMA-13B 的单条序列就占 1.7 GB**；
  - **KV Cache 是动态的**：大小取决于序列长度，**高度可变且不可预测**；
  - **现有系统浪费 60%–80% 的显存**，原因是**碎片化（fragmentation）与过度预留（over-reservation）**。
- **PagedAttention 的做法**：**受操作系统虚拟内存分页启发，把每条序列的 KV Cache 切成固定 token 数的 block，block 在物理内存中不必连续**，**通过 block table 把逻辑块映射到物理块**，**物理块按需分配**。类比是：**block 是页、token 是字节、sequence 是进程。**
- **效果（官方数字）**：**浪费只发生在序列的最后一个 block 上，实际显存浪费低于 4%**（近乎最优利用）；**吞吐相比 HuggingFace Transformers 最高 24×，相比 TGI 最高 3.5×**（测试环境：LLaMA-7B @ A10G、LLaMA-13B @ A100 40GB，ShareGPT 数据集采样输入/输出长度）。
- **论文口径要区分**：**vLLM 论文（arXiv:2309.06180）摘要给出的是「相比 FasterTransformer 与 Orca 等 SOTA 系统，在同等延迟下吞吐提升 2–4×」**——**这是论文与博客口径的差异，两者都真实，引用时说清出处**。
- **第二个优势：内存共享**。**官方数字：parallel sampling / beam search 这类采样算法的内存开销最多可降 55%，对应吞吐最高 2.2× 提升。** 实现方式是**block table 映射 + 引用计数 + Copy-on-Write**。
- **一句话总结**：**「PagedAttention 不让 KV 变小，它让 KV 不浪费——把碎片和预留从 60–80% 压到 4% 以内，同样的卡能塞进更多并发。」**

**Q5：面试官问「架构层优化（GQA/MQA/MLA）到底省在哪？为什么不直接量化？」**

要点：**三层优化各管一件事，互不替代。**
- **架构层（改「存什么」）**：
  - **MQA（Multi-Query Attention）**：所有查询头共享**一组** K/V，**G = 1**，最激进；
  - **GQA（Grouped-Query Attention）**：**每 G 个查询头共享一组 K/V**，**KV Cache 缩小约 H/G 倍**。**Llama 2 的 34B 与 70B 就使用 GQA 以改善推理可扩展性**；Llama 2 70B 的 H/G = 64/8 = 8，与正文"0.31 MB/token"完全对得上。
  - **MLA（Multi-head Latent Attention，DeepSeek-V2，arXiv:2405.04434）**：**低秩联合压缩（low-rank key-value joint compression）**，**把 KV Cache 压缩进一个潜在向量（latent vector）**。论文原话是：**既有方法在减少 KV Cache 时往往牺牲性能，而 MLA 在显著压缩 KV Cache 的同时性能优于 MHA。**
  - **要点**：**这三者改的是「每个 token 存多少」，是模型架构决定的，训练时就定死了**，推理时无法改。
- **系统层（改「怎么放」）**：**PagedAttention 改的是内存布局与调度**，**它不改变单 token 的字节数**，只消除浪费。
- **算法层（改「怎么算」）**：**KV 量化（FP16/BF16 → INT8/INT4）、FlashAttention/FlashDecoding（降低访存次数）、前缀缓存（复用相同前缀的 KV）、滑动窗口注意力（限制可见历史长度）、投机采样（小模型起草、大模型验证，减少大模型 decode 步数）**。
- **为什么不能只量化？** **量化是有损的**——**降低精度会引入数值误差，影响输出质量；而 GQA/MLA 是在训练阶段就用相应机制学出来的，本身不引入额外误差**。**反过来说，量化适用范围更广（不改架构即可用），GQA/MLA 受限于模型是否这样训练过。** **所以它们是「叠加使用」而非「二选一」。**
- **前缀缓存的现代实现值得单独提**：**vLLM 的 Automatic Prefix Caching（APC）通过 `enable_prefix_caching=True` 开启**——**它缓存已有查询的 KV，新查询若共享前缀即可直接复用**。**这正好呼应 Q2 的结论：「前缀不变才能复用」。** 注意它与 [22 篇](./22-缓存命中率高还贵？先看Agent重复输入总量.md) 讲的厂商侧 prompt caching 是**两个层次**：**一个是服务端跨请求复用 KV（省显存、省 prefill），一个是计费折扣（省钱）**。

---

## ⚠️ 常见误区

**误区一：「KV Cache 是显存暴涨的唯一原因。」**

**是主要原因，不是唯一原因。** 正文自己已经写清了另外两项：**模型权重**（70B 模型 FP16 约 140GB，本身就要多卡）和**激活值 / 框架开销 / CUDA context**（常被忽略的固定开销）。**完整的显存账应该是「权重 + KV Cache + 激活 + 运行时开销 + 碎片与预留」。** 面试时把这四项列全，比只说 KV Cache 更显专业——**KV Cache 只是「随请求数与上下文长度增长」的那一项，因而在长上下文高并发下成为主导项。**

**误区二：「有缓存就一定更快，所以缓存越多越好。」**

**KV Cache 省的是「重复计算」，代价是「显存」，而且在 Decode 阶段**加速比会被带宽吃掉**。**所以真正的优化目标不是「缓存更多」，而是「用最少的显存承载最多的有效并发」。** 更关键的是：**缓存有前提——前缀必须不变。** **每轮往系统提示里追加时间戳、随机 ID、动态内容，会让前缀每轮都变，缓存全部失效**，**这时你付了显存却拿不到复用收益**。**这与 [22 篇](./22-缓存命中率高还贵？先看Agent重复输入总量.md) 里「前缀稳定性决定缓存收益」是同一条结论的两面：一面讲钱，一面讲显存。**

**误区三：「有了 KV Cache，Attention 的计算量就从 O(n²) 降下来了。」**

**没有。** KV Cache 省掉的是**「把历史重跑一遍」的那部分前向计算**，**但每一步 decode 仍然要算 Q 与全部历史 K 的点积（O(n)），再对全部历史 V 加权求和**——**所以单步 decode 的注意力计算仍是 O(n)，n 个 token 总共仍是 O(n²) 的注意力 FLOPs**。**真正被改变的是「前向传播的次数」与「KV 的搬运量」，不是注意力的复杂度。** 混淆这一点会导致对 FlashAttention 这类「不改变复杂度、但显著降低访存」的优化理解错位：**FlashAttention 的价值在 IO 复杂度优化（避免把 O(n²) 的注意力矩阵写回 HBM），不在降低 FLOPs。**

**误区四：「PagedAttention 是注意力算法上的改进，所以能提高模型精度。」**

**它不改变模型的任何计算结果。** PagedAttention 是**内存管理与调度技术**——**把 KV Cache 切成 block 存到非连续内存，通过 block table 映射，按需分配物理块**。**它优化的是「同样显存能跑多少并发」和「碎片浪费多少」，与模型输出质量无关。** vLLM 官方博客给出的对照数字是**「浪费从 60–80% 降到 4% 以内」「吞吐最高 24×（vs HF）」**——**全是系统指标，没有一个是精度指标。** **把它说成「新的注意力机制」是常见误解。**

**误区五（补充）：「所有『省显存』的技术都可以直接叠加。」**

**它们之间有真实的取舍与前提，不能简单相加。** 几个必须知道的点：
- **GQA/MQA 改架构 → 推理时不可用**：**只有模型本身就是这样训练/转换出来的才能用**，**不能给一个标准 MHA 模型在推理时「改成分享 K/V」**。
- **MLA 的压缩是有秩损失约束的**：DeepSeek-V2 论文的表述是**「在减少 KV Cache 的同时性能优于 MHA」**——**这是通过低秩联合压缩 + 训练时的解耦设计达成的，不是推理时打个折就能得到的效果。**
- **KV 量化与 MLA/GQA 叠加时要看数值稳定性**：**精度降低与压缩率之间不是线性的**，**端到端质量必须用固定评测集回归验证**，而不是看显存省了多少。
- **前缀缓存有命中率上限**：**只有真正共享前缀的请求才能复用**；**若每个请求的前缀都不同（多租户、动态系统提示），APC 的收益接近零**。

---

## 六、实践 Checklist

### 立即可做（5 分钟内）

- [ ] 记住单 token 公式：2 × 层数 × KV 头数 × 头维度 × 精度字节数。（原稿要点）
- [ ] 用 Llama 2 70B 现场算出 2.5MB/token 与 4096 上下文约 10GB。（原稿要点）
- [ ] 分清 Prefill（算力受限）与 Decode（带宽受限）。(原稿要点）
- [ ] 能说清 GQA/MQA/MLA 属架构层、PagedAttention 属系统层。（原稿要点）
- [ ] **打开目标模型的 `config.json`，抄下 `num_hidden_layers` / `num_attention_heads` / `num_key_value_heads` / `hidden_size` 四个数**——**这是所有显存账的唯一输入，抄错一个后面全错。**

### 本周实践

- [ ] **做一张自己的显存预算表**：**权重（参数量 × 精度）+ KV Cache（batch × seq × 2 × layers × kv_heads × head_dim × bytes）+ 激活 + 运行时开销 + 预留**，**并按目标并发数与上下文长度代入**。
- [ ] **用公式做敏感性分析**：**分别把 batch、seq、精度、kv_heads 各翻倍，看哪一项最先撑爆显存**——**通常结论是 batch × seq 的乘积项**，这能直接指导「优先限并发还是优先限长度」。
- [ ] **对照官方文档核一遍 A100 的两个数**：**80GB SXM 带宽 2,039 GB/s、FP16 Tensor Core 312 TF**，**自己算 312/2.039 ≈ 153 FLOP/byte**，**验证「约 150 次/字节」的来源**（记住它是峰值口径的量级估计）。
- [ ] **实测一次前缀缓存命中**：**用 vLLM 开 `enable_prefix_caching=True`，用两个共享长前缀的请求测一遍**，**观察第二个请求的 prefill 是否明显变短**；**再用一个每次都不同的前缀测一遍，对比差异**。
- [ ] **检查你的 Agent 系统提示里有没有「每轮变化」的内容**（时间戳、请求 ID、动态注入的上下文）：**如果有，考虑把它移到消息末尾或做成后缀**，**保住前缀的稳定性**（这同时影响 [22 篇](./22-缓存命中率高还贵？先看Agent重复输入总量.md) 讲的厂商侧缓存命中率）。
- [ ] **做一次显存实测对照**：**同一模型、同一上下文，分别用开启/关闭 PagedAttention 与 prefix caching 的配置跑，观测 `nvidia-smi` 的显存占用与吞吐**——**把 60–80% 浪费 vs 4% 以内的说法落到自己的数据上。**

### 进阶挑战

- [ ] **算清楚「显存 → 并发」的换算**：**给定一张 80GB 卡，先扣掉权重与开销，剩下的除以「单序列 KV 大小」得到理论并发上限**，**再乘以 PagedAttention 后的有效利用率**，**得到实际可承载并发**——**这是容量规划的基本动作。**
- [ ] **设计一个「KV 预算」策略**：**按请求类型分配上下文上限**（短问答短上限、长文档任务长上限但少并发），**在入口处做 admission control**，**而不是等 OOM 再处理**。
- [ ] **评估 MLA 类方案**：**读 DeepSeek-V2 论文（arXiv:2405.04434）的 MLA 部分**，**理解「低秩联合压缩」与「解耦 RoPE」如何共同工作**，**并对比 GQA 的 H/G 缩减与 MLA 的潜在向量压缩在同口径下的量级**。
- [ ] **做一次「精度-显存」权衡实验**：**同一批任务，在 KV Cache 上分别用 FP16 / INT8 / INT4**，**同时记录显存占用、吞吐、以及固定评测集上的任务成功率**——**省显存和保质量必须一起报，只报一个就是误导。**
- [ ] **区分「三类缓存」并分别治理**：**① 服务端 prefix caching（省显存/省 prefill）② 厂商 prompt caching（省钱，按命中计费折扣）③ 应用层上下文缓存/摘要（省上下文，见 [22 篇](./22-缓存命中率高还贵？先看Agent重复输入总量.md)）**——**三者机制不同、度量不同，混在一起说会露出不熟。**
- [ ] **把结论沉淀成一张选型表**：**「场景 → 瓶颈 → 首选手段 → 预期指标」**（长上下文单请求 → KV 显存 → GQA/MLA/量化；高并发短请求 → 吞吐 → PagedAttention + continuous batching；共享系统提示的多租户 → 重复 prefill → prefix caching）——**这张表是本主题最值钱的产出。**

## 七、总结（一句话带走）

> **KV Cache 是用显存换算力的短期记忆；它的显存账由层数、KV 头数、头维度和精度四个数决定，优化分架构、系统、算法三层。**

---

## 💡 一句话带走（补充）

> **问「显存暴涨」时先算账再谈优化：权重 + KV Cache + 激活 + 运行时开销，其中只有 KV Cache 随并发与上下文线性增长——所以它才是长上下文高并发下的主项。**

---

## 来源边界
- 全部内容基于豆包两轮回复整理，**未核对原片**；豆包自称“视频完整原文”、给出的视频标题“一个缓存，为什么能省掉大模型 99% 的重复计算？/ 神经元出逃计划”均未经独立核验，且与清单中记录的 250 号标题（大模型显存暴涨之谜：KVCache）不完全一致，需要回看原片确认是否为同一期。
- 首轮为摘要、第二轮为豆包生成的长文；文中所有数字（1,499,500 次位置计算、2.5MB/token、500GB、7 张 A100、320GB、150 次/字节）均来自豆包输出，属可核算的示意量级，但未经我逐条验算。
- 自注意力公式在页面纯文本复制时分式结构丢失，原始笔记中已标注按上下文还原为 `softmax(QKᵀ/√d)V`。
- “√d 缩放”“投机采样降低每词延迟”等表述为豆包原文，具体细节（如 FlashAttention 与 FlashDecoding 的区别边界）未展开核验。


## 📚 来源与边界

### 一手权威源（本次富化补充，均为实际访问）

1. [NVIDIA Technical Blog — Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)（2023-11-17） —— **本篇公式与 Prefill/Decode 口径的一手依据**：**「Size of KV cache per token in bytes = 2 * (num_layers) * (num_heads * dim_head) * precision_in_bytes」，并说明「第一个 2 对应 K 与 V 两个矩阵，通常 (num_heads * dim_head) 等于 hidden_size，这些属性可在 model card 或 config 文件中查到」**；**总量公式「= (batch_size) * (sequence_length) * 2 * (num_layers) * (hidden_size) * sizeof(FP16)」**，**官方算例 Llama 2 7B / 16-bit / batch=1 → 1 × 4096 × 2 × 32 × 4096 × 2 bytes ≈ 2 GB**；**prefill 阶段并行处理输入、decode 阶段自回归逐 token 生成且受内存带宽限制**的官方表述。
2. [vLLM 官方博客 — vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://blog.vllm.ai/2023/06/20/vllm.html)（UC Berkeley，Woosuk Kwon / Zhuohan Li） —— **PagedAttention 机制与全部数字的出处**：**「KV cache 是 Large（LLaMA-13B 单条序列 1.7GB）、Dynamic（大小取决于序列长度、高度可变不可预测）」**；**「existing systems waste 60%–80% of memory due to fragmentation and over-reservation」**；**PagedAttention 把 KV Cache 切成固定 token 数的 block，存入非连续内存，用 block table 把逻辑块映射到物理块、物理块按需分配**（类比：block=页、token=字节、sequence=进程）；**「memory waste only happens in the last block of a sequence… a mere waste of under 4%」**；**「delivers up to 24x higher throughput than HuggingFace Transformers」与「up to 3.5x higher throughput than TGI」**（测试环境 LLaMA-7B @ A10G、LLaMA-13B @ A100 40GB，ShareGPT 采样长度）；**内存共享通过 block table + 引用计数 + Copy-on-Write 实现，parallel sampling / beam search 的内存开销最多降低 55%、吞吐最高提升 2.2×**；**官方 FAQ 说明 Chatbot Arena 超过一半请求以 vLLM 为后端、服务 GPU 数量减少 50%**。
3. [vLLM 论文 — Efficient Memory Management for Large Language Model Serving with PagedAttention（arXiv:2309.06180）](https://arxiv.org/abs/2309.06180) —— **与博客口径不同的论文口径**：**「vLLM improves the throughput of popular LLMs by 2-4× with the same level of latency compared to the state-of-the-art systems, such as FasterTransformer and Orca」**，并提出 **near-zero waste in KV cache memory** 与 **flexible sharing of KV cache within and across requests**。⚠️ **与博客的 24× 是不同对比基准（vs HF / vs TGI vs SOTA），引用时必须说明对比对象，不可混用。**
4. [NVIDIA A100 官方 Data Sheet](https://images.nvidia.com/data-center/a100/a100-datasheet.pdf) —— **本文「150 次/字节」的推导依据**：**A100 80GB SXM：GPU Memory Bandwidth 2,039 GB/s；Peak FP16 Tensor Core 312 TF（开稀疏 624 TF）；Peak TF32 156 TF / 312 TF；GPU Memory 80GB**；**A100 40GB SXM / PCIe：带宽 1,555 GB/s**；**HBM2e 带宽「over 2TB/sec」、DRAM 利用效率 95%**。**据此 312 TF ÷ 2.039 TB/s ≈ 153 FLOP/byte**。
5. [GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints（arXiv:2305.13245, Ainslie et al., EMNLP 2023）](https://arxiv.org/abs/2305.13245) —— **GQA 机制与 KV Cache 缩减来源**：**提出把 MHA 与 MQA 之间的中间态作为可训练目标**，**「the KV-cache scales with model dimension while model FLOPs and parameters scale with the square of model dimension」**（这解释了为何大模型尤其受益于 KV 压缩）；**GQA 相对 MHA 的 KV Cache 缩减倍数约为 H/G（G 为分组数，H 为查询头数；G=1 即退化为 MQA）**。
6. [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model（arXiv:2405.04434）](https://arxiv.org/abs/2405.04434) —— **MLA 的出处**：**「MLA guarantees efficient inference through significantly compressing the Key-Value (KV) cache into a latent vector」**；**「introduce MLA, an attention mechanism equipped with low-rank key-value joint compression… MLA achieves superior performance compared with MHA, and meanwhile significantly reduces the KV cache during inference」**。
7. [Llama 2: Open Foundation and Fine-Tuned Chat Models（arXiv:2307.09288）](https://arxiv.org/abs/2307.09288) —— **模型配置与 GQA 归属的一手依据**：**「Bigger models — 34B and 70B — use Grouped-Query Attention (GQA) for improved inference scalability」**；**70B 的模型维度为 8192**。配套的 [Ollama llama2:70b 元数据](https://ollama.com/library/llama2:70b) 给出 `head_count = 64`、`attention.head_count_kv = 8`、层数 80，与本文代入的数字一致。
8. [vLLM 官方文档 — Automatic Prefix Caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/) —— **APC 的开启方式与语义**：**「Set enable_prefix_caching=True in vLLM engine to enable APC」**，**「caches the KV cache of existing queries, so that a new query can directly reuse the KV cache」**。

### 结论的规范性质说明

| 结论 | 性质 | 边界 |
| --- | --- | --- |
| 单 token KV 公式与总量公式 | **NVIDIA 官方博客表述** | **适用于「当前主流 LLM 架构」**（官方原话）；**GQA/MLA 模型须把 num_heads 换成 num_kv_heads，或改用 MLA 的潜在维度**，直接套用会算错 |
| Llama 2 70B 的 2.5MB/token、10GB、537GB、7 张 A100 | **本文按官方公式与公开 config 复算** | **假设 FP16、batch=1（总量处按并发数线性放大）、不含权重与框架开销**；**实际可用并发还要再扣权重与激活** |
| 128k 上下文约 343.6 GB | **本文复算** | ⚠️ **原文写的「约 320 GB」与之略有偏差（差约 7%），本文按公式给出精确值并标注偏差** |
| A100 约 150 次/字节（153 FLOP/byte） | **峰值算力 ÷ HBM 带宽的粗略 roofline** | **是量级估计而非精确 roofline 上界**；真实可达算力受 kernel 效率与非矩阵算子占比影响，**不可当作严格性能模型** |
| 碎片浪费 60–80% → 4% 以内；吞吐最高 24×（vs HF）/ 3.5×（vs TGI） | **vLLM 官方博客数据** | **特定模型/硬件/数据集下的峰值结果**；**不可外推到你的场景** |
| 吞吐提升 2–4× | **vLLM 论文摘要口径** | **对比对象是 FasterTransformer / Orca**，**与博客的 24× 基准不同，两者不可混引** |
| GQA 缩减约 H/G 倍 | **GQA 论文 + 业界通行表述** | **对 Llama 2 70B（64/8）恰为 8 倍；不同模型分组数不同，必须逐模型核对 config** |
| MLA 低秩联合压缩 | **DeepSeek-V2 论文** | **是特定架构设计，推理时无法给其他模型「套上」** |
| APC 需 `enable_prefix_caching=True` | **vLLM 官方文档** | **具体开关与默认值随 vLLM 版本变化，引用前应核对所用版本** |

### 本篇不承担的结论

- **不主张**任何具体的并发上限或「一张 80GB 卡能跑多少上下文」——**必须用目标模型的 config 与目标精度现场算**。
- **不提供**实测的 FlashAttention / FlashDecoding / 投机采样加速比——**正文来源边界已声明这些细节未展开核验，本次亦未补充实测数据**。
- **不覆盖**训练侧显存（激活重计算、ZeRO 等）、量化算法细节（GPTQ/AWQ/SmoothQuant）与推理框架调度细节（continuous batching、chunked prefill）——**这些超出本篇主题**。
- **仍不宣称已核对原视频** —— **原片内容仍未独立核验**，本篇新增部分全部来自上列一手公开资料。

## 八、总结（补充）

> **KV Cache 的显存账是四个数（层数、KV 头数、头维度、精度）的乘积再乘 2；架构层决定「每 token 存多少」，系统层决定「同样的卡能塞多少」，算法层决定「同样的卡能算多快」——三层要分开谈。**

> ⚠️ **时效更新（2026-11）**：KV Cache 显存账中的头数、精度、块大小及 vLLM 的 `enable_prefix_caching` 等开关与默认值随模型架构和推理框架版本变化；文中数字均为示意量级，落地前请用目标模型 config 与所用框架当期文档重新核算。
