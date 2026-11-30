---
url: /mod/repo/starhistory.md
---
# x repo starhistory

輸出倉庫 star 歷史的 TSV（date\tcount），寫到 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 並打印到 TTY


::: tip
owner 倉庫：走 stargazers 全量，按 starredAt 日期分桶取最大序號 —— 完整歷史。非 owner 倉庫自動降級：只記當前 stargazer_count + 今天日期，後續運行累積成時間序列。
:::

::: tip
文件不存在 = rebuild 模式；文件存在 = append 模式（fetch 當前 stargazer_count 加一行 today）。同一 date 多次 append 時保留 max count。
:::


## Examples

首次跑：rebuild 模式，walk 全量 stargazers，輸出完整歷史到 TTY + 寫文件

```sh
x repo starhistory x-bash/repo
```

後續跑：append 模式，加一行 today 的 stargazer_count

```sh
x repo starhistory x-bash/repo
```

強制 rebuild（覆蓋現有文件）

```sh
x repo starhistory --rebuild x-bash/repo
```

## Usage

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--rebuild` | 強制重新走 stargazers 全量重建（覆蓋 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv）；不傳則 append 模式 |
| `-h` | 查看 starhistory 幫助 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | 倉庫 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 會被剝離 |


### x repo starhistory id

倉庫 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 會被剝離


- **Usage**:

```sh
x repo starhistory id
```