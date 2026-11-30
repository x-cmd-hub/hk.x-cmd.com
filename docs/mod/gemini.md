---
url: /mod/gemini.md
---
# x gemini

使用 Gemini AI 模型


::: tip
- Gemini 私人令牌獲取: https://aistudio.google.com/app/api-keys
- 交互環境中可使用 `x gemini init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x gemini --cfg apikey=<apikey>` 添加私人令牌
- 可通過 @gemini 命令來快速使用
- 注意：x-cmd gemini 模組（含 @gemini）基於 Gemini API 實現，非 Google 官方 gemini-cli。如需官方 CLI，執行 `x env use gemini-cli` 後使用 `gemini` 命令
:::


## Examples

生成 Git 提交信息

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

把文件內容翻譯為中文 （使用 alias 的方式）

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

上傳圖片給 AI, 並生產內容 (使用 alias)

```sh
@gemini --file pic.jpg  what is it
```

把文件內容翻譯為中文

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

計算消耗的 tokens 數目

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

列出所有模型

```sh
x gemini model ls
```

基於 CentOS 的維基百科內容進行多輪聊天

```sh
x wkp extract CentOS | @gemini
```
## 介紹

x gemini 模組是谷歌大模型 Gemini 的命令列客户端工具，由 x-cmd 驅動，主要使用 posix shell, awk 和 curl 來實現。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini init](/mod/gemini/init.md) | 使用交互模式初始化配置 |
| [x gemini --cfg](/mod/gemini/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x gemini --cur](/mod/gemini/--cur.md) | 當前會話默認值管理 |
| [x gemini model](/mod/gemini/model.md) | 獲取模型的信息 |
| [x gemini chat](/mod/gemini/chat.md) | 與 gemini 對話 |
| [x gemini gg](/mod/gemini/gg.md) | 調用 Gemini AI 中的 Google Search 工具，默認不輸出搜索結果來源的網絡鏈接 |
| [x gemini cli](/mod/gemini/cli.md) | 調用 Google 官方推出的 Gemini CLI |
