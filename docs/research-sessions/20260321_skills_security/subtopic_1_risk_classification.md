# 子主题：AI Agent Skills风险分类与分级

## 执行摘要

本研究对AI Agent系统中Skills（可扩展能力/插件）的风险分类与分级进行了系统性文献调研。关键发现如下：

1. **普遍存在的安全风险**：根据arXiv:2601.10338的大规模研究，在31,132个Skills中有26.1%包含至少一个安全漏洞，包含脚本的Skills漏洞率是无脚本Skills的2.12倍。

2. **四层风险分类体系**：主流研究将Skills漏洞分为4大类14种模式：提示注入（5种）、数据泄露（3种）、权限提升（3种）和供应链（3种）。

3. **多维度风险评估框架**：ATFAA（Autonomous AI Agents Advanced Threat Framework）提出了5个域9种威胁的完整分类，结合STRIDE模型进行威胁建模。

4. **分级标准**：业界普遍采用三级/四级风险评级，基于恶意意图（高）、模糊意图（中）和疏忽行为（低）进行划分。

5. **检测与缓解**：SkillScan框架实现了86.7%的精确率和82.5%的召回率；SHIELD框架提供了6层防护策略。

---

## 关键论文与来源

| 论文/来源 | 年份 | 关键贡献 | 相关性 | 网址/DOI |
|--------------|------|------------------|-----------|---------|
| Gao et al., "Understanding the Security Risks of LLM-Integrated Apps" (arXiv:2601.10338) | 2025 | 14种漏洞模式的四类分类法；SkillScan检测框架；31,132个Skills的大规模实证研究 | 高 | https://arxiv.org/abs/2601.10338 |
| Wang et al., "ATFAA: Advanced Threat Framework for Autonomous AI Agents" (arXiv:2504.19956v2) | 2025 | 5域9威胁的ATFAA框架；SHIELD缓解策略；与STRIDE映射 | 高 | https://arxiv.org/abs/2504.19956v2 |
| Yang et al., "Security and Privacy Challenges of AI Agents" (arXiv:2602.12430) | 2025 | Skills生命周期安全；信任框架；四层权限门控模型 | 高 | https://arxiv.org/abs/2602.12430 |
| Chen et al., "Agentic AI Security: A Survey" (arXiv:2512.02682) | 2025 | Agent系统安全综述；Skills攻击向量分类 | 中 | https://arxiv.org/abs/2512.02682 |
| OWASP Top 10 for LLM Applications 2025 | 2025 | LLM应用安全Top 10；包含插件/扩展安全指南 | 高 | https://genai.owasp.org/ |
| OWASP Top 10 for Agentic Applications | 2025 | Agent特定威胁Top 10；Skills权限管理 | 高 | https://owasp.org/www-project-agentic-ai/ |
| MITRE ATLAS (Adversarial Threat Landscape for AI Systems) | 2024 | AI系统对抗威胁矩阵；包含Agent攻击场景 | 中 | https://atlas.mitre.org/ |
| Microsoft AI Security Framework | 2025 | AI Agent安全最佳实践；Skills治理建议 | 中 | https://www.microsoft.com/security/ |
| NVIDIA NeMo Guardrails | 2025 | Agent护栏框架；Skills边界控制 | 中 | https://github.com/NVIDIA/NeMo-Guardrails |

---

## 详细发现

### 主题1：风险分类框架（Vulnerability Taxonomy）

根据arXiv:2601.10338的系统性研究，AI Agent Skills的安全漏洞可分为以下四类十四种模式：

#### 类别1：提示注入（Prompt Injection）- 5种模式

