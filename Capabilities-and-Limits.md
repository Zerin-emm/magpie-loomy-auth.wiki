# 能力与边界

## 登录

- 短信验证码登录（发码 → 6 位码完成，session 14 天）。
- 手动粘贴 session。
- 无续期接口；过期业务码 `020002`/`100002` 需要重新登录。
- 网关对失效 session 回 HTTP 200 + 业务码，插件转成 401 并提示登录失效；其它业务码转 502 带厂商原文。

## 聊天

- `POST {modelBase}/chat/completions`，OpenAI 形态基本透传。
- 思考档折进 low/medium/high；旧版 DeepSeek（`deepseek-v4-flash-0731`）的 data-URI 图片转 `<image_base64>` 标记；DeepSeek-V4.1-Flash 和 `deepseek-v4-flash-1017` 保持 OpenAI `image_url`。
- SSE 流式；请求头带 `charset=utf-8`。
- 带 `X-Loomy-Client`、`X-Loomy-Kernel`、`traceparent`、`TurnId`、每账号固定的 `X-Loomy-Device-ID`。
- 请求超过 Loomy 大小上限时，把上游 400 按 413 `request_too_large` 报出，便于 Magpie 裁剪历史。

## 画图

- `POST {modelBase}/images/generations`，`Accept: application/json`，返回普通 JSON。
- `/images/edits` 暂不转发（multipart 形态未实测）。

## 视频

- `POST {modelBase}/videos` 创建任务（带 `Idempotency-Key`），`GET /videos/{id}` 查询，`GET /videos/{id}/content` 取 mp4。
- 尺寸 720p/1080p（Fast/Mini/Flash 仅 720p）；时长 4–15 秒；默认带音频；只收一张首帧图；请求体上限 3 MiB。
- `acceptance_unknown` 当作进行中；`cancelled`/`expired` 当作失败。

## 模型

- 登录前给静态表；登录后以 `GET /api/v1/models` 实时目录为准。
- 实时目录的扁平行 `{id,type,input_modalities,context_length,max_output_tokens}` 与 `capabilities` 都读取。
- 静态表里实时目录没列的 id 登录后不再给出；`auto` 与自己加的模型保留；目录读不到/为空时保留原表。

## 积分（usage）

- `GET /api/v2/points/records?...` → 永久积分 + 每日赠送积分两个窗口。
- 路由读两者合计的“积分合计”窗口；每日剩余积分在北京时间零点失效，用 `runsOutAt`/`runsOut` 报出。
- 响应缺余额字段时报 error，不把“未知”当 0。

## 每日签到

- 见 [每日签到与网页会话](Check-in-and-Web-Session)。

## 本修改版没有实现 / 没有改变

- 官方客户端的设备证据头 `X-Loomy-Device-Token` / `X-Loomy-Risk-Authorized`；
- `ChatId` / `MsgId`、同一 Run 固定 `TurnId`；
- 画图、视频不在插件内重试（只透传限流头）；
- 非 Windows 的官方客户端 Cookie 自动读取（当前只支持 Windows）。
