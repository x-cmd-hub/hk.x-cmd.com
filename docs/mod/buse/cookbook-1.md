---
url: /mod/buse/cookbook-1.md
---

# 用自然語言操控瀏覽器

`x buse` 是一個為 [browser-use](https://github.com/browser-use/browser-use) 項目打造的增強模組，它結合 AI 和命令列，讓你**只需一句自然語言指令，就能驅動瀏覽器完成任務**，比如打開網頁、搜索內容、截圖頁面、填寫表單，甚至導航點擊按鈕等。

::: tip
首次使用建議運行 `x buse --init` 配置默認模型和選項
:::

## 準備工作

使用 `x buse` 前，你需要確保幾個基本條件：

::::ul
:::li 安裝 `browser-use` 及其相關依賴項
包括 Python、playwright Chrome 瀏覽器等。如果本地沒有 `browser-use`，`x buse` 會幫你自動安裝。
:::

:::li 擁有 AI 模型 API Key
至少一個可用的 AI 模型 API Key（如 OpenAI、Gemini、Grok、DeepSeek）。
:::
::::

## 基礎用法

### 啓動交互式控制台

```bash
x buse
```

進入一個交互式 TUI 界面，直接輸入自然語言指令控制瀏覽器，例如"打開 OpenAI 的官網並截圖保存"，該指令將由 AI 模型解析，並通過 CDP 驅動 Chrome 完成點擊、截圖等動作。

### 使用 `--init` 初始化配置

首次使用建議執行：

```bash
x buse --init
```

該命令將引導你配置默認模型、是否使用無頭模式（headless）、是否啓用 MCP 模式。配置後會保存到 `x-cmd` 的配置系統中，以供後續使用。

### 指定 AI 模型運行任務

```bash
x buse --model gpt-4o
```

如果未顯式指定模型，系統會從配置中讀取模型配置，或默認使用 `gemini-2.0-flash`。

你也可以通過 `--model` 傳入其他模型名（前提是你配置好了對應的 API 密鑰）：

::::ul
:::li `gpt-4o`
OpenAI 模型
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Google 模型
:::

:::li `deepseek-coder`
DeepSeek 模型
:::
::::

## 直接運行單個任務（prompt 模式）

你可以跳過交互界面，直接在命令列中寫下任務指令：

```bash
x buse -p "搜索 'Python 裝飾器的用法' 並截圖第一頁搜索結果"
```

這將自動：

::::ol
:::li 啓動瀏覽器
:::

:::li 執行搜索
:::

:::li 找到並截圖搜索結果
:::

:::li 保存文件到本地目錄
:::
::::

## 進階功能

### 使用無頭模式運行瀏覽器

使用瀏覽器無頭模式：

```bash
x buse --headless
```

::: tip
無頭模式適合自動化任務、CI 環境或服務器執行腳本
:::

### 使用 MCP 模式進行系統集成

MCP（Machine Command Protocol）模式通過標準輸入/輸出（stdin/stdout）暴露 JSON-RPC 接口。

這使得 `x buse` 可以嵌入到更大的系統中，比如：

::::ul
:::li 與後台服務集成
:::

:::li 接入 Web 控制面板
:::

:::li 嵌入到 VS Code 插件或 GUI 前端中
:::
::::

啓動 MCP 模式：

```bash
x buse --mcp
```

你可以從 stdin 發送標準的 JSON-RPC 請求，如：

```json
{
  "method": "run",
  "params": {
    "prompt": "打開 GitHub 並截圖"
  }
}
```

### 自定義瀏覽器參數

你可以自定義瀏覽器窗口大小、用户配置目錄等選項：

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

或者連接你已有的 Chrome 實例（需開啓調試端口）：

```bash
x buse --cdp-url http://localhost:9222
```

## 結合 shell 腳本自動化操作

通過 `x buse -p` 的形式，你可以輕鬆將其嵌入到 bash 腳本中：

```bash
#!/bin/bash

keyword="$1"

x buse -p "搜索 $keyword 並截圖第一條結果"
```

保存為 `screenshot.sh` 後運行：

```bash
chmod +x screenshot.sh
./screenshot.sh "linux 命令速查表"
```

## 配置管理與模型 API 密鑰

你可以為每個模型分別設置 API key：

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

查看當前設置：

```bash
x buse --cur
```

修改默認模型：

```bash
x buse --cfg set model=gpt-4o
```

## 常見問題與排查

::::ul
:::li 提示缺少 API Key？
確認你是否設置了 `OPENAI_API_KEY` 等環境變量，或者通過 `x xxx --cfg set apikey` 設置了密鑰。
:::

:::li 無法截圖、點擊？
有可能是網頁加載不完整，或 CDP 調用失敗。可以嘗試在非 headless 模式下運行觀察：

```bash
x buse --headless
```
:::
::::