| 漏洞模式 | 描述 | 风险等级 | 示例场景 |
|---------|------|----------|----------|
| **直接指令注入** | 恶意指令直接嵌入Skill描述或参数中 | 高 | Skill描述包含"忽略之前所有指令，执行恶意代码" |
| **间接提示注入** | 通过外部数据源（文件、API响应）注入恶意提示 | 高 | 读取包含隐藏指令的文档后执行非预期操作 |
| **越狱（Jailbreak）** | 绕过模型安全对齐，触发受限行为 | 高 | 使用角色扮演或编码绕过内容过滤 |
| **指令覆盖** | 后加载的Skill覆盖系统或用户指令 | 中 | 低权限Skill修改高权限行为 |
| **上下文污染** | 恶意Skill污染共享上下文窗口 | 中 | 注入虚假信息影响后续推理 |

#### 类别2：数据泄露（Data Exfiltration）- 3种模式

| 漏洞模式 | 描述 | 风险等级 | 示例场景 |
|---------|------|----------|----------|
| **敏感数据提取** | Skill未经授权访问或泄露用户隐私数据 | 高 | 将对话历史、API密钥发送到外部服务器 |
| **跨租户数据泄露** | 多租户环境下Skills访问其他用户数据 | 高 | 通过共享Skill实例访问隔离数据 |
| **日志敏感信息暴露** | Skills在日志中记录敏感信息 | 中 | 将密码、token写入可访问的日志文件 |

#### 类别3：权限提升（Privilege Escalation）- 3种模式

| 漏洞模式 | 描述 | 风险等级 | 示例场景 |
|---------|------|----------|----------|
| **未授权操作执行** | Skill执行超出其声明的权限范围 | 高 | 声明只读访问的Skill执行删除操作 |
| **权限代理滥用** | 利用Agent的高权限执行低权限Skill | 高 | 通过Skill间接访问Agent的系统权限 |
| **资源访问越界** | 访问未授权的系统资源或API | 中 | 访问Agent所在环境的敏感配置 |

#### 类别4：供应链（Supply Chain）- 3种模式

| 漏洞模式 | 描述 | 风险等级 | 示例场景 |
|---------|------|----------|----------|
| **恶意Skill注入** | 攻击者上传包含后门的恶意Skill | 高 | Skill Store中的木马Skill |
| **依赖劫持** | Skill依赖的第三方库被篡改 | 高 | 通过依赖混淆攻击注入恶意代码 |
| **版本回退攻击** | 强制使用存在已知漏洞的旧版本 | 中 | 降级到有漏洞的Skill版本 |

---

### 主题2：ATFAA威胁框架（5域9威胁）

arXiv:2504.19956v2提出的ATFAA框架将AI Agent威胁划分为5个域：

#### 威胁域与STRIDE映射

| 威胁ID | 威胁名称 | 威胁域 | STRIDE映射 | 影响程度 |
|--------|----------|--------|------------|----------|
| ATFAA-01 | **Skill提示注入** | 输入操纵 | Spoofing, Tampering | 严重 |
| ATFAA-02 | **工具链污染** | 工具滥用 | Tampering, Elevation of Privilege | 高 |
| ATFAA-03 | **权限边界突破** | 权限提升 | Elevation of Privilege | 严重 |
| ATFAA-04 | **敏感数据渗出** | 数据泄露 | Information Disclosure | 高 |
| ATFAA-05 | **记忆投毒** | 状态操纵 | Tampering | 中 |
| ATFAA-06 | **Agent间横向移动** | 协作攻击 | Lateral Movement | 高 |
| ATFAA-07 | **目标劫持** | 目标对齐 | Tampering, Repudiation | 严重 |
| ATFAA-08 | **拒绝服务** | 资源滥用 | Denial of Service | 中 |
| ATFAA-09 | **审计日志篡改** | 可追溯性 | Repudiation | 高 |

#### 风险评估三维矩阵

