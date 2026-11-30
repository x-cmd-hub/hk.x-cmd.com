---
url: /mod/eget/ls.md
---
# x eget ls

不帶參數時，列出 x install 資料庫中所有可用 eget 安裝的包；帶參數時，列出倉庫的 release 版本或指定版本的 artifact


::: tip 無參數調用 `x eget ls` 會從 `x install --ls --tsv` 中篩選 rule 列含 `/eget` 的條目，輸出 NAME / REPO / DESCRIPTION 三列 TSV。
數據量較大（約 800+ 行），適合管道處理：`x eget ls | grep ripgrep`、`x eget ls | head`、`x eget ls | fzf`。
:::


## Examples

列出所有可用 eget 安裝的包（來自 x install）

```sh
x eget ls
```

過濾特定關鍵詞

```sh
x eget ls | grep ripgrep
```

列出倉庫的所有 release 版本

```sh
x eget ls BurntSushi/ripgrep
```

列出指定 release 的 artifact

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

列出 GitLab 倉庫的 release

```sh
x eget ls gl:owner/repo
```

## Usage

```sh
x eget ls [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫（user/repo 或 gh:/gl:/cb: 短名） |
| `#2` | 指定版本標籤（省略則列出所有版本） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--forge` | 指定平台 |
| `--limit` | 最大列出版本數（默認 20） |
| `--no-ccmd` | 跳過緩存，強制重新請求 API |
