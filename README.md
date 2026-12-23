<!--
  GitHub 个人主页 README（xiyangsuna/xiyangsuna 仓库根目录 README.md）
  状态：可直接粘贴。推送顺序：先推 CommercePilot 主线批次（含 v19 截图），再推本文件。
  联系方式用 GitHub 链接占位（用户 2026-12-16 决定暂不放邮箱）。所有数字溯源见文件末尾注释，发布时可保留注释（不渲染）。
-->

## 你好，我是 sang 👋

**我做能落地的多 Agent 产品：把 RAG、工具调用、评测、Prompt 四件套逐项做成可点开验证的工程证据——旗舰项目 CommercePilot 是面向单商家真实运营的电商 Agent 产品，已做到 PostgreSQL 企业级架构、2,030 项测试全绿、数据不足时降级给带置信度的结论并明示缺口。**

*I build production-grade multi-agent products and ship each capability — RAG, tool calling, evaluation, prompt engineering — as verifiable evidence. My flagship, CommercePilot, is a real e-commerce agent product for single-merchant operations, running on PostgreSQL with 2,030 passing tests; it degrades to confidence-graded conclusions with named gaps when evidence runs short.*

🛠️ **在做**：CommercePilot（电商多 Agent 运营产品）· EarningRouter（全网比价）· Zhiji（个人 AI 沟通教练）
💬 **联系方式**：[GitHub](https://github.com/xiyangsuna)（Issue / 私信均可）

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

### 🚀 CommercePilot — 多智能体电商运营分析产品（单商家真实闭环）

[![CI](https://github.com/xiyangsuna/commercepilot/actions/workflows/ci.yml/badge.svg)](https://github.com/xiyangsuna/commercepilot/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/badge/coverage-82.02%25-brightgreen)](https://github.com/xiyangsuna/commercepilot/actions/runs/51326012081)
[![Tests](https://img.shields.io/badge/tests-2%2C030%20passed-blue)](https://github.com/xiyangsuna/commercepilot/actions/runs/51326011974)

**在线展示**：[运营端](https://xiyangsuna.github.io/commercepilot/) · [管理后台](https://xiyangsuna.github.io/commercepilot/admin.html) · **仓库**：https://github.com/xiyangsuna/commercepilot

![CommercePilot Codex 式工作台：真实回答链路](https://raw.githubusercontent.com/xiyangsuna/commercepilot/main/docs/screenshots/v19-declutter-workbench/03-thread-chain.png)

给单商家自用开店的多 Agent 分析产品：10 个 Agent 围绕选品决策、上架物料、客服处理、热点日报、经营复盘五件日常闭环工作。主界面是 **Codex 式工作台**（线程边栏+对话流），Agent 回答全程真实可见——计划理由→工具证据→反思→补查→Critic 质疑→带引用的结论；每条断言必须引用证据，**证据不足时先自动排查修复，穷尽手段后给带置信度的降级结论并列明缺口**，不以模拟数据凑数、不编造方向。

- **运行时**：模型驱动循环为核心推理引擎——意图识别→问题拆解为可见待办→模型流式思考并自选工具与参数→结果回喂反思补查→流式结论（每步可见，工具决策全留痕）；LangGraph 编排骨架（审批 interrupt / checkpoint 续跑）+ 四道缰绳（步数预算、成本上限、证据增量、Critic 风险标注）；统一 Task/Run 协议（事件按 seq 重放、Outbox 幂等派发、租约 fencing、审批绑定版本哈希）；模型可选择（全局+四角色路由持久化，Qoder 官方 SDK 真流式接入，其他平台填 key 即通）
- **真实回答链路**：证据引用覆盖率 100%、无证据结论拦截率 100%、运行中 steer 插话实测 206ms 生效；任务受理 p95 0.50s、工具事件可见 p95 0.14s、未批准写动作执行 0、多专家协作 99/99（288 次委派=288 个真实子运行）
- **企业级数据面**：PostgreSQL 16 + pgvector、连接池、真实 API 数据面（12 源真请求验证）+ Crawl4AI 公开页抽取层（证据带来源/时间/哈希）；核心读端点 P95 ≤ 78ms（选品首屏 145ms，预算 1s）；试用数据迁移 122 表 / 3,219 行逐表全一致
- **Freefall 集成**：借开源 Skydive 平替 Freefall（MIT）的两级模型分工（规划模型+快速决策模型）、dry-run 全写动作预览、浏览器帧证据循环、MCP 对外暴露（写调用落审批）
- **评测体系**：四类黄金集 79/79、LLM Judge 一致率 1.0（κ 1.0）、Critic 拦截率 100%、RAG Recall@5 1.0、LoRA 微调 v2 准确率 0.9429（规则基线 0.600）
- **工程证据**：2,030 项后端测试全绿（CI #128 全量，E4+M3 轮本地真实 PG 2,026/16/0）、覆盖率 82.02%（coverage-gate #45）（10 核心模块全过 70% 门禁，Eval Gate #9 已绿）、OpenSpec 规格先行、Langfuse 全链路观测、27 家模型预设（LiteLLM 网关）
- **诚实标注**：三家联盟 API 等外部能力标 `needs_key`（接入点已落地、填 key 即通），不冒充已具备

面试讲述稿：[docs/interview-talking-points.md](https://github.com/xiyangsuna/commercepilot/blob/main/docs/interview-talking-points.md) · 开发难点全记录：[docs/dev-challenges-and-solutions.md](https://github.com/xiyangsuna/commercepilot/blob/main/docs/dev-challenges-and-solutions.md) · 能力矩阵：[docs/capability-matrix.md](https://github.com/xiyangsuna/commercepilot/blob/main/docs/capability-matrix.md)

#### English summary

CommercePilot is a multi-agent analysis product for a single merchant running their own store: 10 agents working five daily loops — product selection, listing materials, customer support, hotspot daily, and business review — behind a Codex-style workbench where every answer shows its real chain (plan rationale → tool evidence → reflection → re-query → Critic challenge → cited conclusion; 100% citation coverage, 100% no-evidence interception). It runs on PostgreSQL 16 + pgvector with a real-API data plane, passes 2,030 backend tests (CI #128; E4+M3-round local real-PostgreSQL suite 2,026/16/0) at 82.02% coverage (coverage-gate #45), integrates Freefall-style two-tier planner/decider models, dry-run write previews, and MCP tool exposure, and degrades to confidence-graded conclusions with named gaps instead of dead-ending when evidence runs short.

## 能力证据（每项可点进仓库核对）

| 能力 | 项目证据 | 实测数字 |
|---|---|---|
| Agent 运行时 | LangGraph 编排骨架 + 自主循环 Agent（四道缰绳）、10 Agent 团队、Critic 终审门禁、统一 Task/Run 协议（事件重放/Outbox/租约/审批绑版本） | 受理 p95 0.50s、事件可见 p95 0.14s、未批准写执行 0 |
| 多 Agent 协作 | Supervisor 计划校验（DAG/授权交集）+ 专家真实委派（child run） | 协作 99/99；288 次委派=288 个真实子运行 |
| 真实回答链路 | 计划理由→工具证据→反思→补查→Critic→引用结论全程事件流可见；steer 插话、协作取消、真流式 | 引用覆盖率 100%；无证据拦截 100%；steer 206ms |
| RAG | 多路检索 + 重排序 + Rewrite + 溯源引用；bge 向量路 A/B 未达标按门禁保留 TF-IDF | Recall@5 1.0、MRR 0.9884 |
| Function Calling / 工具健壮性 | MCP 工具注册表 + 健壮层（超时/退避重试/幂等/权限域/审计）+ MCP 对外暴露（写调用落审批） | 故障注入五场景全绿 |
| 评测体系 | 四类黄金集 + 对抗集 + 多路 Judge + Badcase 五分类归因 + 发布门禁 | 黄金集 79/79；LLM Judge 一致率 1.0（κ 1.0）；Critic 拦截 100%、误杀 0% |
| Prompt / 上下文工程 | 分层提示 + 引用护栏 + 上下文组装/压缩/注入防御 | 长上下文引用覆盖率 1.0 |
| 微调 | LoRA SFT 数据管线 + 真跑 + 前后对比（v1 未超规则如实记录） | v2 准确率 0.9429（规则 0.600、基座 0.200），难子集 0.30→0.90 |
| 后端与数据 | FastAPI + PostgreSQL 16/pgvector + 连接池 + pg_dump 备份 + 迁移脚本；Crawl4AI 公开页抽取层 | 迁移 122 表 / 3,219 行逐表全一致；核心读 P95 ≤ 78ms |
| 自动化测试 / CI | pytest 分片进 CI + 覆盖率门禁 + SQLite/PG 双跑防偶发失败 | 2,030 passed / 18 skipped / 0 failed（CI #128）；覆盖率 82.02%（coverage-gate #45，门槛 70%） |
| 可观测性 | Langfuse 全链路 trace（轮次/工具/Critic span）+ 评测 scores + Dataset 同步 | 官方 SDK 载荷核查通过，本地 trace 离线兜底可补传 |
| 全栈交付 | React 19 + TypeScript 双端（运营端/管理后台）+ Docker Compose 全栈 + 一键本地运行 | 首屏 0 请求；二次打开 KPI 可见约 1.8s |
| FDE 交付件 | 需求翻译/场景识别/验收模板/培训手册/私有化部署清单 | 见仓库 docs/fde/ 交付工具包 |

能力与证据完整映射：[docs/capability-matrix.md](https://github.com/xiyangsuna/commercepilot/blob/main/docs/capability-matrix.md)

## 其他项目

- **[EarningRouter（盈路）](https://github.com/xiyangsuna/EarningRouter)** · [公网](https://xiyangsuna.github.io/EarningRouter/) — 全球赚钱机会聚合：变现入口/公开职位/参考模式分开标注商业模式与风险；「全网比价」跨 9 渠道算到手价并给出证据（3 个真实商品实测）；数据质量治理把可行动重复率 6.25%→0.00%、活跃集过期占比 23.5%→0.02%；全局中英切换 1,126 词条。
- **[知己 Zhiji](https://github.com/xiyangsuna/zhiji-personal-agent)** · [展示页](https://xiyangsuna.github.io/zhiji-personal-agent/) — 个人 AI 沟通教练：Expo/React Native 移动应用 + FastAPI 模型后端；58 平台数据源矩阵只用可核查的公开数据；AI 连接按数据类型细粒度同意、内容披露边界前置。
- **[LearningRouter](https://github.com/xiyangsuna/LearningRouter)** · [公网](https://xiyangsuna.github.io/LearningRouter/) — 学习信息聚合与个性化学习路径（与 EarningRouter 仅差一个字母，是两个不同项目：此为学习聚合，彼为赚钱机会探索）。当前处于迭代间歇，v1.6.0 已上线。

## 工作方式

- **规格先行**：OpenSpec 写规格、严格校验通过才写代码，任务勾选只认测试证据
- **借用成熟项目，不重复造轮子**：先查官方开放平台与 GitHub 成熟实现（许可证/活跃度/契合度），自研只写薄适配层，借用决策落文档；没思路时先去 GitHub 找同类项目学做法再动手
- **诚实标注**：跑过的写结果，管线就绪的标 pipeline-ready，需密钥的标 needs_key——面试时每个数字都能当场点开核对

## 联系我

- 💬 联系方式：[GitHub](https://github.com/xiyangsuna)
- GitHub：[@xiyangsuna](https://github.com/xiyangsuna)（欢迎在各仓库提 Issue 聊 Agent 落地）

<!--
  数字溯源（不渲染）：
  - 能力矩阵：commercepilot/docs/capability-matrix.md
  - 2,030 passed/18 skipped/0 failed：CI #128 https://github.com/xiyangsuna/commercepilot/actions/runs/51326011974（2026-12-23，真实闭环系统侧轮（观察窗未起算），提交 e357958；E4+M3 轮本地真实 PG 2,026/16/0；E3+M2 轮 CI #121 为 1,996/18/0，E1+M1 轮 CI #117 为 1,970/18/0，历史口径）
  - 覆盖率 82.02%（65,984 行）：coverage-gate #45 https://github.com/xiyangsuna/commercepilot/actions/runs/51326012081
  - 受理 p95 0.50s / 事件可见 0.14s / 未批准写 0 / 协作 99/99 / 288 委派：backend/evidence/agent-first/acceptance-metrics.json
  - 引用覆盖率 100% / 无证据拦截 100% / steer 206ms：docs/codex-workbench-freefall.md（本轮主线验证，收官后以最终证据为准）
  - P95 ≤78ms / 选品首屏 145ms / 迁移 122 表 3,219 行 / 12 源验证：backend/evidence/enterprise-pg/acceptance-summary.md 与试用迁移报告
  - 黄金集 79/79 / Judge / Critic / RAG / LoRA / 27 家预设：docs/capability-matrix.md、docs/eval/
  - EarningRouter 9 渠道 / 1,126 词条 / 6.25%→0.00% / 23.5%→0.02%：EarningRouter/README.md
  - Zhiji 58 平台矩阵：zhiji-personal-agent/README.md
  已同步（2026-12-22）：Codex 内核 P1+P1e 轮收官，测试数/覆盖率以 CI #113 / coverage-gate #38 为准。
-->
