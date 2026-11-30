---
url: /mod/gt.md
---
# x gt

在命令列管理 Gitee 工作


::: tip Gitee 私人令牌獲取: https://gitee.com/profile/personal_access_tokens
- 交互環境中可使用 `x gt init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x gt --cfg token=<token>` 添加私人令牌
:::


## Examples

獲取當前用户信息

```sh
x gt user info
```

開啓交互式表格查看當前用户倉庫

```sh
x gt repo ls
```

將文件作為發行版本附件上傳

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## 介紹



gt 模組是由 x-cmd 團隊基於 Gitee API 使用 Shell 與 AWK 封裝 Gitee CLI 模組，旨在以輕便高效的方式管理 Gitee 的工作流程。


- 作為 x-cmd 的模組之一，gt 模組提供開箱即用的完整功能以及友好的命令列補全。
- gt 模組在命令設計遵循 x-cmd CLI 的設計理念，從而保持與其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 體系，提供一致且易用的命令列交互界面。

## Usage

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | gt 配置管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo](/mod/gt/repo.md) | 倉庫管理 |
| [x gt user](/mod/gt/user.md) | 用户管理 |
| [x gt org](/mod/gt/org.md) | 組織管理 |
| [x gt enterprise](/mod/gt/enterprise.md) | 企業管理 |
| [x gt issue](/mod/gt/issue.md) | Issue 管理 |
| [x gt pr](/mod/gt/pr.md) | Pull Request 管理 |
| [x gt notification](/mod/gt/notification.md) | 通知管理 |
| [x gt codeurl](/mod/gt/codeurl.md) | 獲取 Gitee 資源地址 |
| [x gt avatar](/mod/gt/avatar.md) | 用户地址薄管理 |
| [x gt init](/mod/gt/init.md) | 使用交互模式初始化配置 |
| [x gt cl](/mod/gt/cl.md) | `x gt repo clone` 的簡寫別名 |
