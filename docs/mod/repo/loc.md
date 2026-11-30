---
url: /mod/repo/loc.md
---
# x repo loc

統計本地克隆的代碼行數（tokei）


::: tip
與 `x repo card` 的分工：card 全程只走 API、不碰磁盤；loc 是唯一會 clone/更新並讀工作區的路徑。兩者的語言統計口徑也不同 —— card 的 `language:` 是 GitHub linguist 的**字節數**（默認分支），loc 是本地工作區的**物理行數**，linguist 會跳過 vendored/generated 目錄而 tokei 照數，所以對不上是正常的。
:::

::: tip
`total.code` 是 tokei 自己的 Total，**不等於**各語言行數之和：嵌在其他文件裏的代碼（Markdown 代碼塊等）計入 Total，但不計入宿主語言的頂層計數。Total 才是「這個倉庫多少行」的答案，因此原樣輸出，沒有替換成看起來更整齊的求和。
:::

::: tip
倉庫有未提交改動時更新會失敗（merge 被擋），此時不會中斷，而是按磁盤現狀統計，YAML 裏多一行 `stale: true`，表格頭部也會標註 `(not refreshed)`。`<id>@<wtname>` 形式則從不觸發更新，直接統計該 worktree 的當前狀態。
:::


## Examples

基本用法: 默認 --auto，TTY 輸出彩色表格，管道/重定向輸出 YAML

```sh
x repo loc jqlang/jq
```

抽取合計: yq 拿 code / comments / blanks / files

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

統計某個 worktree: @&lt;wtname&gt; 直接指向對應工作區，且不會觸發更新

```sh
x repo loc x-bash/repo@feat~auth
```

## Usage

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tty` | 強制以彩色表格形式輸出 |
| `--yml` | 強制輸出裸 YAML |
| `--auto` | 自動選擇輸出格式（默認；TTY 走 --tty，管道/重定向走 --yml） |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | 倉庫 id；與 x repo 其他子命令同款解析，支持 owner/repo、gh/owner/repo、/ 前綴模糊匹配、以及 &lt;id&gt;@&lt;wtname&gt; 指向某個 worktree |


### x repo loc id

倉庫 id；與 x repo 其他子命令同款解析，支持 owner/repo、gh/owner/repo、/ 前綴模糊匹配、以及 &lt;id&gt;@&lt;wtname&gt; 指向某個 worktree


- **Usage**:

```sh
x repo loc id
```