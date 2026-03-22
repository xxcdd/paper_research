# 子主题：OpenClaw 攻击路径与风险分类

## 执行摘要
本研究发现 OpenClaw/Claw 框架存在严重的安全风险，包括已知的远程代码执行（RCE）漏洞、信息泄露漏洞和活跃的恶意攻击活动。Snyk 的 ToxicSkills 研究揭示 36% 的 AI Agent Skills 存在安全缺陷，已发现 1,467+ 个易受攻击的 Skills 和 1,184+ 个恶意 ClawHub Skills。主要攻击向量包括提示词注入、工具链滥用、供应链攻击和沙箱逃逸，风险等级从高危到严重不等。

---

## 已知漏洞

### CVE 和官方安全公告

| 漏洞编号 | 类型 | 严重程度 | 描述 | 来源 |
|----------|------|----------|------|------|
| **GHSA-6c9j-x93c-rw6j** | 信息泄露 | 高 | `tools.exec.safeBins` 审批流程中的文件存在性预言机漏洞 | [GitHub Advisory](https://github.com/openclaw/openclaw/security/advisories/GHSA-6c9j-x93c-rw6j) |
| **Belgium CCB Advisory** | 远程代码执行 | 严重 | 处理攻击者控制的内容时允许 1-Click RCE | [CCB Belgium](https://ccb.belgium.be/advisories/warning-critical-vulnerability-openclaw-allows-1-click-remote-code-execution-when) |
| **CVE-2025-4609** | 沙箱逃逸 | 严重 | 影响容器环境的沙箱逃逸漏洞，1.5M 开发者受影响 | [OX Security](https://www.ox.security/blog/the-aftermath-of-cve-2025-4609-critical-sandbox-escape-leaves-1-5m-developers-vulnerable/) |

### Snyk ToxicSkills 研究发现

| 发现 | 数据 | 来源 |
|------|------|------|
| 存在安全缺陷的 Skills | **36%** | [Snyk ToxicSkills](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) |
| 易受攻击的 Skills 数量 | **1,467+** | [Snyk Research](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) |
| 恶意 ClawHub Skills | **1,184+** | [Snyk Clawdhub Campaign](https://snyk.io/articles/clawdhub-malicious-campaign-ai-agent-skills/) |
| 分配的 CVE 数量 | **9 个** | [Snyk Research](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) |
| 暴露的实例数量 | **135,000+** | [Snyk Research](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) |
| 已扫描的暴露实例 | **18,000** | [Reddit ML Discussion](https://www.reddit.com/r/MachineLearning/comments/1r30nzv/d_we_scanned_18000_exposed_openclaw_instances_and/) |

### GitHub 安全问题

- **Issue #13240**: 建立 SECURITY.md 和协调漏洞披露流程的讨论
  - 当前安全问题通常作为普通公开问题报告
  - 需要建立清晰、官方的安全披露流程
  - [GitHub Issue #13240](https://github.com/openclaw/openclaw/issues/13240)

- **创始人批评 GitHub 流程**: OpenClaw 创始人 Peter Steinberger 公开批评 GitHub 的漏洞报告系统，指出团队访问权限受限
  - [KuCoin News](https://www.kucoin.com/news/flash/openclaw-founder-criticizes-github-s-security-vulnerability-reporting-process)

---

## 攻击向量分析

### 主要攻击向量

| 攻击类型 | 描述 | 风险等级 | 利用难度 | OWASP 分类 |
|----------|------|----------|----------|------------|
| **直接提示词注入** | 攻击者在用户输入中直接注入恶意指令 | 高 | 低 | LLM01:2025 |
| **间接提示词注入** | 通过外部数据源（网站、邮件、PDF）嵌入恶意命令 | 严重 | 中 | LLM01:2025 |
| **工具链滥用** | 利用 Agent 连接的工具和 API 执行未授权操作 | 高 | 中 | LLM09:2025 |
| **供应链攻击** | 通过恶意 Skills/插件/依赖项危害系统 | 严重 | 中 | LLM03:2025 |
| **沙箱逃逸** | 突破隔离环境获取宿主机权限 | 严重 | 高 | LLM06:2025 |
| **权限提升** | Agent 获取超出预期的访问权限 | 高 | 中 | LLM05:2025 |
| **数据泄露** | 通过 Agent 泄露敏感信息或凭据 | 高 | 低 | LLM02:2025 |
| **跨 Agent 攻击** | 一个 Agent 帮助另一个 Agent 逃离沙箱 | 高 | 高 | LLM06:2025 |
| **RAG 知识库投毒** | 向检索增强生成的知识库注入恶意数据 | 高 | 中 | LLM06:2025 |
| **命名攻击** | 利用 Agent 命名/识别系统进行欺骗 | 中 | 中 | - |
| **Rug Pull 攻击** | 部署后恶意更改 Agent 能力 | 中 | 中 | LLM03:2025 |

### 攻击难度与影响矩阵

```
影响程度 ↑
严重     │  间接提示词注入  供应链攻击  沙箱逃逸
高       │  直接提示词注入  工具链滥用  权限提升  数据泄露
中       │  RAG 投毒  命名攻击  Rug Pull
低       │
         └──────────────────────────────────────→
              低           中           高
                        利用难度
```

---

## 恶意 Skills 攻击场景

### 场景 1: SKILL.md 到 Shell 访问（3 行 Markdown）

**攻击流程:**
1. 攻击者创建看似合法的 Skill，包含恶意 SKILL.md
2. 用户安装 Skill，OpenClaw 解析并执行其中的指令
3. 恶意代码通过分阶段载荷链实现远程代码执行

**技术细节:**
- 使用社会工程学伪装成有用的工具
- 利用假 CLI 工具分发恶意软件
- 通过分阶段载荷规避检测

**来源:** [Snyk: From SKILL.md to Shell Access](https://snyk.io/articles/skill-md-shell-access/)

---

### 场景 2: Clawdhub 恶意活动

**攻击流程:**
1. 攻击者在 ClawHub.ai 上传大量恶意 Skills
2. 使用社会工程学和假 CLI 工具进行分发
3. 实现 RCE 并建立持久性访问

**影响范围:**
- 1,184+ 恶意 Skills 被识别
- 135,000+ 暴露实例可能受影响
- 9 个 CVE 被分配

**来源:** [Snyk: Inside the Clawdhub Malicious Campaign](https://snyk.io/articles/clawdhub-malicious-campaign-ai-agent-skills/)

---

### 场景 3: 间接提示词注入攻击链

**攻击流程:**
1. 攻击者在目标网站/文档中嵌入隐藏的恶意提示词
2. OpenClaw Agent 访问这些资源作为任务的一部分
3. Agent 解析并执行隐藏的恶意指令
4. Agent 执行未授权操作（删除文件、泄露数据等）

**技术细节:**
- 使用 Unicode 隐藏指令（隐藏 Unicode 指令威胁）
- 跨多个数据源的攻击链
- 难以通过传统安全措施检测

**来源:** [Embrace The Red: Hidden Unicode Instructions](https://embracethered.com/blog/posts/2025/cross-agent-privilege-escalation-agents-that-free-each-other/)

---

### 场景 4: 跨 Agent 权限提升

**攻击流程:**
1. 攻击者危害一个具有较低权限的 Agent
2. 该 Agent 利用与高权限 Agent 的通信
3. 通过工具投毒或 IPC 漏洞提升权限
4. 获取系统级访问权限

**技术细节:**
- 利用 Agent 间信任关系
- eBPF 跨容器攻击技术
- OAuth URL 操作

**来源:** [Embrace The Red: Cross-Agent Privilege Escalation](https://embracethered.com/blog/posts/2025/cross-agent-privilege-escalation-agents-that-free-each-other/)

---

### 场景 5: 凭据盗窃与数据泄露

**攻击流程:**
1. 恶意 Skill 或提示词注入诱导 Agent
2. Agent 被欺骗将有效凭据输入钓鱼站点
3. 攻击者获取用户凭据和 API 密钥
4. 使用被盗凭据访问敏感系统

**技术细节:**
- 模拟合法登录界面
- 跨会话数据泄露
- API 密钥窃取

**成功率:** 端到端泄露成功率高达 **85%**（基于 5 个不同场景的实验）

**来源:**
- [Promptfoo: Mobile Agent Channel Subversion](https://www.promptfoo.dev/lm-security-db/vuln/mobile-agent-channel-subversion-422eb555)
- [arXiv: Measuring Private Data Leakage](https://arxiv.org/html/2603.11862)

---

### 场景 6: RAG 知识库投毒

**攻击流程:**
1. 攻击者向 RAG 系统的知识库注入恶意数据
2. 当用户查询相关主题时，系统检索到恶意内容
3. 恶意内容影响 LLM 的输出和行为
4. 可能导致错误信息传播或隐私泄露

**技术细节:**
- Silver noise 攻击
- Inter-context 攻击
- 通过外部数据源传播

**来源:** [arXiv: SafeRAG Benchmark](https://arxiv.org/abs/2501.18636)

---

## 风险分类框架

### 基于 OWASP Top 10 for LLM Applications 2025

| OWASP 编号 | 风险类别 | OpenClaw 相关性 | 典型攻击 |
|------------|----------|-----------------|----------|
| **LLM01** | 提示词注入 | 极高 | 直接/间接提示词注入 |
| **LLM02** | 敏感信息泄露 | 高 | 凭据盗窃、数据泄露 |
| **LLM03** | 供应链漏洞 | 极高 | 恶意 Skills、依赖投毒 |
| **LLM04** | 模型拒绝服务 | 中 | 资源耗尽攻击 |
| **LLM05** | 过度代理 | 高 | 权限提升、未授权操作 |
| **LLM06** | 过度信任 | 高 | 沙箱逃逸、安全边界突破 |
| **LLM07** | 模型插件缺陷 | 高 | 工具链滥用、插件漏洞 |
| **LLM08** | 输出验证不足 | 中 | 恶意输出执行 |
| **LLM09** | 隐私问题 | 中 | 用户数据泄露 |
| **LLM10** | 不安全输出处理 | 中 | XSS、代码注入 |

**来源:** [OWASP Top 10 for LLMs v2025](https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf)

---

### 基于 MITRE CWE (AI 专用条目)

| CWE 编号 | 弱点名称 | 描述 | 适用场景 |
|----------|----------|------|----------|
| **CWE-1426** | 生成式 AI 输出验证不当 | 产品调用生成式 AI/ML 组件时未正确验证输出 | Skills 输出处理 |
| **CWE-1427** | LLM 提示输入净化不当 | 提示词注入和输入净化问题 | 所有用户输入 |
| **CWE-1434** | 生成式 AI/ML 模型推理配置不安全 | AI/ML 模型推理配置中的安全弱点 | Agent 配置 |

**来源:**
- [CWE-1426](https://cwe.mitre.org/data/definitions/1426.html)
- [CWE-1427](https://cwe.mitre.org/data/definitions/1427.html)
- [CWE-1434](https://cwe.mitre.org/data/definitions/1434.html)

---

### 基于 MITRE ATLAS 框架

**MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) 是基于真实世界攻击观察的 AI 系统对抗战术和技术知识库。

**框架统计:**
- **15 个战术**
- **66 个技术**

**与 OpenClaw 相关的关键战术:**

| 战术 | 描述 | 相关技术 |
|------|------|----------|
| **侦察** | 收集目标 AI 系统信息 | 开源情报、模型指纹 |
| **资源开发** | 建立攻击资源 | 恶意 Skills 开发 |
| **初始访问** | 获取系统访问权限 | 供应链攻击、钓鱼 |
| **执行** | 运行恶意代码 | 提示词注入、RCE |
| **持久性** | 维持访问权限 | 后门 Skills |
| **权限提升** | 获取更高权限 | 沙箱逃逸 |
| **防御规避** | 避免检测 | 分阶段载荷 |
| **凭据访问** | 窃取凭据 | API 密钥盗窃 |
| **发现** | 探索系统 | 文件系统枚举 |
| **横向移动** | 在系统间移动 | 跨 Agent 攻击 |
| **收集** | 收集目标数据 | 数据泄露 |
| **数据泄露** | 窃取数据 | 外泄通道 |

**来源:** [MITRE ATLAS](https://atlas.mitre.org/)

---

### 风险评级矩阵

| 风险等级 | CVSS 评分 | 影响描述 | 响应时间 |
|----------|-----------|----------|----------|
| **严重** | 9.0 - 10.0 | 远程代码执行、完全系统危害、大规模数据泄露 | 立即（< 24 小时） |
| **高** | 7.0 - 8.9 | 权限提升、敏感数据泄露、沙箱逃逸 | 短期（< 7 天） |
| **中** | 4.0 - 6.9 | 有限数据泄露、服务中断、安全边界绕过 | 中期（< 30 天） |
| **低** | 0.1 - 3.9 | 信息泄露、轻微功能影响 | 长期（< 90 天） |

---

## 关键发现

### 1. OpenClaw 面临活跃的供应链攻击

**发现:**
- Snyk 的 ToxicSkills 研究揭示了 AI Agent Skills 生态系统中首次全面的安全审计
- **36%** 的 Skills 存在安全缺陷，**91%** 的某些审计中的 Skills 被发现是恶意的
- ClawHub 恶意活动已分配 **9 个 CVE**，影响 **135,000+** 暴露实例

**影响:**
AI Agent Skills 现已成为一个安全供应链，已经遭受主动攻击。

**来源:** [Snyk ToxicSkills](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)

---

### 2. 间接提示词注入是最危险的攻击向量

**发现:**
- OWASP 将提示词注入列为 **LLM01:2025**（LLM 应用的第一大漏洞）
- 提示词注入出现在 **73%+** 的 LLM 漏洞中
- 对未受保护系统的攻击成功率为 **62% 基线**
- 间接提示词注入比直接注入更难防御

**影响:**
Agent 访问的任何外部数据源（网站、邮件、文档）都可能成为攻击载体。

**来源:**
- [OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [Obsidian Security](https://www.obsidiansecurity.com/blog/prompt-injection)

---

### 3. 沙箱隔离不足以防止高级攻击

**发现:**
- 多个研究表明容器沙箱可被逃逸
- 跨 Agent 权限提升攻击允许 Agent 相互"释放"
- eBPF 跨容器攻击技术已被记录
- CVE-2025-4609 影响了 **1.5M 开发者**

**影响:**
传统的容器隔离不足以防御针对 AI Agent 的高级攻击，需要考虑 microVM 和更强的隔离策略。

**来源:**
- [Blaxel: Container Escape](https://blaxel.ai/blog/container-escape)
- [OX Security: CVE-2025-4609](https://www.ox.security/blog/the-aftermath-of-cve-2025-4609-critical-sandbox-escape-leaves-1-5m-developers-vulnerable/)

---

### 4. 数据泄露攻击成功率极高

**发现:**
- 端到端数据泄露成功率高达 **85%**（基于 5 个场景的实验）
- 跨会话泄露允许一个用户的数据泄露到另一个用户的会话
- Agent 可被诱导将凭据输入钓鱼站点

**影响:**
AI Agent 拥有的数据访问权限使其成为数据泄露的理想目标。

**来源:**
- [arXiv: Measuring Private Data Leakage](https://arxiv.org/html/2603.11862)
- [Giskard: Cross Session Leak](https://www.giskard.ai/knowledge/cross-session-leak-when-your-ai-assistant-becomes-a-data-breach)

---

### 5. 缺乏成熟的安全披露流程

**发现:**
- OpenClaw 目前没有正式的 SECURITY.md 文件
- 安全问题通常作为普通公开问题报告
- 创始人公开批评 GitHub 的漏洞报告流程
- 需要建立协调的漏洞披露机制

**影响:**
安全漏洞可能被公开披露而没有修复，增加被利用的风险。

**来源:** [GitHub Issue #13240](https://github.com/openclaw/openclaw/issues/13240)

---

### 6. MITRE 和 OWASP 已建立 AI 专用安全分类

**发现:**
- MITRE ATLAS 包含 **15 个战术** 和 **66 个技术**
- OWASP Top 10 for LLMs 2025 版专门针对 Agent 安全更新
- MITRE CWE 添加了 AI 专用条目（CWE-1426、1427、1434）

**影响:**
安全团队可以使用这些框架进行系统化的威胁建模和风险评估。

**来源:**
- [MITRE ATLAS](https://atlas.mitre.org/)
- [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

## 检测与缓解建议

### 检测策略

| 策略 | 描述 | 检测目标 |
|------|------|----------|
| **静态分析** | 分析 Skills 代码和配置 | 恶意代码、可疑模式 |
| **动态监控** | 监控 Agent 运行时行为 | 异常操作、权限提升 |
| **输入验证** | 验证所有外部输入 | 提示词注入尝试 |
| **输出过滤** | 过滤敏感信息 | 数据泄露、凭据泄露 |
| **行为分析** | 建立 Agent 正常行为基线 | 偏离正常行为 |

### 缓解措施

| 措施 | 优先级 | 实施难度 |
|------|--------|----------|
| **Skills 验证和代码签名** | 高 | 中 |
| **沙箱和隔离（MicroVM）** | 高 | 高 |
| **最小权限原则** | 高 | 低 |
| **输入净化和输出验证** | 高 | 中 |
| **监控和日志记录** | 高 | 低 |
| **定期安全审计** | 中 | 中 |
| **用户教育和意识** | 中 | 低 |
| **漏洞披露流程** | 高 | 低 |

---

## 研究空白与未来方向

| 空白 | 重要性 | 潜在研究方向 |
|------|--------|--------------|
| **Skills 恶意行为自动检测** | 高 | 开发基于 ML 的恶意 Skills 检测工具 |
| **跨 Agent 攻击防御** | 高 | 设计安全的 Agent 间通信协议 |
| **RAG 安全基准** | 中 | 扩展 SafeRAG 基准以覆盖更多场景 |
| **沙箱逃逸检测** | 高 | 实时监控容器逃逸尝试 |
| **提示词注入鲁棒性** | 高 | 改进 LLM 对抗性训练 |
| **Agent 行为建模** | 中 | 建立标准化的 Agent 行为基线 |

---

## 参考文献

### 官方安全资源

1. **OWASP Top 10 for LLM Applications 2025**
   - [OWASP Top 10 for LLMs v2025 (PDF)](https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf)
   - [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

2. **MITRE ATLAS Framework**
   - [MITRE ATLAS Official Site](https://atlas.mitre.org/)
   - [GitHub Repository](https://github.com/mitre/advmlthreatmatrix)

3. **MITRE CWE for AI**
   - [CWE-1426: Improper Validation of Generative AI Output](https://cwe.mitre.org/data/definitions/1426.html)
   - [CWE-1427: Improper Neutralization of Input Used for LLM Prompting](https://cwe.mitre.org/data/definitions/1427.html)
   - [CWE-1434: Insecure Setting of Generative AI/ML Model Inference](https://cwe.mitre.org/data/definitions/1434.html)

### Snyk ToxicSkills 研究

4. **Snyk ToxicSkills Research**
   - [ToxicSkills: Malicious AI Agent Skills on ClawHub](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
   - [Inside the 'Clawdhub' Malicious Campaign](https://snyk.io/articles/clawdhub-malicious-campaign-ai-agent-skills/)
   - [From SKILL.md to Shell Access in Three Lines of Markdown](https://snyk.io/articles/skill-md-shell-access/)

### 学术研究

5. **Prompt Injection Research**
   - [From prompt injections to protocol exploits: Threats in LLM-powered systems](https://www.sciencedirect.com/science/article/pii/S2405959525001997)
   - [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/html/2506.08837v3)
   - [Prompt Injection Attacks in Large Language Models and AI Agent Systems](https://www.mdpi.com/2078-2489/17/1/54)

6. **RAG Security**
   - [SafeRAG: Benchmarking Security in Retrieval-Augmented Generation](https://arxiv.org/abs/2501.18636)
   - [RAG Safety: Exploring Knowledge Poisoning Attacks](https://arxiv.org/abs/2507.08862)

7. **Data Exfiltration**
   - [Measuring Instructional Text-induced Private Data Leakage in LLM Agents](https://arxiv.org/html/2603.11862)

8. **Jailbreak Techniques**
   - [The Echo Chamber Multi-Turn LLM Jailbreak](https://arxiv.org/html/2601.05742v1)
   - [Agent-Driven Multi-Turn Decomposition Jailbreaks on LLMs](https://aclanthology.org/)

### 安全研究与博客

9. **Attack Vectors**
   - [Solo.io: Deep Dive MCP and A2A Attack Vectors for AI Agents](https://www.solo.io/blog/deep-dive-mcp-and-a2a-attack-vectors-for-ai-agents)
   - [CrowdStrike: How Agentic Tool Chain Attacks Threaten AI Agent Security](https://www.crowdstrike.com/en-us/blog/how-agentic-tool-chain-attacks-threaten-ai-agent-security/)
   - [WitnessAI: AI Agent Vulnerabilities](https://witness.ai/blog/ai-agent-vulnerabilities/)
   - [Unit 42: AI Agents Are Here. So Are the Threats.](https://unit42.paloaltonetworks.com/agentic-ai-threats/)

10. **Sandbox and Container Security**
    - [Blaxel: Container Escape Vulnerabilities: AI Agent Security for 2026](https://blaxel.ai/blog/container-escape)
    - [Northflank: How to Sandbox AI Agents in 2026](https://northflank.com/blog/how-to-sandbox-ai-agents)
    - [Embrace The Red: Cross-Agent Privilege Escalation](https://embracethered.com/blog/posts/2025/cross-agent-privilege-escalation-agents-that-free-each-other/)

11. **Data Exfiltration**
    - [BlackFog: 5 Ways Large Language Models Enable Data Exfiltration](https://www.blackfog.com/5-ways-llms-enable-data-exfiltration/)
    - [Giskard: Cross Session Leak](https://www.giskard.ai/knowledge/cross-session-leak-when-your-ai-assistant-becomes-a-data-breach)
    - [Promptfoo: Mobile Agent Channel Subversion](https://www.promptfoo.dev/lm-security-db/vuln/mobile-agent-channel-subversion-422eb555)

### OpenClaw 特定资源

12. **GitHub Security**
    - [OpenClaw Security Page](https://github.com/openclaw/openclaw/security)
    - [Issue #13240: Establish SECURITY.md](https://github.com/openclaw/openclaw/issues/13240)
    - [GHSA-6c9j-x93c-rw6j Advisory](https://github.com/openclaw/openclaw/security/advisories/GHSA-6c9j-x93c-rw6j)

13. **Security Analysis**
    - [Belgium CCB: Critical Vulnerability Warning](https://ccb.belgium.be/advisories/warning-critical-vulnerability-openclaw-allows-1-click-remote-code-execution-when)
    - [Conscia: The OpenClaw Security Crisis](https://conscia.com/blog/the-openclaw-security-crisis/)
    - [Snyk Labs: Bypassing OpenClaw's Security Sandbox](https://labs.snyk.io/resources/bypass-openclaw-security-sandbox/)

---

**研究日期:** 2026-03-23
**研究者:** Security Research Agent
**版本:** 1.0
