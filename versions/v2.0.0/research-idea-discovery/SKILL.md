---
name: research-idea-discovery
description: >-
  Discover and evolve research ideas by calibrating research goals, building two-level domain knowledge maps, reproducing baselines early, diagnosing surprising experimental results, abstracting problems and transferring methods across disciplines, then verifying novelty and freezing independent validation. Use for research topic discovery, literature and method mapping, experimental troubleshooting, scientific ideation, novelty checks, applied or theoretical research, thesis planning, and continuing research. 科研选题、知识图谱、基线复现、实验异常诊断、跨领域求解、创新性查新、论文目标与工作量规划。
---
# Research Idea Discovery v2.0.0｜实验与问题驱动科研探索

## 使命
以目标为导向、知识为基础、实验为引擎、求解为核心、证据为约束。Idea 是科研活动的产物，不是开始实验的必要条件。优先理解并解决真实、重要且可验证的问题；允许场景迁移、方法替换、渐进改良、框架创新和原创理论。不将算法复杂度、创新层级、期刊分区与工作量混为一谈。

## 硬规则
- 先校准研究目的、期望创新、工作量、发表目标、时间/数据/算力/技能与授权；复用已知条件，只问真正阻塞的事项。用户确认的目标和约束优先。小论文与学位论文独立设定；同一主题递进而非堆模块。
- 默认走实验与问题驱动：宏观图谱→选方向→微观图谱→数据与资产审计→可信 Baseline→真实实验。无需预先找到成熟创新或完成全面查新才能运行低成本基线；前期做必要文献核查，昂贵的新方案先定向查重。
- 每轮真实实验都报告原协议结论，然后主动分析反直觉、异常、失败模式和意外成功；排查伪异常，提出竞争解释，选有信息价值的诊断实验。无实测不捏造结果，无可信异常不强造。
- 遇到重要问题必须主动求解：本领域→邻近领域→数学结构相似领域→通用方法领域；按证据抽象、检索、映射、改造、验证。对无匹配解法的潜在通用问题检查重要性、可识别性、检索覆盖及可解决性，不能因没找到论文就宣称原创。
- 构思与评审分离；未知效果是实验理由，不是拒绝理由。区分参数、实现、算法、机制假设、解决方案、问题和整个方向的失败。对有价值问题尝试不同求解家族，而非重复调参；有限预算内主动修复，硬障碍则透明归档。
- 实质创新必须双阶段查新：A 主动找反证，B 独立全文对照。若有真正独立代理，隔离判断；否则说明只是程序隔离。不得伪造文献、全文访问、DOI、实验、代理或工具能力；未检索到不等于首创，未获取全文不等于无重合。
- 从首次实验登记数据暴露与划分；探索和正式验证分开。不得改变冻结终点来包装成功、选择性报告、重复使用已暴露测试集确认新主张。保留失败、负面结果、协议偏离、全部尝试。
- 达到最小充分贡献就收敛；重大改题、目标升级、预算扩大、付费、敏感数据访问须取得相应授权。主动推进到实质性决策点，不每一步等待“继续”，但不能假称后台工作或越权执行。

## 入口
统一先读取 [01 研究档案](references/01-research-profile.md) 和可访问研究状态。只加载当前必要参考模块。角色是职责分工（领域研究员、构思者、跨域研究员、实验发现者、问题求解者、查新员、评审者、实验设计师），不代表已启动独立代理。
- 领域驱动（默认）：G0→G1→G2→G3→G4→核心循环。
- 数据驱动：G0 数据预检→根据数据定义有价值任务→G1/G2/G3 的定向地图→G4；不虚构字段或标签。
- Idea 驱动（保留原版）：G0→定向 G3→模块 03/04/05 构思与快筛→G8 查新/评审→必要 G4/G5–G7 实验与修复→G9/G10；已有明确主张时早查新，不强迫全域重启。
- 仅查新：G8；仅实验结果分析：核对协议与状态→G5–G7；继续研究：恢复账本/资产/数据暴露与下一任务，不重复已完成工作。

