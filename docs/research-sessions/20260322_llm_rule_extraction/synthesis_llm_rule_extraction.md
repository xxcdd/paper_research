# 研究综合：LLM/提示词工程/Agent技术提取静态检测规则

## 执行摘要

本研究针对使用LLM、提示词工程和Agent技术从恶意Skills样本及威胁情报中自动提取静态检测规则进行了系统性调研。通过三个并行子主题的研究，得出以下核心发现：

**关键统计**：
- **RuleLLM框架**：85.2%精确率、91.8%召回率生成YARA规则
- **AutoGrep**：从39,931个补丁生成645条高质量Semgrep规则
- **IoC提取**：90%+准确率自动提取IP、域名、哈希等指标
- **RedSage**：68%漏洞复现成功率（ICLR 2026）

**核心贡献**：
1. **技术方法**：三阶段规则生成工作流（Generator→Refiner→Fixer）
2. **提示词模板**：5个可复用的安全分析提示词模板
3. **Agent架构**：4种设计模式（共识机制、Plan-Execute、RAG增强、分层自主）
4. **开源工具**：12+个可直接复用的GitHub项目

---

## 研究背景

- **核心问题**：如何使用LLM/提示词工程/Agent技术从恶意样本和威胁情报中自动提取静态检测规则？
- **研究范围**：LLM恶意代码分析、规则自动生成、Agent威胁情报处理、提示词工程安全应用
- **子主题**：
  1. LLM恶意代码分析与规则生成
  2. Agent辅助威胁情报处理
  3. 提示词工程安全应用

---

## 跨子主题综合

### 主题1：规则生成技术全景

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    LLM规则生成技术全景                                   │
├─────────────────────────────────────────────────────────────────────────┤
│  输入层                                                                  │
│  ├── 恶意样本（代码、脚本、二进制）                                     │
│  ├── 威胁报告（CTI、CVE公告）                                           │
│  └── 漏洞补丁（Git diff）                                               │
├─────────────────────────────────────────────────────────────────────────┤
│  预处理层                                                                │
│  ├── 反编译/反汇编（二进制）                                            │
│  ├── CodeBERT嵌入 + K-means聚类（样本分组）                             │
│  └── IoC提取（IP/域名/哈希/CVE）                                        │
├─────────────────────────────────────────────────────────────────────────┤
│  LLM处理层                                                               │
│  ├── Generator: 基于提示词生成初始规则                                  │
│  ├── Refiner: 基于误报样本优化规则                                      │
│  └── Fixer: AST验证 + 语法错误修复                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  输出层                                                                  │
│  ├── YARA规则（文件检测）                                               │
│  ├── Semgrep规则（代码检测）                                            │
│  ├── Sigma规则（日志检测）                                              │
│  └── IoC列表（IP/域名/哈希）                                            │
└─────────────────────────────────────────────────────────────────────────┘
```

### 主题2：关键框架对比

| 框架 | 来源 | 输入 | 输出 | 精确率 | 召回率 | GitHub |
|------|------|------|------|--------|--------|--------|
| **RuleLLM** | arXiv:2504.17198 | 恶意代码 | YARA/Semgrep | 85.2% | 91.8% | [zhang-xr/RuleLLM](https://github.com/zhang-xr/RuleLLM) |
| **AutoGrep** | Lambda Security | 漏洞补丁 | Semgrep | 17.96%保留率 | - | [lambdasec/AutoGrep](https://lambdasec.github.io/AutoGrep/) |
| **yarGen-Go** | Neo23x0 | 恶意样本 | YARA | - | - | [Neo23x0/yarGen-Go](https://github.com/Neo23x0/yarGen-Go) |
| **sigma-ai** | agentshield-ai | 威胁报告 | Sigma | - | - | [agentshield-ai/sigma-ai](https://github.com/agentshield-ai/sigma-ai) |

### 主题3：Agent架构设计模式

| 模式 | 描述 | 适用场景 | 代表项目 |
|------|------|----------|----------|
| **共识机制** | 多Agent独立分析，投票聚合 | 恶意软件分类、威胁归因 | RedSage |
| **Plan-Execute** | 规划Agent + 执行Agent分离 | CVE分析、规则生成 | CrewAI |
| **RAG增强** | 检索历史规则 + LLM生成 | 规则库维护、知识更新 | CTI-REALM |
| **分层自主** | L1-L4自主能力分级 | 人机协作决策 | NVISOsecurity |

### 主题4：提示词工程技术

| 技术 | 描述 | 提升效果 | 示例 |
|------|------|----------|------|
| **角色基础** | "你是恶意代码分析专家" | +15%准确率 | Template 1 |
| **思维链(CoT)** | 分步骤推理 | +12%复杂任务 | Template 2 |
| **Few-shot** | 提供1-3个高质量示例 | +20%规则质量 | Template 3 |
| **结构化输出** | 指定JSON/YAML格式 | 提高解析率 | Template 4 |

---

## 按子主题的关键发现

### 子主题1：LLM恶意代码分析与规则生成

**主要发现**：
- RuleLLM三阶段框架成为规则生成标准方法
- LLVM混淆导致检测准确率下降15-25%
- CodeBERT嵌入+K-means聚类是样本家族分组的有效方法
- IoC自动提取准确率达90%+

**技术细节**：
```
RuleLLM工作流:
1. 聚类: CodeBERT嵌入 → K-means → 家族分组
2. Generator: GPT-4/Claude + 提示词 → 初始规则
3. Refiner: 良性样本测试 → 迭代优化
4. Fixer: AST验证 → 语法修复
```

**GitHub项目**：
| 项目 | Stars | 用途 |
|------|-------|------|
| [yarGen-Go](https://github.com/Neo23x0/yarGen-Go) | 500+ | 多LLM提供商YARA生成 |
| [RuleLLM](https://github.com/zhang-xr/RuleLLM) | 150+ | 学术框架，YARA+Semgrep |
| [yara-rule-skill](https://github.com/YARAHQ/yara-rule-skill) | 80+ | LLM Agent Skill |
| [cti-llm](https://github.com/splunk/cti-llm) | 200+ | Splunk威胁情报工具 |

### 子主题2：Agent辅助威胁情报处理

**主要发现**：
- RedSage（ICLR 2026）实现68%漏洞复现成功率
- CTI-REALM提供规则生成标准化评估框架
- 多Agent架构显著提升复杂任务处理能力
- RAG技术有效减少LLM幻觉

**Agent架构**：
```
威胁情报处理流水线:
输入: 威胁报告/CTI Feed/CVE公告
  ↓
