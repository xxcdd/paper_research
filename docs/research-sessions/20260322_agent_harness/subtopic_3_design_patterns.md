# Agent Harness 设计模式与最佳实践

## 执行摘要

Agent Harness（代理框架）是将无状态的大语言模型（LLM）转化为具有持久状态、工具使用能力和自我修正能力的代理系统的运行时协调基础设施。本报告综合了来自 LangChain、Anthropic、Microsoft Azure、Google 和学术研究的最新发现，总结了五大核心编排模式、四层安全架构、以及上下文工程的关键设计原则。关键发现包括：(1) **确定性编排优于运行时检查** - 通过工具模式过滤而非权限检查来强制安全约束；(2) **上下文压力是核心设计约束** - 工具输出通常消耗 70-80% 的上下文窗口；(3) **分层防御架构** - 五层独立安全机制确保无单点故障。

---

## 一、核心概念与定义

### 1.1 什么是 Agent Harness？

**Agent Harness（代理框架）** 是运行时协调层，它包装核心推理循环并协调以下功能：
- 工具调度（Tool Dispatch）
- 上下文管理（Context Management）
- 安全强制（Safety Enforcement）
- 会话持久化（Session Persistence）

> "The harness is the orchestration infrastructure that turns a stateless LLM into a stateful agent." — Anthropic Engineering

### 1.2 关键术语

| 术语 | 定义 |
|------|------|
| **Scaffolding（脚手架）** | 在首次提示前组装代理（系统提示、工具模式、子代理注册） |
| **Harness（框架）** | 首次提示后的一切运行时行为：调度工具、压缩上下文、强制安全不变量 |
| **Evaluation Harness（评估框架）** | 端到端运行评估的基础设施，提供指令和工具、并发运行任务、记录步骤、评分输出 |
| **Agent Harness/Scaffold** | 使模型能够作为代理运行的系统：处理输入、编排工具调用、返回结果 |

---

## 二、五大编排模式（Orchestration Patterns）

基于 Microsoft Azure Architecture Center 的官方指南，AI 代理系统有五种基本编排模式：

### 2.1 顺序编排（Sequential Orchestration）

**别名**: Pipeline, Prompt Chaining, Linear Delegation

```
[输入] → Agent A → Agent B → Agent C → [输出]
```

**特点**:
- 预定义的线性顺序
- 每个代理处理前一个代理的输出
- 类似于 Pipes and Filters 云设计模式

**适用场景**:
- 具有清晰线性依赖的多阶段流程
- 数据转换管道
- 渐进式优化工作流（起草 → 审核 → 润色）

**避免场景**:
- 阶段可以并行化
- 早期阶段可能失败且无法防止后续步骤处理错误输出
- 需要动态路由或回溯

**案例 - 法律文档生成**:
1. 模板选择代理 → 选择基础模板
2. 条款定制代理 → 根据业务条款修改
3. 法规合规代理 → 审查法律合规性
4. 风险评估代理 → 全面风险分析

### 2.2 并发编排（Concurrent Orchestration）

**别名**: Parallel, Fan-out/Fan-in, Scatter-Gather, Map-Reduce

```
          ┌→ Agent A ─┐
[输入] ──→├→ Agent B ─┼→ [聚合] → [输出]
          └→ Agent C ─┘
```

**特点**:
- 多个代理同时处理同一任务
- 独立分析和处理
- 结果聚合策略：投票、加权合并、LLM 综合

**适用场景**:
- 需要多角度独立分析
- 时间敏感场景（减少延迟）
- 头脑风暴、集成推理、基于投票的决策

**避免场景**:
- 代理需要按特定顺序相互构建
- 资源限制使并行处理不可行
- 无明确的冲突解决策略

**案例 - 股票分析系统**:
- 基本面分析代理 → 评估财务报表
- 技术分析代理 → 检查价格模式
- 情绪分析代理 → 处理新闻和社交媒体
- ESG 代理 → 评估可持续性风险

