---
url: /mod/mankier/cookbook-1.md
---

# x mankier - ManKier 手冊頁搜索和瀏覽工具

`x mankier` 是一個命令列工具，用於搜索和瀏覽 ManKier 上的手冊頁。ManKier 提供了大量的 Unix 命令手冊頁，`x mankier` 讓你能夠方便地訪問和使用這些信息。

## 解釋命令

使用 `explain` 或 `e` 命令來解釋一個 shell 命令：

```bash
x mankier explain ls -l
```

這將返回 `ls -l` 命令的解釋。

## 搜索手冊頁

使用 `query` 或 `q` 命令搜索手冊頁：

```bash
x mankier query grep
```

這將搜索所有包含 "grep" 的手冊頁。你可以使用 `-j`, `-c`, `-y` 參數分別以 JSON, CSV, YAML 格式輸出結果。  `--app` 參數則會以交互式界面展示結果。

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## 獲取手冊頁詳情

使用 `page` 命令獲取指定手冊頁的詳細信息：

```bash
x mankier page grep.1
```

這將返回 `grep` 命令的手冊頁內容。同樣，`-j` 和 `-y` 參數可以控制輸出格式。

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## 獲取手冊頁章節內容

使用 `section` 命令獲取手冊頁中特定章節的內容：

```bash
x mankier section grep.1 NAME
```

這將返回 `grep` 命令手冊頁中 "NAME" 章節的內容。`--json` 和 `--txt` 參數控制輸出格式。

## 獲取手冊頁關聯信息

使用 `ref` 命令獲取所有指向和來自指定手冊頁的連接：

```bash
x mankier ref grep.1
```

這將返回所有與 `grep.1` 手冊頁相關的鏈接信息。`-j` 參數可以控制輸出格式。

## 使用 DuckDuckGo 搜索

使用 `ddgo` 或 `:` 命令結合 DuckDuckGo 在 ManKier 網站搜索信息：

```bash
x mankier : awk
```

這將使用 DuckDuckGo 在 ManKier 網站搜索 "awk" 相關信息。

::: tip
ManKier 提供了豐富的 Unix 命令手冊頁，是學習 Linux/Unix 命令的絕佳資源
:::

## 更多信息

請訪問 [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier) 獲取更多信息。
