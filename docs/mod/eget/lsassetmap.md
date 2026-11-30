---
url: /mod/eget/lsassetmap.md
---
# x eget lsassetmap

輸出 6 平台各自的最佳 candidate（獨立診斷工具，不影響實際下載選擇）


::: tip 跟 `x eget lsasset` 同一次 release JSON，但只輸出 6 行（darwin/linux/win × arm64/amd64），每行對應一個平台的"如果用這個平台會選哪個 asset"。空槽表示該平台無 candidate 達到 threshold。
與 `lsasset` 的差異：lsasset 列所有原始 asset；lsassetmap 列每平台的最優 1 個。`resolve` / `download` / `use` / `snap` 等所有 subcmd 的 asset 選擇不受 lsassetmap 影響 —— 它是隻讀診斷工具。

用例：當前平台 best 分數異常低（勉強過 5）時，看其它平台是不是都高分 → 提示 `--system` 選錯了或者上游沒給本平台 asset。
:::


## Examples

看 ripgrep 在 6 平台的最佳 asset

```sh
x eget lsassetmap BurntSushi/ripgrep
```

看 h5i 缺哪個平台的 asset

```sh
x eget lsassetmap h5i-dev/h5i
```

看指定 tag 的 6 平台分佈

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## Usage

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 指定 release 版本標籤 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pre-release` | 允許預發佈版本（無 --tag 時生效） |