### 2.3 群聊编排（Group Chat Orchestration）

**别名**: Roundtable, Collaborative, Multi-agent Debate, Council

```
          ┌───────────────────────┐
          │    Chat Manager       │
          └──────────┬────────────┘
                     │ 协调
     ┌───────────────┼───────────────┐
     ↓               ↓               ↓
[Agent A] ←────→ [Agent B] ←────→ [Agent C]
     └───────────────┴───────────────┘
              共享对话线程
```

**特点**:
- 代理通过共享对话线程协作
- 聊天管理器控制流程
- 支持自由流畅的头脑风暴或结构化审查工作流
- 代理通常处于"只读"模式，不使用工具更改运行系统

**适用场景**:
- 创意头脑风暴
- 需要辩论和共识构建的决策过程
- Maker-Checker 循环（创建-验证循环）
- 人机协作场景

**Maker-Checker 循环**（特殊类型）:
- Maker（创建者）: 创建或提议某事物
- Checker（检查者）: 根据定义的标准评估结果
- 如果 Checker 识别问题，推回给 Maker 进行修订
- 循环直到 Checker 批准或达到最大迭代限制

**避免场景**:
- 基本任务委托或线性管道处理足够
- 实时处理要求使讨论开销不可接受
- 聊天管理器无法客观确定任务是否完成
- 建议限制为 3 个或更少的代理

**案例 - 公园开发提案评估**:
- 社区参与代理 → 评估可访问性
- 环境规划代理 → 评估生态影响
- 预算运营代理 → 分析成本
- 市政府员工参与实时讨论

### 2.4 移交编排（Handoff Orchestration）

**别名**: Routing, Triage, Transfer, Dispatch, Delegation

```
[输入] → Triage Agent ─→ [动态路由]
                           ↓
              ┌────────────┼────────────┐
              ↓            ↓            ↓
         [Agent A]    [Agent B]    [Agent C]
              │            │            │
              └────────────┴────────────┘
                    单一活动代理
```

**特点**:
- 基于上下文动态委托任务
- 一次只有一个活动代理
- 完全控制权从一个代理转移到另一个

**适用场景**:
- 专业知识需求在处理过程中才明确
- 多领域问题需要不同专家
- 可以预定逻辑关系指示何时切换

**避免场景**:
- 合适的代理或顺序可以从初始输入识别
- 任务路由是确定性和基于规则的
- 多个操作应该并发运行

**案例 - 电信客户支持**:
1. 分类支持代理 → 解释请求，处理常见问题
2. 网络问题 → 移交给技术基础设施代理
3. 账单争议 → 移交给财务解决代理
4. 需要人工 → 移交给人工支持

### 2.5 磁性编排（Magentic Orchestration）

**别名**: Dynamic Orchestration, Task-Ledger-Based Orchestration, Adaptive Planning

```
                    ┌─────────────────────┐
                    │   Magentic Manager  │
                    │   (构建任务账本)     │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ↓                      ↓                      ↓
  [Diagnostics Agent]   [Infrastructure Agent]  [Rollback Agent]
        │                      │                      │
        └──────────────────────┴──────────────────────┘
                    反馈循环到管理器
```

**特点**:
- 专为开放性和复杂问题设计
- 无预定解决方案路径
- 动态构建和完善任务账本
- 代理具有直接更改外部系统的工具

**适用场景**:
- 复杂或开放性用例，无预定解决路径
- 需要生成完整方法计划供人工审核
- 代理配备与外部系统交互的工具

**避免场景**:
- 解决路径应该以确定性方式开发
- 任务复杂度低，更简单的模式可解决
- 时间敏感（此模式专注于构建和辩论可行计划）

**案例 - SRE 事件响应**:
1. 检测到服务中断
2. 磁性管理器创建初始任务账本
3. 诊断代理分析日志
4. 基础设施代理了解系统状态
5. 通信代理提供利益相关者通知
6. 回滚代理（如需要）
7. 持续完善计划

