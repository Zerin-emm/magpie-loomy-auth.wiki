# 环境变量与配置

## 插件行为（本修改版）

| 变量 | 默认 | 说明 |
|---|---|---|
| `LOOMY_429_RETRIES` | `3` | chat 的 429 最大重试次数；`0` 关闭插件内重试，只依赖宿主（如 Magpie） |
| `LOOMY_429_RETRY_BASE_MS` | `1000` | 没有 `Retry-After` 时的首次退避毫秒数 |
| `LOOMY_429_RETRY_MAX_MS` | `30000` | 单次等待上限（毫秒） |
| `LOOMY_MAX_CONCURRENCY` | `0` | 同一账号同时进行的 chat 请求上限；`0` 为不限 |
| `LOOMY_DISABLE_OFFICIAL_COOKIE` | `0` | 设为 `1` 禁用自动读取本机 Loomy 客户端 Cookie |
| `LOOMY_USER_DATA` | `%USERPROFILE%\.loomy` | Loomy 客户端用户数据目录（Windows） |
| `LOOMY_COOKIE_DB` | 自动拼接 | 自定义 Cookie 数据库路径（调试/镜像用） |

## 上游地址（测试 / 镜像用，与 agent2api 同名）

| 变量 | 默认 |
|---|---|
| `LOOMY_XFYUN_BASE_URL` | `https://account.xfinfr.com` |
| `LOOMY_POINTS_BASE_URL` | `https://loomyad.xunfei.cn` |
| `LOOMY_WEB_BASE_URL` | `https://loomy.xunfei.cn` |

## 示例

```powershell
# 只用 Magpie 自己的 429 重试
$env:LOOMY_429_RETRIES = "0"

# 限制同一账号最多 2 个并发 chat
$env:LOOMY_MAX_CONCURRENCY = "2"

# 禁用自动读取官方客户端 Cookie
$env:LOOMY_DISABLE_OFFICIAL_COOKIE = "1"
```
