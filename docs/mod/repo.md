---
url: /mod/repo.md
---
# x repo

為 AI agent 統一管理代碼倉庫克隆路徑（默認 ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;，跨 agent 共享）


::: tip
除非用户另行指定或已有慣例，新克隆均按默認佈局放置——便於多 agent 複用、`x repo` 發現，以及後續同步與共享緩存加速。
:::

::: tip
不帶格式選項時，交互終端以 csv app 瀏覽，管道或重定向則以 TSV 輸出。
:::

::: tip
裸庫存遠端狀態（refs/remotes/origin/*），worktree 存本地狀態（refs/heads/*）；update 先 fetch 到前者，再讓每個 wt 快進，並把各 wt 的分支推到遠端；wt 有未提交改動時會先問再推（非交互環境則跳過並報告）。
:::

::: tip
打開 tmux：`x repo t <id>` 或 `x tmux repo <id>`，session 名按 `<provider>/<owner>/<name>` 命名（github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb）。
:::


## Examples

默認: 解析後 cd 進本地倉庫；不存在則 update 克隆

```sh
x repo x-bash/repo
```

示例: 列出所有已克隆的倉庫

```sh
x repo ls
```

原始路徑: provider/org/repo 格式，適合腳本處理

```sh
x repo ls --raw
```

TSV 格式: 帶表頭，適合管道和 awk 處理

```sh
x repo ls --tsv
```

CSV 格式: 適合表格軟件和資料庫導入

```sh
x repo ls --csv
```

解析 owner/name 為本地路徑 (owner 含 sh, name 含 re)

```sh
x repo which sh/re
```

which 的模糊模式: 前綴 / 走 fuzzywhich 解析

```sh
x repo which /sh/re
```

which 的 wt 模式: @&lt;wtname&gt; 直接解析到對應 worktree 路徑（wtname 可以是 branch / tag / SHA / agent 名 / issue id）

```sh
x repo which x-bash/repo@feat~auth
```

顯式 cd: 與默認 x repo &lt;name&gt; 等價

```sh
x repo cd x-bash/repo
```

fresh 簡寫 (fe): 解析後用 fresh 編輯器打開

```sh
x repo fe x-bash/repo
```

code 簡寫 (c): 解析後用 vscode 打開; 不存在則 update 克隆

```sh
x repo c x-bash/repo
```

tmux 簡寫 (t): 打開（或新建）session :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

批量: 對每個 id 解析後 clone 或 update 一次

```sh
x repo update x-bash/repo x-bash/brew
```

多倉工作面準備: 每個 id clone 或 update 一次，並打印解析路徑供 ../&lt;sibling&gt; 引用

```sh
x repo prepare x-bash/repo x-bash/wsl
```

倉庫評分卡: 1 次 GraphQL（合併 16 個 search 計數）+ 1 次 REST /stats/commit_activity，輸出 about/timeline/popularity/language/recent 五段，全程 API 不碰本地 clone

```sh
x repo card x-cmd/install
```

評分卡 + 代碼行數: 在 card 之後追加 loc 的 CODE 表（會 clone/更新倉庫）

```sh
x repo card --verbose jqlang/jq
```

代碼行數: clone/更新後用 tokei 統計，按 code 降序列出各語言的 code/comments/blanks/files

```sh
x repo loc jqlang/jq
```

默認形式: 在 feat/auth 分支上創建或 attach worktree（分支不存在則從 HEAD 新建，存在則 attach）

```sh
x repo wt x-bash/repo feat/auth
```

列出該倉庫的所有 worktree（裸庫 + 默認 wt + 額外的 wt）

```sh
x repo wt ls x-bash/repo
```

優雅刪除 worktree（走 git worktree remove，bare 的 worktrees/ 登記表同步更新）

```sh
x repo wt rm x-bash/repo feat/auth
```

覆盤 wt 路徑: x repo which &lt;id&gt;@&lt;wtname&gt; 直接解析到對應 worktree

```sh
x repo which x-bash/repo@feat~auth
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo ls](/mod/repo/ls.md) | 列出所有已克隆的代碼倉庫 |
| [x repo which](/mod/repo/which.md) | 將 owner/name 或 provider/owner/name 解析為本地克隆路徑（前綴 / 走 fuzzywhich 模糊匹配） |
| [x repo cd](/mod/repo/cd.md) | 解析後 cd 進本地倉庫路徑（不存在則 update 克隆再 cd） |
| [x repo fresh](/mod/repo/fresh.md) | 解析後用 fresh 編輯器打開本地倉庫 |
| [x repo code](/mod/repo/code.md) | 解析後用 vscode 打開本地倉庫（不存在則 update 克隆再打開） |
| [x repo tmux](/mod/repo/tmux.md) | 解析後打開 tmux session（命名規則與 x tmux repo 一致，見 tip） |
| [x repo update](/mod/repo/update.md) | 解析每個 id；本地存在則更新所有 worktree 並把各自分支推到遠端，不存在則 clone；接受多個 id |
| [x repo prepare](/mod/repo/prepare.md) | 為多倉協作準備本地工作面；每個 id clone 或 update 一次，並打印解析路徑 |
| [x repo card](/mod/repo/card.md) | 為倉庫生成評分卡：1 次 GraphQL（合併 16 個 search 計數）+ 1 次 REST /stats/commit_activity，默認 --auto（TTY 表格 / 管道 YAML），全程 API，不碰本地 clone |
| [x repo starhistory](/mod/repo/starhistory.md) | 輸出倉庫 star 歷史的 TSV（date\tcount），寫到 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 並打印到 TTY |
| [x repo pulse](/mod/repo/pulse.md) | 輸出倉庫 9 列指標快照 TSV 到 TTY 並寫入 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv，bucket 含 10 個年點 + 12 個月點 + 31 個日點 |
| [x repo init](/mod/repo/init.md) | 把裸庫推進到 initialized 狀態：裸庫不存在則按需創建（遠端可 clone 則 clone，否則本地新建），scaffold 一份最小 README，commit 後 push 到 main，再 attach 默認 wt |
| [x repo rm](/mod/repo/rm.md) | 刪除倉庫：先用 git worktree remove 移除所有 worktree，再刪除裸庫（危險操作，裸庫是提交的唯一副本） |
| [x repo loc](/mod/repo/loc.md) | 統計本地克隆的代碼行數（tokei） |
| [x repo wt](/mod/repo/wt.md) | 管理 worktree：創建或 attach（默認）、顯式 create、列出（ls）、刪除（rm）；僅做 worktree 層面的包裝，不參與 git fetch/merge |
