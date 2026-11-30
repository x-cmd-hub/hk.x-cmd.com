---
url: /mod/aider.md
---
# x aider

Aider 是由 Aider-AI 團隊開源的 AI 編程工具，它以 命令列/終端為主界面，無需複雜圖形界面即可與大型語言模型 (LLM) 搭檔編程。

開箱即用地支持 Claude 3.7 Sonnet、DeepSeek R1、Chat V3、OpenAI o1、o3-mini、GPT-4o 等主流模型，還可連接本地或兼容 API 的任意 LLM。它會自動對整個 Git 倉庫生成代碼結構地圖，從而在多個文件間理解上下文並執行連貫修改。Aider 同時支持超過 100 種編程語言，可自動生成語義化的 Git 提交信息並執行提交；支持語音輸入（Voice-to-Code）、嵌入截圖/網頁內容、自動 lint 與測試，適合開發者在本地 workflow 中實現"AI Pair-Programming"。

項目地址: https://github.com/Aider-AI/aider


::: tip Aider 需要在 Git 倉庫中運行才能發揮最佳效果。
使用語音輸入功能需要安裝額外的語音依賴。
:::


## Examples

啓動交互式 AI Pair-Programming 模式

```sh
x aider
```

## Usage

```sh
x aider
```