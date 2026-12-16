<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Wenjian Mo (@mmmmiss) — Backend & AI Systems Engineer" src="./assets/banner-dark.svg" width="100%" />
  </picture>

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=3000&pause=1200&color=A78BFA&center=true&vCenter=true&width=560&height=40&lines=Building+reliable+backends+with+Java+21+%26+Spring;Shipping+evaluable+AI+agents+with+LangGraph+%26+MCP;Benchmarks+over+buzzwords." alt="Typing SVG" />
</div>

### 👋 About Me

- 🔭 专注 **Java 后端** 与 **AI Agent 工程**：高并发、数据一致性，以及可评测、可审计的智能体系统
- ⚡ 习惯用压测、消融实验和单元测试为设计背书，并在文档里写清楚取舍与踩坑
- 🌱 最近在做：LangGraph 多智能体编排 · MCP 读写隔离 · Hybrid RAG 评测 · AI 求职决策助手
- 📫 联系我：[mwj_2029@163.com](mailto:mwj_2029@163.com)

### ✨ Featured Projects

<a href="https://github.com/mmmmiss/opspilot"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-opspilot-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-opspilot-light.svg" /><img alt="OpsPilot" src="./assets/project-opspilot-dark.svg" width="49.5%" /></picture></a>&nbsp;<a href="https://github.com/mmmmiss/Job-Worth"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-jobworth-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-jobworth-light.svg" /><img alt="职得投 Job-Worth" src="./assets/project-jobworth-dark.svg" width="49.5%" /></picture></a>

<a href="https://github.com/mmmmiss/freshmart"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-freshmart-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-freshmart-light.svg" /><img alt="FreshMart" src="./assets/project-freshmart-dark.svg" width="49.5%" /></picture></a>&nbsp;<a href="https://github.com/mmmmiss/zhiguang-community"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-zhiguang-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/project-zhiguang-light.svg" /><img alt="知光 Zhiguang" src="./assets/project-zhiguang-dark.svg" width="49.5%" /></picture></a>

<details>
<summary><b>📋 展开查看项目亮点与文档</b></summary>
<br />

**[OpsPilot](https://github.com/mmmmiss/opspilot)** — 企业级故障分诊与运维多智能体平台
- LangGraph Supervisor + 原生 `interrupt()` 实现可持久化的人工审批（HITL）；只读诊断 / 写操作两个 MCP 服务物理隔离，写操作需短期 HMAC 审批令牌 + 4 级 RBAC
- `bge-m3` + BM25 + RRF + Reranker 混合检索：`MRR@5 0.9833`、`Hit@3 100%`；批量向量化 `236s → 8.6s`（27×）
- 📄 [架构设计](https://github.com/mmmmiss/opspilot/blob/main/docs/ARCHITECTURE.md) · [RAG 消融评测](https://github.com/mmmmiss/opspilot/blob/main/docs/benchmarks/m3-hybrid-rag-eval.md) · [Agent 评测报告](https://github.com/mmmmiss/opspilot/blob/main/docs/benchmarks/m5-agent-eval-report.md)

**[职得投 Job-Worth](https://github.com/mmmmiss/Job-Worth)** — 面向大学生的 AI 求职岗位准入核验与决策助手
- Chrome / Edge MV3 浏览器扩展（在 BOSS 直聘岗位页即点即判）+ React 18 / TypeScript Web 端 + FastAPI 后端；个人画像仅存浏览器本地，隐私与模型调用严格隔离
- 拆解为「AI 结构化提取并绑定原文证据 → 人工复核可追溯 → 确定性规则引擎输出 MATCH / CONFLICT / UNKNOWN 三态结论」，硬性冲突优先于分数，配套 20 份 JD 评测集
- 📄 [在线体验](https://37ognqb9p4zee5te1g2.traesite.cn/) · [演示视频](https://www.bilibili.com/video/BV1Aukfz8EAQ) · [技术设计](https://github.com/mmmmiss/Job-Worth/blob/main/docs/04-technical-design.md) · [决策记录](https://github.com/mmmmiss/Job-Worth/blob/main/docs/11-decision-log.md)

**[FreshMart](https://github.com/mmmmiss/freshmart)** — 社区生鲜预售履约系统
- Redis Lua 原子预占 + MySQL 账本 / 流水兜底，200 并发抢 10 件零超卖；退款状态机 + 渠道幂等键，5 个自提点对账差额为 0
- 下单 SQL `18 → 9` 条，P99 `500ms → 190ms`；9 个定时任务用 Redisson 锁防多实例重复执行
- 📄 [领域模型](https://github.com/mmmmiss/freshmart/blob/main/docs/02-%E9%A2%86%E5%9F%9F%E6%A8%A1%E5%9E%8B%E4%B8%8E%E8%A1%A8%E7%BB%93%E6%9E%84.md) · [性能优化与故障复盘](https://github.com/mmmmiss/freshmart/blob/main/docs/10-%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E4%B8%8E%E6%95%85%E9%9A%9C%E5%A4%8D%E7%9B%98.md) · [自研压测器](https://github.com/mmmmiss/freshmart/blob/main/tools/loadtest/OrderLoadTest.java)

**[知光 Zhiguang](https://github.com/mmmmiss/zhiguang-community)** — 图文知识社区后端（基于开源项目的二次工程实践）
- 位图存点赞事实 + Kafka 异步聚合，压测 4,097 req/s 且 MySQL 计数写入 0 次；ES `search_after` 深分页第 1 / 100 页耗时持平
- 修复热 key 探测器并发丢计数（8 线程下丢失 81% → 精确计数）、空闲 key 内存泄漏与 Kafka 毒丸消息阻塞
- 📄 [HotKeyDetector 修复](https://github.com/mmmmiss/zhiguang-community/blob/main/backend/src/main/java/com/tongji/cache/hotkey/HotKeyDetector.java) · [对应单测](https://github.com/mmmmiss/zhiguang-community/blob/main/backend/src/test/java/com/tongji/cache/hotkey/HotKeyDetectorTest.java)

</details>

### 🛠 Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cpy%2Cfastapi%2Creact%2Cts%2Cmysql%2Cpostgres%2Credis%2Ckafka%2Celasticsearch%2Cdocker%2Cgit%2Clinux&perline=14&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cpy%2Cfastapi%2Creact%2Cts%2Cmysql%2Cpostgres%2Credis%2Ckafka%2Celasticsearch%2Cdocker%2Cgit%2Clinux&perline=14&theme=light" />
    <img alt="Tech Stack" src="https://skillicons.dev/icons?i=java%2Cspring%2Cpy%2Cfastapi%2Creact%2Cts%2Cmysql%2Cpostgres%2Credis%2Ckafka%2Celasticsearch%2Cdocker%2Cgit%2Clinux&perline=14&theme=dark" />
  </picture>
</p>

<p align="center">
  <code>LangGraph</code>&nbsp; <code>MCP</code>&nbsp; <code>Spring AI</code>&nbsp; <code>Hybrid RAG</code>&nbsp; <code>pgvector</code>&nbsp; <code>Redisson</code>&nbsp; <code>Canal</code>&nbsp; <code>JUnit 5</code>&nbsp; <code>pytest</code>&nbsp; <code>JMeter</code>
</p>

<!--
  贡献贪吃蛇：推送后在 Actions 里手动运行一次 "Generate Contribution Snake"，再取消下面的注释

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mmmmiss/mmmmiss/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mmmmiss/mmmmiss/output/github-contribution-grid-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/mmmmiss/mmmmiss/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="" src="./assets/footer-dark.svg" width="100%" />
</picture>
