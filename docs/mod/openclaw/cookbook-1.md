---
url: /mod/openclaw/cookbook-1.md
---

# 快速安裝 openclaw

::: info 項目熱度
OpenClaw 是 2026 年最火爆的開源 AI Agent 項目之一，GitHub 已收穫 **230K+ Stars**，被譽為"開源史上增長最快的 AI 項目"。
:::

::: danger
⚠️ 安全提示
OpenClaw 是一個強大的 AI Agent（智能體）平台，具備執行復雜任務的能力。為防止智能體失控或持續運行，X-CMD 提供了"最後手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為"緊急制動"手段，可執行以下操作：
- 強制熔斷：立即終止所有相關的智能體進程；
- 數據保全：歸檔智能體的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::

## 先睹為快

```bash
# 如果你沒有安裝 x-cmd , 請完成此條命令
eval "$(curl https://get.x-cmd.com)"

# 如果你在 macOS，但沒有 brew, 可以先安裝 brew
x install brew

# 安裝 openclaw, 以及常用 skills 所需的命令和環境的最新版本
x openclaw --install
```

## 詳細解釋

### 如果你沒有安裝 x-cmd, 只需要打開你的終端:

x-cmd 是一個一站式的命令列工具集，其強大的功能可以為人類用户和AI共同使用。它還簡化了很多工具的安裝方法。

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
如果你仍不知道如何安裝，請參考 https://x-cmd.com/start
:::

注意，你可能需要較新的 x-cmd 才有 openclaw 模組，請運行

```bash
x upgrade beta
```

### 安裝 OpenClaw

為了更好使用 OpenClaw，我們打造了 openclaw 模組。用户可以一鍵安裝使用:

```bash
x openclaw --install
```

![openclaw-install](/image/mod/openclaw.1_1.webp)

::: warning
這個命令除了安裝 openclaw 之外，還會安裝運行 openclaw 所需要的常用命令工具，如收發工具，等等。另外，如果你在 macOS，還會調用 brew 安裝 macOS 平台特有的工具
:::

如果你沒有 brew，可以運行 `x i brew` 來快速安裝 brew

![install-brew](/image/mod/openclaw.1_2.webp)

## 下一步 -- 配置

::: info
放心，這也很簡單，只是需要更多的耐心
:::
