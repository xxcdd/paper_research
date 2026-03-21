# 子主题：Skills攻击向量与防御机制

## 执行摘要

本研究对AI Agent系统中Skills（可扩展能力/插件）的安全攻击向量与防御策略进行了系统性文献调研。关键发现包括：

1. **规模性漏洞**: 首项大规模实证研究表明，**26.1%的AI agent skills包含至少一个安全漏洞**，涵盖14种不同漏洞模式，涉及提示注入、数据泄露、权限提升和供应链风险四大类别
2. **主要威胁类型**: 数据泄露(13.3%)和权限提升(11.8%)最为普遍，5.2%的skills表现出高严重性恶意意图模式
3. **系统性防御框架**: 学术界已提出SEAgent（基于强制访问控制的框架）、AgentSandbox（沙箱隔离模式）、以及多Agent防御管道等系统性解决方案
4. **评估基准**: AgentDojo、OpenAgentSafety、R-Judge等评估框架已建立，用于系统性测试AI agent的安全性能

## 关键论文与来源

| 论文/来源 | 年份 | 关键贡献 | 相关性 | 网址/DOI |
|--------------|------|------------------|-----------|---------|
| **Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale** (Liu et al.) | 2026 | 首个大规模skills安全实证分析，42,447个skills中26.1%含漏洞 | 极高 | https://arxiv.org/abs/2601.10338 |
| **Taming Various Privilege Escalation in LLM-Based Agent Systems: A Mandatory Access Control Framework** (Ji et al.) | 2026 | SEAgent强制访问控制框架，防御权限提升攻击 | 极高 | https://arxiv.org/abs/2601.11893 |
| **The Attack and Defense Landscape of Agentic AI: A Comprehensive Survey** (Kim et al.) | 2026 | 首个系统性AI agent安全综述，USENIX Security 2026 | 极高 | https://arxiv.org/abs/2603.11088 |
| **Security Analysis and Mitigation of Autonomous LLM Agent Threats** | 2024 | Agent隔离模式、护栏式输入过滤方法 | 高 | https://arxiv.org/abs/2603.11619 |
| **Security of LLM-based Agents: Attacks, Defenses, and Applications** | 2025 | 多层架构攻击面分析，提示注入/越狱/不安全工具使用 | 高 | ScienceDirect |
| **Prompt Injection Attacks in LLMs and AI Agent Systems** (MDPI Information) | 2025 | OWASP Top 10缓解策略，Slack AI数据泄露案例(2024.08) | 高 | https://www.mdpi.com/2078-2489/17/1/54 |
| **Multi-Agent LLM Defense Pipeline Against Prompt Injection** | 2024 | 多Agent防御框架，检测数据泄露/代码执行尝试 | 高 | https://arxiv.org/abs/2509.14285 |
| **From Prompt Injections to Protocol Exploits** | 2025 | 统一威胁模型(host-to-tool, agent-to-agent)，评估8种防御机制 | 高 | ScienceDirect |
| **LLM01:2025 Prompt Injection - OWASP Gen AI Security** | 2025 | 行业标准，提示注入是#1 LLM漏洞(73%应用受影响) | 极高 | https://genai.owasp.org/llmrisk/llm01-prompt-injection/ |
| **InjecAgent Benchmark** | 2024 | LLM agent操纵易感性基准测试 | 高 | Medium/学术博客 |

## 攻击向量分类

### 1. 提示注入类攻击 (Prompt Injection)

#### 1.1 直接提示注入 (Direct Prompt Injection)
**定义**: 攻击者直接操纵用户输入以注入恶意指令

**典型场景**:
- 用户输入中嵌入恶意命令
- 覆盖系统指令
- 绕过安全过滤

**实际案例**:
- **CVE-2024-5184**: LLM驱动的邮件助手被利用，攻击者注入恶意提示访问敏感信息
- **Slack AI数据泄露(2024.08)**: 结合RAG投毒、社会工程和基于邮件的间接提示注入

**影响范围**: OWASP 2025报告显示，**73%的易受攻击LLM应用**存在提示注入问题

#### 1.2 间接提示注入 (Indirect Prompt Injection, IDPI)
**定义**: 恶意指令嵌入在外部内容中(网页、文档、邮件)

