# Getting-Started

把锦食坊三端跑到本机，并知道改哪里。

## 环境

| 项 | 要求 |
|---|---|
| JDK | 17 |
| Node | ≥ 18（商家端 / 小程序） |
| Maven | 系统 Maven（无 `mvnw`） |
| 中间件 | MySQL80 · Redis · MongoDB · MinIO（见 [Local-Deploy](Local-Deploy)） |
| 云服务 | 百炼（Qwen）· 内容安全 Green · 微信小程序 |

必填环境变量（**只写名称，勿提交明文**）：

| 变量 | 用途 |
|---|---|
| `ALIBABA_CLOUD_ACCESS_KEY_ID` / `SECRET` | OSS、Green |
| `ALIBABA_CLOUD_BAILIAN_ACCESS_KEY` | 百炼大模型 |
| `Wechat_APP_ID` / `Wechat_SECRET` | 小程序登录 |

## 常用命令

```powershell
# 中间件
powershell -File deploy\local\up-native.ps1

# 后端（仓库内）
cd code\web\training-web\training-server
mvn spring-boot:run -DskipTests "-Dspring-boot.run.profiles=local"
# → http://127.0.0.1:8848

# 商家端
cd code\vue\training-vue3-main
npm install
npm run dev
# → http://127.0.0.1:9527  （admin / 123456）

# 小程序
cd code\uniapp\training-uniapp-master
npm install
npm run dev:mp-weixin
# 微信开发者工具导入 dist\dev\mp-weixin
```

首次还需：导入 `code/web/training-web/sql/cq_take_out.sql`；商家端上传 `assets/images/dishes/` 菜品图。

## 端口别混

| 端口 | 用途 |
|---|---|
| **8848** | 后端 API |
| **9527** | 商家管理端（proxy `/dev-api` → 8848） |
| **8091** | README 预览壳（根目录 `python -m http.server 8091`） |
| 微信开发者工具 | 小程序产物，不是浏览器端口 |

8091 的 `preview-readme.html` **不是** GitHub Wiki，也不是线上站。勿用 `file://` 打开。

## 推荐演示顺序

1. 商家端登录 → 上传菜品图 / 知识库 / 敏感词  
2. 小程序点餐 → 下单 → 评价页试 AI 四模式扩写  
3. 消息页「小锦」→「想吃辣的」→ 看推荐卡片 → 必要时转人工  

下一步：[Local-Deploy](Local-Deploy) · [AI-Modules](AI-Modules) · [FAQ](FAQ)
