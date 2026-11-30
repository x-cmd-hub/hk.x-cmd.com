---
url: /mod/claude/cookbook-5.md
---

# 激活 DeepSeek-V4-Pro Max 模式與 1M 上下文，榨乾國產旗艦模型的性能

DeepSeek-V4-Pro 是當前國產最強的編程模型：

- **代碼能力登頂**：Codeforces 3206 分（超越 GPT-5.4），LiveCodeBench 93.5，SWE Verified 80.6%
- **百萬 Token 上下文**：1M 上下文窗口，輕鬆處理大型代碼庫
- **Max 推理模式**：開啓後推理深度大幅提升，專為複雜編程任務優化

`x claude ds` 已經為你開箱即用地配置好了 Max 模式和 1M 上下文，無需手動調參。

## 快速上手

### 第一步：配置 DeepSeek API Key

在 [DeepSeek 開放平台](https://platform.deepseek.com/api_keys) 獲取 API Key 後，一行命令完成配置：

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### 第二步：啓動 Claude Code

```bash
x claude ds
```

就這麼簡單。

## 常見問題（FAQ）

### Q: `x claude ds` 做了哪些配置？

`x claude ds` 會在後台自動完成三件事：

| 配置項 | 自動設定值 | 作用 |
|--------|-----------|------|
| 模型 | `deepseek-v4-pro[1m]` | 激活百萬 Token 上下文 |
| 推理模式 | `max` | 啓用最強推理能力 |
| 子代理模型 | `deepseek-v4-flash` | 輕量任務自動切換，兼顧速度與成本 |

`max` 模式會大幅增加推理深度，讓模型在給出答案前進行更充分的思考。對於複雜算法、多文件重構、非平凡 Bug 修復等任務，`max` 模式的提升尤其顯著。

### Q: 為什麼 DeepSeek-V4-Pro + Max 模式是編程首選？

DeepSeek-V4-Pro 的 API 定價僅為國際主流模型的 1/5 到 1/10。對於需要頻繁調用 AI 編程的開發者，長期使用可節省 80% 以上的費用。

### Q: 如何將 DeepSeek-V4-Pro 設為 Claude Code 的默認模型？

運行以下命令，會將 `x claude ds` 的 DeepSeek 配置寫入 `~/.claude/settings.json`，之後每次輸入 `claude` 命令都會自動使用 DeepSeek：

```bash
x claude use ds
```

### Q: 我需要手動開啓 Max 模式或 1M 上下文嗎？

不需要。`x claude ds` 默認使用 `deepseek-v4-pro[1m]` 模型並設置推理強度為 `max`，你什麼都不用配置。

### Q: V4-Flash 和 V4-Pro 有什麼區別？

| | V4-Pro | V4-Flash |
|---|---|---|
| 定位 | 旗艦，最強代碼能力 | 輕量，極致性價比 |
| 總參數量 | 1.6T | 284B |
| 激活參數量 | 49B | 13B |
| 適用場景 | 複雜架構、大型重構 | 日常補全、簡單問答 |

`x claude ds` 會將 V4-Pro 作為主模型，V4-Flash 作為子代理模型，兼顧性能與成本。
