# Skills安全检测方法研究表格

## 1. 检测框架对比总表

| 框架名称 | 发表会议/年份 | 检测类型 | 核心技术 | 目标漏洞类型 | 开源状态 | GitHub/代码链接 |
|----------|---------------|----------|----------|--------------|----------|-----------------|
| **SkillScan** | arXiv 2026 | 混合检测 | 静态分析 + LLM语义分类 | 14种漏洞模式 | ✅ 已开源 | [kurtpayne/skillscan-security](https://github.com/kurtpayne/skillscan-security), [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) |
| **AgentFuzz** | USENIX Security 2025 | 动态检测 | 有向灰盒模糊测试 | 污点式漏洞 | ✅ 已开源 | [Zenodo Dataset](https://zenodo.org/records/15590097), [USENIX Page](https://www.usenix.org/conference/usenixsecurity25/presentation/liu-fengyu) |
| **AgentSpec** | ICSE 2026 | 动态监控 | 轻量级DSL约束强制 | 运行时不安全行为 | ⚠️ 待公开 | 论文: [arXiv:2503.18666](https://arxiv.org/abs/2503.18666), [PDF](https://cposkitt.github.io/files/publications/agentspec_llm_enforcement_icse26.pdf) |
| **Attention Tracker** | NAACL 2025 | 静态检测 | 注意力模式分析 | 提示注入 | ✅ 已开源 | [khhung-906/Attention-Tracker](https://github.com/khhung-906/Attention-Tracker) |
| **SafeAgent/AutoSafe** | 2025 | 混合检测 | 自动化风险评估 | 综合风险 | ✅ 已开源 | [Zxy-MLlab/AutoSafe](https://github.com/Zxy-MLlab/AutoSafe/), [auto-safe.github.io](https://auto-safe.github.io/) |
| **GuardAgent** | ICML 2025 | 动态监控 | 知识启用验证 | 安全策略违反 | ⚠️ 待公开 | [OpenReview](https://openreview.net/forum?id=2nBcjCZrrP), [ICML Poster](https://icml.cc/virtual/2025/poster/46569) |
| **AgentGuard** | arXiv 2025 | 动态监控 | 运行时验证 | Agentic AI风险 | ⚠️ 待公开 | [arXiv:2509.23864](https://arxiv.org/html/2509.23864v1) |
| **Proactive Enforcement** | arXiv 2025 | 动态预测 | 学习式风险预测 | 未来风险状态 | ⚠️ 待公开 | [arXiv:2508.00500](https://arxiv.org/abs/2508.00500) |

### 基准测试框架

| 框架名称 | 发表会议/年份 | 用途 | 开源状态 | GitHub/代码链接 |
|----------|---------------|------|----------|-----------------|
| **AgentDojo** | NeurIPS 2024 | 提示注入攻击评估基准 | ✅ 已开源 | [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo), [agentdojo.spylab.ai](https://agentdojo.spylab.ai/) |
| **Agent Security Bench (ASB)** | ICLR 2025 | 攻击与防御基准测试 | ✅ 已开源 | [agiresearch/ASB](https://github.com/agiresearch/ASB) |
| **R-Judge** | EMNLP 2024 | 安全风险意识评估 | ✅ 已开源 | [Lordog/R-Judge](https://github.com/Lordog/R-Judge), [rjudgebench.github.io](https://rjudgebench.github.io/) |
| **OpenAgentSafety** | arXiv 2025 | 8类风险综合评估 | ✅ 已开源 | [OSU-NLP-Group/AgentSafety](https://github.com/OSU-NLP-Group/AgentSafety), [HuggingFace Dataset](https://huggingface.co/datasets/sani903/openagentsafety) |
| **SafeAgentBench** | 2025 | 具身Agent安全任务规划 | ✅ 已开源 | [shengyin1224/SafeAgentBench](https://github.com/shengyin1224/SafeAgentBench) |
| **MalTool Dataset** | arXiv 2025 | 恶意工具攻击数据集 | ⚠️ 待公开 | [arXiv:2602.12194](https://arxiv.org/abs/2602.12194) (6,487样本) |

图例：✅ 已开源 | ⚠️ 待公开/论文中 | ❌ 未公开

---

## 2. 性能指标对比表

| 框架名称 | 精确率(Precision) | 召回率(Recall) | F1分数 | 检测延迟 | 系统开销 | 其他关键指标 |
|----------|-------------------|----------------|--------|----------|----------|--------------|
| **SkillScan** | 86.7% | 82.5% | 84.5% | 中等 | 低 | 组合检测效果最佳 |
| **AgentFuzz** | - | - | - | 高（模糊测试） | 中 | 发现34个0-day，效率提升33x |
| **AgentSpec** | - | - | - | 极低（运行时） | 极低 | 代码Agent: 90%+阻止；具身Agent: 100%阻止 |
| **Attention Tracker** | - | - | - | 无额外开销 | 无 | 无需训练，无推理开销 |
| **SafeAgent** | - | - | - | 中等 | 中 | 安全分数提升45%，任务改进28.91% |
| **Proactive Enforcement** | - | - | - | 极低（预测式） | 低 | 100%违规预测准确，提前38.66秒预警 |

---

## 3. 检测方法详细分析表

### 3.1 SkillScan（arXiv:2601.10338）

| 维度 | 内容 |
|------|------|
| **检测类型** | 混合检测（静态分析 + LLM语义分类） |
| **输入** | Skills源代码、配置文件、描述文本 |
| **输出** | 漏洞分类、风险等级、具体位置 |
| **检测流程** | 1. 静态代码分析 → 2. 提示模式匹配 → 3. 行为建模 → 4. 综合判定 |
| **漏洞覆盖** | 4大类14种模式：提示注入(5)、数据泄露(3)、权限提升(3)、供应链(3) |
| **核心算法** | 静态分析(78.3%P) + 模式匹配(82.1%P) + 行为建模(91.2%P) → 组合(86.7%P) |
| **适用场景** | Skills上架前安全审查、批量扫描 |
| **优势** | 高精确率、覆盖漏洞类型全面、可离线部署 |
| **劣势** | 无法检测运行时攻击、需要源代码访问 |
| **论文链接** | https://arxiv.org/abs/2601.10338 |

### 3.2 AgentFuzz（USENIX Security 2025）

| 维度 | 内容 |
|------|------|
| **检测类型** | 动态检测（有向灰盒模糊测试） |
| **输入** | Agent应用、API规范、种子输入 |
| **输出** | 漏洞报告、可利用性证明、PoC |
| **检测流程** | 1. 识别污点源(用户输入) → 2. 追踪污点传播 → 3. 检测污点到达SSO → 4. 模糊测试生成用例 → 5. 验证漏洞 |
| **漏洞覆盖** | 污点式漏洞（RCE、提示注入、数据泄露） |
| **核心算法** | 基于LLM的种子生成 + 污点传播分析 + 自适应变异策略 |
| **适用场景** | Agent应用渗透测试、漏洞挖掘 |
| **优势** | 可发现0-day漏洞、自动化程度高、可验证可利用性 |
| **劣势** | 检测时间长、需要完整Agent环境、误报需人工确认 |
| **实测结果** | 20个开源Agent应用中发现34个0-day漏洞 |
| **论文链接** | https://arxiv.org/abs/2410.02644 |

### 3.3 AgentSpec（ICSE 2026）

| 维度 | 内容 |
|------|------|
| **检测类型** | 动态监控（运行时约束强制执行） |
| **输入** | Agent运行时行为、用户定义的安全规则 |
| **输出** | 阻止/放行决策、违规告警、审计日志 |
| **检测流程** | 1. 拦截工具调用 → 2. 规则匹配 → 3. 条件检查 → 4. 执行动作(阻断/告警/限流) |
| **漏洞覆盖** | 不安全文件操作、未授权API调用、权限越界、资源滥用 |
| **DSL示例** | `rule unsafe_file: trigger: tool_call("file_*"), condition: not is_safe_path(args["path"]), action: block` |
| **适用场景** | 生产环境运行时保护、高风险操作监控 |
| **优势** | 实时响应、可定制规则、性能开销极低 |
| **劣势** | 需要预定义规则、无法检测未知攻击模式 |
| **部署方式** | 中间件层，部署在LLM和工具之间 |
| **论文链接** | https://arxiv.org/abs/2503.18666 |

### 3.4 Attention Tracker（NAACL 2025）

| 维度 | 内容 |
|------|------|
| **检测类型** | 静态检测（注意力模式分析） |
| **输入** | 用户输入文本、模型注意力权重 |
| **输出** | 提示注入检测结果（SAFE/PROMPT_INJECTION_DETECTED） |
| **检测流程** | 1. 获取模型注意力权重 → 2. 计算指令token注意力分数 → 3. 识别关键注意力头 → 4. 检测模式异常 |
| **漏洞覆盖** | 提示注入攻击（直接/间接注入） |
| **核心原理** | 提示注入发生时，注意力模式会从合法指令转移（"分心效应"） |
| **适用场景** | 输入过滤层、实时提示注入检测 |
| **优势** | 无需训练、无额外推理开销、可解释性强 |
| **劣势** | 仅针对提示注入、需要访问模型内部状态 |
| **论文链接** | https://arxiv.org/abs/2411.00348 |

### 3.5 SafeAgent（2025）

| 维度 | 内容 |
|------|------|
| **检测类型** | 混合检测（自动化风险评估） |
| **输入** | Agent行为序列、环境状态、任务上下文 |
| **输出** | 实时安全分数、风险等级、防护建议 |
| **检测流程** | 1. 行为采集 → 2. 风险评估模型 → 3. 分数计算 → 4. 动态策略调整 |
| **漏洞覆盖** | 综合风险评估（行为异常、权限滥用、数据泄露） |
| **核心算法** | 多维度风险评分 + 自适应策略调整 |
| **适用场景** | 真实世界任务安全评估、持续监控 |
| **优势** | 自动化程度高、适应性强、可动态调整 |
| **劣势** | 需要大量训练数据、模型可解释性较差 |
| **性能指标** | 安全分数提升45%，真实任务改进28.91% |
| **项目链接** | https://auto-safe.github.io/ |

### 3.6 Proactive Runtime Enforcement（arXiv 2025）

| 维度 | 内容 |
|------|------|
| **检测类型** | 动态预测（学习式风险预测） |
| **输入** | Agent历史行为、环境状态序列 |
| **输出** | 未来风险概率、预警时间、干预建议 |
| **检测流程** | 1. 状态序列采集 → 2. 风险预测模型 → 3. 概率估计 → 4. 提前干预 |
| **漏洞覆盖** | 未来可能发生的违规（交通违规、碰撞、资源耗尽） |
| **核心算法** | 序列学习 + 风险概率估计 + 提前干预触发 |
| **适用场景** | 高风险场景（自动驾驶、机器人控制） |
| **优势** | 提前预警、预防性保护、高预测准确率 |
| **劣势** | 需要领域特定训练、计算开销较高 |
| **性能指标** | 自动驾驶场景100%违规预测，提前38.66秒预警 |
| **论文链接** | https://arxiv.org/abs/2508.00500 |

---

## 4. 检测方法适用场景矩阵

| 场景 | SkillScan | AgentFuzz | AgentSpec | Attention Tracker | SafeAgent | Proactive |
|------|:---------:|:---------:|:---------:|:-----------------:|:---------:|:---------:|
| **Skills上架前审查** | ✅ 最佳 | ⚠️ 可用 | ❌ | ✅ | ⚠️ 可用 | ❌ |
| **生产环境运行时保护** | ❌ | ❌ | ✅ 最佳 | ✅ | ✅ | ✅ |
| **渗透测试/漏洞挖掘** | ⚠️ 可用 | ✅ 最佳 | ❌ | ❌ | ⚠️ 可用 | ❌ |
| **提示注入专项检测** | ✅ | ⚠️ 可用 | ❌ | ✅ 最佳 | ⚠️ 可用 | ❌ |
| **多轮对话安全监控** | ❌ | ⚠️ 可用 | ✅ | ⚠️ 可用 | ✅ 最佳 | ✅ |
| **高风险场景预防** | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ 最佳 |
| **大规模批量扫描** | ✅ 最佳 | ❌ | ❌ | ✅ | ⚠️ 可用 | ❌ |
| **实时输入过滤** | ❌ | ❌ | ⚠️ 可用 | ✅ 最佳 | ⚠️ 可用 | ⚠️ 可用 |

图例：✅ 适用/最佳 | ⚠️ 可用但有局限 | ❌ 不适用

---

## 5. 检测技术栈对比

| 技术栈层级 | SkillScan | AgentFuzz | AgentSpec | Attention Tracker |
|------------|-----------|-----------|-----------|-------------------|
| **代码层** | SAST、SCA、模式匹配 | 污点分析、变异测试 | - | - |
| **模型层** | LLM语义分类 | - | - | 注意力权重分析 |
| **运行时层** | - | 模糊测试执行 | DSL规则引擎 | 实时注意力监控 |
| **行为层** | 行为建模 | 执行路径追踪 | 工具调用拦截 | 指令注意力追踪 |
| **集成层** | CI/CD集成 | 测试环境集成 | 中间件部署 | 输入层集成 |

---

## 6. 企业级部署建议

### 6.1 单一框架部署

| 组织规模 | 推荐框架 | 理由 |
|----------|----------|------|
| **小型团队** | AgentSpec | 轻量级、易部署、低开销 |
| **中型企业** | SkillScan + AgentSpec | 覆盖开发到运行全周期 |
| **大型企业** | 多框架组合 | 见下方组合方案 |

### 6.2 多框架组合方案

```
┌─────────────────────────────────────────────────────────────────┐
│                    企业级Skills安全检测架构                      │
├─────────────────────────────────────────────────────────────────┤
│ 第一层：开发阶段                                                 │
│   └── SkillScan: Skills上架前静态分析 + 语义分类                │
├─────────────────────────────────────────────────────────────────┤
│ 第二层：测试阶段                                                 │
│   └── AgentFuzz: 渗透测试 + 0-day漏洞挖掘                       │
├─────────────────────────────────────────────────────────────────┤
│ 第三层：部署阶段                                                 │
│   └── 输入过滤: Attention Tracker (提示注入检测)                │
├─────────────────────────────────────────────────────────────────┤
│ 第四层：运行时                                                   │
│   └── AgentSpec: 运行时约束强制 + 实时阻断                      │
├─────────────────────────────────────────────────────────────────┤
│ 第五层：持续监控                                                 │
│   └── SafeAgent: 自动化风险评估 + 动态策略调整                  │
├─────────────────────────────────────────────────────────────────┤
│ 第六层：高危场景（可选）                                         │
│   └── Proactive Enforcement: 提前预警 + 预防性干预              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. 检测方法研究空白与机会

| 空白领域 | 当前状态 | 研究机会 | 潜在方法 |
|----------|----------|----------|----------|
| **多轮对话检测** | 现有方法主要针对单轮 | 开发跨轮次上下文追踪 | 状态机 + 长期记忆分析 |
| **工具链安全** | 单工具检测为主 | 工具组合风险分析 | 依赖图 + 传播分析 |
| **自适应攻击防御** | 静态规则易绕过 | 对抗性检测方法 | 对抗训练 + 强化学习 |
| **跨平台标准化** | 各框架独立 | 统一评估标准 | 扩展ASB基准 |
| **实时高性能检测** | 高吞吐场景延迟高 | 轻量级算法 | 模型蒸馏 + 边缘部署 |
| **隐私保护检测** | 检测可能泄露隐私 | 隐私保护分析 | 联邦学习 + 差分隐私 |

---

## 8. 参考文献

### 检测框架论文

| 序号 | 论文 | 会议 | 论文链接 | GitHub/代码 |
|------|------|------|----------|-------------|
| 1 | SkillScan: Understanding the Security Risks of LLM-Integrated Apps | arXiv 2026 | [arXiv:2601.10338](https://arxiv.org/abs/2601.10338) | [kurtpayne/skillscan-security](https://github.com/kurtpayne/skillscan-security) |
| 2 | AgentFuzz: Automatic Detection of Taint-Style Vulnerabilities | USENIX Security 2025 | [arXiv:2410.02644](https://arxiv.org/abs/2410.02644) | [Zenodo](https://zenodo.org/records/15590097) |
| 3 | AgentSpec: Customizable Runtime Enforcement | ICSE 2026 | [arXiv:2503.18666](https://arxiv.org/abs/2503.18666) | 待公开 |
| 4 | Attention Tracker: Detecting Prompt Injection Attacks | NAACL 2025 | [arXiv:2411.00348](https://arxiv.org/abs/2411.00348) | [khhung-906/Attention-Tracker](https://github.com/khhung-906/Attention-Tracker) |
| 5 | SafeAgent/AutoSafe: Automated Risk Assessment | 2025 | [arXiv:2505.17735](https://arxiv.org/pdf/2505.17735) | [Zxy-MLlab/AutoSafe](https://github.com/Zxy-MLlab/AutoSafe/) |
| 6 | Proactive Runtime Enforcement of LLM Agent Safety | arXiv 2025 | [arXiv:2508.00500](https://arxiv.org/abs/2508.00500) | 待公开 |
| 7 | GuardAgent: Knowledge-Enabled Verification | ICML 2025 | [OpenReview](https://openreview.net/forum?id=2nBcjCZrrP) | 待公开 |
| 8 | MalTool: Malicious Tool Attacks on LLM Agents | arXiv 2025 | [arXiv:2602.12194](https://arxiv.org/abs/2602.12194) | 数据集待公开 |

### 基准测试框架

| 序号 | 框架 | 会议 | 论文链接 | GitHub |
|------|------|------|----------|--------|
| 9 | AgentDojo: Prompt Injection Benchmark | NeurIPS 2024 | [arXiv:2406.13352](https://arxiv.org/abs/2406.13352) | [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) |
| 10 | Agent Security Bench (ASB) | ICLR 2025 | [ICLR Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/file/5750f91d8fb9d5c02bd8ad2c3b44456b-Paper-Conference.pdf) | [agiresearch/ASB](https://github.com/agiresearch/ASB) |
| 11 | R-Judge: Safety Risk Awareness | EMNLP 2024 | [arXiv:2401.10019](https://arxiv.org/html/2401.10019v1) | [Lordog/R-Judge](https://github.com/Lordog/R-Judge) |
| 12 | OpenAgentSafety | arXiv 2025 | [arXiv:2507.06134](https://arxiv.org/html/2507.06134v1) | [OSU-NLP-Group/AgentSafety](https://github.com/OSU-NLP-Group/AgentSafety) |
| 13 | SafeAgentBench | 2025 | - | [shengyin1224/SafeAgentBench](https://github.com/shengyin1224/SafeAgentBench) |

### 社区安全扫描工具

| 工具 | 描述 | GitHub |
|------|------|--------|
| SkillScan Security | 免费、离线、无API密钥的Skills安全扫描器 | [kurtpayne/skillscan-security](https://github.com/kurtpayne/skillscan-security) |
| Cisco Skill Scanner | 检测AI Skills中的已知和潜在风险模式 | [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) |
| AI Skill Scanner | AI驱动的Claude Code插件安全扫描器 | [suchithnarayan/ai-skill-scanner](https://github.com/suchithnarayan/ai-skill-scanner) |
| Microsoft SafeAgentEval | 多Agent系统安全评估框架 | [microsoft/SafeAgentEval](https://github.com/microsoft/SafeAgentEval) |

---

## 9. 开源状态汇总

### 已开源项目（可直接使用）

| 项目 | 开源程度 | 活跃度 | 推荐度 |
|------|----------|--------|--------|
| **AgentDojo** | 完整代码 + 文档 | 活跃 | ⭐⭐⭐⭐⭐ |
| **ASB** | 完整代码 + 数据集 | 活跃 | ⭐⭐⭐⭐⭐ |
| **Attention Tracker** | 完整代码 | 活跃 | ⭐⭐⭐⭐ |
| **R-Judge** | 完整代码 + 数据集 | 活跃 | ⭐⭐⭐⭐ |
| **AutoSafe/SafeAgent** | 完整代码 | 活跃 | ⭐⭐⭐⭐ |
| **skillscan-security** | 完整代码 | 活跃 | ⭐⭐⭐⭐ |
| **OpenAgentSafety** | 完整代码 + 数据集 | 中等 | ⭐⭐⭐ |

### 待公开项目（仅论文可用）

| 项目 | 状态 | 预期 |
|------|------|------|
| **AgentSpec** | 论文已发表，代码待公开 | 关注作者GitHub |
| **GuardAgent** | ICML 2025接收，代码待公开 | 关注OpenReview |
| **Proactive Enforcement** | 论文已发表，代码待公开 | 关注arXiv |
| **MalTool Dataset** | 论文已发表，数据集待公开 | 关注arXiv |

---

**表格版本**: v1.1
**更新日期**: 2026-03-22
**维护者**: Claude Code Research Agent
