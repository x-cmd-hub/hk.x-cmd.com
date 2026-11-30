---
url: /mod/repo/card.md
---
# x repo card

為倉庫生成評分卡：1 次 GraphQL（合併 16 個 search 計數）+ 1 次 REST /stats/commit_activity，默認 --auto（TTY 表格 / 管道 YAML），全程 API，不碰本地 clone


::: tip
`--verbose` 直接複用 `x repo loc`：TTY 下在評分卡後追加同一張 CODE 表，YAML 下追加 `loc:` / `locTotal:` / `locPath:` 段（改名是為了不和 card 自己的 `total:` 撞段）。不加此選項時 card 依然全程只走 API、不碰磁盤。
:::

::: tip
不再觸碰本地 clone：head / lastCommit / commit 數 全部走 GitHub API，倉庫還沒 clone 時也能直接跑，不用先 `x repo <id>` 拉一份到本地。
:::

::: tip
管道/重定向輸出為 YAML；YAML 1.2 是 JSON 的超集（對這些標量字段而言），下游按字段抽取可以走 `yq`：例如 `x repo card x-cmd/install | yq '.popularity'`。
:::

::: tip
YAML 分段：`about:`（描述 / license / homepage / head / latest ver / 採集時刻）、`timeline:`（創建 / 最後提交 / 最後發佈日）、`popularity:`（star / watcher / fork / release / contributor / pullRequest / issue）、`language:` + `totalLine`（linguist 字節構成）、`recent:`（last30d/60d/90d/180d/360d/720d 六個窗口的 release / 合併 PR / open PR / closed issue / open issue / commit 計數）、`total:`（同樣六項指標的全量歷史數）。
:::

::: tip
**窗口指標怎麼讀**：`mergedPR` / `openPR` / `closedIssue` / `openIssue` 四項都按**創建時間**篩（`created:>since`），而 open / merged / closed 是**查詢當下**的狀態，不是窗口末尾那一刻的快照。所以 `last180d openPR: 47` 讀作「180 天內創建的 PR 中現在還開着 47 個」，而不是「180 天前有 47 個 open」。推論：`openPR` / `openIssue` 是存量而非流量，窗口拉長會單調遞增並收斂到當前 open 總數（即 `total:` 那一行）；`mergedPR + openPR + 關閉但未合併 = 該窗口創建的 PR 總數`，三者互斥但不互補。
:::

::: tip
**GitHub 認證**：card 需要 token 才能穩（未鑑權時 GraphQL 降到 60 req/h）。優先 `gh auth login` 後由 `gh auth token` 提供；也可設置 `$GH_TOKEN` 或 `$GITHUB_TOKEN`。
:::


## Examples

基本用法: 默認 --auto，TTY 輸出彩色表格，管道/重定向輸出 YAML（6 個固定窗口 + total 行）

```sh
x repo card jqlang/jq
```

帶代碼行數: 追加 x repo loc 的統計結果（唯一會落盤的路徑）

```sh
x repo card --verbose jqlang/jq
```

抽取 popularity 段: yq 拿結構化數據

```sh
x repo card x-cmd/install | yq '.popularity'
```

YAML 文件落地: --yml 鎖定裸 YAML，重定向到文件供後續工具消費

```sh
x repo card --yml x-cmd/install > card.yml
```

## Usage

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--days` |  | 追加一個自定義天數的統計窗口（默認 90；30/60/180/360/720 五個窗口恆在，重複值會被去掉） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tty` | 強制以彩色表格形式輸出 |
| `--yml` | 強制輸出裸 YAML |
| `--auto` | 自動選擇輸出格式（默認；TTY 走 --tty，管道/重定向走 --yml） |
| `--verbose`, `-v` | 追加 x repo loc 的代碼行數統計（會 clone/更新本地倉庫，是 card 唯一落盤的路徑） |
| `-h` | 查看 card 幫助 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | 倉庫 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 會被剝離 |


### x repo card id

倉庫 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 會被剝離


- **Usage**:

```sh
x repo card id
```