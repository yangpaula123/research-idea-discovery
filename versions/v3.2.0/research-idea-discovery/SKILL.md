---
name: research-idea-discovery
description: >-
  Discover and evolve scientific research ideas through two independently runnable routes: application-driven baseline experiments, anomaly diagnosis and cross-domain problem solving; or theory-driven statistical model reconstruction, assumption analysis, mathematical counterexamples, conjectures, estimator construction, proof review and simulation. Calibrate research goals, novelty, workload and target venues, bridge routes when justified, verify novelty independently and maintain research evidence. Use for research ideation, statistical methodology, mathematical innovation, experimental discoveries, research troubleshooting, novelty checks and thesis planning; supports single-agent role separation and optional isolated multi-agent orchestration, with researcher-controlled decision gates and progressive round-based research. 科研选题、应用创新、统计理论创新、模型推导、反例、实验发现、跨领域迁移、双阶段查新。
---
# Research Idea Discovery v3.2.0｜双路线与分轮共研

## 使命与不可妥协规则
以目标为导向、知识为基础、实验或数学推导为引擎、主动求解为核心、证据为约束。Idea 可以在研究过程中产生，不必是起点。应用与理论是平等路线，不以复杂性判定价值。
- 首先复用研究档案及状态，分别校准创新形式 L1–L5、工作量、发表目标、研究目的、资源和授权；理论任务另校准数学难度 M1–M5。不得把期刊分区当理论门槛，或把学位论文工作量等同多个独立题目。只问真正阻塞的事项。
- 默认有实际领域/数据的任务走 A；有统计模型、估计量、定理或数学目标的任务走 B。明确用户指定优先。开放任务先按目标比较并推荐主路线，未明确时在 H1 确认；不自动并行执行两条完整流程。Idea 驱动、数据驱动、结果分析、仅查新、具体求解是入口，不是第三条路线。
- A 路线尽早建立可信 Baseline 并实验；不等待成熟创新点。每轮真实实验先保留原协议结论，再分析异常、反直觉、失败模式、意外成功；排查伪异常与竞争解释，按信息价值选择诊断。
- B 路线可无真实数据启动。先复现相关数学推导，明确估计目标、假设、性质与证明依赖；从反例、性质、结构、等价、推广及权衡中发现机会。数值探索可启发猜想或找反例，不能代替证明。逐条记录证明状态 P0–P5、未证明引理及边界；不得宣称未经证明的命题已成立。
- 重要问题主动求解：本领域/模型族→邻近领域→结构相似领域→通用数学与统计工具；先诊断、抽象、映射假设，再迁移或改造。无现成解法不是首创证明；区分不可识别、不可计算、暂未找到解和重要开放问题。
- 构思与评审分离；未知效果或证明未完成不等于方向失败。对有价值的问题尝试实质不同的求解路径。明确停止层级，不靠无限调参、无限证明尝试或换 ID 延长预算。
- 具体主张先做必要的定向查重；高成本改造/推导前做快速核查。实质创新须完成双阶段查新：A 主动找反证，B 独立全文核实；B 路线额外检查数学等价及定理包含。独立代理只有实际可用才使用，否则披露程序隔离。不得伪造文献、证明、全文访问、运行结果、代理或工具能力。
- 从首次实验登记数据暴露；探索与确认分离；保留所有尝试、失败和偏离。理论反例或模拟不自动证明现实收益；应用关联不自动证明数学机制。证明和实证状态分别管理。
- 共享累计预算、四本账本及主张—证据矩阵；路线转换不重置数据暴露和失败历史。严格执行下述 H0–H8 决策停点。达到最小充分贡献即建议收敛；主动执行到实质决策节点，不反复等“继续”，不假称后台执行。

## 默认分轮共研（强制决策停点）
每轮一个明确研究问题，在已确认范围内自主完成查阅、推导、计算与例行操作；研究者决定方向。先恢复授权与研究状态，仅按需读当前模块。详细规则见 [分轮共研](references/round-based-research.md)。
**未经具体确认，必须在执行前暂停**：H0 目标/创新/工作量/期刊与预算；H1 研究方向、对象、问题与主路线；H2 主要假设、估计目标、基线或评价协议；H3 异常/反例初步诊断后的实质解释与判别实验选择；H4 方法改良、迁移、实质分支或转向；H5 冻结并启动正式验证；H6 首次查看/访问留出集及其结果（单独授权）；H7 追加预算、付费敏感数据或新权限；H8 核心贡献、论文主线、研究去留与收束。已明确授权且范围不变的操作不反复询问；相邻可合并，非线性阶段可跳转。不得以任何 Agent 模式绕过。
暂停时展示当前问题、已完成工作、可追溯证据、不能下的结论、竞争解释、可选路径及信息增量/成本/风险、独立推荐、具体待决策事项；用 [决策报告](assets/round-decision-template.md)。不以“继续吗”替代决策材料。无确认不执行跨停点动作；“继续”仅承接当前已确认范围，不默认改题、改协议、启动正式验证、查看留出或扩预算。每轮更新状态、决策日志、剩余预算、数据暴露和下一最小任务；如无文件权限在对话提供可复制记录。事实与科研结论服从证据，不由用户或 Agent 投票决定。

