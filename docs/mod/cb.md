---
url: /mod/cb.md
---
# x cb

Codeberg 命令列上的最佳拍檔。


::: tip Codeberg 私人令牌獲取: https://codeberg.org/user/settings/applications
- 交互環境中可使用 `x cb init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x cb --cfg token=<token>` 添加私人令牌
:::


## Usage

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 當前命令運行所使用配置文件路徑 |
| `--profile` &lt;name&gt; |  | 當前命令運行所使用配置信息名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | 當前會話默認值管理 |
| `--cfg` | cb 配置管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb ddgo](/mod/cb/ddgo.md) | 使用 Duckduckgo 搜索 codeberg.org 相關信息 |
| [x cb repo](/mod/cb/repo.md) | 倉庫管理 |
| [x cb issue](/mod/cb/issue.md) | 倉庫 issue 管理 |
| [x cb user](/mod/cb/user.md) | 用户管理 |
| [x cb org](/mod/cb/org.md) | 組織管理 |
| [x cb team](/mod/cb/team.md) | 團隊管理 |
| [x cb notification](/mod/cb/notification.md) | notification 管理 |
| [x cb codeurl](/mod/cb/codeurl.md) | 獲取 Codeberg 資源地址 |
| [x cb avatar](/mod/cb/avatar.md) | 用户地址薄管理 |
| [x cb init](/mod/cb/init.md) | 使用交互模式初始化配置 |
| [x cb cl](/mod/cb/cl.md) | `x cb repo clone` 的簡寫別名 |
| [x cb pr](/mod/cb/pr.md) | 倉庫 pull request 管理 |
