---
url: /mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard 是一個由開源安全基金會（Open Source Security Foundation，OpenSSF）開發的項目，它用於自動化評估開源項目的安全性和最佳實踐遵從情況。

`x scorecard` 模組嘗試將 scorecard.dev API 服務封裝成更為簡單的命令，以幫助開發者和用户更好的使用 scorecard 識別潛在的安全風險。


::: tip
運行 `x scorecard help` 可以獲取 scorecard 命令的幫助
:::


## Examples

顯示 github.com/ossf/scorecard 項目的 OpenSSF 記分卡

```sh
x scorecard info github.com/ossf/scorecard
```

查找 OpenSSF Scorecard 支持的開源項目

```sh
x scorecard search
```

打開 github.com/ossf/scorecard 項目的 OpenSSF 記分卡報告

```sh
x scorecard open github.com/ossf/scorecard
```

## Usage

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `scorecard` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x scorecard info](/mod/scorecard/info.md) | 顯示開源軟件的 OpenSSF 記分卡 |
| [x scorecard search](/mod/scorecard/search.md) | 查找 OpenSSF Scorecard 支持的開源項目 |
| [x scorecard open](/mod/scorecard/open.md) | 打開指定項目的 OpenSSF 記分卡報告 |
| [x scorecard update](/mod/scorecard/update.md) | 更新本地的 scorecard 索引數據 |