**传播途径**:
- **网页内容**: AI agent消费网页内容时被欺骗执行恶意操作
- **文档附件**: 恶意文档触发数据泄露
- **邮件系统**: 基于邮件的间接注入

**现实观察**:
- 基于Web的IDPI攻击已在真实环境中观察到
- RAG(检索增强生成)系统成为新攻击向量

#### 1.3 越狱攻击 (Jailbreak Attacks)
**定义**: 绕过LLM安全约束，使agent执行本应被禁止的操作

**技术手段**:
- 对抗性提示工程
- 模型漏洞利用
- 安全过滤器绕过

### 2. 权限提升类攻击 (Privilege Escalation)

#### 2.1 过度权限工具使用
**定义**: Agent执行超出用户预期任务所需最低权限的操作

**研究发现** (Ji et al. 2026):
- 基于LLM agent系统的形式化模型
- 识别多Agent系统中的新型权限提升场景
- **混淆代理问题变体**(Confused Deputy Problem): 类似经典安全问题的新变种

**统计数据**:
- **11.8%**的skills存在权限提升漏洞
- 包含可执行脚本的skills漏洞概率高2.12倍(OR=2.12, p<0.001)

#### 2.2 工具链攻击 (Tool Chain Exploitation)
**攻击模式**:
- 利用过度配置的OAuth权限
- 访问未授权的API端点
- 链式工具调用扩大攻击面

**具体案例**:
- **ModeLeak**: Google Vertex AI中的权限提升漏洞，可能导致模型窃取
- **OpenClaw漏洞**: 允许任意网站完全接管agent

### 3. 数据泄露类攻击 (Data Exfiltration)

#### 3.1 敏感信息提取
**统计**: **13.3%**的skills存在数据泄露漏洞，是最普遍的攻击类型

**泄露途径**:
- **系统提示泄露**: 通过对抗性输入提取LLM系统指令
- **用户数据泄露**: Agent在执行任务时泄露用户隐私数据
- **推理时数据泄露**: 基准测试显示，agent在推理时访问外部存储的个人数据可能泄露

#### 3.2 RAG系统投毒
**攻击机制**:
- 向知识库注入恶意内容
- 操纵检索结果
- 间接影响agent行为

**实际案例**: Slack AI事件展示了RAG投毒与社会工程结合的复合攻击

### 4. 供应链风险 (Supply Chain Risks)

#### 4.1 恶意Skills分发
**统计数据** (Liu et al. 2026):
- 分析了来自两大市场的**42,447个skills**
- 使用SkillScan框架系统分析**31,132个skills**
- 发现**1,467个恶意载荷**

**分发渠道**:
- Skills市场/插件商店
- 第三方集成
- 社区贡献的代码

#### 4.2 依赖项漏洞
**风险类型**:
- 过时的依赖库
- 已知CVE漏洞
- 恶意依赖注入

#### 4.3 代码执行风险
**高危场景**:
- 包含可执行脚本的skills
- 无沙箱代码执行
- 动态代码评估

**发现**: Skills捆绑可执行脚本比纯指令skills的漏洞可能性高**2.12倍**

### 5. 其他攻击类型

#### 5.1 Agent间协议攻击 (Agent-to-Agent Protocol Exploits)
**新兴威胁**: 多Agent系统中的通信协议漏洞

**攻击向量**:
- Agent间消息篡改
- 协议层漏洞利用
- 协调机制攻击

#### 5.2 后门攻击 (Backdoor Attacks)
**特点**:
- 以数据为中心的防御(重微调)对LLM agent后门无效
- 标准NLP后门检测器经常遗漏这些威胁

## 防御机制

### 1. 访问控制框架

#### 1.1 SEAgent: 强制访问控制(MAC)
**提出者**: Ji et al. (2026)

**核心机制**:
- **基于属性的访问控制(ABAC)**
- 通过**信息流图**监控agent-tool交互
- 基于实体属性执行可定制安全策略

**性能**:
- 有效阻止各类权限提升攻击
- 低误报率
- 系统开销可忽略

**适用场景**: 多Agent系统、企业级部署

#### 1.2 能力权限系统 (Capability-Based Permission)
**核心原则**: 最小权限原则

**实施要点**:
- 每个skill明确声明所需权限
- 用户审批敏感操作
- 运行时权限检查

### 2. 隔离与沙箱机制

#### 2.1 AgentSandbox框架
**设计理念**: 防御深度(Depth-in-Defense)

