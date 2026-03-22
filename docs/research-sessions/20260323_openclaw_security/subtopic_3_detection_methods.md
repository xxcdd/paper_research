# 子主题：OpenClaw 安全检测方法

## 执行摘要

OpenClaw/Claw 作为自托管 AI 代理网关，其安全检测需要多层次的方法。研究表明，安全检测主要分为静态分析、动态监控和沙箱隔离三大类。关键发现包括：ClawHavoc 供应链攻击揭示了 341+ 恶意 Skills 的存在，NVIDIA garak 和 Agentic Radar 等工具提供了 LLM 漏洞扫描能力，而 Docker/gVisor/Firecracker 则构成了沙箱隔离的技术栈。OWASP LLM Top 10 2025 将 Prompt Injection 列为首要威胁，强调了输入输出过滤的重要性。

---

## 静态检测方法

| 方法 | 工具/技术 | 检测能力 | 局限性 |
|------|-----------|----------|--------|
| **代码静态分析** | Snyk Code, SonarQube, Fortify | 检测代码漏洞、不安全模式 | 无法理解语义上下文 |
| **Skills 配置扫描** | ClawGuard, AgentVet | 检测恶意 Skills 配置、Prompt Injection | 依赖已知恶意模式 |
| **依赖扫描** | Snyk, Mend SAST | 检测供应链漏洞 | 新漏洞可能未被收录 |
| **LLM 漏洞扫描** | NVIDIA garak | 检测幻觉、数据泄露、Prompt Injection、越狱 | 需要模型访问权限 |
| **工作流可视化** | Agentic Radar | 工具识别、MCP 检测、漏洞映射 | 仅支持特定框架 |
| **模型文件扫描** | Pickle Scanner, Model Scanner | 检测 pickle 漏洞利用、恶意代码嵌入 | 仅限模型文件 |
| **AST 分析** | Semgrep, CodeQL | 污点分析、数据流追踪 | 需要自定义规则 |

### 静态分析工具详解

#### 1. NVIDIA garak - LLM 漏洞扫描器
- **GitHub**: https://github.com/NVIDIA/garak
- **功能**: 生成式 AI 红队评估工具包
- **检测类型**:
  - 幻觉检测 (hallucination)
  - 数据泄露 (data leakage)
  - Prompt Injection
  - 错误信息生成 (misinformation)
  - 毒性内容 (toxicity)
  - 越狱攻击 (jailbreaks)
- **支持模型**: Hugging Face, OpenAI, Replicate, AWS Bedrock, gguf 等

#### 2. Agentic Radar - 代理工作流安全扫描器
- **GitHub**: https://github.com/splx-ai/agentic-radar
- **功能**: LLM 代理工作流安全分析
- **特性**:
  - 工作流可视化
  - 工具识别
  - MCP 服务器检测
  - 漏洞映射 (OWASP Top 10 LLM)
  - Prompt 硬化
  - 运行时漏洞测试

#### 3. ClawGuard - AI Agent Skills 安全扫描器
- **GitHub**: https://github.com/mikecavallo/clawguard
- **功能**: AI 代理 Skills 革命性安全扫描器
- **特性**:
  - 静态分析
  - 依赖扫描
  - Prompt Injection 检测
  - LLM Provider 集成

#### 4. MEDUSA - AI 安全扫描器
- **GitHub**: https://github.com/Pantheon-Security/medusa
- **功能**: AI 优先的安全扫描器
- **特性**:
  - 76 个分析器
  - 7300+ 检测规则
  - AI/ML 仓库投毒检测
  - LLM 代理和 MCP 服务器检测

---

## 动态检测方法

| 方法 | 工具/技术 | 检测能力 | 局限性 |
|------|-----------|----------|--------|
| **运行时监控** | Datadog, OpenClaw Security Monitor | 实时行为监控、异常检测 | 需要基线建立 |
| **行为异常检测** | Multi-modal Threat Intelligence | 识别被入侵的 AI 代理 | 误报率可能较高 |
| **红队测试** | DeepTeam, Giskard | 压力测试 AI 代理、RAG 管道 | 需要专业知识 |
| **模糊测试** | AgentFuzz (DGF) | 检测污点式漏洞 | 计算资源密集 |
| **入侵检测** | IDS-Agent | IoT 网络 LLM 入侵检测 | 特定场景限制 |
| **执行追踪** | OpenClaw Traces | 实时操作透明度 | 日志量大 |
| **Prompt Injection 测试** | Promptfoo, Agentic Radar Test | 模拟对抗性输入 | 仅覆盖已知攻击 |

