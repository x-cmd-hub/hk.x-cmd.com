---
url: /mod/eget/upgrade.md
---
# x eget upgrade

把 use 裝的 binary 刷新到最新 release（默認走 snap cache，重複 use 是不會自動升級的）


::: tip `x eget use <name>` 不會自動檢查升級 —— 首次安裝後，重複調用永遠走 snap cache，0 網絡。
想拿到最新版本必須顯式調用 `x eget upgrade`。

裸 `x eget upgrade`（無參數、無 --all）會報錯以避免誤觸 —— 要麼指定名字，要麼顯式 --all。

`update` 是 `upgrade` 的別名（eget 沒有 package index，二者語義無區別）。
:::


## Examples

預覽所有可升級的 binary（不改文件）

```sh
x eget upgrade --dry-run --all
```

升級所有 use 裝的 binary

```sh
x eget upgrade --all
```

只升級匹配名字或 owner/repo 的 binary

```sh
x eget upgrade fzf
```

## Usage

```sh
x eget upgrade [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 名字或 owner/repo（按 binname 精確匹配，否則按 owner/repo 子串匹配） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | 升級 use 跟蹤的所有 binary |
| `--dry-run` | 只打印 current→latest 對比，不下載、不替換文件 |