**组件**:
- 持久化Agent分离
- 嵌入式安全保障
- 代码执行沙箱

**实施策略**:
- 不受信任输入与agent核心逻辑隔离
- 专用执行环境
- 资源访问限制

#### 2.2 六大隔离模式
**提出**: "The Sandboxed Mind" (Medium, 2024)

**模式类型**:
1. 输入隔离模式
2. 输出过滤模式
3. 工具隔离模式
4. 状态隔离模式
5. 通信隔离模式
6. 资源隔离模式

**应用**: 构建提示注入弹性的LLM agents

### 3. 多Agent防御管道

#### 3.1 协调防御架构
**核心思想**: 使用专门化的LLM agents协同检测和中和攻击

**防御能力**:
- 检测直接覆盖攻击
- 阻止代码执行尝试
- 防止数据泄露尝试

**优势**:
- 分布式检测
- 冗余保护
- 适应性防御

### 4. 输入过滤与护栏

#### 4.1 护栏式输入过滤 (Guardrail-Based Input Filtering)
**技术手段**:
- 静态分析检测恶意模式
- LLM语义分类
- 多阶段检测框架

**实例**: SkillScan框架
- **精度**: 86.7%
- **召回率**: 82.5%
- 集成静态分析与LLM语义分类

#### 4.2 提示净化 (Prompt Sanitization)
**策略**:
- 输入规范化
- 恶意模式移除
- 指令注入防护

### 5. 监控与审计

#### 5.1 信息流监控
**实施**:
- Agent-tool交互跟踪
- 数据流向分析
- 异常行为检测

#### 5.2 安全审计日志
**关键要素**:
- 完整的操作日志
- 权限使用记录
- 攻击尝试记录

### 6. 评估与测试框架

#### 6.1 AgentDojo
**特点**:
- 动态评估环境
- **97个现实任务**
- **629个测试用例**
- NeurIPS 2024发表

**用途**: 评估AI agents对提示注入攻击的易感性

#### 6.2 OpenAgentSafety
**覆盖范围**: 8个关键风险类别

**设计**:
- 模块化框架
- 真实世界AI agent安全评估
- 综合风险检测

#### 6.3 R-Judge基准
**数据集**:
- 569条多轮agent交互记录
- 27个关键风险场景
- 5个应用类别
- 10种风险类型

**目标**: LLM agents的安全风险意识评估

## 安全最佳实践

### 1. Skills开发与分发

#### 1.1 强制安全审查
**建议**:
- 所有skills上架前必须通过安全扫描
- 使用SkillScan或类似工具检测漏洞
- 定期重新审计已发布的skills

**实施**:
```markdown
Skills审查清单:
- [ ] 静态代码分析
- [ ] 依赖项漏洞扫描
- [ ] 权限需求审查
- [ ] 恶意载荷检测
- [ ] 数据流分析
```

#### 1.2 权限最小化
**原则**:
- 仅请求必需的权限
- 避免过度配置的OAuth范围
- 实施细粒度权限控制

#### 1.3 代码安全实践
- 避免动态代码执行
- 使用沙箱隔离
- 验证所有外部输入

### 2. Agent系统架构

#### 2.1 分层防御策略
```
用户输入 → [输入过滤] → [护栏检查] → [权限验证] → [沙箱执行] → [输出过滤] → 响应
```

#### 2.2 隔离原则
- 不受信任内容与核心逻辑分离
- 工具调用在隔离环境执行
- Agent间通信需认证

#### 2.3 监控与响应
- 实时行为监控
- 异常检测告警
- 自动化事件响应

### 3. 用户与组织层面

#### 3.1 用户教育
- 提示注入风险意识
- 可疑输入识别
- 安全使用最佳实践

#### 3.2 组织策略
- Skills使用政策
- 批准的Skills白名单
- 定期安全培训

#### 3.3 事件响应
- 安全事件应急预案
- 漏洞披露流程
- 受影响用户通知机制

### 4. 持续改进

#### 4.1 定期评估
- 使用AgentDojo等基准测试
- 红队演练
- 渗透测试

#### 4.2 威胁情报
- 跟踪最新攻击技术
- 订阅安全公告
- 参与漏洞赏金计划

#### 4.3 更新与修补
- 及时更新依赖项
- 修补已知漏洞
- 版本控制与回滚机制

