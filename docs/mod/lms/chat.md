---
url: /mod/lms/chat.md
---
# x lms chat

與 LM Studio 聊天

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | 發起請求 |


### x lms chat request

發起請求


- **Usage**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 參數內容將會以空格相連，作為 question 發佈給 AI |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | 控制模型生成結果的多樣性，取值大於等於 0，當 temperature 較高時，模型會更加隨機 |
| `--seed` |  | 控制作業的可重複性。傳入相同的種子和作業參數應該產生相同的結果，但在極少數情況下可能會有所不同。如果沒有指定種子，將生成一個。 |
| `--maxtoken` |  | 控制模型響應的最大令牌長度 |
| `--jina` |  | 通過 jina reader 將網頁內容，作為上下文傳遞給 AI |
| `--ddgo` |  | 將 ddgo 搜索內容作為上下文傳遞給 AI |
| `--tldr` |  | 將 tldr 內容作為上下文傳遞給 AI |
| `--eval` |  | 將執行命令的結果作為上下文傳遞給 AI |
| `-e` |  | 將變量的值作為上下文傳遞給 AI |
| `--file`, `-f` |  | 將文件內容作為上下文傳遞給 AI |
| `--kv` |  | 指定 key-value 鍵值對，作為上下文傳遞給 AI |
| `--session` |  | 指定 session 的值 |
| `--minion` |  | 指定 minion 文件 |
| `--history`, `-n` |  | 指定作為上下文的歷史條數 |
| `--model` |  | 指定 AI 模型 |
| `-p`, `--pipe` |  | 指定獲取 pipe 進來的內容 |
| `--tool`, `--allowed-tools` |  | 允許使用以逗號或空格分隔的工具名稱列表（例如“writefile,writefile,shcmd”) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-P`, `--nopipe` | 指定不獲取 pipe 進來的內容 |
| `-c` | 請求 AI 前確認一遍要發送的內容 |
| `--edit` | 在終端編輯請求的內容 |
| `--question` | 請求的內容 |
| `--reasoning` | 顯示 AI 的推理過程 |
| `--no-reasoning` | 不顯示 AI 的推理過程，默認開啓 |
| `--stream` | 使用流式輸出，默認開啓 |
| `--no-stream` | 不使用流式輸出 |
| `--require-question` | 不允許空的請求內容 |
| `--start-with-repl` | 在發送請求前啓動 REPL 模式 |
| `--end-with-repl` | 在發送請求後啓動 REPL 模式（交互模式下：默認行為） |
| `--start-without-repl` | 在發送請求前不啓動 REPL 模式 |
| `--end-without-repl` | 在發送請求後不啓動 REPL 模式 |
| `--without-repl` | 不啓動 REPL 模式 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Usage**:

```sh
x lms chat request request
```