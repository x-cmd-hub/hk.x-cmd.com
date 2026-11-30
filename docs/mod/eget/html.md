---
url: /mod/eget/html.md
---
# x eget html

通過 GitHub releases 頁面 HTML 抓取 release 信息（API 限流時的降級路徑）


::: tip 當 api.github.com 被限流（60 req/hr/IP 未認證配額耗盡）時，download / use / snap 路徑會自動回退到這條 HTML 抓取路徑。
`x eget html <repo>` 直接調用抓取器，不經 API —— 用來診斷「限流時 eget 實際看到什麼」很方便。

等價於社區裏常用的 `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download`，但按 GitHub releases 頁面結構錨定了 owner/repo，避免誤匹配。

輸出與 API 路徑同結構的 JSON（`{tag_name, assets[]}`），digest 留空、size 為 0 —— 因為 HTML 頁面不提供這些字段。
:::


## Examples

抓取最新 release（不經 API）

```sh
x eget html ljh-sh/zhhz
```

抓取指定 tag 的 release

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## Usage

```sh
x eget html [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 指定 release 版本標籤 |
