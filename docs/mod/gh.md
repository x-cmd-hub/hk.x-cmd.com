---
url: /mod/gh.md
---
# x gh

在命令列管理 GitHub 工作


::: tip GitHub 私人令牌獲取: https://github.com/settings/tokens
- 交互環境中可使用 `x gh init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x gh --cfg token=<token>` 添加私人令牌
:::


## Examples

獲取當前用户信息

```sh
x gh user info
```

開啓交互式表格查看當前用户倉庫

```sh
x gh repo app
```
## 介紹



gh 模組是由 x-cmd 團隊基於 GitHub API 使用 Shell 與 AWK 封裝 GitHub CLI 模組，旨在以輕便高效的方式管理 GitHub 的工作流程。


- 作為 x-cmd 的模組之一，gh 模組提供開箱即用的完整功能以及友好的命令列補全。
- gh 模組在命令設計遵循 x-cmd CLI 的設計理念，從而保持與其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 體系，提供一致且易用的命令列交互界面。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo](/mod/gh/repo.md) | 倉庫管理 |
| [x gh issue](/mod/gh/issue.md) | 倉庫 issue 管理 |
| [x gh pr](/mod/gh/pr.md) | 倉庫 pull request 管理 |
| [x gh action](/mod/gh/action.md) | GitHub action 管理 |
| [x gh readme](/mod/gh/readme.md) | 下載 readme 文件 |
| [x gh codeurl](/mod/gh/codeurl.md) | 獲取 GitHub 資源地址 |
| [x gh anyrun](/mod/gh/anyrun.md) | 通過 GitHub Actions 遠程運行腳本 |
| [x gh package](/mod/gh/package.md) | GitHub packages 管理 |
| [x gh secret](/mod/gh/secret.md) | GitHub secret 管理 |
| [x gh user](/mod/gh/user.md) | 用户管理 |
| [x gh org](/mod/gh/org.md) | 組織管理 |
| [x gh team](/mod/gh/team.md) | 團隊管理 |
| [x gh ddgo](/mod/gh/ddgo.md) | DuckDuckGo 搜索 GitHub 相關的信息列表 |
| [x gh ddgoai](/mod/gh/ddgoai.md) | DuckDuckGo 和 AI 模組搜索總結 GitHub 相關的信息列表 |
| [x gh browse](/mod/gh/browse.md) | 使用瀏覽器打開 GitHub 資源 |
| [x gh avatar](/mod/gh/avatar.md) | 用户地址薄管理 |
| [x gh init](/mod/gh/init.md) | 使用交互模式初始化配置 |
| [x gh wf](/mod/gh/wf.md) | `x gh action workflow` 的簡寫別名 |
| [x gh run](/mod/gh/run.md) | `x gh action run` 的簡寫別名 |
| [x gh art](/mod/gh/art.md) | `x gh action artifact` 的簡寫別名 |
| [x gh notification](/mod/gh/notification.md) | 通知管理 |
| [x gh cl](/mod/gh/cl.md) | `x gh repo clone` 的簡寫別名 |
| [x gh search](/mod/gh/search.md) | 搜索倉庫和主題 |
