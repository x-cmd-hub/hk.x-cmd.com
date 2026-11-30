---
url: /mod/eget/rate.md
---
# x eget rate

查看 GitHub API 速率限制


::: tip 目前只支持 GitHub —— api.github.com 提供 /rate_limit 端點返回剩餘配額。
GitLab / Codeberg 只在每個 API 響應頭裏報告 rate limit，沒有可獨立查詢的端點，因此暫不支持。

速率數據基於 EGET_GITHUB_TOKEN / GITHUB_TOKEN 鑑權。
:::


## Examples

查看 GitHub API 速率限制（剩餘 / 上限 / 重置時間）

```sh
x eget rate
```

短名等價於默認 github

```sh
x eget rate gh
```

## Usage

```sh
x eget rate
```