### 2.6 编排模式选择指南

| 模式 | 协调方式 | 路由方式 | 最佳用途 | 注意事项 |
|------|----------|----------|----------|----------|
| **Sequential** | 线性管道 | 确定性预定义顺序 | 具有清晰阶段依赖的逐步优化 | 早期阶段失败传播；无并行 |
| **Concurrent** | 并行 | 确定性或动态选择 | 多角度独立分析；延迟敏感 | 需要冲突解决；资源密集 |
| **Group Chat** | 对话式 | 聊天管理器控制轮次 | 共识构建、头脑风暴、迭代验证 | 对话循环；多代理难以控制 |
| **Handoff** | 动态委托 | 代理决定何时转移 | 处理过程中专家才明确的任务 | 无限移交循环；不可预测的路由 |
| **Magentic** | 计划-构建-执行 | 管理器动态分配任务 | 无预定解决路径的开放性问题 | 收敛慢；目标模糊时停滞 |

---

## 三、安全架构设计

### 3.1 五层防御深度架构

基于 OpenDev 和工业界最佳实践，推荐五层独立安全架构：

```
┌─────────────────────────────────────────────────────────────┐
│                    Layer 1: Prompt-Level Guardrails         │
│                    (提示级护栏)                              │
├─────────────────────────────────────────────────────────────┤
│                    Layer 2: Schema-Level Tool Gating        │
│                    (模式级工具门控)                          │
├─────────────────────────────────────────────────────────────┤
│                    Layer 3: Runtime Approval System         │
│                    (运行时审批系统)                          │
├─────────────────────────────────────────────────────────────┤
│                    Layer 4: Tool-Level Validation           │
│                    (工具级验证)                              │
├─────────────────────────────────────────────────────────────┤
│                    Layer 5: Lifecycle Hooks                 │
│                    (生命周期钩子)                            │
└─────────────────────────────────────────────────────────────┘
```

**关键原则**: 每层设计为独立防止一类伤害，因此任何单点故障不会危及系统。

#### Layer 1: Prompt-Level Guardrails (提示级护栏)
- 在系统提示中编码安全策略
- 宪法 AI (Constitutional AI) 方法
- 使用自然语言规则定义允许和限制的内容

#### Layer 2: Schema-Level Tool Gating (模式级工具门控)
- **最关键的架构决策**: 通过工具模式过滤而非运行时权限检查
- 如果写工具不在代理的模式中，代理就无法尝试写入
- 代理无法推理它不知道存在的功能
- **示例**: 计划模式代理只看到只读工具，写工具完全不存在于其模式中

#### Layer 3: Runtime Approval System (运行时审批系统)
- 三级自主性控制：
  - **Manual**: 每个工具调用需要显式批准
  - **Semi-Auto**: 自动批准只读操作，写入需要提示
  - **Auto**: 批准所有操作
- 持久化权限规则（防止批准疲劳）
- 默认危险规则（如 `rm -rf /`）不可覆盖

#### Layer 4: Tool-Level Validation (工具级验证)
- 每个工具的输入验证
- 陈旧读取检测（防止并发覆盖）
- 二进制检测和输出截断

#### Layer 5: Lifecycle Hooks (生命周期钩子)
- 10 个生命周期事件：SESSION_START, USER_PROMPT_SUBMIT, PRE_TOOL_USE, POST_TOOL_USE, POST_TOOL_USE_FAILURE, SUBAGENT_START, SUBAGENT_STOP, PRE_COMPACT, SESSION_END, STOP
- 阻塞事件可防止操作（exit code 2）
- 可变工工具参数
- 全局和项目级钩子合并

### 3.2 沙盒设计模式

#### 3.2.1 隔离执行环境

**Sandbox (沙盒)**: 隔离的、受限的执行环境，代理在其中操作时不会影响主机系统。