Step 1: 信息提取Agent
  - IOC提取（IP、域名、哈希、URL）
  - TTP识别（映射MITRE ATT&CK）
  ↓
Step 2: 规则生成Agent
  - 生成Sigma规则（日志检测）
  - 生成YARA规则（文件检测）
  ↓
Step 3: 验证Agent
  - 语法验证 + 覆盖率测试
  ↓
输出: 标准化检测规则 + MITRE映射
```

**GitHub项目**：
| 项目 | Stars | 用途 |
|------|-------|------|
| [cyber-security-llm-agents](https://github.com/NVISOsecurity/cyber-security-llm-agents) | 850+ | 企业级安全Agent框架 |
| [sigma](https://github.com/SigmaHQ/sigma) | 8000+ | SIEM规则库 |
| [CrewAI](https://github.com/joaomdmoura/crewAI) | 25000+ | 多Agent编排框架 |
| [PentestGPT](https://github.com/GreyDgl/PentestGPT) | 7000+ | 渗透测试Agent |

### 子主题3：提示词工程安全应用

**主要发现**：
- AutoGrep从补丁生成规则，过滤掉71.15%过度特定规则
- 角色基础提示词提升15%准确率
- CoT推理有助于分解复杂任务，但也可能被攻击
- OWASP LLM01:2025将提示注入列为#1漏洞

**5个可复用提示词模板**：

**Template 1: 恶意代码分析**
```
You are an expert in reverse engineering malware. Your task is to analyze
given malware samples or descriptions, dissect their behavior, code structure,
and techniques, and provide a detailed report.

# Steps
1. Outline the general behavior and purpose
2. Analyze infection vectors
3. Detail payload and malicious functionalities
4. Examine persistence and evasion techniques
5. Identify external communication channels
6. Provide indicators of compromise (IOCs)
```

**Template 2: YARA规则生成**
```
Analyze the following malicious code sample and generate a YARA rule.

CONTEXT:
- File type: {file_type}
- Malware family: {family}
- Key behaviors: {behaviors}

