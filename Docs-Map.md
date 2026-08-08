# Docs-Map

仓库文档怎么对照读，避免把传统毕设当成现行 API。

## 推荐阅读顺序

1. 根 [`README.md`](https://github.com/Aafff623/sky-out-ai/blob/main/README.md) — 人读上手  
2. [`CONTEXT.md`](https://github.com/Aafff623/sky-out-ai/blob/main/CONTEXT.md) — 领域硬约束  
3. [`AGENTS.md`](https://github.com/Aafff623/sky-out-ai/blob/main/AGENTS.md) — Agent 门禁  
4. 分端 `docs/contexts/{api,admin,weapp}/CONTEXT.md`  
5. `code/` 源码  

## 对照表

| 你想知道 | 去哪看 | 别去哪 |
|---|---|---|
| 现行端口 / 存储 / AI 边界 | `CONTEXT.md` | 2023 论文正文当 API |
| 共享用词（锦食坊 / 小锦） | `LANGUAGES.md` | 自造同义词 |
| AI 论文扩写结构 | `_conv/AI模块设计.md` | 满香宜论文当 AI 真相 |
| 传统外卖母版 | `docs/苍穹外卖文档/`（满香宜） | 与 code AI 混谈 |
| 本机中间件 | `deploy/local/README.md` | 过期 VM 步骤当默认 |
| Agent 任务流 | `docs/agents/workflow.md` | 把 Wiki 当 PRD |
| 交接快照 | `docs/outputs/handoff/` | 复制粘贴进 Wiki 全文 |

## 命名提醒

| 正确 | 避免 |
|---|---|
| 锦食坊 | 满香宜（仅历史叙事） |
| 小锦 | 泛称「AI 机器人」且不指人设 |
| 商家端 / 用户端 | 后台 / 前台乱指三端 |
