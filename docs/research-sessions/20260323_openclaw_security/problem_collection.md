# 问题收集表格 - OpenClaw 安全性调研（已完成）

## 核心研究问题
OpenClaw 框架存在哪些安全性问题？如何识别、分类和防御相关威胁？

## 范围边界
- 包含: 威胁模型、攻击路径、风险分类、安全检测、安全防护
- 排除: OpenClaw 的功能性开发、非安全相关的性能优化

## 问题收集表（已填充）

| ID | 研究问题 | 子主题 | 优先级 | 来源/背景 | 发现 | 状态 | 备注 |
|----|----------|--------|--------|-----------|------|--------|------|
| RQ-001 | OpenClaw 的核心架构是什么？有哪些信任边界？ | 威胁模型 | 高 | 架构分析 | Gateway + Pi Agent Runtime + Skills Platform；4 层信任边界：输入验证 → 认知/执行 → 沙箱隔离 → 系统访问 | 已解答 | 基于 MAESTRO 七层框架 |
| RQ-002 | Skills 执行时的安全边界在哪里？ | 威胁模型 | 高 | 执行模型 | 边界3 沙箱隔离边界：Docker 容器（sandbox.mode: all/non-main）；存在 Elevated 工具逃逸风险 | 已解答 | 推荐使用 all 模式 |
| RQ-003 | 已知的 OpenClaw/Claw 安全漏洞有哪些？ | 攻击路径 | 高 | CVE/Issue | GHSA-6c9j-x93c-rw6j（信息泄露）、Belgium CCB Advisory（1-Click RCE）、CVE-2025-4609（沙箱逃逸）、CVE-2026-25253（ClawJacked） | 已解答 | 9 个 CVE 已分配给 ClawHub 活动 |
| RQ-004 | 恶意 Skills 可能的攻击向量是什么？ | 攻击路径 | 高 | 攻击分析 | 11 种：间接提示词注入、供应链攻击、沙箱逃逸（严重）；直接注入、工具链滥用、权限提升、数据泄露（高） | 已解答 | 36% Skills 存在缺陷 |
| RQ-005 | 如何对 OpenClaw 的风险进行分类？ | 风险分类 | 中 | 风险评估 | OWASP Top 10 for LLMs 2025（LLM01-LLM10）；MITRE CWE（1426/1427/1434）；MITRE ATLAS（15 战术、66 技术） | 已解答 | 提示注入 LLM01 为首要威胁 |
| RQ-006 | 有哪些静态检测方法可用于 Skills 安全扫描？ | 安全检测 | 高 | 检测技术 | NVIDIA garak（LLM 漏洞）、Agentic Radar（工作流）、ClawGuard（Skills）、MEDUSA（76 分析器/7300+ 规则） | 已解答 | 静态分析无法理解语义意图 |
| RQ-007 | 动态检测/沙箱执行方案有哪些？ | 安全检测 | 高 | 沙箱技术 | Firecracker（MicroVM，最强）> gVisor（用户态内核）> Docker（Namespace）；OpenClaw 支持 off/non-main/all 三级 | 已解答 | 推荐生产用 Firecracker |
| RQ-008 | 现有的恶意 Skills 检测技术是什么？ | 安全检测 | 中 | 威胁检测 | SKILL.md 分析、供应链验证、LLM 意图分析（AgentVet）、形式化验证；ClawHavoc 签名检测 | 已解答 | 需要 LLM 辅助的意图分析 |
| RQ-009 | OpenClaw 提供了哪些内置安全机制？ | 安全防护 | 高 | 内置防护 | 个人助理安全模型、无 MCP 支持（刻意）、Security Policy 页面、Skills Registry；局限：无权限继承、全有或全无权限 | 已解答 | 企业部署需额外加固 |
| RQ-010 | 业界有哪些类似的 Agent 框架安全最佳实践？ | 安全防护 | 中 | 最佳实践 | 三层纵深防御（基础→标准→高级）；容器化、网络隔离、凭证隔离、工具白名单、人工审批环 | 已解答 | 已有成熟加固方案 |
| RQ-011 | LLM Agent 安全的学术研究现状如何？ | 安全防护 | 中 | 学术研究 | Meta LlamaFirewall（开源防护栏）、AGRail（自适应防护）、SAGA（治理架构）；OWASP Agentic AI Top 10 | 已解答 | 代理安全成为独立研究领域 |
| RQ-012 | 输入验证和输出过滤的推荐方案？ | 安全防护 | 高 | 防护技术 | 输入：提示注入检测、关注点分离、上下文白名单；输出：结构化验证、风险评分、外部安全层、人工审批环 | 已解答 | Human-in-the-Loop 是必要保护 |

## 关键统计数据

| 指标 | 数值 | 来源 |
|------|------|------|
| 存在安全缺陷的 Skills | **36%** | Snyk ToxicSkills |
| 恶意 Skills 数量 | **1,184+** | Snyk |
| 暴露实例数量 | **135,000+** | Snyk |
| 已分配 CVE 数量 | **9 个** | Snyk |
| 数据泄露攻击成功率 | **85%** | arXiv 研究 |
| 提示注入在 LLM 漏洞中占比 | **73%+** | OWASP |

## 研究完成状态

| 子主题 | 状态 | 输出文件 |
|--------|------|----------|
| 威胁模型与架构安全 | ✅ 已完成 | subtopic_1_threat_model.md |
| 攻击路径与风险分类 | ✅ 已完成 | subtopic_2_attack_paths.md |
| 安全检测方法 | ✅ 已完成 | subtopic_3_detection_methods.md |
| 安全防护机制 | ✅ 已完成 | subtopic_4_defense_mechanisms.md |
| 综合报告 | ✅ 已完成 | synthesis_openclaw_security.md |

---

*研究日期: 2026-03-23*
*研究方法: 并行子Agent调研（4 个子主题）*
