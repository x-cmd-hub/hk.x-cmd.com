---
url: /mod/scorecard/cookbook-1.md
---

# x scorecard - OpenSSF Scorecard 安全評估

OpenSSF Scorecard 是一個由開源安全基金會 (OpenSSF) 開發的項目，它自動化評估開源項目的安全性以及最佳實踐合規性。`x scorecard` 模組將 scorecard.dev API 服務封裝成更簡單的命令，方便開發者和用户使用 Scorecard 識別潛在的安全風險。

## 獲取幫助

運行 `x scorecard help` 命令可以獲取所有可用的子命令和選項的幫助信息。

## 查看項目安全評分 (info/i)

使用 `info` 或 `i` 子命令查看指定開源項目的 OpenSSF Scorecard 評分。  你可以指定項目的地址，例如 GitHub 倉庫地址。

```bash
x scorecard info github.com/ossf/scorecard
```

該命令會顯示項目的評分結果。 你還可以使用 `--json`, `--yaml`, `--csv` 參數指定輸出格式：

```bash
x scorecard info --json github.com/ossf/scorecard  # JSON 格式輸出
x scorecard info --yaml github.com/ossf/scorecard  # YAML 格式輸出
x scorecard info --csv github.com/ossf/scorecard   # CSV 格式輸出
```

## 搜索支持的項目 (search/s)

使用 `search` 或 `s` 子命令搜索 OpenSSF Scorecard 支持的開源項目。 你可以提供關鍵詞進行搜索：

```bash
x scorecard search kubernetes
```

## 打開項目報告 (open)

使用 `open` 子命令打開指定項目的 OpenSSF Scorecard 報告：

```bash
x scorecard open github.com/ossf/scorecard
```

這將打開項目的 Scorecard 報告頁面 (如果你的系統配置了默認瀏覽器)。

## 更新本地索引 (update)

`update` 子命令用於更新本地 Scorecard 索引數據，確保你擁有最新的項目信息：

```bash
x scorecard update
```

## 示例

::::ul
:::li 顯示項目的 OpenSSF Scorecard
`x scorecard info github.com/ossf/scorecard`
:::

:::li 搜索包含 "kubernetes" 關鍵詞的項目
`x scorecard search kubernetes`
:::

:::li 打開項目的 OpenSSF Scorecard 報告
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard 可以幫助您評估開源項目的安全性
:::

## 更多信息

請訪問 [https://x-cmd.com](https://x-cmd.com) 獲取更多信息。
