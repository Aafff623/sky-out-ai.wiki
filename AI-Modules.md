# AI-Modules

五大 AI 模块速览。论文向细节见仓库 [`AI模块设计.md`](https://github.com/Aafff623/sky-out-ai/blob/main/docs/%E8%8B%8D%E7%A9%B9%E5%A4%96%E5%8D%96%E6%96%87%E6%A1%A3/_conv/AI%E6%A8%A1%E5%9D%97%E8%AE%BE%E8%AE%A1.md)；**实现以 `code/` 为准**。

## 总览

| 模块 | 谁用 | 要点 |
|---|---|---|
| 智能客服「小锦」 | 用户端 | SSE 流式 · Redis 记忆（窗口 20 / TTL 6h）· RAG · Dish/Order Tools · 转人工 WebSocket |
| 菜品推荐 | 用户端 | 偏好语义 + 关键词/热度降级 |
| 评论 AI | 用户端 | 帮写 / 续写 / 润色 / 精简；可异步自动回复 |
| 知识库 | 商家端 | 文档解析切块向量化 → RAG |
| 敏感词 | 商家端 | 阿里云 Green + 本地 DFA |

## 关键入口（摘要）

| 能力 | 路径 / 通道 |
|---|---|
| AI 助手聊天 | `client/ai-assistant/chat`（SSE） |
| 推荐 | `client/ai-assistant/recommend` |
| 评论扩写 | `POST /client/ai-comment/expand`（type 1–4） |
| 知识库 embed | `/store/knowledgeBase/embed` |
| 敏感词 | `/sensitive` |
| 人工客服 WS | `/ws/customer-service/{sessionId}/{userType}` |

SSE 事件码：DATA(1001) 流式文本 / STOP(1002) 结束 / PARAM(1003) 结构化数据。

## 流式与降级机制

**工具结果带外传输**。Tools 执行时，菜品等结构化结果不经过模型文本，而是按 `requestId` 写入 `ToolResultHolder`；回答完成时随 `PARAM(1003)` 事件推给前端渲染推荐卡片。文本流与卡片数据因此解耦，模型不必复述 JSON。

**推荐降级链**（`AiAssistantServiceImpl`，三处回落保证推荐不因大模型不可用而中断）：

1. 无偏好 → 直接走传统规则，不等大模型
2. 有偏好 → 候选压缩至前 10 道菜 + 极简提示词，百炼调用以 12 秒超时包裹
3. 超时 / 解析失败 / 异常 → 回落关键词 / 热度规则

**敏感词双层过滤**。阿里云 Green（云审核）与本地 DFA 词典在评论 / 回复 Service 内联执行，词库由 `/sensitive` CRUD 维护、即时生效；新增 AI 文本出口需手动接入这层过滤。

## 编排位置

- 装配：`LangChain4jConfiguration`（客服显式 `AiServices.builder`）
- 人设：`resources/Consultant.txt`
- Tools：`DishRecommendTool` · `OrderTool`
- 记忆 key：`training:session:messages:{sessionId}`
- RAG：`maxResults=2` · `minScore=0.6`

## 硬边界（答辩别夸大）

1. 天气 = 提示词口语能力，无实时 API  
2. `item_views` 只采集，不参与推荐排序  
3. 推荐候选以启售**菜品**为主  
4. 大模型失败有规则 / 模板降级  

## 模型

对话：`qwen-plus-latest` · 向量：`text-embedding-v4`（百炼）。
