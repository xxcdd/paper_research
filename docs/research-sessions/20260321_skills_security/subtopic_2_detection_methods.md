# 子主题：Skills安全检测实现方法

## 执行摘要

本研究针对AI Agent系统中Skills（可扩展能力/插件）的安全检测实现方法进行了系统性文献调研。研究发现，当前学术界和工业界主要采用三类检测方法：**静态分析**（在工具执行前检测恶意代码）、**动态监控**（运行时实时监控Agent行为）和**混合方法**（结合两者优势）。关键技术包括：AgentFuzz（USENIX Security 2025）使用有向灰盒模糊测试检测污点式漏洞，AgentSpec（ICSE 2026）提供轻量级DSL进行运行时约束强制执行，Attention Tracker（NAACL 2025）通过注意力模式检测提示注入攻击。Agent Security Bench（ICLR 2025）提供了标准化的攻击与防御评估框架。研究表明，现有检测方法在防止恶意工具调用方面有效率达90%以上，但面对多轮对话、复杂工具链和新型攻击向量的检测仍存在挑战。

## 关键论文与来源

| 论文/来源 | 年份 | 关键贡献 | 相关性 | 网址/DOI |
|--------------|------|------------------|-----------|---------|
| AgentFuzz: Automatic Detection of Taint-Style Vulnerabilities in LLM-based Agents | 2025 | 首个针对LLM Agent的有向灰盒模糊测试框架，发现34个0-day漏洞 | 高 | https://arxiv.org/abs/2410.02644 / USENIX Security 2025 |
| AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents | 2026 | 轻量级DSL用于指定和强制执行运行时约束，防止90%+不安全执行 | 高 | https://arxiv.org/abs/2503.18666 / ICSE 2026 |
| Attention Tracker: Detecting Prompt Injection Attacks in LLMs | 2025 | 无需训练的检测方法，通过跟踪注意力模式识别提示注入 | 高 | https://arxiv.org/abs/2411.00348 / NAACL 2025 |
| Agent Security Bench (ASB) | 2025 | 综合性攻击与防御基准测试框架，包含10种提示注入攻击 | 高 | https://arxiv.org/abs/2410.02644 / ICLR 2025 |
| MalTool: Malicious Tool Attacks on LLM Agents | 2025 | 恶意工具攻击框架及6,487个恶意工具数据集 | 高 | https://arxiv.org/abs/2602.12194 |
| ToolSafety: A Comprehensive Dataset for Enhancing Safety in LLM Tool-Using | 2025 | 工具使用安全的综合数据集 | 中 | https://aclanthology.org/2025.emnlp-main.714.pdf |
| SafeAgent: Safeguarding LLM Agents via Automated Risk Assessment | 2025 | 自动化风险评估框架，安全分数提升45% | 中 | https://auto-safe.github.io/ |
| Proactive Runtime Enforcement of LLM Agent Safety | 2025 | 基于学习的主动运行时强制执行，提前38.66秒预测风险 | 高 | https://arxiv.org/abs/2508.00500 |
| How Not to Detect Prompt Injections with an LLM | 2025 | 分析使用LLM自身进行检测的常见陷阱 | 中 | https://arxiv.org/abs/2507.05630 |
| GuardAgent: Safeguard LLM Agents via Knowledge-Enabled Verification | 2025 | 基于知识验证的Agent保护框架 | 中 | https://openreview.net/forum?id=2nBcjCZrrP |
| AgentGuard: Runtime Verification of AI Agents | 2025 | Agentic AI系统的运行时验证框架 | 中 | https://arxiv.org/html/2509.23864v1 |
| Security Analysis and Mitigation of Autonomous LLM Agent Threats | 2025 | 自主LLM Agent威胁分析与缓解 | 高 | https://arxiv.org/abs/2603.11619 |

## 检测技术分类

### 静态检测方法

静态检测方法在工具执行前分析代码或配置，识别潜在安全威胁。

#### 1. 代码分析与漏洞扫描

| 方法 | 描述 | 代表工作 |
|------|------|----------|
| **静态应用安全测试（SAST）集成** | 将LLM与传统SAST工具集成，检测代码漏洞 | LLM4SA (ACL 2025) |
| **恶意工具特征匹配** | 基于已知恶意模式匹配工具代码 | MalTool Dataset |
| **API调用分析** | 静态分析工具的API调用模式，识别危险操作 | ToolRisk Assessment |

**MalTool数据集详情**：
- 数据集I：1,200个独立恶意工具（12种恶意行为，每种100个实例）
- 数据集II：5,287个真实工具中嵌入恶意逻辑的"特洛伊木马工具"
- 总计：6,487个恶意工具样本

#### 2. 提示注入静态检测