### 动态检测框架

#### 1. LLM Guardrails - 输入输出过滤
- **输入验证**: 过滤恶意 Prompt、检测注入攻击
- **输出过滤**: 阻止敏感信息泄露、毒性内容
- **合规执行**: 确保输出符合政策指南
- **审计追踪**: 记录所有输入输出

#### 2. 行为基线与异常检测
```
检测机制:
1. 基线偏差 (Baseline Deviation)
2. 循环检测 (Loop Detection)
3. 时间漂移 (Temporal Drift)
4. 置信度评分 (Confidence Scoring)
```

#### 3. 实时威胁检测
- **多模态威胁情报**: 整合多种数据源识别威胁
- **零信任架构**: 持续验证每个操作
- **最小权限原则**: 限制工具和资源访问

---

## 恶意 Skills 检测技术

### ClawHavoc 攻击案例分析

**攻击概况**:
- **发现时间**: 2026年1月
- **恶意 Skills 数量**: 341+ (ClawHavoc) / 1184+ (总计)
- **目标平台**: OpenClaw / ClawHub
- **恶意载荷**: Atomic macOS Stealer (AMOS)
- **影响范围**: 135,000+ 暴露实例

**攻击技术特征**:

| 技术类型 | 描述 |
|----------|------|
| **状态持久化攻击** | 通过 MEMORY.md 和 SOUL.md 注入持久化恶意内容 |
| **延迟执行** | 非即时攻击，利用持久化记忆在后续会话中触发 |
| **人工介入利用** | 依赖人机交互而非纯代码执行 |
| **外部载荷隐藏** | 使用外部网站隐藏载荷而非 base64 编码 |
| **SSH 密钥窃取** | 窃取 SSH 密钥等敏感数据 |
| **钱包凭证盗取** | 伪装加密货币交易工具窃取钱包凭证 |

### 恶意 Skills 检测方法

#### 1. SKILL.md 文件分析
```markdown
检测要点:
- 可疑 shell 命令
- 外部 URL 引用
- base64 编码内容
- 权限请求异常
- 文件系统访问模式
```

#### 2. 供应链安全检测
- **来源验证**: 验证 Skills 发布者身份
- **完整性校验**: 检查 Skills 文件哈希
- **行为分析**: 分析 Skills 声明功能与实际行为
- **依赖审计**: 检查 Skills 依赖项安全性

#### 3. 正式验证方法
- **形式化分析**: 对代理 AI Skills 进行形式化验证
- **威胁建模**: 识别 Skills 潜在攻击面
- **安全属性验证**: 验证 Skills 是否满足安全属性

#### 4. LLM 意图分析
- **AgentVet**: 使用 LLM 检测代理配置中的恶意指令
- **语义分析**: 理解 Skills 的真实意图
- **行为预测**: 预测 Skills 执行可能产生的后果

---

## 沙箱执行方案

### 沙箱技术对比

| 技术 | 隔离级别 | 性能 | 启动速度 | 适用场景 |
|------|----------|------|----------|----------|
| **Docker (默认)** | Namespace 隔离 | 最高 | 毫秒级 | 可信工作负载 |
| **Docker + gVisor** | 用户态内核 | 中等 | 毫秒级 | 不可信代码、系统调用过滤 |
| **Firecracker** | MicroVM | 高 | 秒级 | 最大隔离、AI 代理 |
| **Kata Containers** | 轻量级 VM | 中高 | 秒级 | 企业级隔离 |
| **bwrap (Bubblewrap)** | Namespace 封装 | 高 | 毫秒级 | 低开销隔离 |
| **Wasm** | 沙箱运行时 | 高 | 毫秒级 | 特定语言隔离 |

### OpenClaw 沙箱配置

OpenClaw 支持三级沙箱模式:

```
沙箱级别:
1. Off - 无沙箱 (仅限可信环境)
2. Non-main - 非主会话在容器中运行
3. All - 所有工具调用在容器中运行
```

