# Zan.Account

Zan 家族统一账户、多产品商业授权与协同 JWT 桥接包（headless，零 `Zan.Gui` 依赖），同时兼容 **Zan.Mvc 网站登录** 与 **绿色便携桌面软件**（`ZanOffice`、`ZanMind`、`ZanCAD`、`ZanPS` 等）。

## 核心能力

1. **Zan.Mvc 网站登录原生兼容（`Zan.Account.Mvc.MvcAccountContract`）**
   - 直接对齐 `Zan.Mvc.Api.AuthController` 路由（`/api/auth/login`、`/api/auth/me`、`/api/auth/logout`）与错误码（`1001` 凭据/限流、`1004` MFA 动态验证码）。
   - 同时支持浏览器 Cookie（`zan_sid`）与桌面端 `Authorization: Bearer`，网站与桌面软件共用一套后端登录接口。
2. **绿色便携 + 全家桶跨软件免重复登录（`AccountSessionStore`）**
   - 优先读取软件目录 `<localDataDir>/account_session.json`（拷贝到 U 盘完全独立隔离）；
   - 若本地未单独登录，则自动回退读取本机共享会话 `~/.zan/account/session.json`，在 `ZanOffice` 登录一次即可让 `ZanMind`、`ZanCAD`、`ZanPS` 自动共享登录态；绝不落盘明文密码。
3. **单品 + 全家桶商业权益模型（`AccountEntitlement` / `AccountSession`）**
   - 支持按 `productId`（如 `zan_office`、`zan_mind`、`zan_cad`、`zan_ps`）与全家桶 `zan_suite` 自动取更高有效档位；
   - 内置 7 天离线宽限期（`GracePeriodSeconds`）、到期只读降级与按特性门控（`AllowsFeature("collab" / "ai" / "cloud_sync")`）。
4. **协同服务端通用 JWT 桥接（`AccountJwtBridge`）**
   - 基于 `Zan.Security.Cryptography.Jwt` 提供 HS256 / RS256 签发与无状态验签，直接对接 `ZanOffice` 的 `collab_server.zan` 及未来 `ZanMind` / `ZanCAD` / `ZanPS` 协同服务。
5. **传输安全策略（`AccountEndpointPolicy`）**
   - 远程认证地址默认强制 HTTPS，本地回环地址允许 HTTP 联调（内网部署可通过 `ZAN_ACCOUNT_ALLOW_INSECURE_HTTP=1` 显式放行）。
