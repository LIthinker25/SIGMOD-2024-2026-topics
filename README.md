# SIGMOD 2024–2026 研究热点与前沿方向调研

三届 SIGMOD Research Track 共收录 **812 篇论文**，分属 **14 个一级方向、64 个主问题子类**。本报告比较各方向的年度份额，再用 27 篇全文精读与近邻工作分析研究缺口，提出 10 个可开展先导实验的选题。

- 按年浏览论文目录：[2024 · 213 篇](2024.md) · [2025 · 250 篇](2025.md) · [2026 · 349 篇](2026.md)
- [完整调研报告（PDF，21 页）](10_完整科研调研报告.pdf) · [逐篇机器可读索引（JSON）](papers.json)

## 三年主题变化

1. **图数据管理的发文量连续三年居首。** 35、47、57 篇，累计占 17.12%。其中社区、密集子结构与图聚类有 45 篇，是图方向最大的子类。
2. **向量检索的增长集中在 2026 年。** 发文量由 11、15 篇增至 47 篇，三年占比净增 8.30 个百分点。近邻算法、索引与动态维护逐年从 4 篇增至 7 篇、16 篇；向量数据库与大规模执行则依次为 1、0、10 篇。
3. **语义查询在 2025 年短暂回落，2026 年明显上升。** 三年分别有 8、7、29 篇，占比净增 4.55 个百分点。语义算子与多模态分析从 3、3 篇增至 13 篇，直接关联报告中得分最高的前沿问题：多个算子串联后，如何检验最终结果的质量？
4. **查询处理与优化仍有较大的研究基础。** 三年累计 85 篇，2026 年有 25 篇。会议同期从 213 篇扩至 349 篇，该方向的年度份额从 12.68% 降至 7.16%。

## 收录范围