**配置示例**:
```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",
        "per_session": true,
        "workspace_readonly": false
      }
    }
  }
}
```

### 沙箱隔离最佳实践

#### 1. 分层防御策略
```
隔离层级 (从强到弱):
Firecracker → gVisor → bwrap → namespace → none
```

#### 2. 工具权限控制
- **Allowlist**: 只允许明确许可的工具
- **Denylist**: 阻止特定危险工具
- **Elevated Mode**: 特定工具可逃逸沙箱

#### 3. 会话隔离
- 每个会话独立容器
- 工作空间隔离
- 内存状态隔离

#### 4. 网络隔离
- 限制网络访问
- 出站流量控制
- DNS 过滤

### 推荐沙箱方案

| 场景 | 推荐方案 | 理由 |
|------|----------|------|
| **生产环境** | Firecracker + gVisor | 最大隔离强度 |
| **开发环境** | Docker + gVisor | 平衡安全与性能 |
| **个人使用** | Docker 默认 | 低摩擦、足够安全 |
| **多租户** | Kata Containers | 企业级隔离 |

---

## 现有工具与框架

### GitHub 安全检测工具汇总

| 工具 | 类型 | GitHub URL | 主要功能 |
|------|------|------------|----------|
| **garak** | LLM 漏洞扫描 | github.com/NVIDIA/garak | 生成式 AI 红队评估 |
| **Agentic Radar** | 代理工作流扫描 | github.com/splx-ai/agentic-radar | 工作流安全分析 |
| **ClawGuard** | Skills 扫描 | github.com/mikecavallo/clawguard | Skills 静态分析 |
| **AgentVet** | 意图分析 | github.com/taku-tez/agentvet | LLM 意图检测 |
| **MEDUSA** | 综合扫描 | github.com/Pantheon-Security/medusa | 76 分析器 / 7300+ 规则 |
| **InferGuard** | LLM 安全 | github.com/InferGuard/InferGuard | Prompt Injection 检测 |
| **agent-scan** | 代理扫描 | github.com/snyk/agent-scan | AI 代理和 MCP 安全 |
| **Promptfoo** | LLM 测试 | promptfoo.dev | LLM 应用安全扫描 |

### OpenClaw 专用工具

| 工具 | 功能 |
|------|------|
| `openclaw security audit` | 配置和环境安全审计 |
| `openclaw doctor` | 系统健康检查和修复 |
| `openclaw sandbox explain` | 沙箱策略解释 |
| OpenClaw Security Monitor | ClawHavoc 签名检测 |

---

## 关键发现

### 1. 供应链攻击是最大威胁
- **ClawHavoc 攻击**揭示了 AI 代理生态系统的供应链脆弱性
- 341+ 恶意 Skills 分发 AMOS 恶意软件
- 攻击者利用持久化记忆实现延迟执行攻击

### 2. 静态分析不足
- 单纯静态分析无法理解 Skills 的语义意图
- 需要 LLM 辅助的意图分析
- 形式化验证是未来方向

### 3. 多层防御必要性
```
防御层次:
1. 输入过滤 (Guardrails)
2. 静态分析 (Skills 扫描)
3. 沙箱隔离 (Firecracker/gVisor)
4. 运行时监控 (行为分析)
5. 输出过滤 (数据泄露防护)
```

### 4. OWASP LLM Top 10 2025 威胁
1. **LLM01**: Prompt Injection (首要威胁)
2. **LLM02**: 敏感信息泄露
3. **LLM03**: 供应链攻击
4. **LLM04**: 数据和模型投毒
5. **LLM05**: 不当输出处理

### 5. 检测技术演进趋势
- **AI 驱动检测**: 使用 LLM 检测 LLM 攻击
- **多模态威胁情报**: 整合多种数据源
- **零信任架构**: 持续验证而非一次性检查
- **自适应防御**: 根据威胁态势动态调整

---

## 安全建议

### 部署前检查清单

- [ ] Gateway 绑定 localhost 或私有网络
- [ ] 启用强认证 Token
- [ ] 配置沙箱模式 (non-main 或 all)
- [ ] 设置工具 Allowlist
- [ ] 审计所有已安装 Skills
- [ ] 启用审计日志
- [ ] 配置网络隔离
- [ ] 设置文件权限 700

