---
url: /mod/codex.md
---
# x codex

codex 是由 OpenAI 開發的終端 AI 編程代理工具，支持讀取本地代碼庫、運行 shell 命令、生成代碼補丁，並以對話方式協助開發任務。

它可連接 OpenAI API，結合語義理解和上下文感知能力，幫助開發者在終端中快速完成代碼生成、重構、調試與測試等操作。

codex 支持安全模式、自動批准策略、以及多輪自然語言交互，適用於現代開發流程中的 AI 助手角色。

項目地址：https://github.com/openai/codex

## Examples

啓動交互式對話模式

```sh
x codex
```

使用自然語言提示生成代碼

```sh
x codex e "用 Rust 實現冒泡排序"
```

直接執行自然語言描述的命令

```sh
x codex e "顯示當前目錄文件大小，並按大小排序"
```

使用指定的 API Key 登錄 Codex

```sh
x codex login --api-key "OPENAI_API_KEY"
```

指定模型版本運行 Codex

```sh
x codex --model gpt-4.1
```

在只讀沙箱中運行生成的命令

```sh
x codex --sandbox read-only
```

開啓自動化模式（失敗時才請求人工確認）

```sh
x codex --full-auto
```

啓用網頁搜索功能並查詢最新 Rust async 庫

```sh
x codex --search "最新的 Rust async 庫"
```

將 skill 機制注入到用户級 Codex 環境中

```sh
x codex skill
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x codex deepseek](/mod/codex/deepseek.md) | 啓動 codex 並接入 DeepSeek 模型 |
| [x codex kimi](/mod/codex/kimi.md) | 啓動 codex 並接入 kimi k2 模型 |
| [x codex zhipu](/mod/codex/zhipu.md) | 啓動 codex 並接入智譜模型 |
| [x codex minimax](/mod/codex/minimax.md) | 啓動 codex 並接入 MiniMax 模型 |
| [x codex doubao](/mod/codex/doubao.md) | 啓動 codex 並接入豆包模型 |
| [x codex skill](/mod/codex/skill.md) | 管理用户級 Codex 中的 skill 機制 |
