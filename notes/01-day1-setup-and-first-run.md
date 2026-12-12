# Day 1｜0 基础本地跑通 DeepSeek Harness 与第一眼产品观察

> 日期：2026-12-12  
> 阶段目标：零代码基础在 Windows 本地跑通 DeepSeek Harness（`dsh`），在隔离沙盒目录完成第一条真实任务，并记录非研发视角下的上手体验。

## 1. 环境与启动记录

- **操作系统**：Windows
- **运行环境**：Node.js `v26.14.0`（官方要求 `>=24.0.0`）、Git `2.56.1`
- **配置方式**：
  - 启动本地 Web UI（`http://127.0.0.1:3080`）；
  - 在 `Settings → Models` 填入 DeepSeek API Key（密钥保存在本地 `~/.dsh/.credentials.yaml`，不随项目上传）；
  - 指定独立空白文件夹 `test-workspace` 作为工作目录（Workspace），避免误碰电脑其他文件。

## 2. 第一条真实任务实测

- **下达指令**：让 `dsh` 在当前隔离文件夹里新建 `hello.md`，用 3 条大白话总结 `Model + Harness = Agent`，并读回文件内容确认。
- **实测结果**：✅ 成功生成 `hello.md`（591 字节），完整走通了「理解意图 → 调用写文件工具 → 调用读文件工具确认 → 输出总结」的 Agent 执行循环。

## 3. 非研发视角的第一眼产品观察

1. **「万物皆插件」在安装阶段就能直观感知**：
   拉取依赖时可以看到 `dsh` 将核心能力拆成了上百个细粒度独立插件包，例如：
   - `dsh-compaction-basic` / `dsh-compaction-tool-result-pruner`（上下文压缩与工具结果裁剪）
   - `dsh-user-approval` / `dsh-sandbox-policy`（人工确认与沙盒策略）
   - `dsh-token-meter`（Token 消耗计量）
   - `dsh-mcp-client`（MCP 外部工具接入）
   - `dsh-tool-subagent`（子 Agent 调度）
2. **上手门槛观察（产品/交付视角）**：
   - 对非研发用户而言，首次通过命令行启动时面临网络波动、依赖包数量多、本地环境差异等摩擦；
   - 提供 Web UI 界面和可视化 `Settings → Models` 配置大幅降低了使用门槛，适合作为企业内部工具的交付形态基础。

## 4. 下一步

克隆 `deepseek-ai/deepseek-harness` 官方源码到本地，从目录结构入手，正式拆解 Agent 主循环与工具调用机制。
