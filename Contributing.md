# Contributing

本仓以培训 / 毕设维护为主。贡献与 Agent 协作规则在版本化文档里，Wiki **不粘贴**全文。

## 必读

| 文档 | 用途 |
|---|---|
| [`AGENTS.md`](https://github.com/Aafff623/sky-out-ai/blob/main/AGENTS.md) | 硬约束、任务流、安全 |
| [`CONTEXT.md`](https://github.com/Aafff623/sky-out-ai/blob/main/CONTEXT.md) | 领域事实 |
| [`LANGUAGES.md`](https://github.com/Aafff623/sky-out-ai/blob/main/LANGUAGES.md) | 规范用词 |
| [`docs/agents/workflow.md`](https://github.com/Aafff623/sky-out-ai/blob/main/docs/agents/workflow.md) | Issue → PRD → handoff → Review |

## 门禁摘要

1. **PRD 未批准不写功能代码**（骨架 / 文档对齐除外）  
2. Review 先于 commit；未经要求不擅自 push 他人分支策略以外的破坏性操作  
3. 密钥与凭据不入库  
4. 文档与代码冲突 → **以代码为准**，再回写 CONTEXT / AI 补充稿  

## 提交风格

个人项目可用中文 Conventional Commit：`feat|fix|docs|chore(scope): …`

商家端本地规范提交可走 `npm run commit`（git-cz）。
