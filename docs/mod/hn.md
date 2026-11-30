---
url: /mod/hn.md
---
# x hn

在命令列界面瀏覽 Hacker News，默認顯示 top 帖子。可以通過 o 和 u 打開 HN 和 文章鏈接

## Examples

示例: 查看 HN top 熱門帖子

```sh
x hn
```

示例: 查看 HN new 最新帖子

```sh
x hn new
```

示例: 查看 HN best 最佳帖子

```sh
x hn best
```

示例: 查看 HN ask 問答帖子

```sh
x hn ask
```

示例: 查看 HN show 展示帖子

```sh
x hn show
```

示例: 查看 HN job 招聘信息

```sh
x hn job
```

示例: 在 HN 網站搜索 nodejs 相關信息

```sh
x hn : nodejs
```

示例: 使用 AI 搜索 llama3 相關信息

```sh
x hn :: llama3
```

示例: 查看 ID 為 12345 的帖子內容

```sh
x hn item 12345
```

示例: 查看用户 dang 的信息

```sh
x hn user dang
```

示例: 計算用户 dang 的 h-index

```sh
x hn hi dang
```

示例: 以 JSON 格式查看 top 第 11-20 條

```sh
x hn top --json 11,20
```

示例: 以預覽模式查看 best 帖子

```sh
x hn best --preview
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hn new](/mod/hn/new.md) | 顯示 HN new 帖子 |
| [x hn top](/mod/hn/top.md) | 顯示 HN top 帖子 |
| [x hn best](/mod/hn/best.md) | 顯示 HN best 帖子 |
| [x hn ask](/mod/hn/ask.md) | 顯示 HN ask 帖子 |
| [x hn show](/mod/hn/show.md) | 顯示 HN show 帖子 |
| [x hn job](/mod/hn/job.md) | 顯示 HN job 帖子 |
| [x hn item](/mod/hn/item.md) | 查看指定帖子的內容 |
| [x hn user](/mod/hn/user.md) | 查看用户數據信息 |
| [x hn hi](/mod/hn/hi.md) | 計算用户 hn-index |
| [x hn init](/mod/hn/init.md) | 使用交互模式初始化配置 |
| [x hn cfg](/mod/hn/cfg.md) | 配置管理，可管理數據存放時間，數據位置和代理等信息 |
| [x hn cur](/mod/hn/cur.md) | 當前會話默認值管理 |
| [x hn ddgo](/mod/hn/ddgo.md) | 使用 DuckDuckGo 在 Hacker News 網站搜索相關信息 |
| [x hn ddgoai](/mod/hn/ddgoai.md) | 使用 DuckDuckGo 和 AI，在 Hacker News 中搜索相關的信息 |
