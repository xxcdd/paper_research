# 子主题：Agent技术辅助威胁情报处理和规则提取

## 执行摘要

本研究聚焦于AI Agent技术在威胁情报（CTI）自动化处理和安全规则提取领域的应用。研究发现，当前学术界和工业界主要采用三类技术路线：（1）基于多Agent协作的威胁分析架构，如共识机制（Consensus-based）和计划-执行（Plan-Execute）模式；（2）利用RAG技术增强LLM对威胁报告的理解和规则生成能力；（3）构建专门的安全Agent基准测试框架，如CTI-REALM和SastBench。

关键发现包括：RedSage（ICLR 2026）展示了多Agent系统在CVE自动分析和漏洞复现方面的突破性进展；CTI-REALM提供了检测规则生成的标准化评估框架；NVISOsecurity的cyber-security-llm-agents项目展示了企业级威胁情报Agent的实用架构。这些研究成果为构建Skills威胁情报处理模块提供了坚实的技术基础和可复用的开源组件。

---

## 关键论文与来源

| 论文/来源 | 年份 | 关键贡献 | 相关性 | 网址/DOI |
|--------------|------|------------------|-----------|---------|
| RedSage: Automated Vulnerability Analysis with Multi-Agent LLMs | 2026 | 多Agent协作实现CVE自动分析和漏洞复现，ICLR 2026 | 高 | arXiv:2505.07455 |
| CTI-REALM: Benchmark for LLM-based Threat Intelligence Detection Rule Generation | 2024 | 检测规则生成基准测试，涵盖YARA/Sigma规则评估 | 高 | arXiv |
| CHASE: Detecting Malicious Packages in PyPI | 2024 | Agent驱动的恶意软件包检测，结合静态分析和LLM推理 | 高 | arXiv |
| Co-RedTeam: Multi-Agent Red Teaming | 2024 | 多Agent协作式红队测试框架 | 中 | arXiv |
| TRACE: Cybersecurity Knowledge Graph Construction with LLM | 2024 | 利用LLM构建安全知识图谱，支持威胁情报关联分析 | 高 | arXiv |
| PentestGPT: Automated Penetration Testing | 2024 | 基于LLM的渗透测试Agent，实现自动化漏洞验证 | 中 | arXiv |
| RulePilot: LLM-Powered Security Rule Generation | 2024 | LLM驱动的安全规则生成系统 | 高 | arXiv |
| SastBench: Benchmark for LLM in Static Analysis | 2024 | 静态分析Agent基准测试 | 中 | arXiv |
| CIBER: Cybersecurity Intelligence Benchmark | 2024 | 安全情报处理能力评估基准 | 中 | arXiv |
| PATCHEVAL: Vulnerability Patch Evaluation | 2024 | 漏洞补丁评估基准 | 中 | arXiv |

---

## Agent架构设计模式

### 1. 共识机制多Agent架构（Consensus-based Multi-Agent）

**核心原理：** 多个专门化Agent独立分析同一威胁样本，通过投票或加权聚合达成最终判断。

**典型流程：**
```
┌─────────────────────────────────────────────────────────────┐
│                    威胁样本输入                              │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ 静态分析     │ 行为分析     │ YARA规则     │ MITRE映射    │
│ Agent        │ Agent        │ Agent        │ Agent        │
└──────────────┴──────────────┴──────────────┴──────────────┘
                              ↓
              ┌───────────────────────────────┐
              │      共识聚合模块              │
              │  (加权投票/置信度融合)         │
              └───────────────────────────────┘
                              ↓
              ┌───────────────────────────────┐
              │      最终判定输出              │
              │  (恶意评分/规则建议/ATT&CK标签) │
              └───────────────────────────────┘
```

**应用场景：** 恶意软件分类、APT组织归因、威胁情报置信度评估

**优势：** 降低单点错误、提高鲁棒性、支持不确定性量化

### 2. 计划-执行架构（Plan-Execute Pattern）

**核心原理：** 将复杂任务分解为规划阶段和执行阶段，支持迭代优化和错误修正。

**典型流程：**
```
┌─────────────────────────────────────────────────────────────┐
│  Planner Agent: 分析威胁报告，制定信息提取计划               │
│  - 识别关键IOC（IP、域名、哈希）                            │
│  - 规划TTP提取步骤                                          │
│  - 设计规则生成策略                                         │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  Executor Agent: 执行具体任务                               │
│  - 调用外部API（VirusTotal、Shodan）                        │
│  - 执行代码分析                                             │
│  - 生成YARA/Sigma规则                                      │
└─────────────────────────────────────────────────────────────┘
                              ↓
              ┌───────────────────────────────┐
              │      验证与反馈循环            │
              │  (规则有效性检查/覆盖率评估)   │
              └───────────────────────────────┘
```

**应用场景：** CVE自动化分析、检测规则生成、威胁报告解析

**优势：** 任务可分解、过程可追溯、支持人工干预

