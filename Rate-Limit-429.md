# 429 / 限流处理

## 根因

本机实测（2026-12-05）429 响应原文：

```json
{"error":{"message":"模型服务当前繁忙，请稍候","type":"rate_limit_error","param":null,"code":429,"metadata":{"provider_name":"iflytek-spark-loomy-2"}}}
```

这是上游模型服务 `iflytek-spark-loomy-2` 的繁忙/限流，不是账号积分不足、不是登录失效，也不是 `provider_name:"loomy"` 的账号级限流。插件内重试只能吸收短时 429，不能消除上游容量限制。

## 0.1.21 起的行为

### 保留上游限流响应头

chat、画图、视频的非 2xx 响应会把上游的 `Retry-After`、`x-ratelimit-*`、`x-request-id`、`x-trace-id` 等响应头带到插件返回的响应里，错误体仍带厂商原文。上游 0.1.20 只写 `content-type`，这些头会丢。

### chat 的 429 插件内重试

- 默认最多重试 **3** 次；
- 优先按上游 `Retry-After` 等待；
- 没有该头时按 **1s → 2s → 4s** 指数退避，单次等待上限 30s；
- 受传入的 `AbortSignal` 约束；
- 每次重试重新生成 `traceparent`/`TurnId`；
- 用完后仍返回最后一次 429 及其响应头。

### 可选按账号并发限制

`LOOMY_MAX_CONCURRENCY`（默认 `0`，不限）；设为 `2` 等可限制同一账号同时进行的 chat 请求。响应体读完/取消后释放槽位；调用方既不读也不取消时 10 分钟兜底释放。

### 设备 ID 补全

短信登录仍按 `userId` 派生 `X-Loomy-Device-ID`；手动粘贴 session 的账号改用 `accountId` 派生，不再缺这个头。它仍是按账号固定的伪设备 ID，不是官方客户端本地随机持久化的安装 ID。

## 与 Magpie 重试的关系

Magpie 自己也会重试 429（1s/2s/4s），插件内重试会与其叠加。若只希望 Magpie 重试，设 `LOOMY_429_RETRIES=0`。

## 画图 / 视频

画图、视频只透传限流头，不在插件内重试，避免重复生成/重复扣费。

## 未实现的官方细节

- 官方客户端的设备证据头 `X-Loomy-Device-Token` / `X-Loomy-Risk-Authorized`；
- `ChatId` / `MsgId`；
- 同一 Run 固定 `TurnId`。

这些需要宿主提供会话/运行信息或走官方设备资料流程，当前插件 API 拿不到。
