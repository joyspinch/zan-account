# ZanAccountServer（纯 Zan 独立商业账号与权益授权中心）

基于 `Zan.Mvc` 通用认证钩子构建的可私有化部署统一账号与商业权益服务端，为 `ZanOffice`、`ZanMind`、`ZanCAD`、`ZanPS` 提供：

- `POST /api/auth/login`：PBKDF2 账号登录，返回 `token`、`entitlementToken`（RS256 签名）、`collabJwt`（HS256 协同令牌）、`entitlements`、`serverUnix`、`offlineUntil`。
- `GET /api/auth/me`：拉取当前登录态并续签权益与协同令牌。
- `POST /api/auth/entitlements/verify`：商业功能（`collab` / `ai` / `cloud_sync`）实时服务端权益核验与续签。
- `GET /api/auth/entitlements/public-key`：对外暴露 RS256 验签公钥 PEM（供发布脚本打入客户端）。
- `POST /api/admin/entitlements/grant`：超级管理员实时发放/更新用户商业权益。

## 编译与启动

```bash
chmod +x build.sh
./build.sh
cd /Users/qq/Desktop/zan-packages-split/zan-account/server
ZAN_ACCOUNT_RSA_KEY_FILE=/path/to/priv.pem \
ZAN_ACCOUNT_RSA_PUB_FILE=/path/to/pub.pem \
ZAN_COLLAB_JWT_SECRET="your-32-char-collab-secret" \
./build/ZanAccountServer
```

## 常用环境变量

- `ZAN_PORT`：监听端口（默认读取 `config/app.json` 中的 `8788`）。
- `ZAN_AUTH_SECRET`：服务端登录令牌密钥（生产环境必须替换为 >= 32 位高熵随机串）。
- `ZAN_ACCOUNT_RSA_KEY_FILE` / `ZAN_ACCOUNT_RSA_PUB_FILE`：RS256 权益签发私钥与公钥路径。
- `ZAN_COLLAB_JWT_SECRET`：与 `Zan.Collab` 协同服务共享的 HS256 JWT 密钥。
- `ZAN_ACCOUNT_SKIP_DEMO_SEED=1`：生产私有化部署时跳过默认 `demo/123456` 与 `free/123456` 演示账号初始化。
