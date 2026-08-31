# Architecture

一页速览。细节与硬约束以仓库 [`CONTEXT.md`](https://github.com/Aafff623/sky-out-ai/blob/main/CONTEXT.md) 为准，**勿把本页当唯一事实源**。

## 三端

```text
微信小程序 / Vue3 商家端
        │ JWT（authentication / token）
        ▼
Spring Boot :8848
  ├─ MySQL · Redis · MongoDB · MinIO
  └─ 百炼 Qwen · Green · 微信
```

## 后端模块

| Maven 模块 | 职责 |
|---|---|
| `training-common` | 横切基座：Result 封装、JWT、阿里云 Green 客户端（`GreenTextScan`）、MinIO、ThreadLocal 上下文、常量与枚举 |
| `training-pojo` | 纯数据层：`entity` / `dto` / `vo` / `query` |
| `training-server` | 全部业务逻辑与 AI 编排；启动类 `TrainingApplication`；测试四层见下 |

Controller 按受众分区，共 32 个：`client` 16（小程序侧，含 AI 助手、评论扩写、客服）、`store` 14（商家侧，含知识库、敏感词、报表）、`upload` 与 `health` 各 1。同一资源（菜品、订单）在两侧各有入口，互不串权限。

## 认证

双 JWT 拦截器，各配登录 / 公开浏览白名单：

| 请求头 | 拦截器 | 守护范围 |
|---|---|---|
| `token`（商家端） | `JwtTokenStoreInterceptor` | `/store/**` |
| `authentication`（用户端） | `JwtTokenClientInterceptor` | `/client/**` |

已知例外：`/store/customer-service/**` 当前临时排除在 JWT 校验之外（WebSocket 通道），生产化前需补 WS 层鉴权。

## AI 编排

装配点在 `LangChain4jConfiguration`，客服「小锦」用 `AiServices.builder()` 显式组装（聊天模型 + 流式模型 + 记忆 + RAG + Tools）：

- **记忆**：`MessageWindowChatMemory` 窗口 20 条，自研 `RedisChatMemoryStore` 持久化到 Redis
- **RAG**：`EmbeddingStoreContentRetriever`，`maxResults=2`、`minScore=0.6`；向量库按 profile 切换（`local` 内存 / `do` Redis Stack）
- **Tools**：`DishRecommendTool`（随机 6 道 / 偏好推荐，回调业务 Service）、`OrderTool`（查单）——LLM 不直接访问数据库
- **人设**：提示词外置 `resources/Consultant.txt`

流式链路：`TokenStream` → Reactor `Flux` → SSE 三事件 `DATA(1001)` / `PARAM(1003)` / `STOP(1002)`。工具的结构化结果按 `requestId` 写入 `ToolResultHolder` 带外传输，回答完成时随 `PARAM` 推给前端渲染卡片——文本与卡片因此解耦。

推荐降级（`AiAssistantServiceImpl`）：无偏好直接走传统规则；有偏好压缩候选（前 10 道菜、极简提示词）+ 12 秒超时包裹百炼调用；超时 / 解析失败 / 异常三处均回落规则推荐。

模块细节与演示路径见 [AI-Modules](AI-Modules)。

## 数据层

| 存储 | 内容 |
|---|---|
| MySQL `cq_take_out` | 18 表 = 传统 11（`dish` / `orders` / `shopping_cart`…）+ AI 5（`knowledge_base` / `sensitive` / `item_views` / `customer_service_session` / `knowledge_base_redis`）+ 履约辅助 2（`shop_info` / `pickup_code`） |
| MongoDB | 评论 / 回复文档 |
| Redis | 业务缓存、会话记忆；`do` 环境兼作向量库（Redis Stack） |
| MinIO | 菜品图、知识库文件 |

辅助设施：`AutoFillAspect` + `@AutoFill` 公共字段自动填充；`OrderTask` 定时处理超时 / 派送中订单；`GlobalExceptionHandler` 全局异常归口；`CustomerServiceWebSocketServer` 单端点按 `userType` 分流用户与商家客服。

## 测试布局

`training-server/src/test` 四层：`base/`（集成基类）→ `integration/`（13 个真实中间件 API 测试，与 Controller 对称）→ `ai/`（真实调百炼）→ `mock/`（JWT 拦截与参数边界）。前端以 `build:prod` / `type-check` 构建门禁代替单测。

## 不要随意拆的地方

- JWT 双拦截器与登录白名单（两侧对称，动一侧要核对另一侧）
- `LangChain4jConfiguration` 装配（模型 / 记忆 / RAG / Tools 在一处显式组装）
- SSE 事件码与 `ToolResultHolder` 带外协议（前后端约定，改动需两端同步）
- 前端硬编码 WS/HTTP 主机（商家端客服页、小程序 AI/客服页，改则同步）
