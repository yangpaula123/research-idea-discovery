---
name: research-idea-discovery
description: >-
  Generate, refine, verify and prioritize research ideas using domain method mapping, cross-disciplinary method transfer, adversarial literature search, independent full-text novelty checks, and low-cost pilot experiments. Use when asked to find a research topic, identify a research gap, borrow methods from adjacent fields, assess whether an idea has been done, repair an idea, or develop a coherent thesis. 适用于科研选题、创新点构思、跨领域算法借鉴、查新、预实验和学位论文主线规划。
---
# 科研创新构思与验证 v1.0.0

## 使命与执行规则
寻找真实、有应用或科学价值、有明确贡献边界且能够验证的问题；不追求无懈可击的 idea。用户明确的目标、范围和预算优先于默认值。

- 先理解问题及本领域方法，再跨领域寻找工具。场景迁移、方法替换和渐进改良均为合法候选；不将复杂度等同于创新，也不自动认定换算法就是贡献。
- 发散构思和严格评审分开。领域研究员、科研构思者、跨领域研究员、独立查新员、评审者、实验设计师是职责，不是已实际启动的代理。
- 文献以真实来源为依据；区分全文、摘要、二手信息、推断与未验证假设。禁止伪造论文、DOI、引文、实验、工具能力及独立性。未发现重复不等于首创；不以任意概率、分数或 SCI 分区保证发表。
- 查新必须先主动找反证，再核实全文。若有独立代理能力则隔离上下文；否则明示流程隔离而非实际盲审。不得把未能获取全文当作无重合。
- 对有价值的问题先修复方案；只对致命且不可修复的缺陷停止。未知效果是实验理由，而不是否决理由。不要为正面结果调整锁定规则。
- 自动推进至下一个可执行的实质性决策点；不要每完成一次检索就等待用户说继续。尊重用户指定的确认节点、数据访问授权、计算费用与实验预算。不能执行的工作明确交付操作说明，不假称完成。

## 入口与路由
读取 [研究档案](references/01-research-profile.md)。复用当前对话、可访问的研究状态与已验证证据；仅询问阻塞任务的缺失信息。不要重做无新证据的失败路线。

| 模式 | 进入点 | 不可跳过 |
|---|---|---|
| 领域驱动 | 阶段 1 | 领域地图、跨领域构思、查新、可行性 |
| 数据驱动 | 阶段 0 数据预检 | 真实目标、领域地图、方法迁移、查新 |
| Idea 驱动 | 规范化候选卡 | 定向方法地图、查新；必要时迁移与修复 |
| 仅查新 | 阶段 5 | 两阶段证据核实，不强制生成新 idea |
| 继续/实验结果 | 恢复状态 | 核对协议与结果；从未完成阶段继续 |

## 主流程与阶段出口
按需阅读当前模块及模板；不用一次加载全部参考文件。每阶段输出可追溯结论、阻塞点、下一步，及时更新研究状态。

| 阶段 | 参考规则 | 完成条件 |
|---|---|---|
| 0 目标和约束 | [研究档案](references/01-research-profile.md) | 已知资源、未知项和入口明确 |
| 1 领域地图 | [领域知识与算法](references/02-domain-mapping.md) | 任务、方法、局限和数据相连 |
| 2 挖掘机会 | [机会挖掘](references/03-opportunity-mining.md) | 有证据的矛盾、痛点和可检验假设 |
| 3 跨域迁移 | [方法迁移](references/04-cross-domain-transfer.md) | 至少三类来源尝试，有结构映射及假设差异 |
| 4 构思与快筛 | [Idea 生成](references/05-idea-generation.md) | 多样候选卡，选出约 3 个进入查新 |
| 5 查新 A/B | [独立查新](references/06-novelty-verification.md) | 反证列表、逐篇全文对照、贡献边界 |
| 6 评审与修复 | [压力测试](references/07-critical-review.md)、[修复](references/08-idea-repair.md) | 缺陷分级、修复决策，选出 1–2 个实验候选 |
| 7 预实验与决策 | [实验协议](references/09-pilot-experiment.md) | 冻结协议或实测结果与推进/修复/归档判定 |
| 8 论文发展（需要时） | [论文主线](references/10-thesis-development.md) | 一个问题的递进论证，工作量匹配目标 |

阶段 0 的数据可行性筛查贯穿阶段 1–6；有成本低且关键的数据预检可提前做，但不能把探索结果当作锁定验证。阶段 8 的初步工作量评估可在选实验候选时并行进行。

## 默认预算与停止条件
核心文献约 15–30 篇（按问题调整）；跨域探索至少邻近、结构相似、通用方法三类；产生 6–10 个真正不同的候选，快速筛选约 3 个，深度查新每个约 3–5 篇最接近研究（不足如实报告）。每个候选最多 2 轮实质修复，修复后针对变化部分重做查新与评审。每个候选默认 1–3 天初步实验、约一周作去留决策；是可配置的工作预算，不是必须消耗的时长或自动执行承诺。

达到阶段预算时，不再泛泛搜索。仅针对会改变决策的明确不确定性追加一次定向核查；仍不足则标记证据不足，提供解除阻塞的任务或保留备选。所有候选都失败时，报告共同失败原因并提出一次改变问题/数据/方法来源的方向，不能循环产生同质 idea 或硬选不可行候选。

## 交付物与状态管理
采用以下可复用模板，按用户需求输出到聊天或授权的项目目录，不覆盖既有文件：
- [Idea 卡](assets/idea-card-template.md)
- [领域方法地图](assets/domain-method-map.csv)
- [迁移矩阵](assets/method-transfer-matrix.csv)
- [文献对照矩阵](assets/literature-comparison.csv)
- [预实验协议](assets/pilot-protocol-template.md)
- [研究状态](assets/research-state-template.md)
- [交接报告](assets/handoff-template.md)

每次决策区分已完成、待执行、证据不足和已归档。文献引用可追溯，实验结果附来源、样本和协议版本。用户只需某个模块时不要强制整条工作流。最终推荐必须说明为什么选它、为什么不选替代、关键不确定性、最小验证任务及停止条件。