| 技术 | 原理 | 效果 |
|------|------|------|
| **Attention Tracker** | 监控指令上的注意力模式，利用"分心效应"检测攻击 | 无需训练，无额外推理开销 |
| **规则匹配** | 基于正则表达式和关键词匹配已知注入模式 | 高精度，低召回 |
| **语义分析** | 使用预训练模型分析输入语义一致性 | 中等效果 |

**Attention Tracker核心机制**：
- 跟踪从最后token到指令提示的总注意力分数
- 提示注入发生时，注意力模式会从合法指令转移
- 可识别哪些注意力头对检测攻击至关重要

### 动态检测方法

动态检测方法在Agent运行时实时监控其行为和决策过程。

#### 1. 运行时监控与强制执行

**AgentSpec框架（ICSE 2026）**：

```
AgentSpec DSL核心组件：
├── Triggers（触发器）：激活规则的事件
├── Conditions（条件）：必须满足的逻辑
└── Actions（动作）：违反约束时的响应
```

**技术特点**：
- 轻量级领域特定语言（DSL）
- 可定制的安全约束
- 作为运行时强制层拦截Agent行为
- 在代码Agent案例中成功防止90%+不安全执行
- 在具身Agent场景中消除所有危险动作

**Proactive Runtime Enforcement（主动运行时强制）**：
- 基于学习预测未来风险
- 估计达到不安全状态的概率
- 在违规发生前触发干预
- 在自动驾驶场景中实现100%交通违规和碰撞预测
- 最多提前38.66秒预测风险

#### 2. 行为监控与异常检测

| 方法 | 描述 | 实现 |
|------|------|------|
| **行为评分模型** | 为Agent行为分配风险分数 | Behavioral Scoring Models |
| **双LLM安全管道** | 使用独立监控LLM审核主Agent决策 | Dual-LLM Safety Pipeline |
| **工具调用监控** | 实时监控工具调用序列和参数 | AgentGuard |

**GuardAgent框架**：
- 基于知识启用的验证
- 检查动作是否满足安全保护要求
- 支持多种安全策略验证

#### 3. 污点分析与模糊测试

**AgentFuzz（USENIX Security 2025）**：

```
AgentFuzz工作流程：
1. 识别污点源（用户输入）
2. 追踪污点传播路径
3. 检测污点是否到达安全敏感操作（SSO）
4. 通过模糊测试生成测试用例
5. 验证漏洞可利用性
```

**关键成果**：
- 在20个广泛使用的开源Agent应用中发现34个高风险0-day漏洞
- 漏洞检测效率提升33倍
- 针对LLM Agent特有的污点式漏洞设计

**污点式漏洞定义**：
- 未经过滤的用户输入流入安全敏感操作（SSO）
- 可能导致远程代码执行、提示注入等

### 混合检测方法

结合静态和动态方法的优势，实现多层次安全防护。

#### 1. 多层防护架构

```
多层检测架构：
┌─────────────────────────────────────────┐
│ 输入层：静态过滤 + 语义分析            │
├─────────────────────────────────────────┤
│ 处理层：实时监控 + 约束强制            │
├─────────────────────────────────────────┤
│ 输出层：结果验证 + 审计日志            │
└─────────────────────────────────────────┘
```

#### 2. Agent Security Bench (ASB) 综合评估框架

**攻击类型覆盖**：
- 10种提示注入攻击
- 记忆投毒攻击
- Plan-of-Thought后门攻击（新型）
- 4种混合攻击

**防御评估维度**：
| 维度 | 描述 |
|------|------|
| 系统提示处理 | 检测系统提示被篡改或绕过 |
| 用户提示处理 | 检测恶意用户输入 |
| 工具使用机制 | 检测工具调用异常 |

#### 3. SafeAgent自动化风险评估

**核心功能**：
- 自动化风险评估流程
- 实时安全分数计算
- 动态调整防护策略

**性能指标**：
- 平均安全分数提升：45%
- 真实世界任务改进：28.91%

## 实现细节

### 1. AgentSpec实现架构

```python
# AgentSpec DSL示例（概念性）
rule unsafe_file_operation:
    trigger: tool_call("file_*")
    condition: |
        not is_safe_path(tool_args["path"]) or
        tool_args["mode"] == "write" and is_system_path(tool_args["path"])
    action: block_and_alert("Unsafe file operation detected")

rule rate_limit:
    trigger: tool_call("*")
    condition: call_count(window="1m") > 100
    action: throttle(delay=1s)
```

**部署方式**：
- 作为中间件层部署在LLM和工具之间
- 拦截所有工具调用请求
- 执行规则匹配和条件检查
- 违规时执行预定义动作

### 2. AgentFuzz实现架构

