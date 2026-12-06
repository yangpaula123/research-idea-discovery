# Research Idea Discovery

科研创新构思与验证 Skill 的版本仓库。

## Versions

- [v2.0.0（历史应用驱动版）](versions/v2.0.0/research-idea-discovery/SKILL.md)：目标校准、两级知识图谱、Baseline 优先、实验发现、跨领域主动求解、Idea 演化、双阶段查新和独立验证。
- [v1.0.0（历史原版）](versions/v1.0.0/research-idea-discovery/SKILL.md)：领域地图、跨领域构思、查新、评审、修复及预实验。原 ZIP 字节保持不变。

完整 ZIP 位于 [archives](archives/)。解压所需版本，将内层 `research-idea-discovery` 文件夹完整复制到本机配置的 Codex Skills 目录。不要同时激活多个同名版本。调用 `$research-idea-discovery`。

v2.0.0 由实际 v1.1.0 版本升级；两版均完成 ZIP 完整性检查，新版完成 YAML、CSV 和内部引用静态检查。尚未完成本地 Codex 安装或真实科研端到端验证。

本仓库包含通用 Skill 指令、参考资料和空白模板，不含真实科研数据。

## v3.0.0 (historical dual-route version)

- [v3.0.0](versions/v3.0.0/research-idea-discovery/SKILL.md): independent application-driven and theory-driven routes, bidirectional transitions, mathematical counterexamples, proof review, and simulation protocols.
- [v3.0.0 ZIP](archives/research-idea-discovery-v3.0.0.zip)

Based on the actual v2.0.0 files; all earlier versions remain available. Static package checks passed; Codex runtime and research workflow tests are pending.

## Latest: v3.1.0

- [v3.1.0（推荐）](versions/v3.1.0/research-idea-discovery/SKILL.md)：应用与理论双路线；协调者、规划者、执行者和审稿人；S1 单 Agent 完整基础模式，S2 多会话、S3 多 Agent 按实际能力增强；结构化交接、独立性标记与证据裁决。
- [v3.1.0 ZIP](archives/research-idea-discovery-v3.1.0.zip)

基于实际 v3.0.0，保留全部 56 个原文件路径，新增 11 个，共 67 个文件。历史版本保持不变。归档 CRC、内容哈希及新增引用静态核查通过；实际 Codex 调用、代理隔离和科研效果尚未测试。
