# Agent Harness 开源项目研究

## 执行摘要
GitHub 上 AI Agent 生态系统呈现高度活跃状态，主要分为五大类别：Multi-Agent 框架、Agent Evaluation/Testing 工具、Agent Sandbox/Runtime 环境、Agent Harness 基础设施和 Agent Platform 平台。LangChain/LangGraph、AutoGen、CrewAI 是当前最流行的三大框架，AutoGPT 以 182,000+ stars 成为历史上增长最快的开源项目之一。E2B 是 Agent Sandbox 领域的领导者，而 AgentBench 是最早的综合 Agent 评估基准。

---

## 核心项目

### Multi-Agent 框架 (Top Tier)

| 项目名 | Stars | 描述 | 主要特性 | 链接 |
|--------|-------|------|----------|------|
| **AutoGPT** | 182,000+ | 自主 AI Agent 平台 | 自主任务执行、目标驱动、100天达到100k stars | [github.com/significant-gravitas/autogpt](https://github.com/significant-gravitas/autogpt) |
| **LangChain** | 122,850+ | LLM 应用开发框架 | 丰富的集成、链式调用、成熟生态 | [github.com/langchain-ai/langchain](https://github.com/langchain-ai/langchain) |
| **LangGraph** | 24,800+ | 状态化多 Agent 编排 | 图抽象层、确定性工作流、27,100月搜索量 | [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) |
| **MetaGPT** | 61,919+ | 软件开发多 Agent | PRD→设计→代码→仓库、角色扮演、结构化流程 | [github.com/geekan/MetaGPT](https://github.com/geekan/MetaGPT) |
| **AutoGen** | 52,927+ | 微软多 Agent 框架 | 对话模式、代码生成执行、企业集成 | [github.com/microsoft/autogen](https://github.com/microsoft/autogen) |
| **CrewAI** | 35,000+ | 角色协作 Agent 框架 | Crew 协作、角色定义、14,800月搜索量 | [github.com/crewaiinc/crewAI](https://github.com/crewaiinc/crewAI) |
| **Dify** | 100,000+ | LLM 应用开发平台 | RAG 管道、Agent 能力、可视化界面、生产部署 | [github.com/langgenius/dify](https://github.com/langgenius/dify) |
| **CAMEL** | 10,000+ | 角色扮演多 Agent | 首个多 Agent 通信框架、Scaling Laws 研究 | [github.com/camel-ai/camel](https://github.com/camel-ai/camel) |
| **BabyAGI** | - | 任务管理 Agent | 简单框架、AI 任务管理、最小化原型 | [github.com/yoheinakajima/babyagi](https://github.com/yoheinakajima/babyagi) |

### Agent Harness & Infrastructure

| 项目名 | 描述 | 主要特性 | 链接 |
|--------|------|----------|------|
| **DeerFlow** | SuperAgent Harness | 基于 LangGraph/LangChain、完全可扩展、电池包含 | [github.com/bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| **Langroid** | 多 Agent 编程框架 | 轻量、可扩展、CMU/UW-Madison 研究 | [github.com/langroid/langroid](https://github.com/langroid/langroid) |
| **Agent Harness** | 生产级 Harness | OpenAI/Anthropic SDK 热切换、统一工具注册 | [github.com/haasonsaas/agent-harness](https://github.com/haasonsaas/agent-harness) |
| **OpenAI Swarm** | 教育性多 Agent 框架 | 轻量编排、高度可控、易于测试 | [github.com/openai/swarm](https://github.com/openai/swarm) |
| **OpenAI Agents SDK** | 生产级 Agent SDK | Swarm 的生产升级版、少量抽象 | [openai.github.io/openai-agents-python](https://openai.github.io/openai-agents-python/) |

### Agent Evaluation & Testing

| 项目名 | 描述 | 主要特性 | 链接 |
|--------|------|----------|------|
| **AgentBench** | LLM-as-Agent 基准 | 8 个环境、ICLR 2024、首个综合基准 | [github.com/THUDM/AgentBench](https://github.com/THUDM/AgentBench) |
| **HAL-Harness** | Holistic Agent Leaderboard | 标准化评估、可复现、多基准 | [github.com/princeton-pli/hal-harness](https://github.com/princeton-pli/hal-harness) |
| **DeepEval** | LLM 评估框架 | Pytest 风格、单元测试、开源 | [github.com/confident-ai/deepeval](https://github.com/confident-ai/deepeval) |
| **OpenAI Evals** | OpenAI 官方评估框架 | 现有 eval 注册表、LLM 系统 | [github.com/openai/evals](https://github.com/openai/evals) |
| **AgentEvals** | Agent 轨迹评估 | LangChain 出品、Agent 性能评估 | [github.com/langchain-ai/agentevals](https://github.com/langchain-ai/agentevals) |
| **LM Evaluation Harness** | 生成式 LM 评估 | EleutherAI、多任务评估 | [github.com/EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) |
| **Strands Agents Evals** | Agent 评估框架 | 简单输出验证到复杂多 Agent 交互 | [github.com/strands-agents/evals](https://github.com/strands-agents/evals) |

### Agent Sandbox & Runtime

| 项目名 | 描述 | 主要特性 | 链接 |
|--------|------|----------|------|
| **E2B** | 企业级 Agent 云沙箱 | 隔离环境、Linux 兼容、毫秒级启动、MCP 集成 | [e2b.dev](https://e2b.dev/) |
| **AIO Sandbox** | 一体化 Agent 沙箱 | Browser+Shell+File+MCP+VSCode、Docker 容器 | [github.com/agent-infra/sandbox](https://github.com/agent-infra/sandbox) |
| **Agent Sandbox** | E2B 兼容运行时 | 企业级、云原生、安全执行 LLM 代码 | [github.com/agent-sandbox/agent-sandbox](https://github.com/agent-sandbox/agent-sandbox) |
| **K8s Agent Sandbox** | K8s SIG 项目 | 隔离有状态单例工作负载、K8s 环境 | [github.com/kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) |
| **Agent Sandbox ZSH** | Docker 脚本方案 | 可重用镜像、临时容器、项目目录隔离 | [github.com/cdaein/agent-sandbox-zsh](https://github.com/cdaein/agent-sandbox-zsh) |
| **Novita AI Sandbox** | E2B 兼容运行时 | <200ms 启动、浏览器访问、按秒计费 | [novita.ai/sandbox](https://novita.ai/sandbox) |

### Agent Platform

| 项目名 | 描述 | 主要特性 | 链接 |
|--------|------|----------|------|
| **SuperAGI** | 开源自主 Agent 平台 | MIT 许可、开发者优先、最小监督 | [github.com/TransformerOptimus/SuperAGI](https://github.com/TransformerOptimus/SuperAGI) |
| **AgentGPT** | 自主 Agent 部署 | 目标驱动、自定义 AI、Reworkd | [github.com/reworkd/AgentGPT](https://github.com/reworkd/AgentGPT) |
| **GPT Researcher** | 研究型 Agent | 在线综合研究、GPT 驱动 | [github.com/assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher) |

---

## 项目分类

### 1. Multi-Agent 框架
**用途**: 构建多个协作 Agent 系统

| 类别 | 框架 | 最佳场景 |
|------|------|----------|
| **图编排型** | LangGraph, DeerFlow | 复杂生产级应用、确定性工作流 |
| **角色协作型** | CrewAI, CAMEL, MetaGPT | 团队协作、角色扮演、软件开发 |
| **对话驱动型** | AutoGen, OpenAI Swarm | 研究对话模式、多 Agent 通信 |
| **目标驱动型** | AutoGPT, BabyAGI, AgentGPT | 自主任务执行、最小监督 |
| **一体化平台** | Dify, LangChain | LLM 应用开发、快速原型 |

### 2. Agent Harness 基础设施
**用途**: 提供标准化的 Agent 运行和管理基础设施

| 类别 | 项目 | 特点 |
|------|------|------|
| **生产级** | Agent Harness, OpenAI Agents SDK | SDK 切换、统一 API、工具注册 |
| **教育性** | OpenAI Swarm | 轻量、可测试、高度可控 |
| **研究型** | Langroid, DeerFlow | 可扩展、电池包含 |

### 3. Agent Testing/Evaluation
**用途**: 评估 Agent 性能和行为

| 类别 | 框架 | 评估维度 |
|------|------|----------|
| **基准测试** | AgentBench, HAL-Harness | 多环境、标准化、可复现 |
| **单元测试** | DeepEval, OpenAI Evals | Pytest 风格、输出验证 |
| **轨迹评估** | AgentEvals, Strands Evals | Agent 轨迹、性能分析 |
| **模型评估** | LM Evaluation Harness | 生成式 LM、多任务 |

### 4. Agent Sandbox/Runtime
**用途**: 安全隔离的 Agent 执行环境

| 类别 | 项目 | 技术栈 |
|------|------|--------|
| **云端托管** | E2B, Novita AI Sandbox | 云原生、毫秒级启动 |
| **Docker 容器** | AIO Sandbox, Agent Sandbox ZSH | 本地开发、可移植 |
| **K8s 原生** | K8s Agent Sandbox | 企业级、K8s 集成 |
| **兼容 E2B** | Agent Sandbox, Novita | API 兼容、可迁移 |

### 5. Agent Platform
**用途**: 端到端的 Agent 开发和部署平台

| 平台 | 特点 | 适用场景 |
|------|------|----------|
| **Dify** | 可视化界面、RAG、生产部署 | 企业级 LLM 应用 |
| **SuperAGI** | MIT 许可、开发者优先 | 自主 Agent 快速开发 |
| **AgentGPT** | 目标驱动、自定义配置 | 演示和原型 |

---

## 架构分析

### 框架架构对比

| 框架 | 架构模式 | 状态管理 | 多 Agent 协作 | 学习曲线 | 生产就绪 |
|------|----------|----------|---------------|----------|----------|
| **LangGraph** | 图抽象 | 内置状态机 | 高 | 中等 | 高 |
| **AutoGen** | 对话驱动 | 会话状态 | 高 | 低 | 中等 |
| **CrewAI** | 角色协作 | 任务队列 | 高 | 低 | 高 |
| **MetaGPT** | 流水线 | 结构化数据 | 高 | 中等 | 高 |
| **OpenAI Swarm** | 手递手 | 无状态 | 中 | 低 | 低(教育性) |
| **Langroid** | Actor 模型 | 消息传递 | 高 | 中等 | 中等 |

### Sandbox 架构对比

| 项目 | 隔离级别 | 启动时间 | 持久化 | 浏览器支持 | 定价模型 |
|------|----------|----------|--------|------------|----------|
| **E2B** | VM 级别 | <200ms | 1-24h | 支持 | 按秒计费 |
| **AIO Sandbox** | Docker | ~1s | 可配置 | 内置 VSCode | 自托管 |
| **K8s Sandbox** | Pod 级别 | 秒级 | K8s PV | 可扩展 | K8s 成本 |
| **Docker 方案** | Container | ~1s | 卷挂载 | 需配置 | 基础设施 |

### 评估框架对比

| 框架 | 评估类型 | 基准覆盖 | 可扩展性 | 集成性 |
|------|----------|----------|----------|--------|
| **AgentBench** | 综合基准 | 8 环境 | 中等 | 低 |
| **DeepEval** | 单元测试 | 自定义 | 高 | 高 |
| **OpenAI Evals** | LLM 评估 | 注册表 | 高 | OpenAI |
| **AgentEvals** | 轨迹评估 | Agent 特定 | 高 | LangChain |

---

## 推荐

### 按使用场景推荐

#### 1. 企业级生产应用
**推荐**: LangGraph + Dify + E2B
- **理由**: LangGraph 提供确定性工作流，Dify 提供可视化管理和生产部署，E2B 提供安全隔离
- **适用**: 金融、医疗、企业级应用

#### 2. 快速原型开发
**推荐**: CrewAI + AutoGen
- **理由**: 低学习曲线，快速搭建多 Agent 系统
- **适用**: POC、MVP、研究项目

#### 3. 软件开发自动化
**推荐**: MetaGPT + OpenAI Agents SDK
- **理由**: 专门为软件开发生命周期设计，结构化流程
- **适用**: 代码生成、项目管理、DevOps

#### 4. 研究和实验
**推荐**: OpenAI Swarm + CAMEL + AgentBench
- **理由**: 教育性框架，易于理解和修改，完善的评估
- **适用**: 学术研究、算法实验

#### 5. 自主任务执行
**推荐**: AutoGPT + SuperAGI
- **理由**: 目标驱动，最小监督需求
- **适用**: 自动化任务、数据收集、监控

#### 6. 安全敏感环境
**推荐**: K8s Agent Sandbox + 私有化 E2B
- **理由**: 企业级隔离，K8s 原生，完全控制
- **适用**: 金融、政府、高安全要求

### 按团队规模推荐

| 团队规模 | 框架推荐 | 平台推荐 | 沙箱推荐 |
|----------|----------|----------|----------|
| **1-5 人** | CrewAI, AutoGen | AgentGPT | AIO Sandbox |
| **5-20 人** | LangGraph, MetaGPT | Dify | E2B |
| **20+ 人** | LangGraph + LangChain | Dify + 自建 | K8s Sandbox |

### 按技术栈推荐

| 技术栈 | 框架 | 理由 |
|--------|------|------|
| **Python 优先** | LangGraph, AutoGen, CrewAI | 原生 Python，生态丰富 |
| **TypeScript/JS** | LangChain.js, OpenAI Agents SDK | JS/TS 原生支持 |
| **Microsoft 生态** | AutoGen, Semantic Kernel | Azure 集成，企业支持 |
| **云原生** | DeerFlow, K8s Sandbox | K8s 原生，容器化 |

---

## 开放性问题与研究空白

### 1. 标准化缺失
- **问题**: 缺乏统一的 Agent 接口标准和评估指标
- **影响**: 框架间互操作性差，评估结果难以比较
- **研究方向**: Agent 协议标准、评估基准统一

### 2. 安全性挑战
- **问题**: Agent 自主性与安全性的平衡
- **影响**: 生产环境中的风险控制
- **研究方向**: 安全约束、审计日志、权限管理

### 3. 可扩展性瓶颈
- **问题**: 大规模 Agent 系统的性能和协调
- **影响**: 企业级部署的挑战
- **研究方向**: 分布式 Agent、联邦学习

### 4. 评估复杂性
- **问题**: Agent 行为的复杂性和不可预测性
- **影响**: 评估结果的不确定性
- **研究方向**: 形式化验证、对抗测试

---

## 关键数据点

| 指标 | 数值 | 来源 |
|------|------|------|
| AutoGPT Stars | 182,000+ | GitHub 2026 |
| LangGraph 月搜索量 | 27,100 | Langfuse 2025 |
| CrewAI 月搜索量 | 14,800 | Langfuse 2025 |
| E2B 启动时间 | <200ms | E2B 官方 |
| AgentBench 环境 | 8 个 | ICLR 2024 |
| Dify Stars | 100,000+ | GitHub 2026 |

---

## 参考链接

### 官方仓库
- [LangChain](https://github.com/langchain-ai/langchain)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [AutoGen](https://github.com/microsoft/autogen)
- [CrewAI](https://github.com/crewaiinc/crewAI)
- [MetaGPT](https://github.com/geekan/MetaGPT)
- [AutoGPT](https://github.com/significant-gravitas/autogpt)
- [Dify](https://github.com/langgenius/dify)
- [OpenAI Swarm](https://github.com/openai/swarm)
- [E2B](https://e2b.dev/)
- [AgentBench](https://github.com/THUDM/AgentBench)

### 精选列表
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents)
- [Awesome LLM Agents](https://github.com/kaushikb11/awesome-llm-agents)
- [AI Agent Frameworks Ranking](https://ossinsight.io/collections/ai-agent-frameworks)

### 对比文章
- [Turing - AI Agent Frameworks](https://www.turing.com/resources/ai-agent-frameworks)
- [XPay.sh - 40+ Frameworks Comparison](https://www.xpay.sh/resources/agentic-frameworks/)
- [Langfuse - AI Agent Comparison](https://langfuse.com/blog/2025-03-19-ai-agent-comparison)
- [知乎 - AI Agent 框架对比](https://zhuanlan.zhihu.com/p/1942991087993062864)

### 学术资源
- [AgentBench - ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e9df36b21ff4ee211a8b71ee8b7e9f57-Abstract-Conference.html)
- [arXiv - AgentBench](https://arxiv.org/html/2308.03688v3)
