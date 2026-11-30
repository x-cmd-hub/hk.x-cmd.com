---
url: /mod/umami.md
---
# x umami

umami 的 CLI


::: tip Umami Cloud 私人令牌獲取: https://umami.is/docs/cloud/api-key
- 交互環境中可使用 `x umami init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x umami --cfg token=<token>` 添加私人令牌
- V2 API 端點: https://api.umami.is (雲端) 或 http://&lt;自託管&gt;/api (自託管 v2)
:::


## Examples

列出所有網站（默認交互表格）

```sh
x umami site ls
```

以 CSV格式列出網站

```sh
x umami site ls --csv
```

以 TSV格式列出網站

```sh
x umami site ls --tsv
```

以 JSON格式列出網站

```sh
x umami site ls --json
```

以 YAML格式列出網站

```sh
x umami site ls --yml
```

創建網站

```sh
x umami site create mysite example.com
```

獲取網站統計（瀏覽量、訪客等）

```sh
x umami site stat x-cmd
```

獲取網站統計（JSON格式）

```sh
x umami site stat x-cmd --json
```

獲取頁面瀏覽量

```sh
x umami site pv x-cmd
```

按天查看頁面瀏覽量

```sh
x umami site pv x-cmd --unit day
```

獲取當前活躍用户數

```sh
x umami site active x-cmd
```

獲取URL訪問排行

```sh
x umami site metric x-cmd --type url
```

獲取國家分佈

```sh
x umami site metric x-cmd --type country
```

獲取瀏覽器統計

```sh
x umami site metric x-cmd --type browser
```

獲取操作系統統計

```sh
x umami site metric x-cmd --type os
```

獲取設備統計

```sh
x umami site metric x-cmd --type device
```

獲取來源統計

```sh
x umami site metric x-cmd --type referrer
```

獲取網站事件列表

```sh
x umami site event x-cmd
```

重置網站（刪除所有數據）

```sh
x umami site reset x-cmd
```

獲取事件數據

```sh
x umami event ls x-cmd
```

獲取事件字段統計

```sh
x umami event field x-cmd
```

獲取事件彙總統計

```sh
x umami event stat x-cmd
```

獲取會話統計

```sh
x umami session stat x-cmd
```

獲取當前用户信息

```sh
x umami me ls --me
```

獲取用户團隊列表

```sh
x umami me ls --teams
```

獲取用户網站列表

```sh
x umami me ls --websites
```

配置 token 和 endpoint

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

查看當前配置

```sh
x umami --cur
```

交互式初始化配置

```sh
x umami init
```

在團隊下創建網站

```sh
x umami site create mysite example.com --teamId <team-id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami cfg](/mod/umami/cfg.md) | 管理 umami 模組配置 |
| [x umami cur](/mod/umami/cur.md) | 管理當前會話的 umami 模組配置 |
| [x umami init](/mod/umami/init.md) | 使用交互式表單初始化配置 |
| [x umami site](/mod/umami/site.md) | 進行管理和統計網站的操作 |
| [x umami event](/mod/umami/event.md) | 獲取 event 數據 |
| [x umami me](/mod/umami/me.md) | 獲取當前用户相關信息 |
| [x umami session](/mod/umami/session.md) | 會話相關操作 |
