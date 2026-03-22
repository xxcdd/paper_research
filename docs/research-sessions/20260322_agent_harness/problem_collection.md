# Agent Harness 研究问题收集表

## 会话信息
- **主题**: Agent Harness
- **日期**: 2026-03-22
- **子主题**: 学术论文, GitHub开源, 设计模式
- **状态**: ✅ 已完成

---

## 问题收集表格（已填写）

| ID | 研究问题 | 子主题 | 优先级 | 来源/背景 | 发现 | 状态 | 备注 |
|----|----------|--------|--------|-----------|------|------|------|
| RQ-001 | 什么是 Agent Harness？它的核心定义和范围是什么？ | 定义 | 高 | 初始范围界定 | 运行时协调层，将无状态 LLM 转化为有状态 Agent，包含工具调度、上下文管理、安全强制、会话持久化四大功能 | ✅ 已解答 | "The harness is the orchestration infrastructure that turns a stateless LLM into a stateful agent." |
| RQ-002 | 有哪些主流的 Agent Harness 开源框架？ | GitHub | 高 | 技术选型 | AutoGPT (182K stars), LangGraph (24K), AutoGen (52K), CrewAI (35K), Dify (100K), MetaGPT (61K) 等 30+ 个框架 | ✅ 已解答 | 按场景推荐：企业级→LangGraph+Dify+E2B |
| RQ-003 | Agent Harness 的核心设计模式有哪些？ | 设计模式 | 高 | 架构设计 | 5 大编排模式：顺序、并发、群聊、移交、嵌套。关键原则：确定性编排优于运行时检查 | ✅ 已解答 | 参考微软 Azure Architecture Center |
| RQ-004 | 如何评估和测试 AI Agent？ | 学术论文 | 高 | 方法论 | AgentBench (ICLR 2024), OSWorld (NeurIPS 2024), ToolBench (ICLR 2024), InterCode (NeurIPS 2023) 等 20+ 基准 | ✅ 已解答 | OSWorld 性能差距：12.24% vs 72.36% 人类 |
| RQ-005 | Agent Harness 的安全考虑有哪些？ | 设计模式 | 高 | 安全设计 | 4 层安全架构：L1工具模式过滤、L2运行时Guardrails、L3沙盒隔离、L4权限控制 | ✅ 已解答 | 关键原则：通过工具模式过滤而非权限检查 |
| RQ-006 | Agent sandbox/沙盒的最佳实践是什么？ | GitHub/论文 | 中 | 安全隔离 | E2B (<200ms 启动), Docker 隔离, K8s 原生。CIBER、HAICOSYSTEM 提供安全评估 | ✅ 已解答 | 识别 30+ 类 AI 代理系统安全缺陷 |
| RQ-007 | 工业界（OpenAI、Anthropic、Google）如何实现 Agent Harness？ | 设计模式 | 中 | 工业案例 | OpenAI Agents SDK, Anthropic Claude Constitution (95% 阻断越狱), Google ADK | ✅ 已解答 | 各家都采用分层防御架构 |
| RQ-008 | Agent Harness 与传统测试框架的区别是什么？ | 对比 | 中 | 理解背景 | 支持多轮交互、工具调用、状态管理、轨迹评估、执行式评估 | ✅ 已解答 | 传统测试缺乏交互性和状态管理 |
| RQ-009 | Multi-agent 系统如何使用 Harness？ | GitHub | 中 | 扩展场景 | 图抽象 (LangGraph)、对话驱动 (AutoGen)、角色协作 (CrewAI)、角色扮演 (MetaGPT) | ✅ 已解答 | 建议：群聊编排限制 3 个或更少代理 |
| RQ-010 | Agent Harness 的未来发展趋势是什么？ | 综合 | 低 | 战略规划 | Harness Engineering 成为核心范式、标准化、安全优先、多模态支持 | ✅ 已解答 | "提示词工程、上下文工程都过时了，现在是 Harness Engineering 的时代" |

---

## 关键数据点汇总

| 指标 | 数值 | 来源 |
|------|------|------|
| AutoGPT Stars | 182,000+ | GitHub 2026 |
| Dify Stars | 100,000+ | GitHub 2026 |
| AgentBench 环境 | 8 个 | ICLR 2024 |
| OSWorld 任务 | 369 个 | NeurIPS 2024 |
| OSWorld SOTA vs 人类 | 12.24% vs 72.36% | NeurIPS 2024 |
| ToolBench APIs | 16,464 个 | ICLR 2024 |
| E2B 启动时间 | <200ms | E2B 官方 |
| 安全缺陷类别 | 30+ 类 | arXiv 2024 |

---

## 研究输出文件

| 文件 | 描述 | 大小 |
|------|------|------|
| `subtopic_1_papers.md` | 学术论文研究 | 18KB |
| `subtopic_2_github.md` | GitHub 开源项目 | 14KB |
| `subtopic_3_design_patterns.md` | 设计模式与最佳实践 | 34KB |
| `synthesis_agent_harness.md` | 综合报告 | 15KB |
| `problem_collection.md` | 本文件 | 4KB |

---

## 状态说明
- ✅ 已解答: 已找到完整答案
- 进行中: 正在研究
- 部分: 部分解答，需要进一步研究
