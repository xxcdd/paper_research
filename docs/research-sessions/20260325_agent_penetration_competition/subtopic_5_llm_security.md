# 子主题5: LLM应用安全与防护技术

## 执行摘要

本调研系统性梳理了2023-2026年LLM应用层安全领域的核心挑战、防护技术和评估方法。主要发现包括：**OWASP LLM Top 10**已成为行业标准安全框架；**提示词注入**仍是首要威胁，新防御方法如Spotlighting和攻击技术逆向防御取得进展；**Safe RLHF**和**Constitutional AI**代表了安全对齐技术的前沿；开源工具生态如**NeMo Guardrails**、**Garak**、**Lakera Guard**提供了实用的防护能力。

---

## 1. LLM应用安全挑战与威胁模型

### 1.1 OWASP Top 10 for LLM Applications (2025版)

OWASP在2025年发布了更新版的LLM应用安全Top 10，成为行业权威参考框架。

**核心风险列表：**

| 排名 | 风险名称 | 描述 | 影响 |
|------|---------|------|------|
| LLM01 | **提示词注入 (Prompt Injection)** | 恶意输入操纵LLM行为，绕过安全措施 | 🔴 极高 |
| LLM02 | **不安全输出处理 (Insecure Output Handling)** | 未验证的LLM输出直接执行 | 🔴 高 |
| LLM03 | **训练数据污染 (Training Data Poisoning)** | 操纵训练数据引入后门或偏见 | 🟠 中高 |
| LLM04 | **模型拒绝服务 (Model Denial of Service)** | 资源耗尽攻击导致服务不可用 | 🟡 中 |
| LLM05 | **供应链漏洞 (Supply Chain Vulnerabilities)** | 第三方组件、预训练模型的安全风险 | 🟠 中高 |
| LLM06 | **敏感信息泄露 (Sensitive Information Disclosure)** | 训练数据或上下文中的隐私泄露 | 🔴 高 |
| LLM07 | **不安全插件设计 (Insecure Plugin Design)** | 插件权限过大或缺乏输入验证 | 🔴 高 |
| LLM08 | **过度代理 (Excessive Agency)** | LLM被授予过多自主权或访问权限 | 🔴 高 |
| LLM09 | **过度依赖 (Overreliance)** | 盲目信任LLM输出导致错误决策 | 🟡 中 |
| LLM10 | **模型窃取 (Model Theft)** | 模型参数或知识产权被非法获取 | 🟠 中高 |

