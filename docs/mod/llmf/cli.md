---
url: /mod/llmf/cli.md
---
# x llmf cli

命令列交互模式，快速執行單次文本生成任務

## Examples

示例: 命令列快速生成文本

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Usage

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | 指定模型文件路徑（GGUF 格式） |
| `--mmproj` &lt;FPATH&gt; |  | 指定多模態投影模型路徑（LLaVA 視覺模型） |
| `-p`, `--prompt` &lt;STRING&gt; |  | 設置文本生成的提示詞 |
| `-t`, `--temp` &lt;N&gt; |  | 設置生成温度（隨機性程度） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--stdin` | 從標準輸入讀取內容追加到 prompt |
| `-`, `--edit` | 使用交互式編輯器編輯 prompt |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | 傳遞原生 llamafile CLI 參數 |


### x llmf cli --

傳遞原生 llamafile CLI 參數


- **Usage**:

```sh
x llmf cli -- <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | llamafile --cli 的額外參數 |
