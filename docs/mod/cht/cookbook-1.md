---
url: /mod/cht/cookbook-1.md
---

# x cht - 開發者的命令列速查表

## 簡介

`x cht` 模組是一個強大的命令列工具，它能幫助開發者快速查找各種命令和編程語言的速查表（cheat sheets）。該模組的數據來源是 [cheat.sh](https://cht.sh/)，一個由社區維護的、包含大量編程語言、資料庫系統和 Unix/Linux 命令的知識庫。  `x cht` 提供簡潔明瞭的示例，方便開發者快速上手和查找特定功能，就像隨身攜帶的"小抄"。

::: tip
相較於冗長的幫助文檔，`x cht` 提供更精簡、更易於理解的使用示例，讓你能夠快速掌握命令的用法。它與 `x tldr` 和傳統的幫助文檔互為補充：
- `x tldr`：提供最常用的簡短示例
- 幫助文檔：提供詳盡的解釋
- `x cht`：涵蓋命令的各種功能和用法
:::


## 主要功能

`x cht` 提供以下幾種主要功能：

:::: ul

::: li **直接查速查表**
執行 `x cht <command|language>` 獲取某命令或語言的速查表，例如 `x cht ls`、`x cht python`。
:::

::: li **關鍵詞搜索**
`x cht -s <keyword>` 按關鍵詞檢索；支持忽略大小寫、遞歸、詞邊界等。例如 `x cht -s python`、`x cht -s -r regex`。
:::

::: li **特定類型速查表**
還可使用：

- `x cht :learn <language>`：初學者向 `learn-x-in-minutes` 風格
- `x cht :1line <language>`：一行代碼合集
- `x cht :weirdness <language>`：偏門或有趣示例

:::

::::

## 使用示例

以下是一些 `x cht` 的使用示例：

::::ul

::: li 獲取 `ls` 命令的速查表:

```bash
x cht ls
```
:::

::: li 獲取 Python 語言的速查表:

```bash
x cht python
```
:::

::: li 搜索包含 "regex" 關鍵詞的速查表 (不區分大小寫，遞歸搜索):

```bash
x cht -s -i -r regex
```
:::

::: li 獲取適合初學者學習 Python 的速查表:

```bash
x cht :learn python
```
:::

::: li 獲取 Python 語言的一行代碼集合:

```bash
x cht :1line python
```
:::

::: li 列出所有可用的速查表:

```bash
x cht -l
```
:::

::: li 查看 `x cht` 的幫助信息:

```bash
x cht -h  # 或 x cht --help 或 x cht :h
```
:::

::::


## 總結

`x cht` 是一個高效便捷的命令列工具，它能幫助開發者快速查找各種命令和編程語言的速查表，極大地提高開發效率。 通過簡潔的命令和強大的搜索功能，`x cht` 成為你開發過程中的得力助手。  建議結合 `x tldr` 和幫助文檔一起使用，以獲得更全面的信息。
