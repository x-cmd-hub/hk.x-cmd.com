---
url: /mod/repo/wt.md
---
# x repo wt

管理 worktree：創建或 attach（默認）、顯式 create、列出（ls）、刪除（rm）；僅做 worktree 層面的包裝，不參與 git fetch/merge

## Examples

默認: 在 feat/auth 上創建或 attach（缺則從 HEAD 新建，存在則 attach）

```sh
x repo wt x-bash/repo feat/auth
```

列出 worktree: 裸庫 + 默認 wt + 額外的 wt

```sh
x repo wt ls x-bash/repo
```

優雅刪除: git worktree remove；不要手動 rm -rf

```sh
x repo wt rm x-bash/repo feat/auth
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | 為 &lt;id&gt; 在 &lt;branch&gt; 上創建 worktree（顯式 create）；等價於默認形式 x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | 列出 &lt;id&gt; 倉庫的所有 worktree（裸庫 + 默認 wt + 額外的 wt；裸庫自己不出現在 git worktree list 裏） |
| [x repo wt rm](#x-repo-wt-rm) | 優雅刪除 &lt;id&gt; 上名為 &lt;branch&gt; 的 worktree；走 git worktree remove，bare 的 worktrees/ 登記表自動同步；不要手動 rm -rf |


### x repo wt create

為 &lt;id&gt; 在 &lt;branch&gt; 上創建 worktree（顯式 create）；等價於默認形式 x repo wt &lt;id&gt; &lt;branch&gt;


- **Usage**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫 id，可帶 / 前綴走 fuzzywhich |
| `#2` | 要在其上創建或 attach worktree 的分支名；缺則從 HEAD 新建，存在則 attach |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | 查看 create 幫助 |


### x repo wt ls

列出 &lt;id&gt; 倉庫的所有 worktree（裸庫 + 默認 wt + 額外的 wt；裸庫自己不出現在 git worktree list 裏）


- **Usage**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫 id，可帶 / 前綴走 fuzzywhich |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | 查看 ls 幫助 |


### x repo wt rm

優雅刪除 &lt;id&gt; 上名為 &lt;branch&gt; 的 worktree；走 git worktree remove，bare 的 worktrees/ 登記表自動同步；不要手動 rm -rf


- **Usage**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫 id，可帶 / 前綴走 fuzzywhich |
| `#2` | 要刪除的 worktree 對應分支名；必須對應已 attach 的 worktree，否則 git 報錯 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | 查看 rm 幫助 |
