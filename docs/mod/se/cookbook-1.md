---
url: /mod/se/cookbook-1.md
---

# x se - Stack Exchange 搜索工具

`x se` 模組是一個強大的命令列工具，用於高效地搜索和瀏覽 Stack Exchange 網絡上的問題和答案。它支持多種搜索方式，並提供多種輸出格式，方便用户快速找到所需信息。

## 初始化配置 (無需配置)

`x se` 模組無需任何初始化配置即可直接使用。

## 搜索問題

使用 `search` 或 `s` 命令可以搜索符合特定條件的問題。

```bash
x se search "how to use jq"
```

此命令將在 Stack Exchange 網絡上搜索包含 "how to use jq" 的問題。

你可以使用 `-j` 或 `--json` 參數以 JSON 格式輸出結果，使用 `-c` 或 `--csv` 參數以 CSV 格式輸出結果，使用 `--app` 參數以交互式 UI 查看結果。

```bash
x se search -j "how to use jq"  # JSON 輸出
x se search -c "how to use jq"  # CSV 輸出
x se search --app "how to use jq" # 交互式 UI
```

## 指定網站搜索

你可以通過在搜索命令後添加網站縮寫來指定在哪個 Stack Exchange 網站上搜索。例如，在 Ask Ubuntu 上搜索 "how to use jq"：

```bash
x se :au search "how to use jq"
```

要查看所有支持的網站縮寫，可以使用 `x se site ls` 命令。  你也可以使用 `x se site domain <縮寫>` 來查看某個縮寫的完整域名。

## 獲取問題答案

使用 `question` 或 `q` 命令可以獲取指定問題的答案。你需要提供問題的 ID。

```bash
x se question 75261408
```

此命令將獲取 ID 為 75261408 的問題的答案。  同樣地，你可以使用 `-j`, `-c`, `--app` 參數來控制輸出格式和查看方式。  `--showall` 參數可以顯示問題的所有答案，而非僅顯示被接受的答案。

```bash
x se question --app 75261408 # 交互式查看答案
x se question --showall 75261408 # 查看所有答案
```

## 獲取指定答案

使用 `answer` 或 `a` 命令可以獲取指定答案的詳細信息。你需要提供答案的 ID。

```bash
x se answer <answer_id>
```

## 使用 DuckDuckGo 搜索

`x se ddgo` 命令允許你使用 DuckDuckGo 在 Stack Exchange 網站上搜索信息。  你需要提供網站縮寫和搜索內容。

```bash
x se ddgo :stackoverflow "how to use python"
```

此命令將在 Stack Overflow 上使用 DuckDuckGo 搜索 "how to use python"。

::: tip
x se 支持多種輸出格式，包括 JSON、CSV 和交互式 UI
:::

## 總結

`x se` 模組提供了一個簡單易用的命令列接口，用於高效地搜索和瀏覽 Stack Exchange 網絡。 通過靈活的搜索選項和多種輸出格式，它可以滿足不同用户的需求。  請訪問 [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) 獲取更多信息。
