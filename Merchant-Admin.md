# Merchant-Admin

商家管理端：`code/vue/training-vue3-main` · 开发端口 **9527**。

## 登录

- 演示账号：`admin` / `123456`
- 请求头：`token`（JWT）
- 代理：`/dev-api` → `http://localhost:8848`

## 页面地图

| 模块 | 用途 |
|---|---|
| workbench | 工作台数据 |
| order | 订单状态 tab（外卖 / 堂食） |
| dish / setmeal / category | 菜品、套餐、分类 |
| employee | 员工 |
| statistics | ECharts 报表 + 导出 |
| knowledge-base | 知识库上传与向量化 |
| customer-service | 人工客服 WebSocket |
| sensitive | 敏感词 CRUD |
| comment / shop | 评论、店铺 |

## 注意

客服页 WebSocket **硬编码** `ws://localhost:8848/ws/customer-service/{sessionId}/staff`。改后端主机需同步。

质量门禁：`npm run build:prod`（含 vue-tsc）+ lint；无单元测试脚本。