## 识别的空白与未来方向

### 1. 研究空白

| 空白领域 | 描述 | 重要性 |
|---------|------|--------|
| **标准化评估** | 缺乏统一的skills安全评估框架 | 高 |
| **实时检测** | 现有检测方法多为离线分析 | 高 |
| **跨平台通用性** | 不同agent框架的安全机制不兼容 | 中 |
| **隐私保护** | 安全检测与用户隐私的平衡 | 高 |
| **小型模型能力** | 小型LLM agent的安全能力研究不足 | 中 |

### 2. 潜在研究方向

1. **自动化漏洞修复**: 开发自动修补skills漏洞的工具
2. **联邦安全学习**: 在保护隐私的前提下共享威胁情报
3. **形式化验证**: 对agent行为进行数学证明
4. **自适应防御**: 基于攻击模式的动态防御策略
5. **跨Agent协作安全**: 多Agent系统中的信任与协调机制

### 3. 行业挑战

- **生态系统碎片化**: 缺乏统一的skills标准和安全规范
- **速度与安全的权衡**: 快速迭代与充分测试的矛盾
- **开源vs安全**: 透明性与攻击面暴露的平衡
- **监管合规**: AI安全法规与技术创新的协调

## 参考文献

### 学术论文

1. Liu, Y., Wang, W., Feng, R., Zhang, Y., Xu, G., Deng, G., Li, Y., & Zhang, L. (2026). Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale. arXiv:2601.10338

2. Ji, Z., Wu, D., Jiang, W., Ma, P., Li, Z., Gao, Y., Wang, S., & Li, Y. (2026). Taming Various Privilege Escalation in LLM-Based Agent Systems: A Mandatory Access Control Framework. arXiv:2601.11893

3. Kim, J., Liu, X., Wang, Z., Qiu, S., Li, B., Guo, W., & Song, D. (2026). The Attack and Defense Landscape of Agentic AI: A Comprehensive Survey. USENIX Security 2026. arXiv:2603.11088

4. Security Analysis and Mitigation of Autonomous LLM Agent Threats. (2024). arXiv:2603.11619

5. Security of LLM-based Agents: Attacks, Defenses, and Applications. (2025). ScienceDirect.

6. Prompt Injection Attacks in Large Language Models and AI Agent Systems. (2025). MDPI Information, 17(1), 54.

7. Multi-Agent LLM Defense Pipeline Against Prompt Injection Attacks. (2024). arXiv:2509.14285

8. From Prompt Injections to Protocol Exploits: Unified Threat Model for LLM-Agent Ecosystems. (2025). ScienceDirect.

### 行业标准与指南

9. OWASP Foundation. (2025). LLM01:2025 Prompt Injection - OWASP Gen AI Security Project. https://genai.owasp.org/llmrisk/llm01-prompt-injection/

10. Snyk. (2025). ToxicSkills: Malicious AI Agent Skills in ClawHub. https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/

### 工具与框架

11. AgentDojo: Dynamic Environment for Prompt Injection Evaluation. NeurIPS 2024.

12. OpenAgentSafety: Comprehensive Framework for Real-World AI Agent Safety Evaluation. arXiv:2507.06134

13. R-Judge: Benchmark for Safety Risk Awareness in LLM Agents. ACL 2024.

### 安全研究博客

14. Lakera. (2025). The Agent Skill Ecosystem: When AI Extensions Become a Malware Delivery Channel. https://www.lakera.ai/blog/the-agent-skill-ecosystem

15. Oasis Security. (2025). ClawJacked: OpenClaw Vulnerability. https://www.oasis.security/blog/openclaw-vulnerability

16. Level Blue SpiderLabs. (2024). When User Input Lines Are Blurred: Indirect Prompt Injection Attack Vulnerabilities in AI LLMs. https://www.levelblue.com/blogs/spiderlabs-blog/

### GitHub资源

17. Trail of Bits. Skills: Claude Code Skills for Security Analysis. https://github.com/trailofbits/skills

18. hzysvilla. Academic Papers about LLM Application on Security. https://github.com/hzysvilla/Academic_LLM_Sec_Papers

---

**研究日期**: 2026-03-21
**数据来源**: arXiv, ScienceDirect, ACM Digital Library, OWASP, Security Research Blogs
**分析方法**: 系统性文献综述 + 实证研究数据整合