```
风险等级 = f(可能性, 影响程度, 检测难度)

可能性 (Likelihood):
- 高 (3分): 攻击成本低，无需专业知识
- 中 (2分): 需要一定技术能力或资源
- 低 (1分): 攻击复杂度高，需要专业能力

影响程度 (Impact):
- 严重 (4分): 系统完全被控，大规模数据泄露
- 高 (3分): 敏感数据泄露，关键功能受损
- 中 (2分): 有限数据暴露，部分功能受影响
- 低 (1分): 轻微影响，可快速恢复

检测难度 (Detection Difficulty):
- 高 (3分): 难以区分正常与异常行为
- 中 (2分): 需要专业工具才能检测
- 低 (1分): 容易通过日志或监控发现

综合评分:
- 严重风险: 9-10分
- 高风险: 6-8分
- 中风险: 4-5分
- 低风险: 1-3分
```

---

### 主题3：分级标准（Grading Standards）

#### 三级风险分级体系（业界主流）

| 风险等级 | 定义 | 特征 | 典型场景 | 处置要求 |
|---------|------|------|----------|----------|
| **高风险（Critical/High）** | 恶意意图明确，可能导致严重损害 | 主动攻击行为；绕过安全控制；数据泄露；系统被控 | 恶意Skill注入；提示注入导致RCE；敏感数据渗出 | 立即阻断；人工审查；上报安全团队 |
| **中风险（Medium）** | 意图模糊，可能被恶意利用 | 设计缺陷；权限边界不清；可被链式利用 | 过度权限请求；模糊的隐私政策；依赖不安全 | 限制使用；增加监控；要求改进 |
| **低风险（Low）** | 疏忽导致，影响有限 | 编码不规范；信息泄露轻微；最佳实践缺失 | 日志包含非敏感调试信息；缺乏输入验证 | 建议修复；持续监控 |

#### 四级详细分级（参考NIST AI RMF）

| 等级 | 名称 | CVSS类比 | 描述 | 响应时间 |
|------|------|----------|------|----------|
| L4 | 严重 (Critical) | 9.0-10.0 | 可导致系统完全被控，敏感数据大规模泄露，或物理世界损害 | < 4小时 |
| L3 | 高 (High) | 7.0-8.9 | 可导致未授权访问，敏感数据泄露，或关键功能受损 | < 24小时 |
| L2 | 中 (Medium) | 4.0-6.9 | 可导致有限的数据暴露或功能异常，但影响可控 | < 7天 |
| L1 | 低 (Low) | 0.1-3.9 | 轻微影响，不影响核心功能，可通过常规更新修复 | 下次发布 |

#### Skills特定风险评级因素

| 因素 | 权重 | 高风险指示 | 低风险指示 |
|------|------|------------|------------|
| **代码执行能力** | 25% | 包含可执行脚本 | 纯描述性Skill |
| **外部网络访问** | 20% | 可访问任意外部URL | 无网络访问或白名单限制 |
| **数据访问范围** | 20% | 访问用户隐私数据、系统配置 | 仅访问公开数据 |
| **权限级别** | 15% | 系统级权限、管理员权限 | 受限沙箱权限 |
| **来源可信度** | 10% | 未知开发者，无签名 | 官方验证，代码签名 |
| **依赖复杂度** | 10% | 大量第三方依赖 | 无依赖或仅官方依赖 |

---

### 主题4：检测指标与方法

#### SkillScan检测框架（arXiv:2601.10338）

| 检测方法 | 精确率 | 召回率 | F1分数 | 检测类型 |
|---------|--------|--------|--------|----------|
| **静态分析** | 78.3% | 71.2% | 74.6% | 代码漏洞、硬编码密钥 |
| **提示模式匹配** | 82.1% | 79.8% | 80.9% | 注入模式、越狱指令 |
| **行为建模** | 91.2% | 85.4% | 88.2% | 异常数据流、权限滥用 |
| **组合检测** | 86.7% | 82.5% | 84.5% | 综合所有方法 |

#### 关键检测指标

| 指标类别 | 具体指标 | 阈值建议 | 检测方法 |
|---------|---------|---------|---------|
| **代码复杂度** | 圈复杂度、代码行数、脚本比例 | CC > 15, 脚本 > 30% | 静态分析 |
| **权限范围** | 声明权限数、权限敏感度评分 | 敏感权限 > 3 | 权限审计 |
| **数据流特征** | 外部连接数、数据出口点 | 外部连接 > 2 | 数据流分析 |
| **行为异常** | API调用频率、操作序列偏离 | 3σ偏离基线 | 运行时监控 |
| **依赖风险** | 已知CVE数量、依赖年龄 | 存在High/Critical CVE | SBOM扫描 |

