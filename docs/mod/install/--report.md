---
url: /mod/install/--report.md
---
# x install --report

渲染軟件的最新項目評分卡（流行度、最近活動、scorecard）


::: tip 通過 x-cmd-install-stat 拉取 latest.card.yml，緩存 1 天，避免 fzf 預覽反覆訪問網絡。
同時也是 fzf 選單右側預覽窗格的內容。
:::


## Examples

渲染 jq 的最新項目評分卡

```sh
x install --report jq
```

輸出 jq 的原始卡片 YAML

```sh
x install --report --yml jq
```

## Usage

```sh
x install --report [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要查詢的軟件名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 輸出原始 YAML 而非渲染後的卡片 |
