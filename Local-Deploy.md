# Local-Deploy

本机原生中间件（默认运行时，取代预配虚拟机）。

## 组件

| 服务 | 端口 | 说明 |
|---|---|---|
| MySQL80 | 3306 | Windows 服务，需事先 Running |
| Redis | 6379 | Scoop |
| MongoDB | 27017 | Scoop |
| MinIO | 9005 / 控制台 9006 | Scoop；bucket `training-take-out` |

脚本：[`deploy/local/README.md`](https://github.com/Aafff623/sky-out-ai/blob/main/deploy/local/README.md)

```powershell
powershell -File deploy\local\up-native.ps1
powershell -File deploy\local\down-native.ps1   # 不停 MySQL80
```

## Spring profile

后端使用 **`local`** → `application-local.yml`。

向量 / RAG：`InMemoryEmbeddingStore`（无 RediSearch）。重启后端后重新 embed 知识库。

## 数据导入

```text
code/web/training-web/sql/cq_take_out.sql → MySQL 库 cq_take_out
```

## 历史方案（一般不用）

| 方案 | 说明 |
|---|---|
| profile `dev` | 预配虚拟机 `192.168.64.100` |
| profile `do` | DigitalOcean + SSH 隧道（回退） |

凭据文件 gitignore，正文不写密码。