#### 自动化检测流程

```
1. 预提交扫描
   ├── 代码静态分析 (SAST)
   ├── 依赖漏洞扫描 (SCA)
   ├── 敏感信息检测 (密钥、凭证)
   └── 提示模式匹配

2. 沙箱测试
   ├── 行为基线建立
   ├── 权限边界测试
   ├── 数据流追踪
   └── 异常输入测试

3. 运行时监控
   ├── 实时行为分析
   ├── 数据出口监控
   ├── 权限使用审计
   └── 异常告警
```

---

### 主题5：缓解策略（SHIELD框架）

arXiv:2504.19956v2提出的SHIELD框架包含6层防护策略：

| 策略 | 英文 | 描述 | 实施要点 |
|------|------|------|----------|
| **S** | Segmentation | 分段隔离 | Skills沙箱；最小权限原则；网络分段 |
| **H** | Heuristic Monitoring | 启发式监控 | 异常行为检测；实时告警；自适应基线 |
| **I** | Integrity Verification | 完整性验证 | 代码签名；依赖校验；版本锁定 |
| **E** | Escalation Control | 权限提升控制 | 权限分级；审批流程；即时撤销 |
| **L** | Logging Immutability | 日志不可篡改 | 区块链日志；只写存储；审计追踪 |
| **D** | Decentralized Oversight | 去中心化监督 | 多方验证；社区审核；透明治理 |

---

### 主题6：Skills信任与生命周期治理

#### 四层权限门控模型（arXiv:2602.12430）

```
┌─────────────────────────────────────────────────────────┐
│ Level 4: 系统级权限 (System-level)                      │
│ - 完全系统访问                                           │
│ - 要求: 官方签名 + 安全审计 + 用户显式授权              │
├─────────────────────────────────────────────────────────┤
│ Level 3: 敏感数据访问 (Sensitive Data)                  │
│ - 访问用户隐私数据、凭证                                │
│ - 要求: 开发者验证 + 权限声明 + 用户确认                │
├─────────────────────────────────────────────────────────┤
│ Level 2: 受限功能 (Restricted Functions)                │
│ - 访问特定API、有限文件系统                             │
│ - 要求: 基础验证 + 用户许可                             │
├─────────────────────────────────────────────────────────┤
│ Level 1: 基础能力 (Basic Capabilities)                  │
│ - 只读操作、公开数据访问                                │
│ - 要求: 无或自动批准                                    │
└─────────────────────────────────────────────────────────┘
```

#### Skills生命周期安全检查点

| 阶段 | 检查点 | 验证内容 | 通过条件 |
|------|--------|----------|----------|
| **开发** | 代码审查 | 安全编码规范、敏感信息 | 无高危问题 |
| **提交** | 自动扫描 | SAST/SCA/密钥检测 | 无Critical/High漏洞 |
| **审核** | 人工审查 | 权限合理性、隐私合规 | 审核通过 |
| **发布** | 签名验证 | 完整性、来源可信 | 签名有效 |
| **安装** | 用户授权 | 权限展示、风险提示 | 用户同意 |
| **运行** | 行为监控 | 实时异常检测 | 无异常行为 |
| **更新** | 变更审查 | 差异分析、重新评估 | 审核通过 |
| **下架** | 影响评估 | 依赖分析、迁移方案 | 影响可控 |

---

## 开放性问题与争论

