<div align="center">
  <img alt="Wenjian Mo (@mmmmiss) — Backend & AI Systems Engineer" src="./assets/banner.jpg" width="100%" />

  <br />

  <h3>Hi there 👋, I'm Wenjian Mo <code>@mmmmiss</code></h3>

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=3000&pause=1200&color=A78BFA&center=true&vCenter=true&width=600&height=38&lines=Backend+%26+AI+Systems+Engineer+%C2%B7+Open+to+opportunities;Building+reliable+backends+with+Java+21+%26+Spring;Shipping+evaluable+AI+agents+with+LangGraph+%26+MCP;Crafting+local-first+desktop+%26+CLI+tools+with+Electron+%26+Go" alt="Typing SVG" />
</div>

### 👋 About Me

- 🔭 专注 **Java 后端**、**AI Agent 工程** 与 **本地优先桌面/CLI 工具**：高并发、可评测智能体，以及克制好用的工程产品
- ⚡ 习惯用压测、消融实验和自动化单测为设计背书，并在文档里写清楚取舍与踩坑
- 🌱 最近在做：DeskSill 4K 沉浸自习室与 AI 插件工作台 · LangGraph 多智能体编排 · MCP 读写隔离 · 离线代理诊断 CLI
- 📫 联系我：[mwj_2029@163.com](mailto:mwj_2029@163.com)

### ✨ Featured Projects

<a href="https://github.com/mmmmiss/DeskSill"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-desksill-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-desksill-light.svg" /><img alt="DeskSill" src="./assets/project-desksill-dark.svg" width="49.5%" /></picture></a>&nbsp;<a href="https://github.com/mmmmiss/opspilot"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-opspilot-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-opspilot-light.svg" /><img alt="OpsPilot" src="./assets/project-opspilot-dark.svg" width="49.5%" /></picture></a>

<a href="https://github.com/mmmmiss/Job-Worth"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-jobworth-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-jobworth-light.svg" /><img alt="职得投 Job-Worth" src="./assets/project-jobworth-dark.svg" width="49.5%" /></picture></a>&nbsp;<a href="https://github.com/mmmmiss/proxydoc"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-proxydoc-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-proxydoc-light.svg" /><img alt="proxydoc" src="./assets/project-proxydoc-dark.svg" width="49.5%" /></picture></a>

<details>
<summary><b>📋 展开查看项目亮点与文档</b></summary>
<br />

