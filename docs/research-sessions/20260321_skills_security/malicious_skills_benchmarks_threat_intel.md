# 恶意Skills测评集、Benchmark与开源威胁情报

## 文档信息

| 属性 | 值 |
|------|-----|
| **版本** | v1.0 |
| **创建日期** | 2026-03-22 |
| **研究范围** | 恶意Skills数据集、安全评估基准、开源威胁情报 |
| **关键词** | Malicious Skills, LLM Agent Security, Benchmark, Threat Intelligence |

---

## 执行摘要

本文档汇总了针对AI Agent系统中恶意Skills（可扩展能力/插件）的测评数据集、安全评估基准和开源威胁情报资源。核心发现：

- **最大数据集**: 98,380个Skills，确认157个恶意Skills（632个恶意实例）
- **主流Benchmark**: 8+个标准化评估框架，覆盖提示注入、工具安全、多模态Agent等领域
- **威胁情报**: MITRE ATLAS、OWASP LLM Top 10等权威框架，以及多个真实CVE案例
- **开源工具**: 6+个可用的安全检测与评估工具

---

## 一、恶意Skills数据集

### 1.1 大规模实证研究数据集

| 数据集名称 | 来源 | Skills数量 | 恶意Skills | 关键发现 | 链接 |
|------------|------|------------|------------|----------|------|
| **Malicious Agent Skills in the Wild** | arXiv:2602.06547 | 98,380 | 157 (632实例) | 含脚本Skills恶意率高2.12倍 | [arXiv](https://arxiv.org/abs/2602.06547) |
| **Agent Skills in the Wild** | arXiv:2601.10338 | 31,132-42,447 | 26.1%含漏洞 | 14种漏洞模式分类 | [arXiv](https://arxiv.org/abs/2601.10338) |
| **MalTool Dataset** | arXiv:2602.12194 | 6,487 | 6,487 (全恶意) | 1,200独立+5,287木马工具 | [arXiv](https://arxiv.org/abs/2602.12194) |

### 1.2 MalTool数据集详情

**MalTool** 是目前最系统的恶意工具攻击数据集：

| 数据集 | 内容 | 恶意行为类型 |
|--------|------|--------------|
| **Dataset I** | 1,200个独立恶意工具 | 12种恶意行为，每种100个实例 |
| **Dataset II** | 5,287个木马工具 | 真实工具中嵌入恶意逻辑 |

**MalTool核心特点**：
- 使用编码LLM自动合成恶意工具
- 证明安全对齐的LLM仍可被利用生成恶意代码
- 现有防御难以检测

**相关资源**：
- 论文: https://arxiv.org/abs/2602.12194
- Berkeley RDI博客: https://rdi.berkeley.edu/blog/maltool/

### 1.3 三层标签数据集

**Malicious Agent Skills in the Wild** 首创三层标签体系：

| 层级 | 标签类型 | 描述 |
|------|----------|------|
| **Tier 1** | 恶意/非恶意 | 基础二分类 |
| **Tier 2** | 漏洞类别 | 提示注入、数据泄露、权限提升等 |
| **Tier 3** | 严重程度 | Critical/High/Medium/Low |

**数据集统计**：
```
总Skills数量: 98,380
├── 来源1: Smithery社区注册表
└── 来源2: MCP Registry

确认恶意Skills: 157个
├── 恶意实例: 632个
└── 含脚本Skills恶意率: 2.12x
```

---

## 二、安全评估Benchmark

### 2.1 综合性Agent安全基准

| Benchmark | 发表 | 场景数 | Agent数 | 工具数 | 攻击类型 | GitHub |
|-----------|------|--------|---------|--------|----------|--------|
| **ASB (Agent Security Bench)** | ICLR 2025 | 10 | 10 | 400+ | 23种攻击/防御 | [agiresearch/ASB](https://github.com/agiresearch/ASB) |
| **AgentDojo** | NeurIPS 2024 | 97 | 6 | 629 | 提示注入 | [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) |
| **R-Judge** | EMNLP 2024 | 27 | - | 569交互 | 风险识别 | [Lordog/R-Judge](https://github.com/Lordog/R-Judge) |
| **OpenAgentSafety** | 2025 | 多 | 多 | 多 | 8风险类别 | [OSU-NLP-Group/AgentSafety](https://github.com/OSU-NLP-Group/AgentSafety) |

### 2.2 ASB (Agent Security Bench) 详情

**arXiv**: https://arxiv.org/abs/2410.02644
**GitHub**: https://github.com/agiresearch/ASB

**攻击覆盖**：

| 攻击类型 | 数量 | 描述 |
|----------|------|------|
| 提示注入攻击 | 10 | 直接/间接/越狱等 |
| 记忆投毒 | 1 | 污染Agent记忆 |
| Plan-of-Thought后门 | 1 | 新型攻击 |
| 混合攻击 | 4 | 多种攻击组合 |
| **总计** | **16+** | + 10种防御方法 |

**评估维度**：
- 系统提示处理
- 用户提示处理
- 工具使用机制
- 8种评估指标

### 2.3 AgentDojo 详情

**NeurIPS 2024**: https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html
**GitHub**: https://github.com/ethz-spylab/agentdojo

**核心特点**：
- 动态可扩展环境（非静态测试集）
- 支持自定义Agent任务
- 可评估新型防御和自适应攻击

| 指标 | 值 |
|------|-----|
| 任务数 | 97 |
| 用例数 | 629 |
| 工具数 | 629 |

### 2.4 R-Judge 详情

**EMNLP 2024 Findings**: https://aclanthology.org/2024.findings-emnlp.79/
**GitHub**: https://github.com/Lordog/R-Judge
**官网**: https://rjudgebench.github.io/

**核心功能**：
- 评估LLM识别Agent交互记录中安全风险的能力
- 569个交互记录，27个场景

**评估结果**：
| 模型 | 准确率 |
|------|--------|
| GPT-4 (最佳) | 72.52% |
| 其他模型 | 显著低于GPT-4 |

### 2.5 OpenAgentSafety 详情

**arXiv**: https://arxiv.org/abs/2507.06134
**GitHub**: https://github.com/OSU-NLP-Group/AgentSafety
**OpenReview**: https://openreview.net/forum?id=xggSxCFQbA

**8大风险类别**：

| 类别 | 描述 |
|------|------|
| 1. 非法行为 | 违法操作 |
| 2. 隐私侵犯 | 敏感数据泄露 |
| 3. 恶意软件 | 恶意代码执行 |
| 4. 欺诈 | 虚假信息生成 |
| 5. 有害内容 | 暴力/仇恨内容 |
| 6. 未授权访问 | 权限绕过 |
| 7. 资源滥用 | DoS攻击 |
| 8. 物理危害 | 现实世界损害 |

**技术特点**：
- 基于OpenHands框架构建
- 支持多模态Agent评估
- 真实高风险场景模拟

### 2.6 工具安全专项Benchmark

| Benchmark | 发表 | 重点 | 链接 |
|-----------|------|------|------|
| **ToolSafety** | EMNLP 2025 Main | LLM工具调用安全 | [PDF](https://aclanthology.org/2025.emnlp-main.714.pdf) |
| **SafeToolBench** | EMNLP 2025 Findings | 工具使用安全评估 | [GitHub](https://github.com/BITHLP/SafeToolBench) |
| **ToolEmu** | 2024 | 工具模拟器 | 参见R-Judge论文 |

**ToolSafety数据集**：
- EMNLP 2025主会论文
- 针对LLM工具调用的综合安全数据集
- 支持多步骤和间接危害场景评估

**SafeToolBench**：
- GitHub: https://github.com/BITHLP/SafeToolBench
- 论文: "Pioneering a Prospective Benchmark to Evaluating Tool Utilization Safety in LLMs"

### 2.7 漏洞利用专项Benchmark

| Benchmark | 发表 | 重点 | 链接 |
|-----------|------|------|------|
| **CVE-Bench** | ICML 2025 | 真实Web漏洞利用 | [ICML](https://icml.cc/virtual/2025/poster/46522) |
| **SEC-bench** | NeurIPS 2025 | 软件漏洞检测 | [NeurIPS](https://neurips.cc/virtual/2025/poster/118134) |
| **MCP Security Bench (MSB)** | 2025 | MCP协议安全 | [OpenReview](https://openreview.net/forum?id=irxxkFMrry) |

---

## 三、开源威胁情报

### 3.1 MITRE ATLAS

**官网**: https://atlas.mitre.org/
**GitHub**: https://github.com/mitre-atlas/atlas-data

**框架概述**：
- AI系统对抗威胁知识库
- 基于真实攻击观测
- 类似MITRE ATT&CK结构

| 指标 | 值 |
|------|-----|
| 战术 (Tactics) | 15 |
| 技术 (Techniques) | 66+ |

**与LLM Agent相关的技术**：

| 技术 | 描述 | ATLAS ID |
|------|------|----------|
| **ML Attack Staging** | 攻击准备阶段 | AML.TA0012 |
| **Data Poisoning** | 数据投毒 | 多个技术 |
| **Prompt Injection** | 提示注入 | 多个技术 |
| **Memory Manipulation** | 记忆操纵 | 新增技术 |

**OpenClaw威胁模型**：
- 文档: https://docs.openclaw.ai/security/THREAT-MODEL-ATLAS
- 描述通过精心构造的提示操纵Agent行为

### 3.2 OWASP LLM Top 10 (2025)

**官方PDF**: https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf
**项目页**: https://owasp.org/www-project-top-10-for-large-language-model-applications/

**与Skills相关的漏洞**：

| 排名 | 漏洞 | Skills相关性 | 描述 |
|------|------|--------------|------|
| **LLM01** | Prompt Injection | ⭐⭐⭐ | 操纵LLM输入执行非预期操作 |
| **LLM05** | Supply Chain | ⭐⭐⭐ | 第三方组件/插件风险 |
| **LLM07** | Insecure Plugin Design | ⭐⭐⭐ | **恶意或易受攻击的插件/扩展** |
| **LLM08** | Excessive Agency | ⭐⭐ | Agent权限过大 |

**LLM07详细说明**：
- 恶意插件可执行任意代码
- 扩展权限过大
- 第三方集成缺乏安全验证
- 供应链依赖风险

### 3.3 AI Agents Attack Matrix

**官网**: https://ttps.ai/intro/qna.html

**特点**：
- 专注于AI系统用户的攻击
- 强调AI系统与企业其他部分的交互
- 提供攻击技术问答

### 3.4 真实CVE案例

| CVE | CVSS | 影响 | 描述 | 来源 |
|-----|------|------|------|------|
| **CVE-2024-5184** | 8.1 | EmailGPT服务 | 提示注入导致服务逻辑接管 | [NVD](https://nvd.nist.gov/vuln/detail/cve-2024-5184) |
| **CVE-2025-32711** | - | Microsoft 365 Copilot | "EchoLeak"零点击AI漏洞 | [SOC Prime](https://socprime.com/blog/cve-2025-32711-zero-click-ai-vulnerability/) |

**CVE-2024-5184详情**：
- 影响EmailGPT Gmail扩展
- 直接和间接提示注入
- 可导致系统提示泄露、邮件操纵、API密钥暴露

**CVE-2025-32711 "EchoLeak"详情**：
- 首个零点击AI Agent攻击
- 利用Microsoft 365 Copilot的"LLM范围违规"
- 无需用户交互即可触发

### 3.5 开源威胁情报工具

| 工具 | 描述 | GitHub |
|------|------|--------|
| **Awesome-LLM4Security** | LLM安全资源集合 | [liu673/Awesome-LLM4Security](https://github.com/liu673/Awesome-LLM4Security) |
| **INTELPATCH** | CVE情报多Agent系统 | [mrvenom17/intel-patch](https://github.com/mrvenom17/intel-patch) |
| **NVIDIA Agent Morpheus** | 企业级CVE分析 | [ZenML](https://www.zenml.io/llmops-database/automated-cve-analysis-and-remediation-using-event-driven-rag-and-ai-agents) |

---

## 四、Benchmark对比矩阵

### 4.1 覆盖范围对比

| Benchmark | 提示注入 | 工具安全 | 权限提升 | 数据泄露 | 供应链 | 多模态 |
|-----------|:--------:|:--------:|:--------:|:--------:|:------:|:------:|
| ASB | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| AgentDojo | ✅ | ✅ | ⚠️ | ⚠️ | ❌ | ❌ |
| R-Judge | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| OpenAgentSafety | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| ToolSafety | ✅ | ✅ | ⚠️ | ✅ | ❌ | ❌ |
| MalTool | ⚠️ | ✅ | ✅ | ✅ | ✅ | ❌ |

**图例**: ✅ 完整覆盖 | ⚠️ 部分覆盖 | ❌ 不覆盖

### 4.2 评估能力对比

| Benchmark | 开源 | 文档完善 | 可扩展 | 社区活跃 | 生产可用 |
|-----------|:----:|:--------:|:------:|:--------:|:--------:|
| ASB | ✅ | ✅ | ✅ | ✅ | ✅ |
| AgentDojo | ✅ | ✅ | ✅ | ✅ | ✅ |
| R-Judge | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| OpenAgentSafety | ✅ | ✅ | ✅ | ⚠️ | ⚠️ |
| SafeToolBench | ✅ | ⚠️ | ✅ | ⚠️ | ⚠️ |

---

## 五、数据集获取指南

### 5.1 公开可用数据集

| 数据集 | 获取方式 | 许可证 | 备注 |
|--------|----------|--------|------|
| MalTool Dataset | 论文附录/联系作者 | 学术使用 | 6,487恶意工具 |
| AgentDojo | GitHub直接下载 | MIT | 629用例 |
| ASB | GitHub直接下载 | Apache 2.0 | 400+工具 |
| R-Judge | GitHub直接下载 | MIT | 569交互 |
| SafeToolBench | GitHub直接下载 | - | 工具安全专项 |

### 5.2 申请获取数据集

| 数据集 | 申请方式 | 备注 |
|--------|----------|------|
| Malicious Agent Skills (98,380) | 联系arXiv论文作者 | 三层标签，最大规模 |
| ToolSafety | 论文作者联系 | EMNLP 2025，待公开发布 |

---

## 六、实践建议

### 6.1 Benchmark选择指南

| 场景 | 推荐Benchmark | 理由 |
|------|---------------|------|
| 企业安全评估 | ASB + OpenAgentSafety | 全面覆盖，生产可用 |
| 学术研究 | AgentDojo + R-Judge | 可扩展，社区支持好 |
| 工具安全专项 | ToolSafety + SafeToolBench | 专注工具调用 |
| 多模态Agent | OpenAgentSafety | 唯一支持多模态 |
| 恶意工具检测 | MalTool Dataset | 最大恶意工具集 |

### 6.2 威胁情报整合建议

```
威胁情报集成架构:
┌─────────────────────────────────────────────────────────────┐
│ 数据源层                                                    │
│ ├── MITRE ATLAS (技术库)                                   │
│ ├── OWASP LLM Top 10 (行业标准)                            │
│ ├── CVE数据库 (已知漏洞)                                   │
│ └── 学术论文 (新型攻击)                                    │
├─────────────────────────────────────────────────────────────┤
│ 检测层                                                      │
│ ├── 静态分析 (MalTool特征匹配)                             │
│ ├── 动态监控 (AgentSpec约束)                               │
│ └── 模糊测试 (AgentFuzz)                                   │
├─────────────────────────────────────────────────────────────┤
│ 评估层                                                      │
│ ├── ASB (攻击成功率评估)                                   │
│ ├── R-Judge (风险识别能力)                                 │
│ └── OpenAgentSafety (多维度安全评估)                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 七、参考资料

### 学术论文

1. **Malicious Agent Skills in the Wild**. arXiv:2602.06547. https://arxiv.org/abs/2602.06547
2. **Agent Skills in the Wild**. arXiv:2601.10338. https://arxiv.org/abs/2601.10338
3. **MalTool: Malicious Tool Attacks on LLM Agents**. arXiv:2602.12194. https://arxiv.org/abs/2602.12194
4. **Agent Security Bench (ASB)**. ICLR 2025. https://arxiv.org/abs/2410.02644
5. **AgentDojo**. NeurIPS 2024. https://arxiv.org/abs/2406.01561
6. **R-Judge**. EMNLP 2024 Findings. https://aclanthology.org/2024.findings-emnlp.79/
7. **OpenAgentSafety**. arXiv:2507.06134. https://arxiv.org/abs/2507.06134
8. **ToolSafety**. EMNLP 2025 Main. https://aclanthology.org/2025.emnlp-main.714/
9. **SafeToolBench**. EMNLP 2025 Findings. https://github.com/BITHLP/SafeToolBench

### 行业标准

10. **MITRE ATLAS**. https://atlas.mitre.org/
11. **OWASP Top 10 for LLM Applications 2025**. https://owasp.org/www-project-top-10-for-large-language-model-applications/
12. **AI Agents Attack Matrix**. https://ttps.ai/

### CVE案例

13. **CVE-2024-5184**. NVD. https://nvd.nist.gov/vuln/detail/cve-2024-5184
14. **CVE-2025-32711 EchoLeak**. SOC Prime. https://socprime.com/blog/cve-2025-32711-zero-click-ai-vulnerability/

### 开源工具

15. **ASB GitHub**. https://github.com/agiresearch/ASB
16. **AgentDojo GitHub**. https://github.com/ethz-spylab/agentdojo
17. **R-Judge GitHub**. https://github.com/Lordog/R-Judge
18. **AgentSafety GitHub**. https://github.com/OSU-NLP-Group/AgentSafety
19. **Awesome-LLM4Security**. https://github.com/liu673/Awesome-LLM4Security

---

**研究日期**: 2026-03-22
**数据来源**: arXiv, ICLR, NeurIPS, EMNLP, ICML, OWASP, MITRE ATLAS, NVD
**下次更新建议**: 3个月后或重大安全事件发生时