**核心组件**:
1. **文件系统隔离**: 使用 chroot、容器或虚拟机
2. **网络隔离**: 限制出站连接
3. **资源限制**: CPU、内存、磁盘配额
4. **进程隔离**: 命名空间和 cgroups

#### 3.2.2 Kubernetes-based Agent Sandbox

基于 Kubernetes 的开源 Agent Sandbox:
- 管理 Stateful Pods
- 提供隔离的执行环境
- 支持资源配额和网络策略

#### 3.2.3 宪法分类器 (Constitutional Classifiers)

Anthropic 的方法:
- 使用合成数据训练的防护措施
- 使用自然语言规则定义允许和限制的内容
- 报告阻止约 95% 的越狱尝试

### 3.3 护栏设计模式 (Guardrails)

#### 输入/输出筛查
- 用户输入验证
- 工具调用验证
- 工具响应验证
- 最终输出验证

#### 行为约束
- 将自主行为限制在可接受的边界内
- 迭代限制
- 递归深度限制

#### 上下文感知护栏
- 浏览器代理的智能护栏
- 特定工具的约束

---

## 四、上下文工程 (Context Engineering)

### 4.1 核心原则

上下文工程是管理 LLM 上下文窗口的艺术和科学，将其视为一级工程关注点。

**三大指导原则** (Hua et al., 2025):

1. **熵减 (Entropy Reduction)**: 每个上下文元素应减少对期望输出的不确定性
2. **最小充分性 (Minimal Sufficiency)**: 只包含必要内容，避免注意力稀释
3. **语义连续性 (Semantic Continuity)**: 上下文应在轮次间连贯演变，而非从头重建

### 4.2 上下文压力管理

**关键洞察**: 工具输出（文件内容、命令结果、搜索命中）消耗典型会话中 70-80% 的上下文，远超系统提示和代理自身推理。

#### 五阶段自适应上下文压缩 (Adaptive Context Compaction)

```
┌──────────────────────────────────────────────────────────────┐
│ Stage 1: Warning (70%)                                       │
│          记录监控，无数据减少                                   │
├──────────────────────────────────────────────────────────────┤
│ Stage 2: Observation Masking (80%)                           │
│          用紧凑引用指针替换旧工具结果消息                         │
├──────────────────────────────────────────────────────────────┤
│ Stage 2.5: Fast Pruning (85%)                                │
│          轻量级修剪，用 [pruned] 标记替换旧结果                  │
├──────────────────────────────────────────────────────────────┤
│ Stage 3: Aggressive Masking (90%)                            │
│          保留窗口缩小到仅最近的工具输出                          │
├──────────────────────────────────────────────────────────────┤
│ Stage 4: Full Compaction (99%)                               │
│          完整历史序列化到暂存文件，LLM 基于摘要压缩中间部分        │
└──────────────────────────────────────────────────────────────┘
```

**效果**: 减少观察的峰值上下文消耗约 54%，通常完全消除紧急压缩的需要。

### 4.3 双记忆架构 (Dual-Memory Architecture)

用于有界思考，受人类认知科学启发：

