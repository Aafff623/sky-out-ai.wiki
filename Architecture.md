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
| `training-common` | Result、JWT、Green、工具常量 |
| `training-pojo` | entity / DTO / VO（评论为 Mongo 文档） |
| `training-server` | 业务；`TrainingApplication` |

Controller 分区：`/client` · `/store` · `/upload` · `/sensitive`。

## AI 编排

客服小锦：流式模型 + Redis 记忆 + RAG + Tools（见 [AI-Modules](AI-Modules)）。

## 不要随意拆的地方

- JWT 双拦截器与登录白名单  
- `LangChain4jConfiguration` 装配顺序  
- 前端硬编码 WS/HTTP 主机（改则三处同步）  
