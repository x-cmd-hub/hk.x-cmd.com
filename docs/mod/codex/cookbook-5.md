---
url: /mod/codex/cookbook-5.md
---

# `x codex doubao` - 無需 ChatGPT 賬號，讓 Codex 接入火山方舟 Coding Plan

`x codex doubao` 通過火山方舟 Coding Plan 啓動 Codex：不需要 ChatGPT 賬號，也不會修改 `~/.codex/config.toml`。

## 快速開始

```bash
x doubao --cfg codingapikey=<你的 Coding Plan API Key>
x codex doubao
```

還沒有 Key：先訂閲[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan)，再到 [API Key 管理頁面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 創建 Key。套餐購買後即可使用，不需要單獨創建模型或接入點。這裏要保存的是 Coding Plan 訂閲密鑰 `codingapikey`，不是普通按量計費的 `apikey`。

首次運行 `x codex doubao` 時，x-cmd 會自動安裝 Codex。啓動後的對話、命令審批和沙箱策略與原生 Codex 一致。

不想把 Key 保存到配置文件時，可以用環境變量臨時傳入：

```bash
export DOUBAO_API_KEY="<你的 Coding Plan API Key>"
x codex doubao
```

偏好交互式配置時，也可以運行 `x doubao init` 填寫 Key、模型和代理。

默認模型是 `doubao-seed-evolving`，請求走 Coding Plan 專用的 Responses API 端點。

## 切換模型

Coding Plan 套餐內包含多家主流編程模型，可以隨時切換：

| 模型 | 定位 |
|------|------|
| `doubao-seed-evolving` | 默認，Auto 智能調度，按任務自動選模 |
| `doubao-seed-2.1-pro` | 豆包旗艦編程模型 |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 輕量高速，適合日常任務 |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | DeepSeek V4 系列 |
| `glm-5.3` / `glm-5.3-flash` | 智譜 GLM 系列 |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi 系列 |

切換模型只需修改 doubao 模組的 `model` 配置：

```bash
x doubao --cfg model=deepseek-v4-pro
```

Key 不需要重新填寫，下次執行 `x codex doubao` 即生效。想確認當前保存的配置，可以運行：

```bash
x doubao --cfg cat
```

## 給 Codex 傳遞額外參數

`x codex doubao` 後面的參數會原樣傳給 `codex` 命令，所以平時給 Codex 加的參數都能繼續用：

```bash
# 自動執行模式：命令失敗時才請求人工確認
x codex doubao --full-auto

# 非交互式執行單次任務
x codex doubao exec "給這個倉庫的工具函數補上單元測試"
```

## 常見問題

:::details 什麼是火山方舟 Coding Plan？ {open}

火山引擎推出的訂閲制 AI 編程服務：支付固定月費後獲得大額度的模型調用配額，而不是按 Token 逐次計費。套餐聚合了豆包 Seed、DeepSeek、GLM、Kimi 等多款主流編程模型，並提供兼容 OpenAI Responses 協議的專用端點，Codex CLI 可以零改造接入。
:::

:::details 為什麼配置的是 `codingapikey` 而不是 `apikey`？ {open}

火山方舟有兩套互相獨立的憑證：`apikey` 是普通 API 密鑰，走按量計費端點 `https://ark.cn-beijing.volces.com/api/v3`；`codingapikey` 是 Coding Plan 訂閲密鑰，走專用端點 `https://ark.cn-beijing.volces.com/api/coding/v3`，調用從套餐配額中扣減。`x codex doubao` 讀取的是 `codingapikey`，配成普通 Key 會鑑權失敗。
:::

:::details 默認使用什麼模型？如何切換？ {open}

默認使用 `doubao-seed-evolving`，即方舟的 Auto 智能調度模型，會根據任務自動選擇合適的底層模型。運行 `x doubao --cfg model=<模型名>` 即可切換，例如 `x doubao --cfg model=deepseek-v4-pro`，下次啓動 `x codex doubao` 時生效。
:::

:::details 需要 ChatGPT 賬號嗎？國內網絡能直連嗎？ {open}

不需要 ChatGPT 賬號。`x codex doubao` 啓動時強制走 API Key 鑑權，有 Coding Plan 的密鑰就能使用。端點 `ark.cn-beijing.volces.com` 位於火山引擎北京區域，國內網絡直連即可，不需要代理。
:::

:::details 啓動後報鑑權失敗怎麼排查？ {open}

先執行 `x doubao --cfg cat` 確認 `codingapikey` 和 `model` 已正確保存；再確認這個 Key 所屬的賬號已經訂閲 Coding Plan，普通按量計費 Key 無法使用套餐端點；最後確認沒有把端點改成 `https://ark.cn-beijing.volces.com/api/v3`，該端點不消耗套餐額度。
:::

:::details `x codex doubao` 和 `x codex ds` 有什麼區別？ {open}

`x codex ds` 接入 DeepSeek 官方 API（`api.deepseek.com`），費用走 DeepSeek 賬户；`x codex doubao` 接入火山方舟 Coding Plan，調用從訂閲套餐配額中扣減，而且套餐內還能切換 GLM、Kimi 等其他模型。兩者都通過 `--config` 覆蓋啓動，不會互相影響。
:::

:::details 和手動編輯 `config.toml` 有什麼區別？ {open}

火山引擎[官方接入文檔](https://www.volcengine.com/docs/82379/2556056)的手動方式需要把 `model_provider`、`base_url`、`wire_api` 等寫入 `~/.codex/config.toml`，切換回 ChatGPT 或 DeepSeek 時還要再改。`x codex doubao` 通過 `--config` 只在本次啓動注入 Coding Plan 的端點、模型和 `DOUBAO_API_KEY`，退出後不影響 Codex 全局配置，也能和 `x codex`、[`x codex ds`](/mod/codex/cookbook-2.md) 共存。
:::