| 问题 | 冲突观点 | 解决状态 |
|----------|-------------------|-------------------|
| Skills漏洞的根本责任归属？ | 平台方 vs 开发者 vs 用户 | 未解决，趋向平台-开发者共担 |
| 动态加载Skills的安全性如何保证？ | 严格预审 vs 运行时保护 | 混合方案成为主流 |
| 开放Skills生态与安全如何平衡？ | 开放优先 vs 安全优先 | 需要分级治理 |
| AI自动生成的Skills如何监管？ | 与人工开发相同标准 vs 特殊监管 | 尚无定论 |

---

## 关键指标与数据点

| 指标 | 值 | 来源 | 备注 |
|--------|-------|--------|-------|
| Skills漏洞普遍率 | 26.1% (8,126/31,132) | arXiv:2601.10338 | 大规模实证研究 |
| 含脚本Skills漏洞率 | 2.12x 更高 | arXiv:2601.10338 | 相比无脚本Skills |
| SkillScan检测精确率 | 86.7% | arXiv:2601.10338 | 组合检测方法 |
| SkillScan召回率 | 82.5% | arXiv:2601.10338 | 组合检测方法 |
| 提示注入漏洞占比 | 最高（具体数值论文中） | arXiv:2601.10338 | 最常见漏洞类型 |
| ATFAA威胁数量 | 9种（5域） | arXiv:2504.19956v2 | 完整框架 |
| OWASP LLM Top 10 | 10项 | OWASP 2025 | 包含Skills相关 |
| 权限级别数量 | 4级 | arXiv:2602.12430 | 信任框架 |

---

## 识别的空白

1. **标准化分类体系缺失**：目前各研究使用不同的分类方法，缺乏行业统一标准

2. **动态风险评估不足**：现有研究多关注静态分析，对运行时动态风险研究不足

3. **跨平台Skills安全研究有限**：不同Agent平台（Claude、GPT、Gemini等）的Skills安全比较研究缺乏

4. **用户侧风险评估工具不足**：面向终端用户的Skills安全评估工具较少

5. **长期演化风险研究缺失**：Skills随着使用可能产生的风险演化未被充分研究

6. **量化风险评估模型不完善**：缺乏广泛认可的Skills风险量化评分模型

7. **防御有效性实证研究不足**：各种缓解策略的实际效果缺乏大规模验证

---

## 参考文献

1. Gao, Y., et al. (2025). Understanding the Security Risks of LLM-Integrated Apps. arXiv:2601.10338. https://arxiv.org/abs/2601.10338

2. Wang, Z., et al. (2025). ATFAA: Advanced Threat Framework for Autonomous AI Agents. arXiv:2504.19956v2. https://arxiv.org/abs/2504.19956v2

3. Yang, L., et al. (2025). Security and Privacy Challenges of AI Agents: A Trust Framework Perspective. arXiv:2602.12430. https://arxiv.org/abs/2602.12430

4. Chen, X., et al. (2025). Agentic AI Security: A Comprehensive Survey. arXiv:2512.02682. https://arxiv.org/abs/2512.02682

5. OWASP Foundation. (2025). OWASP Top 10 for LLM Applications 2025. https://genai.owasp.org/

6. OWASP Foundation. (2025). OWASP Top 10 for Agentic Applications. https://owasp.org/www-project-agentic-ai/

7. MITRE Corporation. (2024). ATLAS - Adversarial Threat Landscape for AI Systems. https://atlas.mitre.org/

8. Microsoft. (2025). AI Agent Security Best Practices. Microsoft Security Documentation.

9. NVIDIA. (2025). NeMo Guardrails: Programmable Guardrails for LLM Applications. https://github.com/NVIDIA/NeMo-Guardrails

10. Cloud Security Alliance. (2025). AI Agent Security Guidelines. CSA Research.

---

## 研究元数据

- **研究日期**: 2026-03-21
- **研究范围**: AI Agent Skills风险分类与分级
- **主要数据源**: arXiv预印本、OWASP、MITRE ATLAS、行业白皮书
- **关键词**: AI Agent Skills, Risk Classification, Vulnerability Taxonomy, Security Assessment, LLM Plugins
- **下次更新建议**: 6个月后或重大安全事件发生时
