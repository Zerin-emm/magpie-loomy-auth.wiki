# Loomy 独立修改版 Wiki

本 Wiki 是 [magpie-loomy-auth](https://github.com/Zerin-emm/magpie-loomy-auth) 的详细文档；项目入口与快速安装见 [README](https://github.com/Zerin-emm/magpie-loomy-auth#readme)。

## 项目定位

- **独立维护的修改版**：基于 [magpie-community/plugins](https://github.com/magpie-community/plugins/tree/main/packages/loomy) 的 `packages/loomy`（`@magpie-community/opencode-loomy-auth` 0.1.20，上游 `main` `e551ae1`）修改。
- **仍然是 Magpie / OpenCode provider 插件**：按 Magpie 插件接口加载；包名沿用上游名称只为兼容 Magpie 的依赖和插件识别，不代表上游原版发布。
- **当前版本**：0.1.22（2026-12-19）。
- **协议来源**：请求形态最初移植自 [aimod-cc/agent2api](https://github.com/aimod-cc/agent2api)（MIT）的 `providers/loomy`。
- **许可**：MIT。

## 页面导航

- [安装与升级](Installation)
- [429 / 限流处理](Rate-Limit-429)
- [每日签到与网页会话](Check-in-and-Web-Session)
- [环境变量与配置](Environment-Variables)
- [能力与边界](Capabilities-and-Limits)
- [版本记录](Release-Notes)

## 快速开始

在 Magpie 的 **插件 → 发现** 页面底部“已有想装的?”输入：

```
github:Zerin-emm/magpie-loomy-auth
```

或点击右侧文件夹按钮选择本机插件目录，然后点 **安装**。详见 [安装与升级](Installation)。

## 版本摘要

- **0.1.22**：签到自动读取本机 Loomy 客户端 `loomy_web_session`（Windows），修复“签到失败：账号没有网页会话”；读不到时保留手动粘贴方式。
- **0.1.21**：429 响应头透传、chat 429 插件内重试（默认 3 次）、可选按账号并发限制、手动粘贴账号的设备 ID 补全。
- **上游基线 0.1.20**：登录、模型目录、聊天请求体适配、画图、视频、积分与签到接口。
