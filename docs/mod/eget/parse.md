---
url: /mod/eget/parse.md
---
# x eget parse

從 stdin 讀 raw release JSON，吐出 per-asset 行（stdin-only 操作算子）


::: tip 純管道操作算子：讀 stdin 上的 release JSON（GitHub / GitLab / Codeberg 都行），不做任何 API 請求。
輸入可來自 `x eget asset --json`、`x eget lsasset --json`、或 `curl .../releases/<tag>`。

三個 shape：
  - `--tsv`  →  `name\turl\tsize\tdigest` 四列（表頭 + 每 asset 一行）
  - `--json` →  原 release 對象直傳（剝掉 release-report envelope），給 `x eget classify` 或 jq 進一步處理
  - `--yml`  →  `{release-report: {collectedAt, release: ...}}` envelope，給 stat 工具聚合

默認 `auto`：stdout 是 tty 時走 `--tty`（帶 header 表格），否則 `--tsv`。
:::

::: tip
和 `x eget classify` 是一對基本算子 —— `parse` 抽 shape、`classify` 打 label，組合覆蓋所有需要 release JSON 的下游場景。
:::


## Examples

把 asset JSON 抽成 4 列 TSV

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl raw release + jq 抽文件名（中間 parse 把 envelope 剝掉）

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

yml envelope 輸出（帶 collectedAt），給 stat 工具聚合用

```sh
< release.json x eget parse --yml
```

## Usage

```sh
x eget parse [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 輸出原 release 對象（剝掉 envelope）作為單行 JSON |
| `--tsv` | 輸出 4 列 TSV：`name \t url \t size \t digest`（帶表頭） |
| `--yml` | 輸出 `{release-report: {collectedAt, release}}` envelope 的 yml |
| `--tty` | stdout 是 tty 時的默認：4 列帶 header 表格 |
| `--auto` | 根據 stdout 自動選 tty 或 tsv |
