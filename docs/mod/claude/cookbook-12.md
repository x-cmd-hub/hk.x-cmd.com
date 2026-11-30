---
url: /mod/claude/cookbook-12.md
---

# Claude Code 接入火山方舟 Coding Plan 教程

[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) 是字節跳動火山引擎推出的訂閲制 AI 編程套餐：固定月費即可獲得大量模型調用額度，官方標稱用量可達 Claude Pro 套餐的數倍，並且兼容 Claude Code、Cursor、Cline 等主流編程工具。

`x claude doubao` 已經把接入所需的端點、Key、模型全部封裝好，無需 Anthropic 賬號，也不必手動編輯 `~/.claude/settings.json`，一行命令即可啓動。

## 快速上手

### 第一步：開通 Coding Plan 並獲取 API Key

::::ol
:::li 訂閲 Coding Plan
訪問 [火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) 頁面訂閲套餐（Lite 套餐限時 9.9 元起）。
:::

:::li 創建 API Key
在 [火山方舟 API Key 管理頁面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 創建密鑰。注意需要使用開通了 **Coding Plan** 的 Key。
:::
::::

### 第二步：配置 API Key

Coding Plan 使用獨立的配置項 `codingapikey`（與普通按量計費的 `apikey` 區分）：

```bash
x doubao --cfg codingapikey=<你的 Coding Plan API Key>
```

也可以使用交互式嚮導一次性完成全部配置：

```bash
x doubao init
```

### 第三步：啓動 Claude Code

```bash
x claude doubao
```

就這麼簡單。啓動後所有對話、工具調用、子代理任務都會走火山方舟 Coding Plan，交互方式與原生 Claude Code 完全一致。

## 切換模型

Coding Plan 不止有豆包模型，一個套餐內可以切換多款主流編程模型：

| 模型 | 定位 |
|------|------|
| `doubao-seed-evolving` | 默認，Auto 智能調度，按任務自動選模 |
| `doubao-seed-2.1-pro` | 豆包旗艦編程模型 |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 輕量高速，適合日常任務 |
| `deepseek-v4-pro` / `deepseek-v4-flash` | DeepSeek V4 系列 |
| `glm-5.3` / `glm-5.3-flash` | 智譜 GLM 系列 |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi 系列 |

切換模型只需修改 doubao 模組的 model 配置：

```bash
x doubao --cfg model=deepseek-v4-pro
```

下次執行 `x claude doubao` 即生效，無需重新填寫 Key。

## 設為默認模型

如果希望直接輸入 `claude` 命令時也默認走火山方舟，運行：

```bash
x claude use doubao
```

配置會寫入 `~/.claude/settings.json`，之後每次啓動 Claude Code 都會自動使用 Coding Plan。想恢復官方 Anthropic 接口，執行 `x claude unuse` 即可。

## 常見問題（FAQ）

### Q: 什麼是火山方舟 Coding Plan？

它是火山引擎推出的訂閲制 AI 編程服務：支付固定月費後獲得大額度的模型調用配額，而不是按 Token 逐次計費。套餐聚合了豆包 Seed、DeepSeek、GLM、Kimi 等多款主流模型，並提供兼容 Anthropic API 的專用端點，因此 Claude Code 可以零改造接入。

### Q: 為什麼配置的是 `codingapikey` 而不是 `apikey`？

火山方舟有兩套互相獨立的憑證：

- `apikey`：普通 API 密鑰，走按量計費端點；
- `codingapikey`：Coding Plan 訂閲密鑰，走專用端點 `https://ark.cn-beijing.volces.com/api/coding`，從套餐配額中扣減。

`x claude doubao` 讀取的是 `codingapikey`，配錯成普通 Key 會鑑權失敗。

### Q: `x claude doubao` 在背後做了哪些配置？

它會在本次啓動中自動注入以下環境，不修改你的全局配置：

| 配置項 | 自動設定值 |
|--------|-----------|
| API 端點 | `https://ark.cn-beijing.volces.com/api/coding` |
| 主模型 | `doubao-seed-evolving`（可用 `x doubao --cfg model=` 覆蓋） |
| 子代理模型 | 與主模型相同 |
| 推理強度 | `auto`（由 Auto 調度自動決定） |

### Q: 國內網絡可以直接用嗎？

可以。端點位於火山引擎北京區域（`ark.cn-beijing.volces.com`），國內直連，不需要代理，延遲穩定。

### Q: 如何確認當前用量或排查鑑權問題？

先檢查 Key 是否已正確保存：

```bash
x doubao --cur codingapikey model
```

若提示未配置，重新執行 `x doubao --cfg codingapikey=<Key>`；若鑑權失敗，請確認該 Key 所屬賬號已成功訂閲 Coding Plan，而不是僅有按量計費額度。
