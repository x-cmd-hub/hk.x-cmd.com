---
url: /mod/buse.md
---
# x buse

browser-use 能讓用户通過 AI 使用自然語言使用瀏覽器，無需編寫複雜的代碼即可將用户的指令自動轉換為瀏覽器行為。

項目來源：https://github.com/browser-use/browser-use


::: tip 需要擁有至少一個可用的 AI 模型 API Key（如 OpenAI、Gemini、Grok、DeepSeek），並完成 API Key 配置，例如：
- 使用配置命令設置：
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- 或通過環境變量設置：
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Examples

啓動交互式終端 UI，您可以在其中輸入自然語言命令來控制瀏覽器

```sh
x buse
```

使用交互模式初始化 buse 模組配置

```sh
x buse --init
```

直接執行單個任務，不進入交互模式

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

指定使用 GPT 模型

```sh
x buse --model gpt-5-mini
```

## Usage

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--model` |  | 指定要使用的模型（如 gpt-4o、gemini-2.0-flash） |
| `--window-width` |  | 設置瀏覽器窗口寬度 |
| `--window-height` |  | 設置瀏覽器窗口高度 |
| `--user-data-dir` |  | 指定 Chrome 本地用户數據目錄 |
| `--profile-directory` |  | 指定用户數據目錄下的具體配置文件 |
| `--cdp-url` |  | 使用 CDP 連接現有 Chrome 實例 |
| `--prompt`, `-p` |  | 使用 prompt 參數直接運行命令 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--debug` | 啓用詳細的啓動日誌 |
| `--headless` | 使用無頭模式運行瀏覽器 |
| `--mcp` | 以 MCP 模式運行（通過 stdin/stdout 暴露 JSON RPC） |
| `--version` | 顯示 browser-use 的版本信息 |
| `--install` | 安裝 browser-use、Chromium 瀏覽器及其系統依賴項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x buse init](/mod/buse/init.md) | 使用交互模式初始化 buse 模組配置 |
| [x buse cfg](/mod/buse/cfg.md) | 管理與 buse 模組相關的配置文件和偏好設置 |
| [x buse cur](/mod/buse/cur.md) | 管理 buse 模組的當前會話默認值 |