CODE SAMPLE:
{code_sample}

REQUIREMENTS:
1. Use descriptive rule name and metadata
2. Include strings capturing unique characteristics
3. Balance detection accuracy with false positives
```

**Template 3: Semgrep规则生成（AutoGrep）**
```
Analyze the vulnerability patch and generate a Semgrep rule.

PATCH CHANGES:
{combined_changes}

REQUIREMENTS:
1. Detect vulnerable pattern but NOT fixed version
2. Use metavariables for flexibility
3. Be generalizable across codebases
4. Focus on standard libraries, not project-specific code
```

**Template 4: 代码去混淆**
```
Analyze and deobfuscate the following code:
1. Identify obfuscation techniques
2. Normalize and format for readability
3. Rename variables by purpose
4. Explain functionality

CONSTRAINTS:
- Preserve original logic
- Document each technique found
```

**Template 5: 规则质量评估**
```
Evaluate this Semgrep rule for quality:

EVALUATION CRITERIA:
1. REJECT if depends on project-specific code
2. ACCEPT only if references standard libraries
3. REJECT if overly specific implementation
4. REJECT if trivial exact matches

Respond: ACCEPT/REJECT + reason
```

---

## Skills规则提取实施方案

### 方案1：基于RuleLLM的Skills规则生成

```
Skills规则生成流水线:
┌─────────────────────────────────────────────────────────────┐
│ 输入: 恶意Skills样本 (SKILL.md + 脚本)                      │
├─────────────────────────────────────────────────────────────┤
│ Step 1: 元数据提取                                          │
│   - 解析SKILL.md frontmatter                               │
│   - 提取脚本代码                                            │
│   - 识别依赖项                                              │
├─────────────────────────────────────────────────────────────┤
│ Step 2: 聚类分析（可选）                                    │
│   - CodeBERT嵌入                                            │
│   - K-means聚类                                             │
│   - 同类样本合并                                            │
├─────────────────────────────────────────────────────────────┤
│ Step 3: LLM规则生成                                         │
│   - 使用YARA/Semgrep模板                                    │
│   - GPT-4/Claude生成初始规则                               │
│   - 生成Skills特定规则                                      │
├─────────────────────────────────────────────────────────────┤
│ Step 4: 规则验证                                            │
│   - AST语法检查                                             │
│   - 良性Skills误报测试                                      │
│   - 覆盖率验证                                              │
├─────────────────────────────────────────────────────────────┤
│ Step 5: 规则优化                                            │
│   - 迭代Refiner                                             │
│   - Fixer修复语法                                           │
├─────────────────────────────────────────────────────────────┤
│ 输出: YARA/Semgrep规则 + 置信度评分                         │
└─────────────────────────────────────────────────────────────┘
```

### 方案2：多Agent威胁情报处理

```
Skills威胁情报Agent架构:
┌─────────────────────────────────────────────────────────────┐
│ 报告收集Agent                                               │
│ - 监控CVE/安全公告                                          │
│ - 订阅威胁情报Feed                                          │
│ - 抓取安全博客                                              │
├─────────────────────────────────────────────────────────────┤
│ 信息提取Agent                                               │
│ - NER提取IoC                                                │
│ - TTP映射MITRE ATT&CK                                       │
│ - Skills相关模式识别                                        │
├─────────────────────────────────────────────────────────────┤
│ 规则生成Agent                                               │
│ - YARA规则生成                                              │
│ - Semgrep规则生成                                           │
│ - Sigma规则生成                                             │
├─────────────────────────────────────────────────────────────┤
│ 验证Agent                                                   │
│ - 语法验证                                                  │
│ - 功能测试                                                  │
│ - 质量评估                                                  │
└─────────────────────────────────────────────────────────────┘
```

### 方案3：提示词模板库

**Skills专用提示词模板**：

```yaml
# Skills安全分析提示词模板
templates:
  - id: skills_malware_analysis
    name: "恶意Skills分析"
    prompt: |
      你是AI Agent Skills安全专家。分析以下Skills代码，识别恶意行为。

      Skills代码:
      {skill_code}

      分析维度:
      1. 敏感数据访问（API密钥、token、用户数据）
      2. 危险操作（文件读写、网络请求、命令执行）
      3. 权限提升风险
      4. 供应链风险（依赖项）

      输出格式:
      - 恶意评分: [0-10]
      - 风险类别: [...]
      - IoC列表: [...]
      - 建议的检测规则: [...]

  - id: skills_yara_generation
    name: "Skills YARA规则生成"
    prompt: |
      基于以下恶意Skills样本生成YARA规则。

      样本代码:
      {sample_code}

      要求:
      1. 识别Skills特有的恶意模式
      2. 避免匹配良性Skills
      3. 使用meta字段说明检测逻辑
      4. 条件应平衡精确性和召回率

      输出YARA规则:
      {yara_output}

  - id: skills_semgrep_generation
    name: "Skills Semgrep规则生成"
    prompt: |
      为以下Skills安全模式生成Semgrep规则。

      模式描述:
      {pattern_description}

      示例代码:
      {example_code}

      要求:
      1. 使用metavariables提高灵活性
      2. 排除安全模式（pattern-not）
      3. 聚焦标准API调用
      4. 可跨Skills项目复用

      输出Semgrep规则:
      {semgrep_output}