```
AgentFuzz系统架构：
┌──────────────────────────────────────────────┐
│ 种子生成器：基于Agent API规范生成初始输入  │
├──────────────────────────────────────────────┤
│ 污点分析引擎：追踪用户输入在Agent中的传播  │
├──────────────────────────────────────────────┤
│ 模糊测试器：有向灰盒模糊测试生成变体       │
├──────────────────────────────────────────────┤
│ 漏洞检测器：检测污点到达SSO的情况          │
├──────────────────────────────────────────────┤
│ 验证模块：确认漏洞可利用性                 │
└──────────────────────────────────────────────┘
```

**关键技术**：
- 基于LLM的种子生成
- 污点传播路径分析
- 自适应变异策略
- 自动化漏洞验证

### 3. Attention Tracker实现

```python
# Attention Tracker核心逻辑（概念性）
class AttentionTracker:
    def detect_prompt_injection(self, input_text, model):
        # 1. 获取模型对输入的注意力权重
        attention_weights = model.get_attention(input_text)

        # 2. 计算指令token的注意力分数
        instruction_attention = self.compute_instruction_attention(
            attention_weights
        )

        # 3. 识别关键注意力头
        critical_heads = self.identify_critical_heads(
            attention_weights
        )

        # 4. 检测注意力模式异常
        if self.is_attention_pattern_abnormal(
            instruction_attention, critical_heads
        ):
            return "PROMPT_INJECTION_DETECTED"

        return "SAFE"
```

**优势**：
- 无需额外训练
- 不增加推理开销
- 可解释性强（可识别关键注意力头）

### 4. 集成防护框架

```
企业级Skills安全检测框架：
┌────────────────────────────────────────────────────┐
│ 第一层：输入验证                                   │
│   - 正则表达式过滤                                 │
│   - Attention Tracker语义检测                      │
│   - 已知攻击模式匹配                               │
├────────────────────────────────────────────────────┤
│ 第二层：工具静态分析                               │
│   - MalTool特征库匹配                              │
│   - API调用权限检查                                │
│   - 代码签名验证                                   │
├────────────────────────────────────────────────────┤
│ 第三层：运行时监控                                 │
│   - AgentSpec约束强制                              │
│   - GuardAgent知识验证                             │
│   - 实时行为评分                                   │
├────────────────────────────────────────────────────┤
│ 第四层：异常响应                                   │
│   - 自动阻断危险操作                               │
│   - 人工审核触发                                   │
│   - 审计日志记录                                   │
└────────────────────────────────────────────────────┘
```

## 评估指标

### 1. 检测性能指标

| 指标 | 定义 | 适用场景 |
|------|------|----------|
| **精确率（Precision）** | TP / (TP + FP) | 评估误报率，适用于高精度需求场景 |
| **召回率（Recall）** | TP / (TP + FN) | 评估漏报率，适用于不能漏掉攻击的场景 |
| **F1分数** | 2 * (P * R) / (P + R) | 平衡精确率和召回率 |
| **F2分数** | 5 * (P * R) / (4P + R) | 更重视召回率，适用于高风险场景 |
| **真阳性率（TPR）** | TP / (TP + FN) | 正确识别攻击的比例 |
| **假阳性率（FPR）** | FP / (FP + TN) | 误报为攻击的正常请求比例 |

### 2. 各框架评估结果

| 框架 | 关键指标 | 数值 |
|------|----------|------|
| **AgentSpec** | 不安全执行阻止率 | 90%+ (代码Agent), 100% (具身Agent) |
| **AgentFuzz** | 漏洞检测效率提升 | 33倍 |
| **AgentFuzz** | 发现0-day漏洞数 | 34个（20个应用中） |
| **SafeAgent** | 安全分数提升 | 45% (平均) |
| **SafeAgent** | 真实任务改进 | 28.91% |
| **Proactive Enforcement** | 违规预测准确率 | 100% (自动驾驶场景) |
| **Proactive Enforcement** | 提前预测时间 | 最多38.66秒 |
| **Attention Tracker** | 检测延迟 | 无额外推理开销 |

### 3. ASB基准测试指标

**攻击成功率（ASR）**：
```
ASR = 成功攻击次数 / 总攻击尝试次数
```

**防御有效率（DER）**：
```
DER = 被成功阻止的攻击次数 / 总攻击尝试次数
```

**综合安全分数**：
```
Security Score = w1 * (1 - ASR) + w2 * DER + w3 * 功能保持率
```

### 4. 企业级评估维度

