# 版本记录

## 0.1.22（2026-12-19）

- 每日签到自动读取本机 Loomy 官方客户端 `loomy-auth` 分区的 `loomy_web_session`（Windows，DPAPI + AES-256-GCM）。
- 登录成功会保存读取到的 `webSession`；签到成功会写回 Magpie 账号。
- 读不到时保留手动粘贴方式，失败文案说明自动读取也失败。
- 新增环境变量：`LOOMY_DISABLE_OFFICIAL_COOKIE`、`LOOMY_USER_DATA`、`LOOMY_COOKIE_DB`。

## 0.1.21（2026-12-19）

- 保留上游限流响应头：`Retry-After`、`x-ratelimit-*`、`x-request-id`、`x-trace-id`。
- chat 的 429 默认插件内重试最多 3 次：优先 `Retry-After`，否则 1s → 2s → 4s 指数退避，单次上限 30s。
- 新增可选按账号并发限制 `LOOMY_MAX_CONCURRENCY`。
- 手动粘贴 session 的账号补全 `X-Loomy-Device-ID`。
- 测试：86 pass，0 fail，498 expect() calls。

## 上游基线 0.1.20

- 来自 [magpie-community/plugins](https://github.com/magpie-community/plugins/tree/main/packages/loomy)，上游 `main` `e551ae1`。
- 登录、模型目录、聊天请求体适配、画图、视频、双积分钱包与网页签到接口。
