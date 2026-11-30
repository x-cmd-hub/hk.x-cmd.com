---
url: /mod/weixin/react.md
---
# x weixin react

監聽微信消息，根據指定模式自動回覆消息

## Examples

啓動默認模式（echo模式），原文返回

```sh
x weixin react
```

啓動交互式指令模式，將收到的消息作為命令執行並返回結果

```sh
x weixin react --runner repl
```

啓動簡單回顯服務，測試通信是否正常

```sh
x weixin react --runner echo
```

## Usage

```sh
x weixin react [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 響應器超時時間 |
| `--runner` &lt;name&gt; |  | 響應器運行模式 |
