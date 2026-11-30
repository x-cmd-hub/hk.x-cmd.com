---
url: /mod/cht.md
---
# x cht

內容來源於 cheat.sh 。相較於 help 文檔，該模組提供的是全面而簡潔的使用示例，便於查找，類似於"小抄"。

## Examples

示例: 獲取 ls 命令的速查表

```sh
x cht ls
```

示例: 獲取 Python 語言的速查表

```sh
x cht python
```

示例: 獲取 Python 中 hello 相關示例

```sh
x cht python/hello
```

示例: 搜索包含 'python' 關鍵詞的速查表

```sh
x cht -s python
```

示例: 遞歸搜索所有速查表中的 'python'

```sh
x cht -s -r python
```

示例: 不區分大小寫搜索 'PYTHON'

```sh
x cht -s -i PYTHON
```

示例: 以 '.py' 為詞邊界搜索

```sh
x cht -s -b .py
```

示例: 獲取 Python 初學者速查表

```sh
x cht --learn python
```

示例: 獲取 Python 一行代碼技巧集合

```sh
x cht 1line python
```

示例: 獲取 Python 語言奇特示例集合

```sh
x cht weirdness python
```

示例: 列出所有可用的速查表

```sh
x cht -l
```

示例: 顯示 cheat.sh 簡介和使用指南

```sh
x cht -i
```

## Usage

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 命令名稱、編程語言、速查表（如 python/hello） |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | 編程語言的一行代碼集合 |
| `--weirdness` |  | 編程語言中奇特示例的集合 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h`, `--help` | 顯示 cht 模組的使用幫助 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cht :intro](/mod/cht/:intro.md) | cheat.sh 簡介，涵蓋了最重要的使用問題 |
| [x cht :list](/mod/cht/:list.md) | 列出 cheat.sh 所有的速查表 |
| [x cht --search](/mod/cht/--search.md) | 根據關鍵詞搜索 |
| [x cht :learn](/mod/cht/:learn.md) | 顯示適合初學該語言的 learn-x-in-minutes 語言速查表 |
| [x cht :h](/mod/cht/:h.md) | 獲取 cheat.sh 的使用手冊 |
