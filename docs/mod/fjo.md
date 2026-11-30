---
url: /mod/fjo.md
---
# x fjo

在命令列管理 forgejo 工作


::: tip 交互環境中可使用 `x fjo init` 進行初始化配置，配置信息將存放於本地保存
亦可運行命令 `x fjo --cfg token=<token>` 添加私人令牌
:::


## Usage

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | fjo 配置管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo repo](/mod/fjo/repo.md) | 倉庫管理 |
| [x fjo issue](/mod/fjo/issue.md) | 倉庫 issue 管理 |
| [x fjo user](/mod/fjo/user.md) | 用户管理 |
| [x fjo org](/mod/fjo/org.md) | 組織管理 |
| [x fjo team](/mod/fjo/team.md) | 團隊管理 |
| [x fjo notification](/mod/fjo/notification.md) | 通知管理 |
| [x fjo avatar](/mod/fjo/avatar.md) | 用户地址薄管理 |
| [x fjo init](/mod/fjo/init.md) | 使用交互模式初始化配置 |
| [x fjo cl](/mod/fjo/cl.md) | `x fjo repo clone` 的簡寫別名 |
| [x fjo pr](/mod/fjo/pr.md) | 倉庫 pull request 管理 |
