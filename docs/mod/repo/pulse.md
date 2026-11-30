---
url: /mod/repo/pulse.md
---
# x repo pulse

輸出倉庫 9 列指標快照 TSV 到 TTY 並寫入 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv，bucket 含 10 個年點 + 12 個月點 + 31 個日點


::: tip
與 card 的區別：card 輸出「過去 N 天的窗口 delta」，pulse 輸出「歷史某日的快照計數」。前者增量，後者時序。
:::

::: tip
任意倉庫可用（不要求 owner）。GraphQL 拆 6 個 round-trip（4 search 桶 + metadata），單次 rebuild ≈ 6 次 HTTP。append 模式僅生成 today 一行。
:::

::: tip
commit 列目前為 0 佔位（/stats/commit_activity 未在本次重構接入）。後續 story 單獨補。
:::

::: tip
文件不存在 = rebuild 模式；文件存在 = append 模式。同一 date 重複 append 時 dedup 保留原行。
:::


## Examples

首次跑：rebuild 模式，寫入 53 個 bucket 點的快照

```sh
x repo pulse x-bash/repo
```

後續跑：append 模式，加一行 today 的快照

```sh
x repo pulse x-bash/repo
```

非 owner 倉庫也可用：snapshot 完全靠 search API delta 反推

```sh
x repo pulse BurntSushi/ripgrep
```

## Usage

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | 查看 pulse 幫助 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | 倉庫 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 會被剝離 |


### x repo pulse id

倉庫 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 會被剝離


- **Usage**:

```sh
x repo pulse id
```