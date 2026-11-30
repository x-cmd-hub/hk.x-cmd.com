---
url: /mod/gl.md
---
# x gl

在命令列管理 GitLab 工作


::: tip GitLab 私人令牌獲取: https://gitlab.com/-/profile/personal_access_tokens
- 交互環境中可使用 `x gl --init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x gl --cfg token=<token>` 添加私人令牌
:::


## Usage

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | gl 配置管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo](/mod/gl/repo.md) | 倉庫管理 |
| [x gl issue](/mod/gl/issue.md) | issue 管理 |
| [x gl user](/mod/gl/user.md) | 用户管理 |
| [x gl group](/mod/gl/group.md) | 團隊管理 |
| [x gl deploy](/mod/gl/deploy.md) | 部署管理 |
| [x gl snippet](/mod/gl/snippet.md) | 項目代碼段管理 |
| [x gl subgroup](/mod/gl/subgroup.md) | 子組管理 |
| [x gl avatar](/mod/gl/avatar.md) | 用户地址薄管理 |
| [x gl codeurl](/mod/gl/codeurl.md) | 獲取 GitLab 資源地址 |
| [x gl init](/mod/gl/init.md) | 使用交互模式初始化配置 |
| [x gl cl](/mod/gl/cl.md) | `x gl repo clone` 的簡寫別名 |
| [x gl ddgo](/mod/gl/ddgo.md) | DuckDuckGo 搜索 GitLab 相關的信息列表 |
| [x gl mr](/mod/gl/mr.md) | `x gl repo mr` 的簡寫別名 |
