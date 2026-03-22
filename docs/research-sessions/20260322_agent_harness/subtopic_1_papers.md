# Agent Harness 学术论文研究

## 执行摘要

本报告系统调研了Agent Harness、评估框架、测试环境和沙盒相关的学术论文。研究发现,Agent Harness作为一个新兴概念正在形成完整的生态系统,包括综合性评估基准(如AgentBench、OSWorld、AgentBoard)、工具使用评估框架(如ToolBench/ToolLLM)、安全沙盒环境(如HAICOSYSTEM、CIBER)以及系统化的评估分类法。当前最佳模型在复杂任务上的表现仍远低于人类水平(OSWorld上仅12.24% vs 人类72.36%),显示该领域仍有巨大发展空间。

---

## 关键论文

### 综合性评估基准

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **AgentBench: Evaluating LLMs as Agents** | 2024 | ICLR 2024 | 首个多维度Agent评估基准,包含8个不同环境 | 高 | [arXiv:2308.03688](https://arxiv.org/abs/2308.03688) |
| **OSWorld: Benchmarking Multimodal Agents** | 2024 | NeurIPS 2024 | 首个可扩展的真实计算机环境,支持369个任务 | 高 | [arXiv:2404.07972](https://arxiv.org/abs/2404.07972) |
| **AgentBoard: Analytical Evaluation Board of Multi-turn LLM Agents** | 2024 | NeurIPS 2024 | 多轮交互分析评估框架,9个多样化任务 | 高 | [arXiv:2401.13178](https://arxiv.org/abs/2401.13178) |
| **GAIA: A Benchmark for General AI Assistants** | 2023 | Meta AI | 通用AI助手基准,测试推理、多模态、工具使用 | 高 | [arXiv:2311.12983](https://arxiv.org/abs/2311.12983) |

### 工具使用与API评估

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs** | 2024 | ICLR 2024 Spotlight | 16,464个真实API,ToolBench数据集,ToolEval评估器 | 高 | [arXiv:2307.16789](https://arxiv.org/abs/2307.16789) |
| **API-Bank** | 2023 | - | 53个API工具,264个注释对话,568个API调用 | 中 | [论文链接](https://docs.feishu.cn/v/wiki/NG1ZwvOv0iuKXHkuzW0c67EZnag/a6) |
| **τ-bench: Benchmark for Tool-Agent-User Interaction** | 2024 | arXiv | 工具-代理-用户交互基准 | 中 | [arXiv:2406.12045](https://arxiv.org/abs/2406.12045) |

### 沙盒与安全评估

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **An Ecosystem for Sandboxing Safety Risks in Human-AI Interactions (HAICOSYSTEM)** | 2024 | arXiv | 模块化沙盒环境,多轮人机交互安全评估 | 高 | [arXiv:2409.16427](https://arxiv.org/abs/2409.16427) |
| **Identifying the Risks of LM Agents with an LM-Emulated Sandbox** | 2023 | arXiv | LM代理风险量化分析,识别严重失败模式 | 高 | [arXiv:2309.15817](https://arxiv.org/abs/2309.15817) |
| **CIBER: Security Evaluation of Code Interpreter-based LLM Agents** | 2024 | arXiv | 动态攻击生成,Docker隔离沙盒,状态评估 | 高 | [arXiv:2602.19547](https://arxiv.org/html/2602.19547v1) |
| **AgentSims: An Open-Source Sandbox for Large Language Model Evaluation** | 2023 | arXiv | 易用基础设施,跨学科LLM代理能力测试 | 中 | [arXiv:2308.04026](https://arxiv.org/abs/2308.04026) |
| **Quantifying Frontier LLM Capabilities for Container Sandbox Escape** | 2024 | arXiv | 记录30+类AI代理系统安全缺陷 | 高 | [arXiv:2603.02277](https://arxiv.org/abs/2603.02277) |

### 安全与红队测试

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **SafeSearch: Automated Red-Teaming for LLM-Based Search Agents** | 2024 | arXiv | LLM搜索代理自动化红队测试 | 中 | [arXiv:2509.23694](https://arxiv.org/abs/2509.23694v1/) |
| **SAGE: A Generic Framework for LLM Safety Evaluation** | 2025 | EMNLP 2025 | 动态对话评估,系统感知用户模型 | 中 | [ACL Anthology](https://aclanthology.org/2025.emnlp-industry.2.pdf) |
| **Agentic AI Security: Threats, Defenses, Evaluation** | 2024 | arXiv | 威胁分类、基准、防御策略综合调研 | 高 | [arXiv:2510.23883](https://arxiv.org/html/2510.23883v1) |

### 代码执行与编程评估

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **InterCode: Standardizing and Benchmarking Interactive Coding** | 2023 | NeurIPS 2023 | 交互式代码环境,Docker驱动,多轮反馈 | 高 | [arXiv:2306.14898](https://arxiv.org/abs/2306.14898) |
| **SWE-agent: Agent-Computer Interfaces for Software Engineering** | 2024 | - | GitHub issue自动修复,ReAct架构 | 高 | [GitHub](https://github.com/princeton-nlp/SWE-agent) |

### 记忆与长期规划评估

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **MemoryAgentBench: Evaluating Memory in LLM Agents** | 2024 | arXiv | 四大核心能力:检索、学习、长期理解、适应 | 中 | [arXiv:2507.05257](https://arxiv.org/abs/2507.05257) |
| **LOCOMO: Evaluating Very Long-Term Conversational Memory** | 2024 | ACL 2024 | 超长期对话记忆评估 | 中 | [ACL Anthology](https://aclanthology.org/2024.acl-long.747.pdf) |
| **Evo-Memory: Streaming Benchmark for Self-Evolving Memory** | 2024 | arXiv | 自演化记忆流式基准 | 中 | [arXiv:2511.20857](https://arxiv.org/html/2511.20857v1) |

### 系统化调研与分类法

| 论文 | 年份 | 会议 | 关键贡献 | 相关性 | 链接 |
|------|------|------|----------|--------|------|
| **Evaluation and Benchmarking of LLM Agents: A Survey** | 2024 | KDD 2025 Tutorial | 二维分类法,系统化评估框架 | 高 | [arXiv:2507.21504](https://arxiv.org/html/2507.21504v1) |
| **Large Language Model Agent: A Survey on Methodology** | 2024 | arXiv | 方法论中心分类法,架构基础与协作机制 | 中 | [arXiv:2503.21460](https://arxiv.org/abs/2503.21460) |

---

## 详细发现

### 主题1: Agent Harness概念演进

**发现:**
Agent Harness作为AI智能体时代的新型工程范式正在快速形成,其核心是为Agent构建可靠的运行时环境、测试框架和安全沙盒,而非单纯优化模型本身。

**支持证据:**
- [知乎专栏:AI Agent强大的关键](https://zhuanlan.zhihu.com/p/2015706753103308732)指出Harness包括测试框架、规则系统和沙盒环境
- [53AI深度分析](https://www.53ai.com/news/LargeLanguageModel/2026031979806.html)讨论了Agent Harness/框架的竞争壁垒
- [BAAI Hub](https://hub.baai.ac.cn/view/53120)提出"提示词工程、上下文工程都过时了,现在是Harness Engineering的时代"

**影响:**
这一趋势表明Agent系统的质量将越来越依赖于Harness工程的质量,而非仅仅依赖底层LLM能力。OpenAI、Anthropic、LangChain等主要玩家都在采用这些实践。

### 主题2: 综合性评估基准

#### AgentBench (ICLR 2024)
- **8个不同环境**: 涵盖操作系统、数据库、知识图谱、数字卡牌游戏等
- **多维度评估**: 推理、决策、规划能力
- **标准化接口**: 统一的评估包和数据集
- **资源**: [GitHub: THUDM/AgentBench](https://github.com/THUDM/AgentBench)

#### OSWorld (NeurIPS 2024)
- **首个真实计算机环境**: 支持Ubuntu、Windows、macOS
- **369个真实任务**: 跨Web应用、桌面应用、文件I/O、多应用工作流
- **执行式评估**: 自定义评估脚本,可靠可重现
- **性能差距**: 最佳模型12.24% vs 人类72.36%
- **主要挑战**: GUI定位(Grounding)和操作知识
- **资源**: [项目页面](https://os-world.github.io/), [GitHub: xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld)

#### AgentBoard (NeurIPS 2024)
- **多轮交互**: 9个多样化任务,部分可观察环境
- **分析式评估**: 理解LLM作为通用代理的能力
- **统一设计**: 简单统一的代理设计评估不同LLM
- **资源**: [GitHub: hkust-nlp/AgentBoard](https://github.com/hkust-nlp/AgentBoard)

#### GAIA (Meta AI)
- **通用AI助手基准**: 真实世界问题
- **核心能力测试**: 推理、多模态处理、Web浏览、工具使用
- **里程碑式目标**: 解决此基准将是AI研究的里程碑
- **资源**: [HuggingFace Leaderboard](https://huggingface.co/spaces/gaia-benchmark/leaderboard)

### 主题3: 工具使用与API调用评估

#### ToolLLM/ToolBench (ICLR 2024 Spotlight)
- **16,464个真实API**: 来自RapidAPI Hub,涵盖49个类别
- **三阶段构建**:
  1. API收集
  2. 指令生成(单工具和多工具场景)
  3. 解决路径标注(API调用链)
- **深度优先搜索决策树**: 增强推理能力,评估多个推理轨迹
- **ToolEval评估器**: 自动化工具使用能力评估
- **ToolLLaMA模型**: 在LLaMA上微调,配备神经API检索器
- **性能**: 与ChatGPT相当的工具使用能力
- **资源**: [GitHub: OpenBMB/ToolBench](https://github.com/OpenBMB/ToolBench)

#### 其他工具评估基准
- **API-Bank**: 53个API工具,264个注释对话,568个API调用
- **τ-bench**: 工具-代理-用户交互基准
- **Seal-Tools**: 自指令API类工具数据集
- **CToolEval (ACL 2024)**: 中文工具评估基准
- **T-Eval**: 逐步工具利用能力评估

### 主题4: 沙盒与安全评估

#### HAICOSYSTEM
- **模块化沙盒**: 模拟人机多轮交互
- **安全评估**: 识别和量化AI代理安全风险
- **应用场景**: 部署前安全测试

#### LM-Emulated Sandbox (arXiv 2309.15817)
- **风险量化分析**: 识别大量潜在严重后果的失败模式
- **LM模拟沙盒**: 使用LM模拟环境进行快速风险评估
- **发现**: 代理在复杂场景中存在多种安全隐患

#### CIBER (Code Interpreter安全评估)
- **动态攻击生成**: 自动化生成攻击场景
- **Docker隔离沙盒**: 安全的代码执行环境
- **状态评估**: 基于状态的评估方法
- **焦点**: 代码解释器型LLM代理的安全漏洞

#### 容器沙盒逃逸研究
- **30+类安全缺陷**: 记录AI代理系统中的安全漏洞类型
- **威胁模型**: 主机系统完整性破坏、未授权自主行动
- **评估对象**: Docker/OCI容器中部署的代理
- **发现**: 前沿LLM具有容器逃逸能力

### 主题5: 安全与红队测试

#### 自动化红队测试
- **SafeSearch**: 针对LLM搜索代理的自动化红队测试
- **SAGE**: 动态对话评估框架,使用系统感知用户模型
- **Code-Switching Red-Teaming**: 多语言能力与安全评估
- **多代理辩论**: 通过多代理辩论进行安全评估

#### 新兴框架
- **SafeEvalAgent**: 自演化安全评估,持续性过程而非一次性审计
- **Safe Harbor Position**: 独立评估和红队测试的重要性

### 主题6: 代码执行与编程评估

#### InterCode (NeurIPS 2023)
- **交互式编码**: 代理从编译器/解释器接收反馈
- **RL环境**: 标准强化学习环境方法
- **Docker驱动**: 安全隔离的代码执行
- **多轮反馈**: 支持多轮交互和执行反馈
- **资源**: [GitHub: princeton-nlp/intercode](https://github.com/princeton-nlp/intercode)

#### SWE-agent
- **ReAct架构**: "推理+行动"循环
- **GitHub Issue修复**: 输入issue,输出pull request
- **评估体系**: 模块化配置,多策略评估
- **性能**: 开源模型在SWE-bench上达到57.4%准确率

### 主题7: 记忆与长期规划评估

#### MemoryAgentBench
基于记忆科学和认知科学经典理论,识别四大核心能力:
1. **准确检索** (Accurate Retrieval)
2. **测试时学习** (Test-time Learning)
3. **长期理解** (Long-range Understanding)
4. **适应性** (Adaptation)

#### 其他记忆评估
- **AMA-Bench**: 首个长时程记忆评估套件
- **LOCOMO (ACL 2024)**: 超长期对话记忆评估
- **Evo-Memory**: 自演化记忆流式基准
- **GoodAI LTM Benchmark**: 长期记忆能力开源基准

### 主题8: 评估分类法与系统化调研

#### KDD 2025 Tutorial: LLM Agent Evaluation
- **二维分类法**: 组织现有Agent评估方法
- **系统化评估框架**: 提供清晰的研究全景
- **资源**: [Tutorial页面](https://sap-samples.github.io/llm-agents-eval-tutorial/)

#### 评估维度
常见的评估维度包括:
- **能力** (Capability): 任务性能
- **行为** (Behavior): 代理行为和决策过程
- **安全性** (Safety): 风险评估和对齐

---

## 关键指标与数据点

| 指标 | 值 | 来源 | 备注 |
|------|-----|------|------|
| OSWorld人类性能 | 72.36% | OSWorld (NeurIPS 2024) | 人类基准 |
| OSWorld最佳模型性能 | 12.24% | OSWorld (NeurIPS 2024) | 主要挑战:GUI定位和操作知识 |
| ToolBench API数量 | 16,464 | ToolLLM (ICLR 2024) | 49个类别 |
| AgentBench环境数量 | 8 | AgentBench (ICLR 2024) | 多维度评估 |
| OSWorld任务数量 | 369 | OSWorld (NeurIPS 2024) | 真实世界任务 |
| AgentBoard任务数量 | 9 | AgentBoard (NeurIPS 2024) | 多轮交互任务 |
| API-Bank API调用数 | 568 | API-Bank (2023) | 264个注释对话 |
| AI代理安全缺陷类型 | 30+ | Container Sandbox Escape (2024) | 记录的漏洞类别 |
| SWE-bench开源模型性能 | 57.4% | SWE-agent (2024) | 百万级轨迹训练 |

---

## 开放性问题与争论

| 问题 | 冲突观点 | 解决状态 |
|------|---------|---------|
| **Agent Harness的竞争壁垒是什么?** | 观点A: 技术实现壁垒 vs 观点B: 生态和数据壁垒 | 未解决 |
| **标准化vs定制化评估** | 观点A: 统一评估标准促进比较 vs 观点B: 领域特定评估更有效 | 部分解决(出现分类法,但仍需领域特定基准) |
| **静态vs动态评估** | 观点A: 静态数据集可重现 vs 观点B: 动态交互更真实 | 趋向动态评估(如OSWorld、InterCode) |
| **安全vs性能权衡** | 观点A: 安全限制影响性能 vs 观点B: 安全是性能的一部分 | 未解决 |
| **通用vs专用Agent基准** | 观点A: 通用基准推动AGI vs 观点B: 专用基准更实用 | 并存(同时发展GAIA和领域基准) |
| **真实环境vs模拟环境** | 观点A: 真实环境不可替代 vs 观点B: 模拟环境更安全可控 | 趋向混合方案(沙盒+真实环境) |

---

## 识别的空白

### 研究空白

| 空白 | 重要性 | 潜在研究方向 |
|------|--------|-------------|
| **跨平台Harness标准化** | 高 | 制定Agent Harness的行业标准接口和协议 |
| **实时安全监控** | 高 | 开发Agent运行时实时安全监控和干预机制 |
| **多模态Harness** | 中 | 支持视觉、音频等多模态Agent的评估框架 |
| **长期记忆评估** | 中 | 更全面的长期记忆和持续学习评估基准 |
| **代理协作评估** | 中 | 多代理系统协作效果评估框架 |
| **可解释性评估** | 中 | Agent决策过程的可解释性评估方法 |
| **成本效益评估** | 低 | Agent部署的成本效益分析框架 |
| **领域适应评估** | 中 | Agent在特定领域(医疗、法律等)的适应能力评估 |

### 技术空白

1. **统一评估框架**: 缺乏能够整合所有现有基准的统一评估框架
2. **实时性能监控**: 缺乏生产环境中Agent性能的实时监控工具
3. **安全标准**: 缺乏Agent系统的安全标准和认证机制
4. **可重现性**: 不同研究之间的评估结果难以直接比较

---

## 实用资源

### GitHub仓库
- [THUDM/AgentBench](https://github.com/THUDM/AgentBench) - AgentBench官方实现
- [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) - OSWorld环境
- [hkust-nlp/AgentBoard](https://github.com/hkust-nlp/AgentBoard) - AgentBoard评估框架
- [OpenBMB/ToolBench](https://github.com/OpenBMB/ToolBench) - ToolBench数据集和评估
- [princeton-nlp/intercode](https://github.com/princeton-nlp/intercode) - InterCode框架
- [princeton-nlp/SWE-agent](https://github.com/princeton-nlp/SWE-agent) - SWE-agent框架

### 排行榜
- [HuggingFace GAIA Leaderboard](https://huggingface.co/spaces/gaia-benchmark/leaderboard)
- [Steel.dev OSWorld Leaderboard](https://leaderboard.steel.dev/registry/benchmarks/osworld/)
- [Steel.dev InterCode Leaderboard](https://leaderboard.steel.dev/registry/benchmarks/intercode)

### 教程与课程
- [KDD 2025 Tutorial: Evaluation & Benchmarking of LLM Agents](https://sap-samples.github.io/llm-agents-eval-tutorial/)

---

## 参考文献

1. Liu, Z., et al. (2024). AgentBench: Evaluating LLMs as Agents. ICLR 2024. arXiv:2308.03688
2. Xie, T., et al. (2024). OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments. NeurIPS 2024. arXiv:2404.07972
3. Ma, Z., et al. (2024). AgentBoard: An Analytical Evaluation Board of Multi-turn LLM Agents. NeurIPS 2024. arXiv:2401.13178
4. Mialon, G., et al. (2023). GAIA: A Benchmark for General AI Assistants. arXiv:2311.12983
5. Qin, Y., et al. (2024). ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs. ICLR 2024 Spotlight. arXiv:2307.16789
6. Yang, K., et al. (2024). An Ecosystem for Sandboxing Safety Risks in Human-AI Interactions. arXiv:2409.16427
7. Xie, T., et al. (2024). CIBER: A Comprehensive Benchmark for Security Evaluation of Code Interpreter-based LLM Agents. arXiv:2602.19547
8. Yang, K., et al. (2023). Identifying the Risks of LM Agents with an LM-Emulated Sandbox. arXiv:2309.15817
9. Yang, J., et al. (2023). InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback. NeurIPS 2023. arXiv:2306.14898
10. Evaluation and Benchmarking of LLM Agents: A Survey. (2024). arXiv:2507.21504
11. SACB: A Comprehensive Benchmark for Evaluating Real-World AI Agent Security. (2024). arXiv:2507.06134
12. Quantifying Frontier LLM Capabilities for Container Sandbox Escape. (2024). arXiv:2603.02277

---

## 研究元数据

- **研究日期**: 2026-03-22
- **研究主题**: Agent Harness学术论文调研
- **子主题**: 评估框架、测试环境、沙盒、基准测试
- **论文数量**: 30+
- **主要会议**: ICLR 2024, NeurIPS 2024, ACL 2024, KDD 2025
- **关键词**: Agent Harness, Agent Evaluation, Benchmark, Sandbox, Tool Use, Security, LLM Agents

---

## 下一步研究方向

1. **深入分析特定基准**: 选择2-3个主要基准进行详细技术分析
2. **实现评估**: 尝试在本地环境部署和运行关键基准测试
3. **安全评估**: 重点关注Agent安全评估的实践方法
4. **跨基准比较**: 分析不同基准之间的评估结果相关性
5. **行业调研**: 调研工业界Agent Harness的实际实现案例
