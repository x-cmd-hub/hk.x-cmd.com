---
url: /mod/codex/cookbook-2.md
---

# `x codex ds` - 無需 ChatGPT 賬號！零門檻讓 Codex 接入 DeepSeek AI 模型

DeepSeek V4 系列模型已經支持 OpenAI Responses API，Codex 可以直接把 DeepSeek 當作後端模型使用。如果你在國內網絡環境遇到訪問、延遲或費用問題，切換到 DeepSeek 會更穩定、成本更低。

## 獲取 DeepSeek API Key

::::ol
:::li 註冊並登錄 DeepSeek 開放平台
訪問 [DeepSeek 開放平台](https://platform.deepseek.com/api_keys) 創建賬號。
:::

:::li 創建 API Key
在 “API Keys” 頁面生成新密鑰。建議為不同項目創建不同 Key，方便管理與追蹤用量。
:::
::::

## 啓動 Codex 並接入 DeepSeek

配置好 Key 後，用 x-cmd 提供的快捷命令啓動即可。

::::ol
:::li 通過 x-cmd 配置 DeepSeek
```bash
x deepseek init
# 或手動設置：x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li 啓動 Codex
```bash
x codex ds
```
:::
::::

也可以直接通過環境變量啓動：

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` 默認使用 `deepseek-v4-flash` 模型，通過 DeepSeek 官方 `https://api.deepseek.com` 端點接入 Responses API。整個代理流程、命令列交互與原生 ChatGPT 模型幾乎一致。

## 這和 DeepSeek 官方接入腳本有什麼區別？

DeepSeek 官方接入教程通常要求直接修改 `~/.codex/config.toml` 以及 `models.json`，把 DeepSeek 模型和 provider 寫進全局配置。這種方式能跑通，但有幾點不便：

- **會改動已有配置**：如果 `~/.codex/config.toml` 裏已經有自定義的 `model`、`provider`、權限策略、MCP、hooks 等，直接編輯可能破壞原有設置。
- **切換模型麻煩**：想切回 OpenAI 模型時，需要再次手動修改配置。

`x codex ds` 的做法是利用 Codex 的 `--config` 參數，把 DeepSeek 所需的配置作為**本次啓動的覆蓋項**傳入：

- **不改全局配置**：隻影響當前 Codex 進程，原來的 `config.toml`、`models.json` 保持原樣。
- **OpenAI 與 DeepSeek 可共存**：平時正常啓動 `x codex` 仍用 OpenAI 配置，需要 DeepSeek 時執行 `x codex ds`，退出後不影響原配置。