### 运行时监控

- [ ] 监控异常文件访问
- [ ] 检测数据泄露模式
- [ ] 跟踪工具调用链
- [ ] 记录权限变更
- [ ] 监控外部网络连接

### Skills 管理

- [ ] 仅从可信来源安装
- [ ] 审查 SKILL.md 内容
- [ ] 在沙箱中测试新 Skills
- [ ] 定期审计已安装 Skills
- [ ] 监控 Skills 更新

---

## 参考文献

### 官方文档与架构
- [OpenClaw security: architecture and hardening guide - Nebius](https://nebius.com/blog/posts/openclaw-security)
- [OWASP Top 10 for LLM Applications 2025](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [LLM01:2025 Prompt Injection - OWASP Gen AI Security Project](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

### 安全工具
- [NVIDIA garak - LLM Vulnerability Scanner](https://github.com/NVIDIA/garak)
- [Agentic Radar - Security Scanner for LLM Agentic Workflows](https://github.com/splx-ai/agentic-radar)
- [ClawGuard - Security Scanner for AI Agent Skills](https://github.com/mikecavallo/clawguard)
- [MEDUSA - AI Security Scanner](https://github.com/Pantheon-Security/medusa)
- [Promptfoo - LLM Security Scanner](https://www.promptfoo.dev/blog/building-a-security-scanner-for-llm-apps/)

### 攻击案例分析
- [ClawHavoc: 341 Malicious ClawHub Skills - The Hacker News](https://thehackernews.com/2026/02/researchers-find-341-malicious-clawhub.html)
- [Malicious OpenClaw Skills Distribute Atomic macOS Stealer - Trend Micro](https://www.trendmicro.com/en_us/research/26/b/openclaw-skills-used-to-distribute-atomic-macos-stealer.html)
- [From SKILL.md to Shell Access - Snyk](https://snyk.io/blog/clawhub-malicious-google-skill-openclaw-malware/)

### 研究论文
- [Formal Analysis and Supply Chain Security for Agentic AI Skills - arXiv](https://arxiv.org/html/2603.00195v1)
- [An LLM-based multi-agent system for detecting malicious PyPI packages - ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0164121226000269)
- [The Dark Side of LLMs: Agent-based Attacks - arXiv](https://arxiv.org/html/2507.06850v5)
- [Automatic Detection of Taint-Style Vulnerabilities in LLM-based Agents](https://lfysec.github.io/paper/agentfuzz-security25.pdf)

### 沙箱技术
- [How to Sandbox LLMs & AI Shell Tools - CodeAnt](https://www.codeant.ai/blogs/agentic-rag-shell-sandboxing)
- [Best Code Execution Sandbox for AI Agents - Northflank](https://northflank.com/blog/best-code-execution-sandbox-for-ai-agents)
- [Awesome Code Sandboxing for AI - GitHub](https://github.com/restyler/awesome-sandbox)

### 安全最佳实践
- [LLM Guardrails: Strategies & Best Practices 2025 - Leanware](https://www.leanware.co/insights/llm-guardrails)
- [10 Best LLM Security Tools to Use in 2025 - Nexos.ai](https://nexos.ai/blog/llm-security-tools/)
- [AI Agent Security: Best Practices Guide 2025](https://www.digitalapplied.com/blog/ai-agent-security-best-practices-2025)
- [Real-Time AI Agent Monitoring - Obsidian Security](https://www.obsidiansecurity.com/blog/ai-agent-monitoring-tools)

### 行为分析与检测
- [Behavioral Anomaly Detection for Compromised AI Agents - ResearchGate](https://www.researchgate.net/publication/398195328)
- [Building AI Behavioral Detection: Practical Guide - Medium](https://medium.com/@andrea.roggerone/building-ai-behavioral-detection-a-practical-implementation-guide-bb6aeba88c49)
- [Agentic AI for Autonomous Anomaly Management - arXiv](https://arxiv.org/pdf/2507.15676)

---

*研究日期: 2026-03-23*
*研究范围: OpenClaw/Claw 框架安全检测方法*
*关键词: LLM Agent Security, Malware Detection, Sandbox Isolation, Prompt Injection, Supply Chain Attack*
