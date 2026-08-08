# FAQ

## 「满香宜」和「锦食坊」是同一个系统吗？

不是。`docs/苍穹外卖文档/` 里的论文 / 开题是 2023 传统版叙事（满香宜），**不含现行 AI**。现行实现以 `code/` + [`CONTEXT.md`](https://github.com/Aafff623/sky-out-ai/blob/main/CONTEXT.md) + `_conv/AI模块设计.md` 为准。

## 天气问答是实时天气吗？

不是。客服提示词里有口语化天气能力，**没有**独立 Weather Tool / 实时天气 API。

## 浏览记录会影响推荐排序吗？

`item_views` 会采集上报，但**当前推荐算法不读浏览记录排序**。候选以启售菜品为主。

## 后端重启后知识库 RAG 失效？

`local` profile 用 `InMemoryEmbeddingStore`，进程重启后向量丢失，需在商家端重新 embed。详见 [Troubleshooting](Troubleshooting)。

## 改后端主机后客服连不上？

部分页面硬编码 `localhost:8848` / `ws://localhost:8848`（商家端客服页、小程序 AI/客服页）。改主机必须同步改这些文件。

## 商家端 / 小程序有单元测试吗？

没有。后端有四层自动化测试（integration / ai / mock 等，本机曾跑通 65 绿）。前端靠 `build:prod` / `type-check` 与手工演示。

## Wiki 和仓库 docs 谁为准？

- 操作手册 / FAQ → Wiki  
- 领域硬约束 / Agent 门禁 → `CONTEXT` / `AGENTS`（版本化，优先）  
冲突时以代码与 `CONTEXT` 为准，并回写文档。
