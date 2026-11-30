---
url: /mod/smart.md
---
# x smart

smartctl 是一個控制和監控磁盤的工具，用於檢查磁盤健康狀況，包括 SMART（自監控、分析和報告技術） 數據。

本模組皆在於幫助用户免安裝快速使用 smartctl 工具，並提供交互方式列出本地磁盤設備，方便用户選擇要檢查的磁盤。


::: tip smartctl 命令需要以 root 權限運行，從而允許訪問磁盤的 SMART 數據。
如果你是 linux 用户，會自動調用 sudo 模組來運行命令，無需加上 sudo 前綴。
:::


## Examples

列出所有可用的磁盤路徑

```sh
x smart --ls
```

打開交互式 UI 選擇磁盤並顯示所有 SMART 信息

```sh
x smart
```

顯示 macOS 中磁盤 /dev/disk0 的所有 SMART 信息

```sh
x smart -a /dev/disk0
```

使用 Gemini 基於磁盤的 SMART 信息生成報告

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

打開交互式 Gemini 會話討論磁盤的 SMART 信息

```sh
x smart -a /dev/disk0 | @gemini
```

搜索 smartmontools.com 網站中關於磁盤健康狀況的內容，並以交互表格形式展示搜索結果

```sh
x smart : disk health
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x smart --app](/mod/smart/--app.md) | 以交互方式顯示磁盤的所有 SMART 信息 |
| [x smart --ls](/mod/smart/--ls.md) | 列出可用的磁盤路徑 |
| [x smart ddgo](/mod/smart/ddgo.md) | 使用 DuckDuckGo 在 smartmontools.com 網站搜索相關信息 |