**[DeskSill](https://github.com/mmmmiss/DeskSill)** — 本地离线 4K 沉浸自习室 & 模块化桌面工作台
- Electron 34 + React 19 + TypeScript + SQLite（sql.js）纯本地桌面端（Windows / macOS 双端），集成 6 款 4K 静谧书房与 4 款真 4K 实拍动态窗景、7 首内置纯音乐与 6 种自然白噪音混播，以及 Windows WASAPI 底层勿扰静音（屏蔽微信/QQ 等提示音）
- 6 大核心模块自由开关（签到 365 天热力图、番茄钟、待办进度、双链 Markdown 笔记、思维导图、流程图），内置 AI Agent 插件工坊与隔离运行时，支持一句话 60 秒生成并热装离线插件，配套 53 项自动化单测与双端 CI 自动发版
- 📄 [中文文档](https://github.com/mmmmiss/DeskSill/blob/main/README.md) · [v1.2.0 下载 (Win / Mac)](https://github.com/mmmmiss/DeskSill/releases/latest) · [插件运行时](https://github.com/mmmmiss/DeskSill/tree/main/electron/plugins)

**[OpsPilot](https://github.com/mmmmiss/opspilot)** — 企业级故障分诊与运维多智能体平台
- LangGraph Supervisor + 原生 `interrupt()` 实现可持久化的人工审批（HITL）；只读诊断 / 写操作两个 MCP 服务物理隔离，写操作需短期 HMAC 审批令牌 + 4 级 RBAC
- `bge-m3` + BM25 + RRF + Reranker 混合检索：`MRR@5 0.9833`、`Hit@3 100%`；批量向量化 `236s → 8.6s`（27×）
- 📄 [架构设计](https://github.com/mmmmiss/opspilot/blob/main/docs/ARCHITECTURE.md) · [RAG 消融评测](https://github.com/mmmmiss/opspilot/blob/main/docs/benchmarks/m3-hybrid-rag-eval.md) · [Agent 评测报告](https://github.com/mmmmiss/opspilot/blob/main/docs/benchmarks/m5-agent-eval-report.md)

**[职得投 Job-Worth](https://github.com/mmmmiss/Job-Worth)** — 面向大学生的 AI 求职岗位准入核验与决策助手
- Chrome / Edge MV3 浏览器扩展（在 BOSS 直聘岗位页即点即判）+ React 18 / TypeScript Web 端 + FastAPI 后端；个人画像仅存浏览器本地，隐私与模型调用严格隔离
- 拆解为「AI 结构化提取并绑定原文证据 → 人工复核可追溯 → 确定性规则引擎输出 MATCH / CONFLICT / UNKNOWN 三态结论」，硬性冲突优先于分数，配套 20 份 JD 评测集
- 📄 [在线体验](https://37ognqb9p4zee5te1g2.traesite.cn/) · [演示视频](https://www.bilibili.com/video/BV1Aukfz8EAQ) · [技术设计](https://github.com/mmmmiss/Job-Worth/blob/main/docs/04-technical-design.md) · [决策记录](https://github.com/mmmmiss/Job-Worth/blob/main/docs/11-decision-log.md)

**[proxydoc](https://github.com/mmmmiss/proxydoc)** — 离线、零 AI 依赖、确定性的本地代理与 TUN 配置诊断 CLI
- 单一静态 Go 二进制文件，4 层只读探测（系统代理 / TUN 与路由 / Shell 环境变量 / Git 配置）覆盖 macOS / Linux / Windows / WSL2 网络脑裂排查
- 内置 6 条确定性冲突规则（含 WSL2 NAT 回环隔离）、`--redact` 脱敏分享与 `--json` 结构化输出，可作为 AI Agent 离线诊断工具
- 📄 [中文文档](https://github.com/mmmmiss/proxydoc/blob/main/README_CN.md) · [Releases 下载](https://github.com/mmmmiss/proxydoc/releases) · [Agent Skill](https://github.com/mmmmiss/proxydoc/blob/main/SKILL.md)

</details>

### 🛠 Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cgo%2Cpy%2Cfastapi%2Creact%2Cts%2Celectron%2Cmysql%2Cpostgres%2Credis%2Ckafka%2Celasticsearch%2Cdocker%2Cgit%2Clinux&perline=16&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cgo%2Cpy%2Cfastapi%2Creact%2Cts%2Celectron%2Cmysql%2Cpostgres%2Credis%2Ckafka%2Celasticsearch%2Cdocker%2Cgit%2Clinux&perline=16&theme=light" />
    <img alt="Tech Stack" src="https://skillicons.dev/icons?i=java%2Cspring%2Cgo%2Cpy%2Cfastapi%2Creact%2Cts%2Celectron%2Cmysql%2Cpostgres%2Credis%2Ckafka%2Celasticsearch%2Cdocker%2Cgit%2Clinux&perline=16&theme=dark" />
  </picture>
</p>

<p align="center">
  <code>LangGraph</code>&nbsp; <code>MCP</code>&nbsp; <code>Spring AI</code>&nbsp; <code>Hybrid RAG</code>&nbsp; <code>pgvector</code>&nbsp; <code>Electron</code>&nbsp; <code>SQLite</code>&nbsp; <code>Redisson</code>&nbsp; <code>Canal</code>&nbsp; <code>JUnit 5</code>&nbsp; <code>pytest</code>&nbsp; <code>JMeter</code>
</p>

### 🐍 Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mmmmiss/mmmmiss/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mmmmiss/mmmmiss/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/mmmmiss/mmmmiss/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="" src="./assets/footer-dark.svg" width="100%" />
</picture>
