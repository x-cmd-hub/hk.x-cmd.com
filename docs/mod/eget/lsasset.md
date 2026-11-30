---
url: /mod/eget/lsasset.md
---
# x eget lsasset

打印 release 的 asset 列表為統一 JSON（不經選 asset 流程）


::: tip 與 `x eget download` 走同一條數據獲取路徑（API 失敗自動 HTML fallback），但跳過 manifest 匹配和打分選 asset，直接吐出原始 release JSON。
適合：管道給 `jq` / `x-cmd` 工具鏈處理、調試 eget 實際看到哪些 asset、給上層腳本做自定義篩選。

與 `x eget html` 的區別：`html` 跳過 API 僅走 HTML 抓取（診斷用），`lsasset` 先試 API、失敗再降級 —— 日常首選。

輸出 shape 固定為 `{tag_name, assets:[{name, browser_download_url, size, digest}]}`，不因數據源（API vs HTML）變化。
:::


## Examples

列出最新 release 的所有 asset

```sh
x eget lsasset BurntSushi/ripgrep
```

列出指定 tag 的 asset

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

管道給 jq 提取文件名

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## Usage

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 指定 release 版本標籤 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pre-release` | 允許預發佈版本（無 --tag 時生效） |