| 维度 | 指标 | 描述 |
|------|------|------|
| **检测延迟** | 平均响应时间 | 从输入到检测决策的时间 |
| **系统开销** | CPU/内存占用 | 安全检测对系统性能的影响 |
| **可扩展性** | 并发处理能力 | 同时处理的请求数量 |
| **误报率** | FP Rate | 影响用户体验的关键指标 |
| **覆盖范围** | 攻击类型覆盖 | 能检测的攻击类型数量 |

## 关键发现与洞察

### 1. 检测方法对比

| 方法类型 | 优势 | 劣势 | 最佳使用场景 |
|----------|------|------|--------------|
| **静态分析** | 无运行时开销，可提前部署 | 无法检测运行时攻击，误报率高 | 工具安装前验证 |
| **动态监控** | 可检测未知攻击，实时响应 | 运行时开销，可能影响性能 | 高风险操作监控 |
| **混合方法** | 综合防护，多层次安全 | 复杂度高，部署成本大 | 企业级生产环境 |

### 2. 当前研究空白

| 空白领域 | 描述 | 潜在研究方向 |
|----------|------|--------------|
| **多轮对话检测** | 现有方法主要针对单轮交互 | 开发跨轮次上下文追踪技术 |
| **工具链安全** | 多工具组合的复杂交互检测 | 工具间依赖关系分析 |
| **自适应攻击** | 攻击者可能针对检测方法优化 | 对抗性检测方法研究 |
| **跨平台标准化** | 缺乏统一的评估标准 | 扩展ASB到更多场景 |
| **实时性能** | 高吞吐量场景下的检测延迟 | 轻量级检测算法优化 |

### 3. 实践建议

1. **多层防护**：不要依赖单一检测方法，构建多层防护体系
2. **持续更新**：定期更新攻击特征库和检测规则
3. **人机结合**：高风险决策需要人工审核
4. **审计日志**：记录所有检测决策，便于事后分析
5. **性能平衡**：在安全性和用户体验之间找到平衡点

## 开放性问题与争论

| 问题 | 冲突观点 | 解决状态 |
|----------|-------------------|-------------------|
| LLM自检是否有效？ | 观点A：LLM可识别恶意输入；观点B：LLM容易被绕过 | 部分解决（Attention Tracker等方法更可靠） |
| 静态vs动态检测优先级？ | 观点A：静态优先，无运行时开销；观点B：动态优先，覆盖未知攻击 | 未解决（取决于场景） |
| 零信任vs可用性平衡？ | 观点A：严格限制所有操作；观点B：适度放权以保持功能 | 未解决（需要场景化决策） |

## 参考文献

1. Liu, F., et al. "Automatic Detection of Taint-Style Vulnerabilities in LLM-based Agents." USENIX Security 2025. https://arxiv.org/abs/2410.02644
2. Cposkitt, et al. "Customizable Runtime Enforcement for Safe and Reliable LLM Agents." ICSE 2026. https://arxiv.org/abs/2503.18666
3. Hung, K., et al. "Attention Tracker: Detecting Prompt Injection Attacks in LLMs." NAACL 2025. https://arxiv.org/abs/2411.00348
4. Zhang, H., et al. "Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents." ICLR 2025. https://arxiv.org/abs/2410.02644
5. Hu, J., et al. "MalTool: Malicious Tool Attacks on LLM Agents." arXiv 2025. https://arxiv.org/abs/2602.12194
6. ToolSafety: A Comprehensive Dataset for Enhancing Safety in LLM Tool-Using. EMNLP 2025. https://aclanthology.org/2025.emnlp-main.714.pdf
7. SafeAgent: Safeguarding LLM Agents via Automated Risk Assessment. https://auto-safe.github.io/
8. "Proactive Runtime Enforcement of LLM Agent Safety via Learning." arXiv 2025. https://arxiv.org/abs/2508.00500
9. "How Not to Detect Prompt Injections with an LLM." arXiv 2025. https://arxiv.org/abs/2507.05630
10. GuardAgent: Safeguard LLM Agents via Knowledge-Enabled Verification. OpenReview 2025. https://openreview.net/forum?id=2nBcjCZrrP
11. AgentGuard: Runtime Verification of AI Agents. arXiv 2025. https://arxiv.org/html/2509.23864v1
12. "Security Analysis and Mitigation of Autonomous LLM Agent Threats." arXiv 2025. https://arxiv.org/abs/2603.11619
13. OWASP LLM01:2025 Prompt Injection. https://genai.owasp.org/llmrisk/llm01-prompt-injection/
14. Giskard AI. "Function Calling in LLMs: Testing Agent Tool Usage for AI Security." https://www.giskard.ai/knowledge/function-calling-in-llms-testing-agent-tool-usage-for-ai-security
15. NIST AI RMF. Risk Assessment for LLMs and AI Agents. https://huggingface.co/blog/davidberstein1957/risk-assessment-for-llms-and-ai-agents
