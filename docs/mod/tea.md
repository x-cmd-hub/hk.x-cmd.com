---
url: /mod/tea.md
---
# x tea

在命令列管理 gitea 工作


::: tip gitea 私人令牌獲取: https://gitea.com/user/settings/applications
- 交互環境中可使用 `x tea init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x tea --cfg token=<token>` 添加私人令牌
:::


## Usage

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | tea 配置管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea ddgo](/mod/tea/ddgo.md) | 使用 Duckduckgo 搜索 gitea.com 相關信息 |
| [x tea repo](/mod/tea/repo.md) | 倉庫管理 |
| [x tea issue](/mod/tea/issue.md) | 倉庫 issue 管理 |
| [x tea user](/mod/tea/user.md) | 用户管理 |
| [x tea org](/mod/tea/org.md) | 組織管理 |
| [x tea team](/mod/tea/team.md) | 團隊管理 |
| [x tea notification](/mod/tea/notification.md) | notification 管理 |
| [x tea avatar](/mod/tea/avatar.md) | 用户地址薄管理 |
| [x tea init](/mod/tea/init.md) | 使用交互模式初始化配置 |
| [x tea cl](/mod/tea/cl.md) | `x tea repo clone` 的簡寫別名 |
