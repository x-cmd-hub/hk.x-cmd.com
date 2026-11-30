---
url: /mod/telegram/react.md
---
# x telegram react

監聽 Telegram 消息，根據指定模式自動回覆消息

## Examples

啓動默認模式（echo模式），原文返回

```sh
x telegram react
```

啓動交互式指令模式，將收到的消息作為命令執行並返回結果

```sh
x telegram react --runner repl
```

啓動簡單回顯服務，測試通信是否正常

```sh
x telegram react --runner echo
```

## Usage

```sh
x telegram react [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 響應器超時時間 |
| `--runner` &lt;name&gt; |  | 響應器運行模式 |
