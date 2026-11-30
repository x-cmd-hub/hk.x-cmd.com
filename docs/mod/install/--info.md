---
url: /mod/install/--info.md
---
# x install --info

同時打印軟件的安裝方法和項目評分卡


::: tip 等價於先 x install --printinfo 再 x install --report：上半段是本地收錄的安裝方法，
下半段是 x-cmd-install-stat 拉來的項目評分卡。
:::


## Examples

查看 jq 的安裝方法和項目評分卡

```sh
x install --info jq
```

## Usage

```sh
x install --info <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要查詢的軟件名 |
