# 研究会话元数据

## 会话信息

| 属性 | 值 |
|------|-----|
| **会话ID** | 20260322_llm_rule_extraction |
| **研究日期** | 2026-03-22 |
| **主主题** | LLM/提示词工程/Agent技术提取静态检测规则 |
| **核心问题** | 如何从恶意Skills样本和威胁情报中自动提取静态检测规则 |

## 研究范围

- **包含**: LLM恶意代码分析、规则自动生成、Agent威胁情报处理、提示词工程安全应用
- **排除**: 非规则生成的LLM应用、纯人工规则编写方法

## 子主题拆解

| 子主题 | 研究者 | 输出文件 | 状态 |
|--------|--------|----------|------|
| LLM恶意代码分析与规则生成 | Agent-1 | subtopic_1_llm_malware_analysis.md | ✅ 完成 |
| Agent辅助威胁情报处理 | Agent-2 | subtopic_2_agent_threat_intel.md | ✅ 完成 |
| 提示词工程安全应用 | Agent-3 | subtopic_3_prompt_engineering.md | ✅ 完成 |

## 输出文件

```
docs/research-sessions/20260322_llm_rule_extraction/
├── session_metadata.md                    # 本文件
├── subtopic_1_llm_malware_analysis.md     # LLM恶意代码分析研究笔记
├── subtopic_2_agent_threat_intel.md       # Agent威胁情报处理研究笔记
├── subtopic_3_prompt_engineering.md       # 提示词工程研究笔记
└── synthesis_llm_rule_extraction.md       # 最终综合报告
```

## 预期成果

1. LLM分析恶意代码的方法论
2. 自动生成YARA/Semgrep规则的技术方案
3. Agent处理威胁情报的架构
4. 可复用的提示词模板
5. 开源项目/GitHub实现清单

---

**创建时间**: 2026-03-22
