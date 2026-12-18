# 每日签到与网页会话

## 接口

`POST https://loomy.xunfei.cn/api/workspace/points/daily-check-in`

- 请求头带 `Cookie: loomy_web_session=<值>`；
- body：`{"businessDate":"YYYY-MM-DD"}`（北京时间日期，与机器时区无关）；
- 判定：`success: true` 且 `data.dailyCheckIn.status === "claimed"`、`businessDate` 等于今天，才记为 `done`；
- 接口幂等，重复调用返回同样状态；插件从不报 `claimed` 或 `credit`。

## 为什么需要单独的网页会话

Magpie 里保存的 Loomy 网关 session 不能当 `loomy_web_session` 用，也没有接口能换取（上游实测 401/404）。因此只做短信/粘贴登录时，账号可能没有 `webSession`，签到就会报：

> 未签到：Loomy 的每日签到要用网页会话 loomy_web_session，这个账号没有。

## 0.1.22 自动读取本机 Loomy 客户端

Windows 上，插件会优先读取官方客户端 `loomy-auth` 分区的 Cookie：

- 用户数据目录：`%USERPROFILE%\.loomy`
- Cookie 数据库：`Partitions\loomy-auth\Network\Cookies`
- 密钥：`Local State` 的 `os_crypt.encrypted_key`，经 Windows DPAPI（CurrentUser）解保护；
- Cookie：Chromium `v10`/`v11`，AES-256-GCM 解密；兼容新版本明文前缀 `SHA-256(host_key)`；
- 只在本机内存中处理，不打印 Cookie。

触发时机：

- 登录（短信/粘贴）时自动读取并写入账号的 `webSession`；
- 签到发现账号没有 `webSession` 时再读一次，并写回 Magpie 账号。

## 读不到时的手动方式

1. 在 `loomy.xunfei.cn` 网页登录（或打开 Loomy 桌面端并完成网页登录）；
2. 从浏览器/Electron 的 Cookie 中复制 `loomy_web_session` 的值；
3. 在 Magpie 重新登录 Loomy 账号时填进“网页会话”一栏（可粘贴整个 Cookie 头或 `loomy_web_session=...`，插件会截取值）。

## 相关环境变量

| 变量 | 说明 |
|---|---|
| `LOOMY_DISABLE_OFFICIAL_COOKIE=1` | 禁用自动读取本机 Loomy 客户端 Cookie，只用账号里保存/手动填写的 `webSession` |
| `LOOMY_USER_DATA` | Loomy 客户端用户数据目录（默认 `%USERPROFILE%\.loomy`） |
| `LOOMY_COOKIE_DB` | 自定义 Cookie 数据库路径（调试/镜像用） |

## 非 Windows

当前自动读取只实现 Windows；macOS/Linux 请手动粘贴 `loomy_web_session`。
