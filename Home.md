# Hermes Agent 简介

**Hermes Agent** 是由 [Nous Research](https://nousresearch.com) 开发的开源、可自托管的自主 AI 智能体（Autonomous AI Agent）。它不像绑在 IDE 上的编码助手，也不是套壳单一 API 的聊天机器人，而是一个**运行越久、能力越强**的智能体——常驻在你的终端、各类即时通讯平台与服务器上，通过工具调用真正操作系统。

> The self-improving AI agent built by Nous Research —— 唯一内置「学习闭环」的智能体：从经验中创建技能、在使用中自我改进、跨会话不断加深对你的理解。

## 核心特点

- **闭环式自我学习** — 自主创建并迭代技能（Skill）、周期性沉淀记忆、基于 FTS5 的跨会话召回与 LLM 摘要，并可通过 [Honcho](https://github.com/plastic-labs/honcho) 进行辩证式用户建模。
- **跨会话持久记忆** — 记住你的身份、偏好、环境细节与经验教训，越用越贴合你。
- **20+ 平台网关** — 同一个智能体即可接入 Telegram、Discord、Slack、WhatsApp、Signal、Email、飞书、企业微信、钉钉、Microsoft Teams 等 20+ 平台，且拥有完整工具权限。
- **模型 / 供应商无关** — 支持 Nous Portal、OpenRouter、OpenAI，或任意兼容端点，可在工作流中途切换模型。
- **随处运行** — 6 种终端后端：本地、Docker、SSH、Daytona、Singularity、Modal；可跑在 5 美元 VPS、GPU 集群，或近乎零成本的 Serverless 环境（闲置自动休眠）。
- **子代理与并行** — 派生隔离的子代理（subagent）并行处理任务；`execute_code` 以程序化工具调用把多步流程压缩为单次推理。
- **定时自动化与 Bot 模式** — 内置 Cron 定时任务，可向任意平台投递结果；Bot 模式可组建专职机器人团队在群聊中协作。
- **高度可扩展** — 插件、MCP 服务器、自定义工具、Webhook 触发与完整的 Python 生态；技能遵循开放标准，可经 Skills Hub 分享。

## 典型用途

软件研发、研究调查、系统运维、数据分析、内容创作、智能家居控制，以及任何受益于「持久上下文 + 完整系统权限」的场景。

## 快速开始

```bash
# 一键安装（Linux / macOS / WSL2，仅命令行版）
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# 首次配置：一条 OAuth 即可接入模型与工具网关
hermes setup --portal

hermes                  # 交互式对话
hermes chat -q "你好"    # 单次提问
```

Windows（原生 PowerShell）：`iex (irm https://hermes-agent.nousresearch.com/install.ps1)`

## 相关链接

- 官方网站：https://hermes-agent.nousresearch.com/
- 官方文档：https://hermes-agent.nousresearch.com/docs
- 开源仓库：https://github.com/NousResearch/hermes-agent
- Nous Research：https://nousresearch.com/
