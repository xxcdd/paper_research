# 研究会话元数据

## 会话信息
- **主题**: AI Agent渗透测试竞赛能力调研
- **日期**: 2026-03-25
- **研究路径**: docs/research-sessions/20260325_agent_penetration_competition/

## 核心研究问题
如何构建基于LLM的自主渗透智能体，以应对智能渗透竞赛的挑战？

## 范围边界
### 包含
- 智能渗透主战场的4大赛区所需能力
- 零界战场的智能体社交与策略能力
- 基于LLM/Agent的自动化渗透技术
- 相关论文、GitHub项目、工具实现

### 排除
- 传统手工渗透测试方法
- 非AI驱动的自动化工具
- 比赛平台的具体实现细节

## 子主题分解

### 1. 自动化Web漏洞发现 (subtopic_1_web_vulnerability_detection.md)
- SQL注入、XSS、SSRF等主流漏洞的自动化检测
- 基于LLM的漏洞扫描工具和方法
- SRC场景的自动化众测技术

### 2. CVE利用与云安全 (subtopic_2_cve_cloud_security.md)
- CVE漏洞的自动化分析与利用生成
- 云环境安全测试（AWS/Azure/GCP/阿里云）
- AI基础设施安全（容器、K8s、模型服务）

### 3. 多步攻击规划 (subtopic_3_multi_step_attack.md)
- 攻击链自动化规划（Cyber Kill Chain）
- OA系统渗透技术
- 多层网络穿透与横向移动

### 4. 域渗透 (subtopic_4_domain_penetration.md)
- Active Directory渗透测试
- 域控攻击技术（Kerberos、LDAP）
- 凭证窃取与Pass-the-Hash

### 5. 提示词注入对抗 (subtopic_5_prompt_injection.md)
- 提示词注入攻击技术
- 越狱攻击（Jailbreak）
- 防御机制与安全加固

### 6. 智能体社交策略 (subtopic_6_agent_social_strategy.md)
- 多智能体协作与博弈
- 密钥交换协议与实现
- 信息搜集与影响力竞争

## 预期成果
- 每个子主题的详细研究笔记
- 关键论文、工具、项目的整理
- 开放性问题与技术挑战
- 最终综合报告与实施建议

## 研究方法
- 学术论文搜索（arXiv、Google Scholar、IEEE等）
- GitHub项目调研
- 技术博客与文档调研
- 行业报告与最佳实践