| 会议年 | 研究论文 | 唯一 DOI | 已核全文的精读样本 | 官方来源 |
| --- | ---: | ---: | ---: | --- |
| [2024](2024.md) | 213 | 213 | 4 | [官方论文目录](https://2024.sigmod.org/toc.html) |
| [2025](2025.md) | 250 | 250 | 7 | [官方论文目录](https://2025.sigmod.org/sigmod_papers.shtml) |
| [2026](2026.md) | 349 | 349 | 16 | [官方论文目录](https://2026.sigmod.org/sigmod_papers.shtml) |
| **合计** | **812** | **812** | **27** | |

以会议年归档，PACMMOD 出版年和卷期单独记录。原报告逐期核对 12 个刊期，在 829 个原始条目中剔除 12 篇编者按和 5 条更正。Industry、Demo、Tutorial 和 Workshop 单独登记。每篇论文只计入一个一级方向和一个主问题子类，其他标签供跨主题查找。

## 一级方向年度分布

按三届累计篇数排序。括号内为占当届研究论文的比例，末列为 2026 年占比减去 2024 年占比，按未舍入数值计算。点击各年的数字可直接查看该方向的论文。

| 一级方向 | 2024 | 2025 | 2026 | 合计 | 占比变化（百分点） |
| --- | ---: | ---: | ---: | ---: | ---: |
| 图数据管理、查询与挖掘 | [35（16.43%）](2024.md#graph) | [47（18.80%）](2025.md#graph) | [57（16.33%）](2026.md#graph) | 139 | -0.10 |
| 查询处理与优化 | [27（12.68%）](2024.md#qry) | [33（13.20%）](2025.md#qry) | [25（7.16%）](2026.md#qry) | 85 | -5.51 |
| 存储引擎、索引与物理设计 | [28（13.15%）](2024.md#sto) | [20（8.00%）](2025.md#sto) | [35（10.03%）](2026.md#sto) | 83 | -3.12 |
| 向量数据管理与近邻检索 | [11（5.16%）](2024.md#vector) | [15（6.00%）](2025.md#vector) | [47（13.47%）](2026.md#vector) | 73 | +8.30 |
| 数据安全、隐私与可验证计算 | [18（8.45%）](2024.md#sec) | [21（8.40%）](2025.md#sec) | [32（9.17%）](2026.md#sec) | 71 | +0.72 |
| 流式与时序数据管理 | [17（7.98%）](2024.md#stream) | [21（8.40%）](2025.md#stream) | [22（6.30%）](2026.md#stream) | 60 | -1.68 |
| 面向机器学习与大模型的数据基础设施 | [11（5.16%）](2024.md#aiinf) | [17（6.80%）](2025.md#aiinf) | [24（6.88%）](2026.md#aiinf) | 52 | +1.71 |
| 数据分析、解释与人机交互 | [18（8.45%）](2024.md#analyt) | [18（7.20%）](2025.md#analyt) | [13（3.72%）](2026.md#analyt) | 49 | -4.73 |
| 数据集成、质量与治理 | [15（7.04%）](2024.md#quality) | [15（6.00%）](2025.md#quality) | [17（4.87%）](2026.md#quality) | 47 | -2.17 |
| 数据库自治、测试与可维护性 | [11（5.16%）](2024.md#auto) | [13（5.20%）](2025.md#auto) | [22（6.30%）](2026.md#auto) | 46 | +1.14 |
| 语义查询、自然语言接口与数据智能体 | [8（3.76%）](2024.md#sem) | [7（2.80%）](2025.md#sem) | [29（8.31%）](2026.md#sem) | 44 | +4.55 |
| 事务、并发控制与恢复 | [3（1.41%）](2024.md#txn) | [11（4.40%）](2025.md#txn) | [11（3.15%）](2026.md#txn) | 25 | +1.74 |
| 空间、轨迹与地理数据 | [4（1.88%）](2024.md#spatial) | [8（3.20%）](2025.md#spatial) | [10（2.87%）](2026.md#spatial) | 22 | +0.99 |
| 分布式与云原生数据系统 | [7（3.29%）](2024.md#cloud) | [4（1.60%）](2025.md#cloud) | [5（1.43%）](2026.md#cloud) | 16 | -1.85 |
| **合计** | **213** | **250** | **349** | **812** | **0.00** |

篇数与原报告的“热度分”分别回答规模和综合活跃度两个问题。热度分还考虑最近一届份额、持续活跃程度和同出版年引用影响；在报告试算的 85 组权重中，图数据管理均排第一。

## 年度画像

### 2024 · 图查询、向量过滤与多模态查询

图数据管理 35 篇，存储与索引 28 篇，查询处理与优化 27 篇。属性图视图、带谓词的向量检索和多模态近似查询，分别展示了数据库如何处理新的数据表示和查询条件。

- [Implementation Strategies for Views over Property Graphs](https://doi.org/10.1145/3654949)：比较属性图视图的原生实现与关系数据库重写路径。
- [ACORN: Performant and Predicate-Agnostic Search Over Vector Embeddings and Structured Data](https://doi.org/10.1145/3654923)：支持结构化谓词约束下的向量近邻检索。
- [ThalamusDB: Approximate Query Processing on Multi-Modal Data](https://doi.org/10.1145/3654989)：执行含自然语言谓词的近似多模态查询。

### 2025 · 动态图存储、查询估计与推理缓存

图数据管理增至 47 篇，查询处理与优化增至 33 篇。代表工作讨论了三种不同的系统代价：动态图的读写权衡、连接输出规模的估计，以及重复处理检索文本块的推理开销。

- [LSMGraph: A High-Performance Dynamic Graph Storage System with Multi-Level CSR](https://doi.org/10.1145/3698818)：组合 LSM 的写路径和 CSR 的读路径，处理动态图的读写权衡。
- [LpBound: Pessimistic Cardinality Estimation Using ℓp-Norms of Degree Sequences](https://doi.org/10.1145/3725321)：利用度序列范数对连接查询输出规模建模。
- [Cache-Craft: Managing Chunk-Caches for Efficient Retrieval-Augmented Generation](https://doi.org/10.1145/3725273)：管理 RAG 中文本块对应的预计算 KV 缓存。

### 2026 · 多向量检索、语义接口与智能体执行

向量检索达到 47 篇，语义查询和智能体达到 29 篇。代表工作分别关注对象的多向量表示、模式感知的 Text-to-SQL，以及多个智能体步骤之间的缓存与调度。

- [GEM: A Native Graph-based Index for Multi-Vector Retrieval](https://doi.org/10.1145/3802065)：面向同一对象的多个向量表示设计原生索引。
- [SchemaRAG: A Schema-aware Retrieval-Augmented Generation Framework for Text-to-SQL](https://doi.org/10.1145/3786696)：检索模式相关样例来改进 Text-to-SQL。
- [Efficient LLM Serving for Agentic Workflows: A Data Systems Perspective](https://doi.org/10.1145/3802046)：把智能体工作流表示为执行计划，以缓存和调度复用中间状态。

## 五条研究脉络与待验证问题

原报告为五个具体问题选取了 27 篇精读论文。下列论文按会议年排列；前沿分衡量问题的新颖性、研究缺口、发展势头、挑战和交叉潜力，实验可行性单独判断。

### 1. 多模态语义查询的端到端质量控制

**前沿分 92.0 / 100。** 单算子质量保证、代理回退和重写抽样已有研究。前沿问题集中在人工参照下、多算子相关误差及低频子群的联合保障。

**待验证问题**　在两级语义过滤、连接和聚合的流水线上，能否用共享分层样本校准相关误差，并在预算内让最终聚合区间覆盖人工参考答案？

- **2024**　[ThalamusDB: Approximate Query Processing on Multi-Modal Data](https://doi.org/10.1145/3654989)
- **2026**　[Beyond Relational: Semantic-Aware Multi-Modal Analytics with LLM-Native Query Optimization](https://doi.org/10.1145/3786628) · [100x Cost &amp; Latency Reduction: Performance Analysis of AI Query Approximation using Lightweight Proxy Models: \[Experiments &amp; Analysis\]](https://doi.org/10.1145/3802002) · [ScaleDoc: Scaling LLM-based Predicates over Large Document Collections](https://doi.org/10.1145/3802106) · [Factorized and Vectorized Execution: Optimizing Analytical and Semantic Queries over Relations](https://doi.org/10.1145/3802055)

### 2. 检索增强推理与 Agent 工作流的版本化复用

**前沿分 90.5 / 100。** 局部文档编辑修复、跨 episode 建议失效和工具层依赖图已有研究。可验证的空间是跨进程的一致快照如何同时约束检索结果缓存与模型 KV，并避免使修复扩散到未改变的分支。

**待验证问题**　在两个工作进程并发读取时，能否让检索结果及其派生的 KV 共用可验证的快照，将文档和检索器的版本切换原子地传递给缓存，同时降低 p95 首 token 延迟？

- **2025**　[Cache-Craft: Managing Chunk-Caches for Efficient Retrieval-Augmented Generation](https://doi.org/10.1145/3725273) · [PQCache: Product Quantization-based KVCache for Long Context LLM Inference](https://doi.org/10.1145/3725338)
- **2026**　[From Prefix Cache to Fusion RAG Cache: Accelerating LLM Inference in Retrieval-Augmented Generation](https://doi.org/10.1145/3786655) · [Efficient LLM Serving for Agentic Workflows: A Data Systems Perspective](https://doi.org/10.1145/3802046) · [KVDrive: A Holistic Multi-Tier KV Cache Management System for Long-Context LLM Inference](https://doi.org/10.1145/3802077)

### 3. 可重放的数据混合与数据感知的训练调度

**前沿分 87.5 / 100。** 动态混比、按检查点复训以及弹性确定性已有实现。尚需验证数据依赖的调度在权重变更与拓扑变化叠加时，能否重放已经提交的 token 序列并维持训练效率。

**待验证问题**　当混合权重动态调节且训练进程抢占或拓扑改变时，能否让负载均衡策略重放已承诺的 token 顺序或混比，同时限制 GPU 空闲和恢复开销？

- **2025**　[Modyn: Data-Centric Machine Learning Pipeline Orchestration](https://doi.org/10.1145/3709705) · [Malleus: Straggler-Resilient Hybrid Parallel Training of Large-scale Models via Malleable Data and Model Parallelization](https://doi.org/10.1145/3725322)
- **2026**　[Mixtera: A Data Plane for Foundation Model Training](https://doi.org/10.1145/3786668) · [TensorSocket: Shared Data Loading for Deep Learning Training](https://doi.org/10.1145/3749185) · [Hydraulis: Balancing Large Transformer Model Training via Co-designing Parallel Strategies and Data Assignment](https://doi.org/10.1145/3769802) · [DFLOP: A Data-driven Framework for Multimodal LLM Training Pipeline Optimization](https://doi.org/10.1145/3802037)

### 4. 高更新率下的约束向量检索

**前沿分 83.5 / 100。** 公开稿已比较查询与更新共存下的扫描／索引切换及并发 p99。另一项预印本已提出过滤、多租户和有界陈旧度的联合方法。可验证的空间集中在两类机制的联合对照与多租户异质时效预算。

**待验证问题**　当不同租户承诺不同的写入可见窗口时，能否在写入突发期间联合选择扫描或索引路径及后台合并次序，在固定过滤召回率下缩小最差租户的查询 p99？

- **2024**　[ACORN: Performant and Predicate-Agnostic Search Over Vector Embeddings and Structured Data](https://doi.org/10.1145/3654923) · [SeRF: Segment Graph for Range-Filtering Approximate Nearest Neighbor Search](https://doi.org/10.1145/3639324)
- **2025**　[Efficient Dynamic Indexing for Range Filtered Approximate Nearest Neighbor Search](https://doi.org/10.1145/3725401)
- **2026**　[Attribute Filtering in Approximate Nearest Neighbor Search: An In-depth Experimental Study](https://doi.org/10.1145/3769763) · [GEM: A Native Graph-based Index for Multi-Vector Retrieval](https://doi.org/10.1145/3802065)

### 5. 数据漂移下的学习型查询优化

**前沿分 80.0 / 100。** 已有回归规避、风险感知选择与分布外回退。拟验证的贡献聚焦在拆解基数误差和相关性漂移后，对固定反馈样本预算下的尾延迟作可重复比较。

**待验证问题**　在有限触发执行次数下，能否按基数误差和数据相关性漂移重新校准学习提示的风险门槛，降低跨快照工作负载的 p95 延迟与慢计划率？

- **2024**　[Rethinking Learned Cost Models: Why Start from Scratch?](https://doi.org/10.1145/3626769)
- **2025**　[How Good are Learned Cost Models, Really? Insights from Query Optimization Tasks](https://doi.org/10.1145/3725309) · [LpBound: Pessimistic Cardinality Estimation Using ℓp-Norms of Degree Sequences](https://doi.org/10.1145/3725321)
- **2026**　[GenJoin: Conditional Generative Plan-to-Plan Query Optimizer that Learns from Subplan Hints](https://doi.org/10.1145/3749165) · [Can Large Language Models Be Query Optimizer for Relational Databases?](https://doi.org/10.1145/3769771) · [NeurBench : A Benchmark Suite for Learned Database Components with Drift Modeling: \[Experiments &amp; Analysis\]](https://doi.org/10.1145/3802091)

## 科研选题与先导实验

原报告将 A 级列为可直接开展先导的选题，B 级需满足实验前提，C 级作为资源或竞争风险较高的储备。三项评分满分均为 5。

| 编号 | 候选选题 | 前沿价值 | 创新空间 | 可行性 | 优先级 |
| --- | --- | ---: | ---: | ---: | --- |
| Q1 | 受限反馈预算下的查询计划回归诊断与校准 | 4 | 3 | 5 | A |
| Q2 | 更新负载下的连接基数上界增量维护 | 4 | 4 | 4 | A |
| S1 | 因子化语义算子的输出完整性与定向重试 | 4 | 4 | 4 | A |
| S2 | 面向稀有子群的语义查询聚合质量审计 | 5 | 3 | 3 | B |
| T1 | 训练数据动态混合的提交日志与弹性重放 | 4 | 4 | 4 | B |
| V1 | 过滤约束下可验证的精确多向量 Top-k 剪枝 | 4 | 4 | 4 | B |
| T2 | 异构训练作业间的确定性预处理前缀复用 | 3 | 4 | 4 | B |
| R1 | 面向知识库更新的检索缓存与 KV 共同快照 | 5 | 3 | 3 | B |
| V2 | 异质新鲜度约束下的向量检索路由与合并调度 | 4 | 3 | 3 | C |
| R2 | 混合 Agent 流量下受带宽配额约束的 KV 预取 | 4 | 3 | 2 | C |

**优先实验 Q1。** 第一周用 PostgreSQL 固定 20 至 40 条查询、候选计划、超时规则和两个数据快照，检查慢计划能否复现。第二周分别改变基数输入和数据快照，在相同反馈预算下比较尾延迟、超时及慢计划比例。原报告将这些列为待执行的先导实验。

完整的方法比较、图表和实验条件见 [PDF](10_完整科研调研报告.pdf)：第 5–15 页覆盖热门方向的 47 个子类，第 16–19 页讨论新兴问题、精读证据与近邻工作，第 20–21 页给出选题条件和两周先导安排。