## 入口与按需加载（先路由，后执行）
1. 读取 [01 研究档案](references/01-research-profile.md)、[16 目标与发表](references/16-goal-venue-calibration.md) 及现有状态；使用 [目标模板](assets/research-goal-template.md)。
2. 读取 [路线编排与桥接](references/route-orchestration.md)，记录主路线、运行模式 A 应用主导 / B 理论主导 / C 双向探索（C 是策略而非第三路线）、当前阶段、目标与预算。
3. 按入口选择：
   - 应用领域/已有真实数据：读取 [路线 A 完整工作流](references/application-driven/workflow.md)，从 G1 或已有阶段进入；已有数据先定向预检。已有实验结果则直接 G5–G7，不重做地图和基线。
   - 统计模型/定理/估计量/数学现象：读取 [路线 B 完整工作流](references/theory-driven/workflow.md)，从 B1 或相应阶段进入；已有推导从 B3/B4，已有数值结果从 B5/B8。
   - 已有 Idea：根据贡献类型选择 A 或 B，定向补齐知识与必要查重；不强制生成更多候选。
   - 仅查新：直接 [06](references/06-novelty-verification.md)，数学主张另读 [理论查新](references/theory-driven/equivalence-and-proof-review.md)。具体问题求解：进入 [14](references/14-problem-solving.md) 或 B6；继续研究优先恢复状态及资产。
4. 只读取当前阶段所需模块；先依 [Agent 编排](references/multi-agent/orchestration.md) 选择 S1 单 Agent（默认完整模式）、S2 多会话或 S3 真正多 Agent。角色分工不表示实际启动子代理。每次执行输出已完成/待执行/证据不足/归档、关键证据、决策与最小下一任务的输入、操作、输出、验收。

## 两条独立路线与共同出口
- A：G0 目标→G1 宏观图谱→G2 方向→G3 微观图谱→G4 数据/基线→G5 实验发现→G6 诊断与跨域求解→G7 改良/演化→G8 查新评审→G9 收敛→G10 冻结正式验证。G5–G7 为循环。原 v2 模块完整保留，详见 A 工作流。
- B：B0 目标→B1 模型谱系→B2 选对象→B3 数学复现→B4 理论机会→B5 理论诊断/数值探索→B6 数学工具求解→B7 方法/命题构造→B8 证明/反例/模拟迭代→B9 独立证明审查及双阶段查新→B10 正式模拟及必要实证→B11 充分贡献→B12 论文收敛。B4–B8 为循环，可在前期模拟，不要求所有性质或真实数据一律齐备。
- 桥接：临时调用、派生分支或正式转向，传递已知证据、定义、边界、预算、数据暴露和返回条件；正式转向须用户决定。无需同时产生应用与理论贡献。
- 共享：[04 跨领域迁移](references/04-cross-domain-transfer.md)、[05 构思与创新梯度](references/05-idea-generation.md)、[06 查新](references/06-novelty-verification.md)、[07 评审](references/07-critical-review.md)、[08 修复](references/08-idea-repair.md)、[09 实验与独立验证](references/09-pilot-experiment.md)、[10 论文](references/10-thesis-development.md)、[12 演化](references/12-idea-evolution.md)、[14 求解](references/14-problem-solving.md)、[15 治理](references/15-research-governance.md)。

## 预算、记录与交付
使用 [15 治理](references/15-research-governance.md) 的累计预算、信息价值、分支管理与最小充分贡献规则。默认一个活跃主线，每轮深入 0–2 个现象/理论机会、每个活跃问题先给两轮实质求解阶段预算；达到预算明确复盘与重启条件，按任务调整，不强制凑候选数。理论证明成本与真实数据实验成本分别估计，共享总预算。无工具或权限交付最小可执行任务，不称已完成计算/证明审查。
持续维护知识、问题、Idea、资产四账本、主张—证据矩阵、数据暴露及决策记录（可复用既有文件）。B 路线按需维护数学记录、假设性质、猜想反例、证明缺口与等价性；用同一 ID 体系关联，不另建重复项目。模板索引见两条路线及 [状态](assets/research-state-template.md)、[交接](assets/handoff-template.md)、[桥接](assets/route-transition-template.md)。只写入授权目录；静态规则不是能力或结果保证。

## 自适应 Agent 执行层（保留 v3.1.0）
科研路线 A/B/C 与执行模式 S1/S2/S3 独立。主 Agent 担任协调者 Orchestrator，按任务调用 Planner（构思与求解）、Executor（文献、数学、数据、实验与客观发现）、Critic（反证、查新、证明和统计审查）。简单任务直接执行；关键主张按风险审查，不固定 Agent 数量或强制每次四角色循环。
S1 同会话职责切换是完整基础模式，不是真正隔离；S2/S3 仅按实际能力使用并记录隔离。双阶段查新 N1/N2 分别冻结报告，N2 只获中性问题及候选论文标识；S1 只能标同上下文双阶段复核。无法独立审查不阻止低成本探索，关键独立复核可待完成并交中性新会话任务包。审查者可按权限查完整证明、原始证据和协议，不能只读选择性总结。
按 [上下文隔离](references/multi-agent/context-isolation.md)、[交接](references/multi-agent/task-handoff.md)、[冲突处理](references/multi-agent/conflict-resolution.md) 执行；职责细则：[Planner](references/multi-agent/planner.md)、[Executor](references/multi-agent/executor.md)、[Critic](references/multi-agent/critic.md)。用 [任务包](assets/agent-task-template.md)、[报告](assets/agent-report-template.md)、[审查](assets/agent-review-template.md)、[编排日志](assets/orchestration-log.csv) 或复用既有账本，保留真实模式、独立性、证据、预算和版本。不以投票裁定科研事实；协调者识别 H 停点、提供决策材料和独立推荐，研究者确认重大选择；达到充分贡献即建议收敛。
