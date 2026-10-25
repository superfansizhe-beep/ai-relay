# AI Relay Desktop

产品级 LLM API 网关/中转站，桌面 App 形态：**new-api 官方二进制（零修改 sidecar）+ Electron 壳（含本地修复与加固）**。

> 本仓库为**私有仓库**。基座 new-api 以 AGPL-3.0 授权，若日后对外分发本 App / 壳的修改，须遵守 AGPL-3.0 开源义务（壳的修改集中在 `electron/main.js`，随仓库即可满足）。

## 架构

```
┌─────────────────────────────────────────┐
│ New-API-App.app (Electron 壳)           │
│  ├─ 窗口/Dock/托盘（main.js）           │
│  └─ Resources/bin/new-api (sidecar)     │
│      ├─ :3000 OpenAI 兼容 API           │
│      ├─ 管理台 / playground / 钱包      │
│      └─ SQLite + 官方倍率计费           │
└─────────────────────────────────────────┘
              │ 上游渠道（可多渠道分流）
              ▼
       智谱 open.bigmodel.cn（type=26 ZhipuV4）
```

## 目录结构

```
ai-relay/
├── electron/            # Electron 壳（源码，可重打包）
│   ├── main.js          # ⚠️ 含本地修改，见下文「壳修改记录」
│   └── package.json     # electron-builder 配置
├── LICENSE              # AGPL-3.0（new-api 官方，随包分发）
├── NOTICE / THIRD-PARTY-LICENSES.md
├── checksums-macos.txt  # 官方二进制 sha256 校验文件
└── .env                 # 本地密钥（已 gitignore，不入库）
```

## 快速开始（macOS ARM）

```bash
# 1. 下载 new-api 官方单二进制（约 160MB，超 GitHub 单文件上限故不入库）
gh release download v1.0.0-rc.47 --repo QuantumNous/new-api \
  -p 'new-api-macos-*' -p 'checksums-macos.txt' -D . --clobber
shasum -a 256 new-api-macos-*   # 与 checksums-macos.txt 核对
mv new-api-macos-v1.0.0-rc.47 new-api && chmod +x new-api

# 2. 打包桌面 App
cd electron
npm install
npm run build:mac          # 产物 dist/New-API-App-1.0.0-arm64.dmg
# Windows: npm run build:win（需 new-api.exe 在根目录）
```

## 运维要点（已在本机配置生效）

- **数据目录**：`~/Library/Application Support/new-api-electron/data/`（备份该目录=备份全部；含 SQLite、session_secret）
- **计费**：11 个 glm 模型已配官方倍率（源：models.dev 预设，经 `POST /api/ratio_sync/fetch` 拉取 + `PATCH /api/option/model_pricing` 应用）；自用模式已关闭
- **监测**：每 10 分钟自动测活；失败 5 次自动禁用；恢复后自动启用（`AutomaticDisableChannelEnabled` 等）
- **充值**：兑换码闭环已验证（`POST /api/redemption/` 建码 → 用户 `POST /api/user/topup` 兑换）；在线支付需在系统设置→支付网关配置易支付商户号
- **上游依赖**：智谱账户余额（贵价模型余额耗尽会上游报 1113）

## 壳修改记录（相对 new-api v1.0.0-rc.47 官方 electron/）

| 修改 | 原因 |
|---|---|
| `showMainWindow()`（恢复 Dock → show → 抢焦点） | 官方版关窗后窗口无法置前，藏于其他窗口后 |
| `activate` 事件统一走 `showMainWindow()` | 官方版仅在窗口数为 0 时建新窗，隐藏窗口永远唤不回 |
| 关窗不再 `app.dock.hide()` | 保留 Dock 图标作为托盘不可靠时的保底唤回路径（macOS Tahoe 实测） |
| sidecar 环境注入 `CRITICAL_RATE_LIMIT=200` | 默认 20 次/20 分钟会被多标签页会话轮询打爆（429 连坐登录） |
| `SESSION_SECRET` 持久化到数据目录 | 官方版每次重启随机生成，用户被迫重新登录 |

## AGPL-3.0 合规备忘

- 分发 App（dmg/zip）时：`licenses/` 已随包携带 LICENSE/NOTICE/THIRD-PARTY-LICENSES（electron-builder extraResources 已配置）
- 本仓库含对壳的修改 → 对外分发时公开本仓库（或等价形式）即满足 AGPL 对应源码义务
- new-api 二进制本身零修改，作为独立 sidecar 经 localhost HTTP 通信