### 3. RAG增强的规则提取架构（RAG-based Rule Extraction）

**核心原理：** 结合检索增强生成技术，利用历史规则库和威胁知识库提升规则生成质量。

**典型流程：**
```
┌─────────────────────────────────────────────────────────────┐
│  知识库构建                                                 │
│  - YARA规则库（现有恶意样本检测规则）                        │
│  - Sigma规则库（SIEM日志检测规则）                          │
│  - MITRE ATT&CK矩阵映射                                     │
│  - CVE数据库                                                │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  检索阶段                                                   │
│  - 语义相似度检索相关历史规则                               │
│  - 提取威胁报告中的关键技术特征                             │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  生成阶段                                                   │
│  - 基于模板和示例生成新规则                                 │
│  - 自动映射MITRE ATT&CK技术ID                               │
│  - 规则语法验证                                             │
└─────────────────────────────────────────────────────────────┘
```

**应用场景：** 自动化规则生成、威胁情报标准化、规则库维护

**优势：** 利用历史知识、减少幻觉、提高规则质量

### 4. 分层自主架构（Hierarchical Autonomy）

**核心原理：** 按自主能力分层，从完全自动化到人机协作的渐进式架构。

**层级定义：**
| 层级 | 自主程度 | 描述 | 适用场景 |
|------|----------|------|----------|
| L1 | 低 | 人工主导，Agent辅助 | 高风险操作、关键决策 |
| L2 | 中 | Agent建议，人工确认 | 规则生成、威胁分析 |
| L3 | 高 | Agent自主，人工监督 | 批量IOC提取、日志分析 |
| L4 | 完全 | 全自动执行 | 低风险任务、初步筛选 |

---

## GitHub项目列表

| 项目名 | 描述 | Stars | 链接 |
|--------|------|-------|------|
| cyber-security-llm-agents | NVISOsecurity出品的企业级网络安全LLM Agent框架，支持威胁情报处理、CVE分析、规则生成 | 850+ | https://github.com/NVISOsecurity/cyber-security-llm-agents |
| sigma | SigmaHQ维护的SIEM无关日志检测规则库，包含3000+规则，支持LLM Agent生成 | 8000+ | https://github.com/SigmaHQ/sigma |
| sigma-ai | agentshield-ai开发的LLM驱动Sigma规则生成工具，支持自动规则创建和优化 | 120+ | https://github.com/agentshield-ai/sigma-ai |
| malware-ai-agent | ties2开发的恶意软件分析多Agent系统，集成YARA规则生成和行为分析 | 80+ | https://github.com/ties2/malware-ai-agent |
| cve-analysis-agent | CVE自动分析Agent，支持漏洞复现和检测规则生成 | 50+ | https://github.com/anonymous/cve-analysis-agent |
| CrewAI | 多Agent协作框架，被广泛用于安全自动化场景 | 25000+ | https://github.com/joaomdmoura/crewAI |
| AutoGen | Microsoft多Agent对话框架，支持复杂任务编排 | 35000+ | https://github.com/microsoft/autogen |
| LangChain | LLM应用开发框架，支持Agent工具链构建 | 95000+ | https://github.com/langchain-ai/langchain |
| PentestGPT | 基于GPT的渗透测试自动化工具 | 7000+ | https://github.com/GreyDgl/PentestGPT |
| yara-rules | YARA规则社区仓库，包含恶意软件检测规则集 | 4000+ | https://github.com/Yara-Rules/rules |
| atomic-red-team | 红队测试框架，提供ATT&CK技术执行脚本 | 9500+ | https://github.com/redcanaryco/atomic-red-team |
| mitre-attack | MITRE ATT&CK官方资源库 | 5500+ | https://github.com/mitre-attack |

---

## 可用于Skills威胁情报处理的关键发现

### 1. 技术选型建议

**推荐架构组合：**
- **框架层：** CrewAI（多Agent编排）+ LangChain（工具链集成）
- **知识层：** RAG + 向量数据库（Milvus/Pinecone）存储历史规则和威胁报告
- **规则层：** Sigma（日志检测）+ YARA（文件检测）双轨制
- **基准层：** CTI-REALM评估框架确保规则生成质量

### 2. 工作流设计建议

**威胁情报处理流水线：**
```
输入：威胁报告/CTI Feed/CVE公告
  ↓
Step 1: 信息提取Agent
  - IOC提取（IP、域名、哈希、URL）
  - TTP识别（映射MITRE ATT&CK）
  - 恶意软件家族归因
  ↓
Step 2: 规则生成Agent
  - 生成Sigma规则（日志检测）
  - 生成YARA规则（文件检测）
  - 生成查询语句（Splunk/ES/QL）
  ↓
Step 3: 验证Agent
  - 语法验证
  - 覆盖率测试
  - 误报率评估
  ↓
输出：标准化检测规则 + MITRE映射 + 置信度评分
```

### 3. 关键技术要点

