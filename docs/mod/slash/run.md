---
url: /mod/slash/run.md
---
# x slash run

通過 x agent request 運行指定的 slash command

## Examples

示例: 運行 review 並傳入描述

```sh
x slash run review "Check the changes in this PR"
```

示例: 直接運行並附帶描述語句

```sh
/review "Check the changes in this PR"
```

示例: 查看 review 的元信息

```sh
/review --info
```

示例: 查看 review 的完整內容

```sh
/review --cat
```

## Usage

```sh
x slash run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | slash command 名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--info` | 顯示 slash command 的元信息，不執行命令 |
| `--cat` | 顯示 slash command 的完整內容，不執行命令 |
| `--debug` | 啓用調試模式，實時輸出 JSON 解析和事件日誌 |
| `--quick` | 儘可能快，減少思考過程 |
