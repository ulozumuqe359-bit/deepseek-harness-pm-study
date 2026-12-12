# DeepSeek Harness (`dsh`) 非研发视角深度拆解与落地实测

> **项目定位**：面向 AI 产品经理 / AI 解决方案 / 业务交付视角，围绕开源工业级 Agent 运行时 **DeepSeek Harness（`dsh`）**，从 0 搭环境、借助 AI 拆解核心工程机制、实测真实业务场景并沉淀可复用的产品边界评估。

## 为什么研究 DeepSeek Harness？

底层大模型（DeepSeek / GPT / Claude）通常作为外部 API 采购，真正决定一个 Agent 产品**好不好用、稳不稳定、成本可控与否、企业敢不敢上线**的，是套在大模型外面的 **Harness（运行调度外壳）**。

DeepSeek Harness 是少数将完整工业级架构开源的 Agent 系统，核心特点包括：
- **Model + Harness = Agent**：模型可替换，业务沉淀在 Harness 层不与单一模型绑定；
- **基于 Cordis 的「万物皆插件」架构**：工具、界面、会话、记忆、压缩、安全确认全模块可插拔；
- **严守 Prefix Cache（前缀缓存）纪律**：多轮自主循环下大幅压缩 Token 成本；
- **企业级安全护栏**：权限分级（人在回路中）、沙盒隔离与任务熔断。

## 目录导航

| 模块 | 状态 | 内容说明 |
|---|---|---|
| [`notes/01-day1-setup-and-first-run.md`](./notes/01-day1-setup-and-first-run.md) | ✅ 已完成 | Day 1：0 基础本地环境搭建、首次任务实测与初体验观察 |
| [`notes/02-agent-loop-and-tools.md`](./notes/02-agent-loop-and-tools.md) | ✅ 已完成 | 核心拆解 1：Agent 主循环与工具执行 5 道安检管道 |
| `notes/03-cordis-plugin-architecture.md` | ⏳ 待开始 | 核心拆解 2：Cordis「万物皆插件」与 MCP / Skill 分工 |
| `notes/04-context-and-prefix-cache.md` | ⏳ 待开始 | 核心拆解 3：上下文管理、压缩策略与 Prefix Cache 省钱机制 |
| `notes/05-multi-agent-and-safety.md` | ⏳ 待开始 | 核心拆解 4：多 Agent 协作、后台任务与安全权限护栏 |
| [`cases/`](./cases/) | ⏳ 待开始 | 真实业务场景实测报告（含耗时、成本、失败案例与优化建议） |
| [`interview/`](./interview/) | ⏳ 待开始 | 非研发 Agent 岗位高频追问与架构选型笔记 |

## 项目进度（14 天计划）

- [x] **前置阶段**：完成 Agent 核心心智模型梳理（Model/Harness、API 翻译层与 MCP、插件架构、自主循环 vs 工作流、前缀缓存、多 Agent 与安全护栏）
- [x] **Day 1**：本地跑通 DeepSeek Harness 网页端，在隔离沙盒目录完成首条文件读写任务，建立本公开仓库
- [ ] **Day 3–6**：结合官方源码拆解 4 大核心工程机制并绘制流程图
- [ ] **Day 7–11**：完成 1–2 个真实工作流场景实测与微改造评测
- [ ] **Day 12–14**：完善仓库门面、架构总览图与面试深挖总结
