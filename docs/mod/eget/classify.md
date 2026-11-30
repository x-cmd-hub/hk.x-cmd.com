---
url: /mod/eget/classify.md
---
# x eget classify

從 stdin 讀 release JSON，給每個 asset 打 fit 標籤（stdin-only 操作算子）


::: tip 跟 `x eget parse` 同源 —— 讀 stdin 上的 release JSON，吐出每個 asset 的 fit label。
label 形式跟 `x eget assetfit` 一致：
  - `platform/<os>/<arch>` —— 單一平台
  - `platform/<os>/universal` —— 真正跨 arch 的 fat/universal binary
  - `runtime/<type>` 或 `runtime/<type>/<arch>` —— 包/解釋器格式

`--json` / `--yml` 多帶兩個可選字段：`sha256`（來自 `<name>.sha256` 兄弟 asset）、`sig`（來自 `<name>.sig` / `.asc` / `.minisig`）。

`--tsv` 只 5 列（不帶 sha256/sig），適合管道給 `awk` / `column`；需要驗籤或哈希完整性時用 `--json` / `--yml`。
:::

::: tip 走跟 `x eget assetfit` 完全相同的 awk 分類器（`lib/awk/share.awk` + `lib/awk/assetfit.awk`）—— 只是輸入從 GitHub API 換成 stdin 上的 raw JSON。
因此 `x eget classify --json < release.json` 的輸出 shape 跟 `x eget assetfit --json --yml`（剝 envelope 後）等價，是 TypeScript `lib/ts/AssetReport.ts` 端口的對齊目標。
:::


## Examples

給每個 asset 打 fit 標籤（5 列 TSV：name / url / size / digest / fit）

```sh
< release.json x eget classify --tsv
```

鏈式調用：asset 給 JSON、classify 給 fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

找所有 runtime 格式 asset（rpm/deb/whl/wasm 等）

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## Usage

```sh
x eget classify [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 每 asset 一對象：`{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | 5 列 TSV：`name \t url \t size \t digest \t fit`（帶表頭） |
| `--yml` | 跟 --json 同 shape 的 flat array yml |
| `--tty` | stdout 是 tty 時的默認：5 列表格 |
| `--auto` | 根據 stdout 自動選 tty 或 tsv |
