# Mini-Program

用户端：`code/uniapp/training-uniapp-master` → 编译到微信小程序。

## 编译

```bash
npm run dev:mp-weixin
# 导入 dist/dev/mp-weixin 到微信开发者工具
```

## Tab / 主链路

| Tab | 路径 | 作用 |
|---|---|---|
| 点餐 | `pages/index` | 分类 · 菜品 · 购物车 · 推荐入口 |
| 消息 | `pages/message` | 小锦 · 人工客服 · 互动消息 |
| 我的 | `pages/user` | 用户信息 |

其他：login · order（外卖/堂食）· address · comment（AI 扩写）。

## 认证

- `uni.login` → `POST /client/user/login`
- 请求头：`authentication`
- AI 聊天超时 45s（流式）

## 注意

`ai-assistant.vue` / `customer-service.vue` 等处硬编码 `http://localhost:8848` / `ws://localhost:8848`。

静态检查：`npm run type-check`。
