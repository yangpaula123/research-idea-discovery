# 路线 B｜理论驱动科研完整工作流
核心目标：理解数学、发现结构、挑战性质、构造方法、严谨验证。不要求首先存在应用领域或真实数据，不以失败为唯一创新来源。可研究模型、估计量、统计量、损失、优化问题、定理、推断程序或数学关系。

| 阶段 | 必读/按需模块 | 出口 |
|---|---|---|
| B0 | 共享 01、16；[目标和模型谱系](model-lineage.md) | 贡献形式、M 难度、资源、理论证明与模拟预算 |
| B1 | [模型谱系](model-lineage.md) | 模型家族、发展关系、已有性质、开放问题、工具 |
| B2 | 同上 | 一个具体对象、重要性、目标适配、最小可研究切口 |
| B3 | [数学复现](mathematical-reproduction.md) | 定义、估计目标、推导、关键定理与假设性质矩阵 |
| B4 | [理论机会与反例](theoretical-discovery.md) | 0–2 个优先理论机会、最小反例或结构性问题 |
| B5 | [理论发现](theoretical-discovery.md)、[模拟](simulation-design.md) | 数学诊断、低维特例、数值观察、候选猜想与竞争解释 |
| B6 | [方法构造](method-construction.md)、共享 04、14 | 跨模型与跨学科数学工具映射、快速等价核查、求解路径 |
| B7 | [方法构造](method-construction.md) | 明确估计量/命题、假设、目标、基线、预期性质与代价 |
| B8 | [证明审查](equivalence-and-proof-review.md)、[模拟](simulation-design.md) | 证明状态、反例、缺口、修正版、数值核验；返回 B4–B7 |
| B9 | [证明与等价](equivalence-and-proof-review.md)、共享 06/07 | 独立审查、全文反证核实、贡献边界、未证明项 |
| B10 | [模拟](simulation-design.md)、共享 09 | 冻结模拟协议、正式结果/不确定性、必要实证；无实际运行则待执行 |
| B11 | 共享 15/16、[模型谱系](model-lineage.md) | 主张—证据、目标匹配、充分贡献/差距、继续或收敛 |
| B12 | 共享 10/15 | 论文结构、定义—引理—定理—证明—模拟/应用、限制、复现资产 |

B4–B8 循环：优先可验证且有信息价值的数学诊断。模拟可提前介入；对猜想主动搜索反例，不能以模拟替代证明。若反例成立，保留反例并修订命题范围，重审假设与等价；若证明受阻，先尝试特殊情形、界、近似、替代工具，再决定暂停。每次更新证明状态 P0–P5（与阶段 B、实验 E、发现 D、创新 L、难度 M 区别）。无适用解法检查问题是否有意义、是否可识别和可解决，不能宣布首创。达到目标后仅补关键证据，不强制证明所有性质或扩展应用。

## 理论职责
数学模型研究者复现定义和推导；理论发现者构造反例、结构关系和猜想；统计方法构造者寻找工具及新方法；数学审查者独立寻找缺口、反例与等价。角色是职责；实际不能隔离时标明同一上下文的程序审查。证明结论需与实证结论分列。
## 记录与模板
复用共享四本账本和主张证据矩阵。理论记录：[模型谱系](../../assets/model-lineage.csv)、[假设性质](../../assets/assumption-property-matrix.csv)、[数学推导](../../assets/mathematical-derivation-template.md)、[反例猜想](../../assets/counterexample-conjecture-log.csv)、[证明记录](../../assets/proof-review-template.md)、[证明缺口](../../assets/proof-gap-ledger.csv)、[等价性](../../assets/mathematical-equivalence.csv)、[模拟协议](../../assets/theory-simulation-protocol.md)。不要求每轮新建八个文件，按需合并既有记录，保留稳定 ID 与证据位置。桥接读 [路线编排](../route-orchestration.md)。

## v3.1.0 执行角色
按 [Agent 编排](../multi-agent/orchestration.md) 运行，S1 完整可用。B1/B3/B5/B8/B10 的文献、推导、反例、模拟由 Executor，B2/B4/B6/B7 的对象、机会、求解和构造由 Planner，B9 查新证明审查由 Critic，协调者管理 B0/B11/B12。S1 自审不冒充独立审查；必要时提供中性证明复核包，证明 P 状态与独立性分列。
