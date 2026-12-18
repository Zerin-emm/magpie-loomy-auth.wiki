# 安装与升级

## 方式一：Magpie 界面直接添加（推荐）

1. 打开 Magpie → 顶部 **插件** → **发现**。
2. 页面底部找到 **“已有想装的?”** 输入框（占位文字：`npm 包名、GitHub 仓库 (github:owner/repo) 或本机文件夹`）。
3. 输入本修改版仓库：

   ```
   github:Zerin-emm/magpie-loomy-auth
   ```

   或点击输入框右侧的文件夹按钮，选择本机插件目录（含 `package.json`）。
4. 点击右侧 **安装**。
5. 在 Loomy 插件里登录（短信验证码或粘贴 session）。

> `github:Zerin-emm/magpie-loomy-auth` 安装的是仓库默认分支 `main` 的当前内容；仓库根目录就是插件目录（`package.json` 在根目录）。

## 方式二：本机文件夹

在 Magpie → 插件 → 发现 → 底部“已有想装的?”输入框右侧点击文件夹图标，选择本机插件目录（含 `package.json`）后点 **安装**；或在插件目录手动配置依赖后运行 `bun install`。

本机开发目录示例：`D:\wenjian\Project\Default\loomy\_loomy_upstream\packages\loomy`（仅当前机器示例）。

## 方式三：本地 tgz（离线/手工）

1. 从 [Release v0.1.22](https://github.com/Zerin-emm/magpie-loomy-auth/releases/tag/v0.1.22) 下载 `magpie-community-opencode-loomy-auth-0.1.22.tgz`，放到 Magpie 插件目录下的 `dist/`。
2. 在插件目录的 `package.json` 中把依赖指向它：

   ```json
   "@magpie-community/opencode-loomy-auth": "./dist/magpie-community-opencode-loomy-auth-0.1.22.tgz"
   ```

3. 在插件目录安装并重启 Magpie：

   ```
   bun install --force --prefer-offline
   ```

## 登录

```
magpie plugin login loomy
```

可选方式：

- **短信验证码登录**：发码 → 输入 6 位码，session 14 天。
- **手动粘贴 session**：粘贴 `token` 头的值。
- **网页会话 `loomy_web_session`**：每日签到用；0.1.22 起 Windows 上可留空自动读取本机 Loomy 客户端，读不到再手动粘贴。

## 升级与回滚

- 升级：把插件依赖指向新 tgz 后运行 `bun install --force`，重启 Magpie。
- 回滚：把 `package.json`、`bun.lock` 和旧插件目录恢复到 Magpie 的 `plugins` 目录，重启 Magpie。
- 不要用 `magpie plugin add @magpie-community/opencode-loomy-auth` 或 npm 包名安装本修改版；那会取上游原版 0.1.20，不是本修改版。

## 构建

```
cd packages/loomy   # 或本仓库根目录
bun test
bun pm pack --destination dist
```

本仓库根目录即插件目录。