```
┌─────────────────────────────────────────────────────────────┐
│                    Episodic Memory                          │
│                    (情景记忆)                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ LLM 生成的完整对话历史摘要                            │    │
│  │ - 捕获战略、长期上下文                                │    │
│  │ - 保留可操作标识符（文件路径、函数名）                  │    │
│  │ - 周期性重新生成（每 5 条新消息）                      │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    Working Memory                           │
│                    (工作记忆)                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 最近几条消息对（默认 6 条）逐字再现                    │    │
│  │ - 包含即时决策所需的细粒度操作细节                     │    │
│  │ - 精确文件内容、错误消息、行号                         │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 4.4 上下文感知系统提醒 (System Reminders)

**问题**: 系统提示影响随对话增长而衰减。在 30+ 工具调用后，代理可靠地违反指令。

**解决方案**: 在代理需要时精确注入简短、单一用途的消息，就在决策点之前。

**八类事件检测器**:
1. 工具失败无重试
2. 探索螺旋（5+ 连续读取）
3. 被拒绝的工具重新尝试
4. 不完整 todo 的过早完成
5. 所有 todo 完成后继续工作
6. 计划批准后未执行
7. 未处理的子代理结果
8. 空完成消息

**护栏计数器**:
- 不完整 todo 提示最多触发 2 次
- 错误恢复提示最多触发 3 次
- 某些信号只触发一次

### 4.5 工具结果优化

**问题**: 原始工具输出消耗的 token 远超其信息价值。

**策略**:
- 文件读取 → 元数据摘要（行数、字符数）
- 搜索结果 → 匹配计数
- 目录列表 → 项目计数
- 命令执行 → 根据长度调整

**大输出卸载**:
- 超过 8,000 字符的输出卸载到暂存文件
- 对话中保留 500 字符预览 + 引用路径
- 代理可按需读取完整输出

---

## 五、评估方法论

### 5.1 评估框架结构

**核心定义**:
- **Task (任务)**: 具有定义输入和成功标准的单个测试
- **Trial (试验)**: 任务的一次尝试
- **Grader (评分器)**: 评分代理某方面表现的逻辑
- **Transcript (转录)**: 试验的完整记录
- **Outcome (结果)**: 试验结束时环境中的最终状态
- **Evaluation Harness**: 端到端运行评估的基础设施

### 5.2 三种评分器类型

#### Code-Based Graders (基于代码的评分器)

| 方法 | 优点 | 缺点 |
|------|------|------|
| 字符串匹配检查（精确、正则、模糊） | 快速、便宜、客观、可重现、易于调试 | 对有效变体脆弱 |
| 二进制测试（fail-to-pass, pass-to-pass） | 验证特定条件 | 缺乏细微差别 |
| 静态分析（lint、类型、安全） | | |
| 结果验证 | | |
| 工具调用验证 | | |

#### Model-Based Graders (基于模型的评分器)

| 方法 | 优点 | 缺点 |
|------|------|------|
| 基于评分标准的评分 | 灵活、可扩展、捕获细微差别 | 非确定性、更昂贵 |
| 自然语言断言 | 处理开放式任务 | 需要与人工评分器校准 |
| 成对比较 | 处理自由输出 | |
| 基于参考的评估 | | |

#### Human Graders (人工评分器)

| 方法 | 优点 | 缺点 |
|------|------|------|
| 专家审核 | 黄金标准质量 | 昂贵、缓慢 |
| 众包判断 | 匹配专家用户判断 | 需要大规模人工专家 |
| 抽样检查 | 用于校准基于模型的评分器 | |

### 5.3 能力评估 vs 回归评估

| 类型 | 问题 | 目标通过率 | 用途 |
|------|------|-----------|------|
| **Capability Eval (能力评估)** | "这个代理能做什么？" | 低（有爬坡空间） | 测量改进 |
| **Regression Eval (回归评估)** | "代理是否仍能处理以前能做的？" | 近 100% | 防止退步 |

### 5.4 pass@k vs pass^k

**pass@k**: 在 k 次尝试中至少获得一个正确解的可能性
- 随着 k 增加，pass@k 上升
- 适用于工具场景（一个成功就足够）

**pass^k**: 所有 k 次试验都成功的概率
- 随着 k 增加，pass^k 下降
- 适用于面向客户的代理（用户期望每次都可靠）

### 5.5 评估最佳实践

#### 从零到一的路线图

1. **早期开始**: 20-50 个来自真实失败的简单任务是很好的起点
2. **从手动检查开始**: 将已验证的行为转换为测试用例
3. **编写明确任务**: 两位领域专家应独立得出相同的通过/失败判断
4. **构建平衡问题集**: 测试行为应该发生和不应该发生的情况
5. **构建健壮的评估框架**: 稳定的环境，隔离试验
6. **深思熟虑设计评分器**: 评分产出而非路径
7. **检查转录**: 验证评分器工作正常
8. **监控饱和**: 100% 的评估无法提供改进信号
9. **长期维护**: 清晰的所有权，开放贡献

---

## 六、工业界案例研究

### 6.1 OpenAI

#### A Practical Guide to Building Agents

**核心设计原则**:
- 从正确的复杂度级别开始
- 单一代理 + 工具通常是正确的默认选择
- 仅在单一代理因提示复杂度、工具过载或安全要求而无法可靠处理任务时才使用多代理

**关键组件**:
1. **Model Selection (模型选择)**: 根据任务复杂度选择模型
2. **Tool Design (工具设计)**: 清晰的模式定义
3. **Guardrails (护栏)**: 多层安全机制
4. **Multi-agent Orchestration (多代理编排)**: 当需要时的协调模式

### 6.2 Anthropic

#### Constitutional AI 方法

**核心原则**:
- **广泛安全**: Claude 在当前发展期间最关键的属性
- **宪法原则**: 明确定义的安全规则
- **AI 监督 AI**: 可扩展、透明、一致应用

#### Claude Code 安全哲学

- 权限控制系统
- 沙盒机制
- 默认最小权限
- 显式授权要求
- 用户主权原则

#### Demystifying Evals for AI Agents

**关键见解**:
- 好的评估帮助团队更自信地发布 AI 代理
- 没有评估，容易陷入被动循环
- 评估的价值在代理生命周期中复合

### 6.3 Google

#### Agent Development Kit (ADK)

**特点**:
- 灵活且模块化的框架
- 针对 Gemini 和 Google 生态系统优化
- 支持多代理架构和层次结构

**三类代理**:
1. **LLM Agents (大脑)**: 核心推理
2. **Workflow Agents (管理者)**: 协调工作流
3. **Custom Agents (专家)**: 专业化任务

**安全功能**:
- 护栏
- 工具内安全
- 工具调用控制

### 6.4 Microsoft Azure

#### AI Agent Orchestration Patterns

**官方指南特点**:
- 五种基本编排模式
- 何时使用和避免每种模式
- 实施考虑因素
- 与 Microsoft Agent Framework 集成

**实施考虑**:
- 上下文和状态管理
- 可靠性（超时、重试、优雅降级）
- 安全（认证、最小权限、审计跟踪）
- 成本优化（每个代理匹配模型）
- 可观察性和测试

### 6.5 LangChain/LangGraph

#### The Anatomy of an Agent Harness

**Ralph Loop 模式**:
- 通过钩子拦截模型的退出尝试
- 在干净的上下文中重新注入原始提示
- 防止代理陷入循环

**LangGraph 方法**:
- 将工作流视为图
- 支持复杂、有状态的流程
- 强大的状态管理和适应性

**特点**:
- 频繁更新（每日到每周）
- 适合受监管企业
- Apache-2.0 许可证
- 审计日志

### 6.6 框架比较

| 框架 | 工作流视图 | 最佳适用 | 发布周期 |
|------|-----------|----------|----------|
| **LangChain/LangGraph** | 图 | 受监管企业 | 每日-每周 |
| **CrewAI** | 具有角色的团队 | 初创公司、快速原型 | - |
| **AutoGen (Microsoft)** | 代理间对话 | 多代理对话系统 | 每月或里程碑 |
| **Google ADK** | 层次结构 | Google 生态系统 | - |

---

## 七、设计模式总结

### 7.1 核心设计模式

| 模式名称 | 描述 | 适用场景 |
|----------|------|----------|
| **ReAct Loop** | 推理-行动循环，交错推理和行动 | 所有代理系统的基础 |
| **Dual-Agent Separation** | 分离规划和执行代理 | 需要安全规划的系统 |
| **Tool Schema Filtering** | 通过工具模式强制安全 | 所有需要权限控制的系统 |
| **Lazy Tool Discovery** | 按需发现外部工具 | 具有许多外部工具的系统 |
| **Adaptive Context Compaction** | 五阶段渐进式上下文压缩 | 长时间运行的会话 |
| **Event-Driven Reminders** | 上下文感知行为指导 | 长时间运行的会话 |
| **Dual-Memory Architecture** | 情景记忆 + 工作记忆 | 需要长期上下文的系统 |
| **Defense-in-Depth Safety** | 五层独立安全机制 | 所有生产系统 |
| **Provider-Conditional Prompts** | 基于提供商的条件提示 | 多模型系统 |
| **Two-Part Prompt Caching** | 稳定 + 动态部分分离 | 支持提示缓存的提供商 |

### 7.2 反模式 (Anti-Patterns)

| 反模式 | 问题 | 解决方案 |
|--------|------|----------|
| **不必要的协调复杂性** | 简单模式足够时使用复杂模式 | 使用最低复杂度级别 |
| **运行时权限检查作为主要抽象** | 模型可推理绕过 | 使用模式级工具门控 |
| **懒惰提示构建** | 首次调用延迟、竞态条件 | 急切构建模式 |
| **内联子代理定义** | 难以扩展 | 基于注册的系统 |
| **纯总结历史** | 丢失关键标识符 | 双记忆架构 |
| **纯最近消息** | 丢失战略上下文 | 双记忆架构 |
| **迭代总结** | 积累错误 | 周期性从完整历史重新生成 |
| **加载所有工具模式** | 消耗 40% 上下文 | 懒惰发现 |
| **加载所有技能** | 浪费上下文 | 两阶段加载 |
| **在每轮自我批评** | 太慢 | 选择性激活 |
| **角色：系统提醒** | 效果较差 | 使用角色：用户 |

---

## 八、最佳实践清单

### 8.1 架构设计

- [ ] 使用最低复杂度级别可靠满足要求
- [ ] 通过工具模式过滤而非运行时权限检查强制安全
- [ ] 实施分层防御，无单点故障
- [ ] 设计工具接口以吸收 LLM 不精确性
- [ ] 将上下文管理视为一级工程关注

### 8.2 上下文工程

- [ ] 实施五阶段自适应上下文压缩
- [ ] 使用双记忆架构进行长时间运行会话
- [ ] 实施上下文感知系统提醒
- [ ] 优化工具结果以减少 token 消耗
- [ ] 使用两部分的提示缓存（如支持）

### 8.3 安全设计

- [ ] 实施五层独立安全机制
- [ ] 持久化批准规则以防止疲劳
- [ ] 设计生命周期钩子以实现可扩展性
- [ ] 实施陈旧读取检测
- [ ] 使用影子 git 快照进行全面撤销

### 8.4 评估设计

- [ ] 早期开始，20-50 个任务
- [ ] 编写明确、无歧义的任务
- [ ] 构建平衡问题集
- [ ] 评分产出而非路径
- [ ] 检查转录以验证评分器
- [ ] 监控评估饱和

---

## 九、参考资料

### 官方文档

1. **Azure Architecture Center** - AI Agent Orchestration Patterns
   https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns

2. **Anthropic** - Demystifying evals for AI agents
   https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

3. **Anthropic** - Claude's Constitution
   https://www.anthropic.com/constitution

4. **Google ADK** - Agent Development Kit Documentation
   https://google.github.io/adk-docs/

5. **Google ADK** - Safety and Guardrails
   https://google.github.io/adk-docs/safety/

6. **LangChain Blog** - The Anatomy of an Agent Harness
   https://blog.langchain.com/the-anatomy-of-an-agent-harness/

7. **OpenAI** - A Practical Guide to Building Agents
   https://openai.com/business/guides-and-resources/a-practical-guide-to-ai-agents/

### 学术研究

8. **arXiv** - Building Effective AI Coding Agents for the Terminal
   https://arxiv.org/html/2603.05344v3

9. **Mei et al.** - A Survey of Context Engineering for Large Language Models
   arXiv:2507.13334

10. **Hua et al.** - Context Engineering 2.0: The Context of Context Engineering
    arXiv:2510.26493

11. **arXiv** - A Safety and Security Framework for Real-World Agentic Systems
    https://arxiv.org/html/2511.21990v1

### 框架比较

12. **instinctools** - Autogen vs LangChain vs CrewAI
    https://www.instinctools.com/blog/autogen-vs-langchain-vs-crewai/

13. **Turing** - A Detailed Comparison of Top 6 AI Agent Frameworks in 2026
    https://www.turing.com/resources/ai-agent-frameworks

### 安全与护栏

14. **Galileo AI** - Essential Framework for AI Agent Guardrails
    https://galileo.ai/blog/ai-agent-guardrails-framework

15. **System Weakness** - Secure AI Agent Execution: Sandboxes, Guardrails, and the Future
    https://systemweakness.com/secure-ai-agent-execution-sandboxes-guardrails-and-the-future-of-trustless-code-e4975500a4b8

16. **Invariant Labs** - Enhancing Browser Agent Safety with Guardrails
    https://invariantlabs.ai/blog/enhancing-browser-agent-safety

17. **InfoQ** - Open-Source Agent Sandbox Enables Secure Deployment
    https://www.infoq.com/news/2025/12/agent-sandbox-kubernetes/

### 评估框架

18. **Confident AI** - LLM Agent Evaluation: Complete Guide
    https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide

19. **DeepEval** - AI Agent Evaluation Guide
    https://deepeval.com/guides/guides-ai-agent-evaluation

20. **OpenAI** - Evaluation Best Practices
    https://developers.openai.com/api/docs/guides/evaluation-best-practices/

21. **Databricks** - Best Practices and Methods for LLM Evaluation
    https://www.databricks.com/blog/best-practices-and-methods-llm-evaluation

### 其他资源

22. **Hatchworks** - Orchestrating AI Agents in Production: The Patterns That Actually Work
    https://hatchworks.com/blog/ai-agents/orchestrating-ai-agents/

23. **IKANGAI** - The Complete Guide to Sandboxing Autonomous Agents
    https://www.ikangai.com/the-complete-guide-to-sandboxing-autonomous-agents-tools-frameworks-and-safety-essentials/

24. **Parallel.ai** - What is an agent harness in the context of large-language models?
    https://parallel.ai/articles/what-is-an-agent-harness

25. **GitHub Gist** - Modern Agent Harness Blueprint 2026
    https://gist.github.com/amazingvince/52158d00fb8b3ba1b8476bc62bb562e3

---

## 十、结论

Agent Harness 设计是一个多维度的工程挑战，需要平衡能力与复杂性、自主性与安全性、通用性与 token 效率。关键见解包括：

1. **确定性编排优于运行时检查**: 通过工具模式过滤而非权限检查来强制安全约束，代理无法推理它不知道存在的功能。

2. **上下文压力是核心设计约束**: 工具输出消耗 70-80% 的上下文窗口，使上下文利用率成为代理寿命的最重要指标。

3. **分层防御是必要的**: 五层独立安全机制确保无单点故障，每层设计为独立防止一类伤害。

4. **设计吸收不精确性**: LLM 产生大约正确的输出，系统应设计为吸收这种不精确性作为一级属性。

5. **懒惰加载和有界增长**: 急切加载在规模上失败，懒惰发现和有界缓存是必要策略。

6. **评估是复合投资**: 好的评估帮助团队更自信地发布，其价值在代理生命周期中复合。

这些模式和最佳实践来自实际的工业经验和学术研究，为构建健壮、安全、高效的代理系统提供了指导。
