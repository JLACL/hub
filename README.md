# AI 免费额度自动领取 · 插件 Hub

收集自 GitHub 的开源工具，用来**定期自动领取各 AI 平台的每日免费额度 / 积分 / Credits**。
全部为上游仓库源码拷贝（已去掉原 `.git`），每个目录保留原始 LICENSE 与 README。

> 更新日期：2026-12-16

## 一览

| 目录 | 形态 | 覆盖平台 | 上游仓库 | ★ |
| :-- | :-- | :-- | :-- | --: |
| [`signdock/`](./signdock) | Windows 托盘桌面工具（Rust + Tauri 2），支持「仅提醒 / 自动签到」双模式 | WorkBuddy、Trae、Qoder、秒哒 等 AI 编程助手 | [xiangsir4088/signdock](https://github.com/xiangsir4088/signdock) | 10 |
| [`anyrouter-auto-checkin/`](./anyrouter-auto-checkin) | Chrome / Edge 浏览器扩展（Manifest V3），每日定时签到 + 启动补签 + 额度核对 | AnyRouter、OmniAI、星驰API、ChatflowsAI、AgentRouter、轻享AI、KEY RUO、AI福利站、贾维斯（9 站） | [panxunying/anyrouter-auto-checkin](https://github.com/panxunying/anyrouter-auto-checkin) | 16 |
| [`ai-token-checkin-workers/`](./ai-token-checkin-workers) | Cloudflare Worker 无服务器套件（关机也能准时打卡），Token 自动轮换 + 飞书告警 | WorkBuddy、Trae CN、Qoder CN、MiniMax Code、ZCode（智谱） | [DewellNaa/ai-token-checkin-workers](https://github.com/DewellNaa/ai-token-checkin-workers) | 12 |
| [`ai-codepass/`](./ai-codepass) | 桌面客户端（Rust + Tauri），多账号秒切 + 自动签到 + 额度监控 | CodeBuddy（腾讯）、Qoder（阿里）、Trae（字节） | [maobukeai/ai-codepass](https://github.com/maobukeai/ai-codepass) | 1 |
| [`qoder-cf-checkin/`](./qoder-cf-checkin) | Cloudflare Worker 单文件，Cron 自动签到 + Token 续期 | Qoder | [chevy222/qoder-cf-checkin](https://github.com/chevy222/qoder-cf-checkin) | - |
| [`trae-cf-checkin/`](./trae-cf-checkin) | Cloudflare Worker 单文件，Cron 自动签到 + Token 续期 | Trae Work | [chevy222/trae-cf-checkin](https://github.com/chevy222/trae-cf-checkin) | - |

## 怎么选

- **只想在 Windows 上开箱即用** → `signdock` 或 `ai-codepass`（电脑开着时自动签到，前者偏「领取额度」，后者偏「多账号管理 + 签到」）。
- **想白嫖各家公益站 / 中转站** → `anyrouter-auto-checkin`，浏览器装扩展即可，覆盖面最广（9 站）。
- **想 7×24 云端自动签、不想开机** → `ai-token-checkin-workers`（多平台全家桶）或 `qoder-cf-checkin` / `trae-cf-checkin`（单平台轻量版），部署到自己的 Cloudflare 账号，免费额度内运行。

## 快速上手

### 1. signdock（Windows 托盘）

- 目录里 `releases/` 已带各版本便携包（如 `releases/v0.1.3/SignDock-portable-0.1.3-windows-x64.zip`），解压运行即可；也可看 `README.md` 自行构建。
- 支持「仅提醒」和「自动签到」两种模式，可在设置里切换。

### 2. anyrouter-auto-checkin（Chrome / Edge 扩展）

1. 打开 `chrome://extensions` 或 `edge://extensions`，开启「开发者模式」；
2. 点「加载已解压的扩展程序」，选择 `hub/anyrouter-auto-checkin` 目录；
3. 按扩展弹窗提示登录各站点账号，设置每日定时签到时间即可。

### 3. ai-token-checkin-workers（Cloudflare Worker）

```bash
cd ai-token-checkin-workers
npm install -g wrangler && wrangler login
# 按 README 在各 workers/<platform>/ 下创建 KV、填 wrangler.toml、wrangler deploy
```

### 4. ai-codepass（桌面客户端）

- 到 [上游 Releases](https://github.com/maobukeai/ai-codepass/releases/latest) 下载安装包；或按 `README.md` 用 Node 18+ / Rust 1.80+ / Tauri v2 自行构建。

### 5. qoder-cf-checkin / trae-cf-checkin

- 各自目录里只有 `worker.js` + `wrangler.toml` + `README.md`，按 README 填 KV 绑定后 `wrangler deploy` 即可。

## 与上游同步

各目录是对应上游 `main`（或默认分支）的拷贝，上游更新后可按需重新拉取覆盖：

```bash
# 例：只取 signdock 最新代码
git clone --depth 1 https://github.com/xiangsir4088/signdock.git signdock
```

## 风险提示（务必先看）

1. **合规与风控**：自动签到绕过客户端/网页正常交互，属于平台服务协议的灰色地带；账号被风控、限流或封禁的风险由使用者自行承担。请勿多账号批量刷量、转售额度。
2. **凭据安全**：这类工具会读取或保存你的登录 Token / Cookie，务必只从你信任的源码运行；不要把生产密钥、公司代码交给来源不明的中转站。
3. **时效性**：平台协议与签到接口随时可能变更，上游停更即可能失效；额度到账以各平台实际为准。
4. **许可证**：各项目以各自目录内 `LICENSE` 为准（多为 MIT），版权归原作者所有。
