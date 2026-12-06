# 上下文隔离与审查独立性
职责隔离不等于真实上下文隔离。S1 同会话通过冻结问题、分阶段职责、独立格式报告、重读原始证据、主动反证及替代推导减少偏差，但仍可见原历史，标 same_context_self_review。
S2 需实际开新会话，检查项目记忆、共享材料、自动注入；只传中性任务，记录实际会话及传入信息。S3 需实际创建子代理，确认独立输入、权限、回传及隔离，先锁定结论再对照。无法确认隔离标 isolation_unverified；未执行独立会话标 pending_external_review。
协调者持全局状态与证据索引；Planner 获目标、客观发现、必要限制和已冻结反馈；Executor 获协议、必要假设、数据、工具和验收；Critic 获冻结主张、完整证明、协议、原始结果及来源，不默认获作者的信心或前位审查结论。N2 只接收客观问题和候选论文标识。执行所需的预设条件不得以隔离为由隐瞒。
上下文隔离不是证据隔离：审查者可按权限核实完整原始证据，不只看选择性总结。保护封存测试集和盲法；不传无关个人信息或凭据。
独立性标签：same_context_self_review / separate_session_verified / separate_agent_verified / isolation_unverified / human_review / pending_external_review。记录可核实依据及限制，不声称角色切换能遗忘历史，不冒充不存在的代理或专家。
