# Troubleshooting

## 后端起不来

1. MySQL80 是否 Running；库是否已导入 `cq_take_out.sql`  
2. `up-native.ps1` 后 6379 / 27017 / 9005 是否 LISTEN  
3. profile 是否为 `local`；环境变量是否齐全  
4. 端口 8848 是否被占用  

## AI 接口 403 / 无响应

- 百炼模型是否开通（`qwen-plus-latest` / `text-embedding-v4`）  
- `ALIBABA_CLOUD_BAILIAN_ACCESS_KEY` 是否有效  
- 敏感词鉴权失败 → 检查 RAM 是否授 Green 相关权限  

## RAG 答非所问 / 空检索

- `local` 重启后是否重新 embed  
- 知识库文档是否上传成功  
- `minScore=0.6` 过严时检索可能为空（属配置行为）  

## 小程序登录失败

- `Wechat_APP_ID` / `SECRET` 与 `manifest.json` appid 是否一致  
- 开发者工具合法域名 / 详情里是否勾选不校验（本地调试）  

## WebSocket 连不上

核对硬编码主机是否仍为 `localhost:8848`，与后端实际地址一致。

## 测试

```bash
cd code/web/training-web
mvn test -pl training-server -am
```

需本机中间件已起；AI 用例会真实调百炼。