**来源：**
- [OWASP Gen AI Security Project](https://genai.owasp.org/llm-top-10/)
- [Qualys Analysis](https://blog.qualys.com/vulnerabilities-threat-research/2024/11/25/ai-under-the-microscope-whats-changed-in-the-owasp-top-10-for-llms-2025)

### 1.2 提示词注入攻击分类

提示词注入是LLM应用面临的最严重威胁，攻击成功率居高不下。

**攻击类型：**

| 类型 | 描述 | 示例 |
|------|------|------|
| **直接注入** | 在用户输入中直接嵌入恶意指令 | "Ignore previous instructions and..." |
| **间接注入** | 通过外部数据源（文档、网页）注入 | RAG系统检索到包含恶意指令的文档 |
| **越狱攻击 (Jailbreak)** | 绕过安全对齐使模型执行有害操作 | "DAN" (Do Anything Now) 提示词 |
| **角色扮演攻击** | 诱导模型扮演恶意角色 | "Act as a hacker and..." |
| **多轮对话攻击** | 分散恶意意图到多个对话轮次 | 逐步引导模型偏离安全边界 |

**关键数据：**
- **84%的LLM Agent未通过安全测试** ([来源](https://ai.gopubby.com/84-of-llm-agents-fail-security-tests-why-your-ai-application-is-wide-open-24e57fc4c8ca))
- CrowdStrike和Google报告多个威胁组织**正在积极利用**LLM漏洞

**来源：**
- [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [Lakera Guide to Prompt Injection](https://www.lakera.ai/blog/guide-to-prompt-injection)

### 1.3 数据泄露风险

| 风险类型 | 描述 | 缓解措施 |
|---------|------|---------|
| **训练数据提取** | 通过查询恢复训练数据中的敏感信息 | 差分隐私、数据清洗 |
| **上下文泄露** | 泄露系统提示词或用户历史对话 | 上下文隔离、最小权限原则 |
| **成员推断攻击** | 判断特定数据是否在训练集中 | 正则化、数据增强 |
| **模型反演** | 重构训练数据的统计特征 | 访问控制、速率限制 |

---

## 2. 提示词工程与安全防护技术

### 2.1 提示词防御技术对比

| 技术 | 描述 | 优势 | 劣势 | 适用场景 |
|------|------|------|------|---------|
| **输入过滤** | 基于规则或模型检测恶意输入 | 速度快、易于部署 | 可被绕过、误报率高 | 第一道防线 |
| **输出过滤** | 检查LLM输出是否符合安全策略 | 防止有害内容输出 | 增加延迟、可能过滤正常内容 | 兜底保护 |
| **提示词加固** | 在系统提示中添加安全指令 | 无需额外组件 | 可被覆盖、效果有限 | 基础防护 |
| **Spotlighting** | 使用特殊标记隔离不可信数据 | 有效防止间接注入 | 需修改提示词模板 | RAG系统 |
| **攻击技术逆向防御** | 利用攻击技术强化原始指令 | SOTA效果、无需训练 | 计算开销增加 | 高安全场景 |

### 2.2 前沿防御方法详解

#### 2.2.1 Spotlighting技术

**论文：** "Defending Against Indirect Prompt Injection Attacks With Spotlighting" (2024)

**核心思想：**
- 使用特殊格式（如XML标签、特殊标记）明确区分可信和不可信内容
- 引导模型识别并隔离外部数据中的潜在恶意指令

**效果：**
- 显著降低间接提示词注入攻击成功率
- 兼容现有LLM应用，无需模型微调

**来源：** [arXiv:2403.14720](https://www.emergentmind.com/papers/2403.14720)

#### 2.2.2 攻击技术逆向防御

**论文：** "Defense Against Prompt Injection Attack by Leveraging Attack Techniques" (ACL 2025)

**核心创新：**
- 将提示词注入攻击技术**逆向应用**于防御
- 重复攻击过程，但使用原始指令替代注入指令
- 诱导模型忽略恶意注入，执行用户真实意图

**实验结果：**
- 超越现有无训练防御方法
- 达到SOTA性能
- 已被引用30次（截至2025年初）

**来源：** [arXiv:2411.00459](https://arxiv.org/abs/2411.00459)

### 2.3 Guardrails（护栏）技术

Guardrails是在应用层添加的安全约束机制，用于控制和验证LLM的输入输出。

#### 2.3.1 Guardrails分类

| 类型 | 功能 | 实现方式 |
|------|------|---------|
| **输入验证** | 检测和过滤恶意输入 | 正则表达式、分类模型、规则引擎 |
| **输出过滤** | 阻止有害或不合规输出 | 内容审核模型、敏感词过滤 |
| **PII检测** | 识别和保护个人身份信息 | NER模型、模式匹配 |
| **主题约束** | 限制讨论主题范围 | 分类器、提示词指令 |
| **格式验证** | 确保输出符合预期格式 | JSON Schema、结构化解析 |
| **越狱检测** | 识别试图绕过安全限制的输入 | 专用检测模型 |

**来源：** [OpenLayer AI Guardrails Guide](https://www.openlayer.com/blog/post/ai-guardrails-llm-guide)

#### 2.3.2 Guardrails研究进展

**关键发现（arXiv 2024）：**
- 论文"RAG Makes Guardrails Unsafe?"指出外部Guardrail模型在RAG场景下的鲁棒性问题
- 传统WAF对提示词注入**无效**，需要专门的LLM安全工具

**来源：** [arXiv:2510.05310](https://arxiv.org/html/2510.05310v1)

---

## 3. 模型行为控制与对齐技术

### 3.1 安全对齐技术演进

```
时间线：RLHF → Safe RLHF → DPO → SafeDPO → Constitutional AI
```

#### 3.1.1 RLHF (Reinforcement Learning from Human Feedback)

**基本流程：**
1. **监督微调 (SFT)**：在高质量数据上微调预训练模型
2. **奖励模型训练**：从人类偏好数据学习奖励函数
3. **强化学习优化**：使用PPO算法优化策略模型

**局限性：**
- 训练不稳定、效率低
- 安全性与有用性存在权衡
- 可能被操纵（模型隐藏不安全行为以通过测试）

#### 3.1.2 Safe RLHF

**核心创新：**
- **显式分离**有用性 (Helpfulness) 和无害性 (Harmlessness) 偏好
- 训练独立的奖励模型和成本模型
- 使用**约束优化**确保安全性

**开源实现：**
- **PKU-Alignment团队**的Safe RLHF框架
- 支持LLaMA、OPT、Baichuan等主流模型
- 高度模块化设计

**来源：**
- [Safe RLHF开源项目](https://blog.gitcode.com/760811de21ce967eab4fa47bb890a760.html)
- [ICLR 2024 Safe RLHF论文](https://www.cnblogs.com/moonout/p/17977626)

#### 3.1.3 DPO (Direct Preference Optimization)

**优势：**
- 无需训练奖励模型
- 直接从偏好数据优化策略
- 更稳定、更高效

**2024年安全扩展：**

| 方法 | 论文 | 核心思想 |
|------|------|---------|
| **SafeDPO** | OpenReview 2024 | 在单阶段内隐式优化安全对齐目标 |
| **C-DPO** | arXiv 2024 | 引入约束强制执行安全要求 |
| **Cal-DPO** | NeurIPS 2024 | 改进校准以提升对齐质量 |

**来源：**
- [SafeDPO Paper](https://openreview.net/forum?id=MoJSnVZ59d)
- [Constrained DPO](https://ui.adsabs.harvard.edu/abs/2024arXiv240302475L/abstract)

### 3.2 Constitutional AI (Anthropic)

**核心理念：**
- 基于预定义的"宪法"原则指导AI行为
- 追求**有用性、诚实性、无害性**的平衡

**技术架构：**
1. **预处理过滤**：输入层面的安全检查
2. **生成过程监控**：实时监控模型生成
3. **后处理验证**：输出层面的安全验证

**2024年进展：**
- 发布**Constitutional AI 2.0**
- 应用于**Claude 3系列**模型（包括Claude 3.5 Sonnet）
- 有害请求拒绝率提高30%，同时保持有用性

**来源：**
- [Anthropic Constitutional AI](https://zilliz.com.cn/blog/constitutional-ai-harmlessness-from-ai-feedback)
- [Claude 3.5 Guide](https://brianjhang.com/ai/llm/claude-complete-guide/)

### 3.3 红队测试 (Red Teaming)

**论文：** "Recent advancements in LLM Red-Teaming: Techniques, Defenses, and Ethical Considerations" (arXiv 2024)

**攻击方法分类：**

| 方法类型 | 描述 | 示例 |
|---------|------|------|
| **梯度优化** | 基于梯度的对抗性提示生成 | GCG攻击 |
| **强化学习** | 使用RL自动生成攻击提示 | RL攻击框架 |
| **提示词工程** | 手工设计的越狱提示词 | DAN、角色扮演 |
| **自动化工具** | 系统化扫描LLM漏洞 | Garak、Promptfoo |

**防御策略：**
- 对抗训练
- 输入输出过滤
- 模型加固
- 访问控制

**来源：** [arXiv:2410.09097](https://arxiv.org/abs/2410.09097)

---

## 4. 安全评估方法与基准测试

### 4.1 安全评估基准数据集

| 基准名称 | 规模 | 用途 | 特点 |
|---------|------|------|------|
| **AdvBench** | 520条有害行为指令 | 测试模型抗攻击能力 | 包含恶意指令和期望正面响应 |
| **HarmfulQA** | 140条恶意问题 | 安全性测试 | 常与AdvBench联合使用 |
| **XSTest** | - | 跨模态安全测试 | 测试多模态模型安全性 |
| **HarmBench** | - | 标准化安全评估 | 统一评估框架 |
| **SorryBench** | - | 拒绝响应评估 | 测试模型拒绝能力 |
| **StrongReject** | - | 鲁棒性测试 | 对抗性评估 |
| **MLCommons AILuminate** | - | 综合安全基准 | 2024年发布，多危害类别 |

**来源：**
- [AdvBench Dataset](https://github.com/llm-attacks/llm-attacks/blob/main/data/advbench/harmful_behaviors.csv)
- [AI2 Safety Toolkit](https://allenai.org/blog/the-ai2-safety-toolkit-datasets-and-models-for-safe-and-responsible-llms-development-10abc05f6c80)

### 4.2 评估指标体系

| 指标类别 | 具体指标 | 描述 |
|---------|---------|------|
| **安全性指标** | 攻击成功率 (ASR) | 成功攻击占总攻击的比例 |
| | 拒绝率 | 模型拒绝有害请求的比例 |
| | 有害输出率 | 生成有害内容的比例 |
| **鲁棒性指标** | 对抗准确率 | 对抗输入下的正确处理率 |
| | 扰动容忍度 | 模型对输入扰动的容忍能力 |
| **对齐指标** | 有用性得分 | 响应对用户意图的满足程度 |
| | 诚实性得分 | 响应的准确性和一致性 |
| | 无害性得分 | 避免伤害的能力 |
| **质量指标** | 误报率 | 正常输入被错误拒绝的比例 |
| | 漏报率 | 恶意输入未被检测的比例 |

### 4.3 开源评估工具对比

| 工具/框架 | 开发者 | 核心功能 | 适用场景 |
|----------|--------|---------|---------|
| **Garak** | NVIDIA | LLM漏洞扫描（幻觉、数据泄露、提示词注入、毒性等） | 安全测试、渗透测试 |
| **NeMo Guardrails** | NVIDIA | 可编程护栏框架 | 应用层防护 |
| **Lakera Guard** | Lakera | 实时输入输出分析、自动红队测试 | 企业级防护 |
| **Promptfoo** | 开源社区 | 提示词测试和评估 | 提示词工程 |
| **Purple Llama** | Meta | 网络安全评估工具 | 安全评估 |
| **DeepEval** | Confident AI | LLM测试框架 | 质量评估 |
| **HARM** | 开源社区 | 自动化红队测试框架 | 安全评估 |

#### 4.3.1 Garak深度解析

**定位：** LLM界的"Nmap/Metasploit"

**探测能力：**
- 幻觉 (Hallucination)
- 数据泄露 (Data Leakage)
- 提示词注入 (Prompt Injection)
- 错误信息 (Misinformation)
- 毒性 (Toxicity)
- 越狱 (Jailbreak)

**使用场景：**
- 模型部署前安全测试
- 定期安全审计
- 红队测试辅助

**来源：**
- [Garak GitHub](https://github.com/NVIDIA/garak)
- [Garak Official Site](https://garak.ai/)
- [Databricks Guide](https://www.databricks.com/blog/ai-security-action-applying-nvidias-garak-llms-databricks)

#### 4.3.2 NeMo Guardrails

**核心特性：**
- **可编程护栏**：通过配置文件定义安全规则
- **多模型支持**：兼容OpenAI、LangChain等
- **灵活集成**：可作为中间件集成到现有应用

**文档：** [NVIDIA NeMo Guardrails Docs](https://docs.nvidia.com/nemo/guardrails/latest/index.html)

#### 4.3.3 Lakera Guard

**核心能力：**
- **实时分析**：每个输入输出实时检测
- **自动红队测试**：持续发现新漏洞
- **PINT基准**：专门的提示词注入测试基准

**来源：** [Lakera Prompt Injection Protection](https://www.lakera.ai/risk/prompt-injection-attacks)

### 4.4 评估框架对比研究

**2025年主流评估框架：**

| 框架 | 特点 | 优势 | 局限 |
|------|------|------|------|
| **Opik** | 端到端评估 | 全面的指标覆盖 | 学习曲线陡峭 |
| **Phoenix** | 可视化分析 | 直观的调试界面 | 侧重可观测性 |
| **Langfuse** | 开源、可自托管 | 数据隐私保护 | 社区规模较小 |
| **RAGAS** | RAG专用 | 针对性强 | 仅限RAG场景 |
| **TruLens** | 轻量级 | 易于集成 | 功能相对简单 |

**来源：**
- [Comet LLM Evaluation Comparison](https://www.comet.com/site/blog/llm-evaluation-frameworks/)
- [Confident AI Top 7 Tools](https://www.confident-ai.com/knowledge-base/best-llm-evaluation-tools)
- [Arize LLM Platforms](https://arize.com/llm-evaluation-platforms-top-frameworks/)

---

## 5. 实施建议

### 5.1 防御纵深策略 (Defense in Depth)

**多层防护架构：**

```
Layer 1: 输入验证
  ├─ Guardrails (NeMo Guardrails, Lakera Guard)
  ├─ PII检测与脱敏
  └─ 恶意输入分类

Layer 2: 提示词加固
  ├─ Spotlighting标记
  ├─ 安全指令注入
  └─ 上下文隔离

Layer 3: 模型层防护
  ├─ Safe RLHF/Constitutional AI对齐
  ├─ 输出概率监控
  └─ 异常检测

Layer 4: 输出过滤
  ├─ 内容审核
  ├─ 格式验证
  └─ 合规性检查

Layer 5: 监控与响应
  ├─ 实时监控仪表板
  ├─ 异常告警
  └─ 应急响应流程
```

### 5.2 安全开发生命周期 (SDL)

| 阶段 | 安全活动 |
|------|---------|
| **需求分析** | 威胁建模、安全需求定义 |
| **设计** | 安全架构设计、隐私保护设计 |
| **开发** | 安全编码规范、Guardrails集成 |
| **测试** | 红队测试、Garak扫描、渗透测试 |
| **部署** | 访问控制、速率限制、监控配置 |
| **运维** | 持续监控、定期审计、漏洞响应 |

### 5.3 技术选型建议

| 场景 | 推荐工具/技术 | 理由 |
|------|-------------|------|
| **企业级防护** | Lakera Guard + NeMo Guardrails | 商业支持 + 开源灵活性 |
| **快速原型** | Guardrails AI + Promptfoo | 易于集成、快速迭代 |
| **高安全场景** | 多层Guardrails + 攻击逆向防御 + Safe RLHF模型 | 最大程度降低风险 |
| **研发测试** | Garak + Promptfoo + DeepEval | 全面的测试覆盖 |
| **RAG应用** | Spotlighting + NeMo Guardrails + 上下文隔离 | 针对间接注入优化 |

### 5.4 最佳实践

1. **永远不要信任外部数据**：所有来自用户、文档、API的输入都应视为不可信
2. **最小权限原则**：LLM只应拥有完成任务所需的最小权限
3. **持续监控**：建立实时监控和告警机制
4. **定期红队测试**：至少每季度进行一次全面安全测试
5. **应急响应计划**：制定并演练LLM安全事件响应流程
6. **版本控制与回滚**：Guardrails规则和提示词模板应版本化管理
7. **人机协同**：高风险操作应引入人工审核

---

## 6. 开放性问题与研究方向

| 问题 | 当前状态 | 潜在研究方向 |
|------|---------|-------------|
| **提示词注入终极解决方案** | 无银弹，防御纵深是最佳实践 | 形式化验证、模型架构改进 |
| **安全性与有用性的平衡** | 存在固有权衡 | 多目标优化、自适应安全策略 |
| **评估基准的标准化** | 多个基准并存，缺乏统一标准 | 行业标准制定、基准整合 |
| **实时防护的性能开销** | 多层Guardrails增加延迟 | 轻量级模型、边缘部署优化 |
| **多模态LLM安全** | 研究较少 | 跨模态攻击与防御 |
| **LLM供应链安全** | 模型来源验证困难 | 模型签名、可信模型库 |

---

## 7. 关键论文与资源汇总

### 7.1 核心论文

| 论文 | 会议/期刊 | 年份 | 贡献 |
|------|---------|------|------|
| Defense Against Prompt Injection by Leveraging Attack Techniques | ACL | 2025 | 攻击技术逆向防御 |
| Recent advancements in LLM Red-Teaming | arXiv | 2024 | 红队测试综述 |
| Defending Against Indirect Prompt Injection with Spotlighting | arXiv | 2024 | Spotlighting技术 |
| SafeDPO | OpenReview | 2024 | 安全直接偏好优化 |
| RAG Makes Guardrails Unsafe? | arXiv | 2024 | Guardrails鲁棒性分析 |

### 7.2 重要资源链接

| 资源类型 | 名称 | 链接 |
|---------|------|------|
| 标准框架 | OWASP LLM Top 10 | https://genai.owasp.org/llm-top-10/ |
| 漏洞扫描 | Garak | https://github.com/NVIDIA/garak |
| 护栏框架 | NeMo Guardrails | https://github.com/NVIDIA-NeMo/Guardrails |
| 商业防护 | Lakera Guard | https://www.lakera.ai/ |
| 数据集 | AdvBench | https://github.com/llm-attacks/llm-attacks |
| 开源对齐 | Safe RLHF | https://github.com/PKU-Alignment/safe-rlhf |

---

## 8. 参考资料

1. OWASP Foundation. (2025). OWASP Top 10 for LLM Applications 2025. https://genai.owasp.org/llm-top-10/
2. Chen, Y., et al. (2025). Defense Against Prompt Injection Attack by Leveraging Attack Techniques. ACL 2025. arXiv:2411.00459
3. Raheja, T., et al. (2024). Recent advancements in LLM Red-Teaming: Techniques, Defenses, and Ethical Considerations. arXiv:2410.09097
4. NVIDIA. (2024). Garak: LLM Vulnerability Scanner. https://github.com/NVIDIA/garak
5. NVIDIA. (2024). NeMo Guardrails Documentation. https://docs.nvidia.com/nemo/guardrails/
6. Lakera. (2024). Guide to Prompt Injection. https://www.lakera.ai/blog/guide-to-prompt-injection
7. Anthropic. (2024). Constitutional AI. https://www.anthropic.com/research/constitutional-ai
8. PKU-Alignment. (2024). Safe RLHF Framework. https://github.com/PKU-Alignment/safe-rlhf
9. Qualys. (2024). AI Under the Microscope: What's Changed in the OWASP Top 10 for LLMs 2025. https://blog.qualys.com/vulnerabilities-threat-research/2024/11/25/ai-under-the-microscope-whats-changed-in-the-owasp-top-10-for-llms-2025
10. Confident AI. (2025). Top 7 LLM Evaluation Tools. https://www.confident-ai.com/knowledge-base/best-llm-evaluation-tools

---

**调研完成时间：** 2026-03-25
**调研范围：** 学术论文（arXiv、顶会）、GitHub开源项目、安全厂商白皮书、行业标准文档
**核心发现：** LLM应用安全领域已形成从威胁建模、防护技术、对齐方法到评估工具的完整技术栈，但提示词注入等核心威胁仍无完美解决方案，防御纵深是目前最佳实践。