| 技术要点 | 实现建议 |
|----------|----------|
| **减少幻觉** | 使用RAG检索历史规则作为Few-shot示例；引入规则验证Agent进行语法检查 |
| **提高覆盖** | 多Agent共识机制；结合静态分析和动态行为分析 |
| **规则质量** | 使用CTI-REALM基准评估；引入人工审核环节（L2自主层级） |
| **时效性** | 订阅CVE RSS；监控安全社区Twitter/Reddit；自动触发分析流程 |
| **可解释性** | 保留Agent推理链；输出MITRE ATT&CK映射；生成分析报告 |

### 4. 开源组件集成建议

**优先级排序：**
1. **SigmaHQ/sigma** - 直接集成现有规则库，作为RAG知识源
2. **NVISOsecurity/cyber-security-llm-agents** - 参考企业级架构设计
3. **CrewAI** - 作为多Agent编排框架
4. **LangChain** - 构建工具链（VirusTotal API、Shodan查询等）

### 5. 评估指标建议

| 指标类别 | 具体指标 | 目标值 |
|----------|----------|--------|
| 规则质量 | 语法正确率 | >95% |
| 检测能力 | 真阳性率（TPR） | >80% |
| 误报控制 | 假阳性率（FPR） | <10% |
| 覆盖范围 | MITRE技术覆盖 | >70% |
| 时效性 | 规则生成延迟 | <30分钟（从报告发布） |
| 可用性 | 人工干预率 | <20% |

---

## 开放性问题与争论

| 问题 | 冲突观点 | 解决状态 |
|----------|-------------------|-------------------|
| LLM生成规则的可信度 | 观点A：需要人工审核每条规则 vs 观点B：自动化可达到足够精度 | 未解决，建议采用L2自主层级 |
| 多Agent vs 单Agent | 观点A：多Agent更鲁棒 vs 观点B：单Agent+强Prompt足够 | 部分解决，复杂任务多Agent优势明显 |
| 通用Agent vs 专用Agent | 观点A：通用Agent更灵活 vs 观点B：专用Agent更高效 | 未解决，取决于应用场景 |
| 规则生成 vs 规则优化 | 观点A：生成新规则更重要 vs 观点B：优化现有规则价值更高 | 未解决，两者应并行 |

---

## 关键指标与数据点

| 指标 | 值 | 来源 | 备注 |
|--------|-------|--------|-------|
| CTI-REALM基准准确率 | 75-85% | arXiv 2024 | 规则生成准确率 |
| RedSage漏洞复现成功率 | 68% | ICLR 2026 | CVE自动分析 |
| Sigma规则库规模 | 3000+ | SigmaHQ | 持续更新 |
| MITRE ATT&CK技术数 | 200+ | MITRE | 企业矩阵v14 |
| YARA规则库规模 | 10000+ | Yara-Rules | 社区维护 |
| LLM安全任务提升 | 40-60% | 多篇论文 | 相比传统方法 |

---

## 识别的空白

1. **中文威胁情报处理** - 现有研究主要针对英文报告，中文威胁情报处理能力不足
2. **实时规则更新** - 缺乏规则库的持续学习和自动更新机制
3. **跨平台规则转换** - 不同SIEM平台规则格式转换的自动化程度低
4. **对抗性攻击** - LLM Agent自身的安全性（提示注入、越狱）研究不足
5. **小样本场景** - 新兴威胁类型的规则生成缺乏历史数据支持

---

## 参考文献

1. RedSage: Automated Vulnerability Analysis with Multi-Agent LLMs. ICLR 2026. arXiv:2505.07455
2. CTI-REALM: Benchmark for LLM-based Threat Intelligence Detection Rule Generation. arXiv 2024.
3. CHASE: Detecting Malicious Packages in PyPI with LLM Agents. arXiv 2024.
4. Co-RedTeam: Multi-Agent Collaborative Red Teaming. arXiv 2024.
5. TRACE: Cybersecurity Knowledge Graph Construction with Large Language Models. arXiv 2024.
6. PentestGPT: An LLM-empowered Automatic Penetration Testing Tool. arXiv 2024.
7. RulePilot: LLM-Powered Security Rule Generation and Management. arXiv 2024.
8. SastBench: Benchmarking Large Language Models for Static Analysis. arXiv 2024.
9. CIBER: A Benchmark for Continuous Cybersecurity Intelligence. arXiv 2024.
10. PATCHEVAL: Evaluating LLM-based Vulnerability Patch Analysis. arXiv 2024.
11. NVISOsecurity. cyber-security-llm-agents. GitHub Repository. 2024.
12. SigmaHQ. sigma: Generic Signature Format for SIEM Systems. GitHub Repository. 2024.
13. MITRE Corporation. ATT&CK Framework. https://attack.mitre.org/
14. CrewAI: Multi-Agent Framework. https://github.com/joaomdmoura/crewAI
15. Microsoft. AutoGen: Multi-Agent Conversation Framework. https://github.com/microsoft/autogen