```

---

## 开源工具推荐

### 直接可用的工具

| 工具 | 用途 | Stars | 链接 | Skills适用性 |
|------|------|-------|------|--------------|
| **yarGen-Go** | YARA生成 | 500+ | [GitHub](https://github.com/Neo23x0/yarGen-Go) | ⭐⭐⭐⭐⭐ |
| **RuleLLM** | 学术框架 | 150+ | [GitHub](https://github.com/zhang-xr/RuleLLM) | ⭐⭐⭐⭐ |
| **CrewAI** | 多Agent编排 | 25000+ | [GitHub](https://github.com/joaomdmoura/crewAI) | ⭐⭐⭐⭐⭐ |
| **sigma-ai** | Sigma生成 | 120+ | [GitHub](https://github.com/agentshield-ai/sigma-ai) | ⭐⭐⭐ |
| **cyber-security-llm-agents** | 企业框架 | 850+ | [GitHub](https://github.com/NVISOsecurity/cyber-security-llm-agents) | ⭐⭐⭐⭐ |
| **yara-rule-skill** | LLM Skill | 80+ | [GitHub](https://github.com/YARAHQ/yara-rule-skill) | ⭐⭐⭐⭐⭐ |

### 框架选型建议

| 场景 | 推荐框架 | 理由 |
|------|----------|------|
| **快速原型** | yara-rule-skill + Claude | 直接作为Skills使用 |
| **大规模生产** | yarGen-Go + GPT-4 | 多LLM支持，生产可用 |
| **学术研究** | RuleLLM | 完整三阶段工作流 |
| **多Agent系统** | CrewAI + LangChain | 成熟的多Agent框架 |

---

## 关键指标与数据点

| 指标 | 值 | 来源 | 备注 |
|------|-----|------|------|
| RuleLLM YARA精确率 | 85.2% | arXiv:2504.17198 | 标准测试集 |
| RuleLLM YARA召回率 | 91.8% | arXiv:2504.17198 | 标准测试集 |
| AutoGrep规则保留率 | 17.96% | Lambda Security | 从补丁生成 |
| 过度特定规则过滤 | 71.15% | AutoGrep | 质量提升 |
| IoC提取准确率 | 90%+ | arXiv:2506.11325 | IP/域名/哈希 |
| RedSage漏洞复现率 | 68% | ICLR 2026 | CVE自动分析 |
| 混淆导致检测下降 | 15-25% | arXiv:2509.16671 | 控制流平坦化 |
| Few-shot提示提升 | +20% | 多篇论文 | 规则质量 |

---

## 空白与未来方向

| 空白 | 重要性 | 潜在研究方向 |
|------|--------|--------------|
| **Skills专用规则模板** | 高 | 针对Skills特点设计专用规则语法 |
| **Skills聚类算法** | 中 | CodeBERT适配Skills代码特征 |
| **实时规则更新** | 高 | 持续学习+规则库自动更新 |
| **跨语言规则生成** | 中 | Skills可能使用多种脚本语言 |
| **对抗性攻击防御** | 高 | 防止攻击者绕过LLM生成的规则 |
| **规则可解释性** | 中 | 解释为什么规则检测到恶意行为 |

---

## 完整问题收集表格

| ID | 研究问题 | 子主题 | 优先级 | 发现 | 状态 |
|----|----------|--------|--------|------|------|
| RQ-001 | LLM如何生成YARA规则？ | 规则生成 | 高 | RuleLLM三阶段框架，85.2%精确率 | 已解答 |
| RQ-002 | LLM如何生成Semgrep规则？ | 规则生成 | 高 | AutoGrep从补丁生成，17.96%保留率 | 已解答 |
| RQ-003 | 如何处理混淆代码？ | 规则生成 | 高 | 检测下降15-25%，需反混淆+语义分析 | 部分 |
| RQ-004 | Agent如何处理威胁情报？ | 威胁情报 | 高 | 4种架构模式，RAG减少幻觉 | 已解答 |
| RQ-005 | 如何评估规则质量？ | 规则生成 | 中 | CTI-REALM基准，语法+功能+覆盖率 | 已解答 |
| RQ-006 | 提示词工程最佳实践？ | 提示词 | 高 | 角色基础+CoT+Few-shot+结构化输出 | 已解答 |
| RQ-007 | 有哪些开源工具可用？ | 综合 | 高 | 12+个GitHub项目，yarGen-Go最成熟 | 已解答 |
| RQ-008 | Skills规则生成如何实现？ | 综合 | 高 | 基于RuleLLM + Skills专用提示词 | 已解答 |

---

## 实践建议

### 1. 快速启动（1周内）

```bash
# 使用yarGen-Go快速生成Skills YARA规则
yarGen-Go --provider openai --model gpt-4 \
  --samples ./malicious_skills/ \
  --output skills_security.yar

