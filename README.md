# AI Agent 架构师学习资料清单（2026.06 版）

> 优先级说明：⭐⭐⭐ 必读核心 ｜ ⭐⭐ 强烈推荐 ｜ ⭐ 按需补充
> 建议路径：一手指南精读（1 周）→ Berkeley 录像选讲（2 周）→ LangGraph 实战项目（3–4 周）→ 论文补理论

---

## 一、一手权威资料（大厂官方工程指南，全部免费）

- [ ] ⭐⭐⭐ **Anthropic — Building Effective Agents**
  https://www.anthropic.com/research/building-effective-agents
  奠基性文章。5 种 workflow 模式（prompt chaining / routing / parallelization / orchestrator-workers / evaluator-optimizer）是行业通用语言。

- [ ] ⭐⭐⭐ **Anthropic — Effective Context Engineering for AI Agents**
  https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
  Context engineering 的定义性文章。核心原则：最小高信号 token 集合、system prompt 的"合适抽象高度"、精选典型示例而非堆砌边缘案例。可与自己的 CLAUDE.md 三层可靠性体系对照。

- [ ] ⭐⭐⭐ **OpenAI — A Practical Guide to Building Agents**（PDF）
  https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
  单 agent vs 多 agent 决策树、工具设计、护栏（guardrails）实践。

- [ ] ⭐⭐⭐ **Google — Agents 白皮书系列**（Kaggle / Google 发布）
  主白皮书 + Agent Companion + Sessions & Memory 白皮书（agent 状态与记忆架构）。

- [ ] ⭐⭐⭐ **MCP 官方规范**
  https://modelcontextprotocol.io
  架构师层面通读 spec：transport、sampling、roots、elicitation 等机制，不止停留在使用层。

- [ ] ⭐⭐ **IBM × Anthropic — Architecting Secure Enterprise AI Agents with MCP**
  企业级 MCP 安全架构蓝图，面试高价值。

- [ ] ⭐⭐ **Anthropic 工程博客补充篇目**
  - Building Agents with the Claude Agent SDK
  - How We Built Our Multi-Agent Research System（多 agent 编排实战复盘）
  - Writing Tools for Agents
  - Agent Skills（2025 底发布，2026.03 开放为共享标准，跨 Claude.ai / Claude Code / API）

---

## 二、系统性课程

- [ ] ⭐⭐⭐ **Berkeley CS294/194 — LLM Agents 系列 MOOC**
  https://llmagents-learning.org
  学术界最权威，Dawn Song 主讲，公开录像。优先看 multi-agent 与 evals 相关讲次。

- [ ] ⭐⭐ **Hugging Face AI Agents Course**（免费 + 认证）
  https://huggingface.co/learn/agents-course
  覆盖 smolagents / LlamaIndex / LangGraph。

- [ ] ⭐⭐ **DeepLearning.AI 短课程**（每门 1–2 小时，适合碎片时间）
  - AI Agents in LangGraph
  - Multi AI Agent Systems (CrewAI)
  - Building Towards Computer Use
  - MCP 专题课

- [ ] ⭐ **Ed Donner — The Complete Agentic AI Engineering Course**（Udemy，付费）
  https://www.udemy.com/course/the-complete-agentic-ai-engineering-course/
  6 周，覆盖 OpenAI Agents SDK / CrewAI / LangGraph / AutoGen / MCP，8 个实战项目。价值在于补齐框架横向视野。

---

## 三、关键论文

### 基础范式
- [ ] ⭐⭐⭐ ReAct — 推理 + 行动循环
- [ ] ⭐⭐⭐ Reflexion — 语言化自我反思
- [ ] ⭐⭐ Toolformer — 工具调用
- [ ] ⭐⭐ Tree of Thoughts — 搜索式推理
- [ ] ⭐⭐ Voyager — 技能库 / 终身学习
- [ ] ⭐⭐⭐ Generative Agents（斯坦福小镇）— memory stream 架构

### 多智能体（三篇对照读）
- [ ] ⭐⭐ AutoGen
- [ ] ⭐⭐ MetaGPT
- [ ] ⭐ ChatDev

### 综述（搭知识地图）
- [ ] ⭐⭐ The Rise and Potential of LLM-Based Agents（清华）
- [ ] ⭐⭐ A Survey on LLM-based Autonomous Agents

### 追新
- [ ] ⭐⭐ GitHub: Awesome-Agentic-System-Design
  https://github.com/gtzheng/Awesome-Agentic-System-Design

---

## 四、框架与工程化（生产侧）

### 编排框架（理解编排模型差异：图状态机 vs 角色分工 vs 事件驱动）
- [ ] ⭐⭐⭐ LangGraph（生产环境事实标准）+ LangChain Academy 免费课
- [ ] ⭐⭐ OpenAI Agents SDK
- [ ] ⭐ CrewAI / Google ADK / AutoGen（横向了解）

### 评估（2026 年 demo 与生产的分水岭）
- [ ] ⭐⭐⭐ Anthropic — Demystifying Claude Evals
- [ ] ⭐⭐ OpenAI Evals 文档
- [ ] ⭐⭐ LangSmith / Braintrust 实践指南

### 安全与可观测性
- [ ] ⭐⭐⭐ OWASP — LLM Top 10 + Agentic AI 威胁清单
  （prompt injection、工具滥用、记忆投毒——架构师面试必问）
- [ ] ⭐⭐ Simon Willison 博客（prompt injection 攻防最佳单一信源）
  https://simonwillison.net

### 官方代码示例库
- [ ] ⭐⭐ Claude Cookbooks — https://github.com/anthropics/claude-cookbooks
- [ ] ⭐⭐ OpenAI Cookbook — https://cookbook.openai.com

---

## 五、书籍

- [ ] ⭐⭐⭐ Chip Huyen —《AI Engineering》(O'Reilly, 2025)
  评估与系统设计章节尤其好。
- [ ] ⭐⭐ Antonio Gulli (Google) — 《Agentic Design Patterns: A Hands-On Guide to Building Intelligent Systems》
  设计模式视角，正是架构师的语言。

---

## 六、持续追踪信源

- [ ] LangChain 博客（context engineering 系列）
- [ ] Anthropic / OpenAI 工程博客
- [ ] Latent Space 播客 + AI Engineer 大会演讲（YouTube 公开，agent track 含金量高）
- [ ] Lilian Weng — LLM Powered Autonomous Agents（被引最多的单篇框架性综述）
  https://lilianweng.github.io/posts/2023-06-23-agent/

---

## 个人行动备注

- 跳过所有"入门路线图"类聚合内容（信息密度低）。
- 把现有的 Claude Code + MCP + git worktree 工作流抽象成架构语言：编排模式、上下文管理策略、人机干预点（HITL）。
- 这套叙事可直接复用于副业内容输出（Juejin / X 技术回复 + CTA 验证）。
- 实战目标：用 LangGraph 搭一个带 eval 的 multi-agent 项目，作为架构师叙事的核心案例。