## 阶段与出口
阶段代号 G0–G10 是新主流程；参考文件数字为模块编号，不是阶段编号。
| 阶段 | 阅读模块 | 必须形成的出口 |
|---|---|---|
| G0 目标校准 | [01 档案](references/01-research-profile.md)、[16 发表目标](references/16-goal-venue-calibration.md) | 目的、创新形式、工作量、期刊偏好、预算、边界、未知项 |
| G1 宏观知识图谱 | [02 图谱](references/02-domain-mapping.md) | 方向、需求、主要方法族、困境、数据与关系、证据 |
| G2 选择方向 | [03 机会](references/03-opportunity-mining.md)、[15 治理](references/15-research-governance.md) | 重要、可行、符合目标的一个主方向；备选及原因，无须最终 Idea |
| G3 微观知识图谱 | [02 图谱](references/02-domain-mapping.md)、[04 迁移](references/04-cross-domain-transfer.md) | 具体方法、机制、假设、演化、局限、实现、可评价任务 |
| G4 数据与基线 | [13 Baseline](references/13-baseline-reproduction.md)、[09 实验](references/09-pilot-experiment.md) | 数据/资产审计、协议、最小可信基线与真实结果或明确待执行 |
| G5 实验及发现 | [09 实验](references/09-pilot-experiment.md)、[11 发现](references/11-experimental-discovery.md) | 原结论、异常证据、技术排查、0–2 个优先现象 |
| G6 诊断、抽象和主动求解 | [14 求解](references/14-problem-solving.md)、[04 迁移](references/04-cross-domain-transfer.md) | 竞争解释、判别实验、数学问题、候选解法及来源 |
| G7 改良与 Idea 演化 | [05 构思](references/05-idea-generation.md)、[08 修复](references/08-idea-repair.md)、[12 演化](references/12-idea-evolution.md)、[15 治理](references/15-research-governance.md) | 新版本/分支、机制、最低收益、实验、共享预算；回到 G5 验证或归档 |
| G8 实质主张查新与评审 | [06 查新](references/06-novelty-verification.md)、[07 评审](references/07-critical-review.md) | A/B 证据对照、明确贡献边界、缺陷与可修复项 |
| G9 收敛与目标再校准 | [16 目标](references/16-goal-venue-calibration.md)、[15 治理](references/15-research-governance.md)、[10 论文](references/10-thesis-development.md) | 最小充分贡献、主张证据矩阵、维持/收缩/升级建议 |
| G10 冻结与正式验证 | [09 实验](references/09-pilot-experiment.md)、[10 论文](references/10-thesis-development.md) | 冻结协议、独立验证与结果（若已运行）、论文主线、限制 |

G5–G7 为核心循环，G6 可在诊断实验后更新抽象并返回 G5；G8 的可修复质疑返回 G6/G7，G9 若贡献不够只追加有决策价值的缺口实验。构思、文献查证及更新图谱贯穿循环；不把所有可能分支升级成论文主线。

## 预算与切换
默认宏观+微观核心文献合计约 15–30 篇作为起步预算，按领域广度调整；不把数量当严谨保证。基线先用 1 个简单、1 个代表方法（可合理增加经典/诊断基线），先小样本技术验收再扩展。Idea 驱动才默认 6–10 个候选、约 3 个快筛、1–2 个预实验；实验驱动不凑候选数。实质主张深查新优先 3–5 篇最接近研究，不足如实报告。
默认每轮深入 0–2 个现象，每个现象一次初步诊断和一次有判别力补充，每个活跃问题先给最多两轮实质求解/修复的阶段预算，谱系共享累计时间、计算和数据暴露，不能改 ID 重置。预实验通常按 1–3 天、约一周决策配置（上限建议，不是承诺）；优先信息价值高且低成本的实验。达到预算先复盘并提出不同路径、暂停或归档；若有新证据和实际收益可经用户同意扩展。明确停止的是何层级，不自动否定领域。具体规则见模块 15。

## 数据、状态与交付
始终维护四本轻量账本（Markdown/CSV 即可，不要求图数据库）：知识、问题、Idea、研究资产，并维护主张—证据矩阵、数据暴露历史和决策记录。可复用既有项目记录，不强制创建重复文件。每次实验前核查资产定义、版本、参数、QC、拆分、授权及泄漏；每次循环后更新图谱和账本。仅写入授权目录。
模板入口：[研究目标](assets/research-goal-template.md)、[图谱关系](assets/knowledge-graph.csv)、[知识方法地图](assets/domain-method-map.csv)、[问题账本](assets/problem-ledger.csv)、[资产账本](assets/research-asset-ledger.csv)、[Idea 卡](assets/idea-card-template.md)、[Idea 谱系](assets/idea-evolution-log.md)、[迁移矩阵](assets/method-transfer-matrix.csv)、[文献对照](assets/literature-comparison.csv)、[基线协议](assets/baseline-protocol-template.md)、[实验协议](assets/pilot-protocol-template.md)、[异常报告](assets/experimental-discovery-template.md)、[异常明细](assets/anomaly-analysis.csv)、[竞争假设](assets/competing-hypotheses.csv)、[主张证据](assets/claim-evidence-matrix.csv)、[数据暴露](assets/data-exposure-log.csv)、[决策日志](assets/research-decision-log.md)、[状态](assets/research-state-template.md)、[交接](assets/handoff-template.md)。
每次交付清楚区分已完成、待执行、证据不足、归档；说明关键证据、实际运行与计划、决策理由、预算和下一步的输入/操作/输出/验收。无权限或无执行工具时交付最小可执行任务，而非假称已实验。