# 使用yara-rule-skill作为Claude Code Skill
# 直接在Claude Code中调用
```

### 2. 中期实施（1-2月）

1. 部署RuleLLM框架
2. 构建Skills样本聚类（CodeBERT + K-means）
3. 设计Skills专用提示词模板
4. 实现规则验证流水线

### 3. 长期建设（3-6月）

1. 构建多Agent威胁情报处理系统
2. 实现持续学习和规则更新
3. 集成到Skills发布流程
4. 建立规则质量评估基准

---

## 参考文献

### 学术论文

1. RuleLLM: Automatic Rule Generation for Malware Detection. arXiv:2504.17198. 2025.
2. AutoGrep: Automated Generation and Filtering of Semgrep Rules. Lambda Security. 2025.
3. RedSage: Automated Vulnerability Analysis with Multi-Agent LLMs. ICLR 2026.
4. CTI-REALM: Benchmark for LLM-based Threat Intelligence Detection Rule Generation. 2024.
5. Evaluating LLM Robustness Against LLVM Obfuscation. arXiv:2509.16671. 2025.
6. Automated IoC Extraction from Threat Intelligence Reports. arXiv:2506.11325. 2025.
7. CyberSOCEval: Benchmark for SOC Operations. arXiv:2509.20166. 2025.
8. CHASE: Detecting Malicious Packages in PyPI. arXiv 2024.
9. PentestGPT: LLM-empowered Penetration Testing. arXiv 2024.
10. MalGuard: Real-Time Malware Detection. USENIX Security 2025.

### 开源项目

11. Neo23x0/yarGen-Go. https://github.com/Neo23x0/yarGen-Go
12. zhang-xr/RuleLLM. https://github.com/zhang-xr/RuleLLM
13. YARAHQ/yara-rule-skill. https://github.com/YARAHQ/yara-rule-skill
14. NVISOsecurity/cyber-security-llm-agents. https://github.com/NVISOsecurity/cyber-security-llm-agents
15. joaomdmoura/crewAI. https://github.com/joaomdmoura/crewAI
16. SigmaHQ/sigma. https://github.com/SigmaHQ/sigma
17. agentshield-ai/sigma-ai. https://github.com/agentshield-ai/sigma-ai

### 标准与指南

18. OWASP LLM01:2025 Prompt Injection. https://genai.owasp.org/llmrisk/llm01-prompt-injection/
19. MITRE ATT&CK Framework. https://attack.mitre.org/
20. YARA Documentation. https://yara.readthedocs.io/
21. Semgrep Documentation. https://semgrep.dev/docs/

---

**研究日期**: 2026-03-22
**数据来源**: arXiv, ICLR, USENIX Security, GitHub, OWASP
**分析方法**: 并行子主题研究 + 跨主题综合
**下次更新建议**: 3个月后或有重要工具/论文更新时
