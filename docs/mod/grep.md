---
url: /mod/grep.md
---
# x grep

grep (global regular expression) 是一個強大的文本搜索工具，用於從文件或標準輸入中搜索符合特定模式的行。

該模組藉助 fzf 為 grep 提供一款交互式 app，實時查看命令運行結果。

## Examples

示例: 啓動交互式 APP 搜索當前目錄

```sh
x grep
```

示例: 使用 fzf 交互式搜索

```sh
x grep --fz
```

示例: 從管道接收數據並交互式搜索

```sh
x ascii | x grep
```

示例: 搜索指定目錄

```sh
x grep --fzfapp ~/.x-cmd.root
```

示例: 直接運行 grep 命令

```sh
x grep --cmd "pattern" file.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grep --fz](/mod/grep/--fz.md) | 使用 fzf 為 grep 提供交互式 APP |
| [x grep --cmd](/mod/grep/--cmd.md) | 直接運行 grep 命令 |
