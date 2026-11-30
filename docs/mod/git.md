---
url: /mod/git.md
---
# x git

Git 分佈式版本控制系統的增強模組。

提供分支管理、配置管理、局部倉庫管理、同步操作等增強功能，

以及與 GitHub/GitLab 等平台的集成功能。



**特色功能:**
- 快捷克隆：支持 :gh/:gt/:gl 等短名和自動補全 owner
- 分支增強：快速創建、複製、刪除分支
- 局部倉庫：稀疏檢出(sparse-checkout)管理大倉庫
- 批量操作：跨多個倉庫執行 push/pull/track
- 服務提供商：針對中國網絡優化的代理配置


::: tip **克隆快捷方式:**
- `x git clone :gh/user/repo` → 克隆 GitHub 倉庫
- `x git clone :gt/user/repo` → 克隆 Gitee 倉庫
- `x git clone repo` → 自動使用默認 owner 克隆



**cl vs clone:**
- `cl`: 輕量克隆，跳過 LFS 大文件下載，適合快速瀏覽
- `clone`: 完整克隆，支持所有選項，克隆後自動應用 gitconfig



**常用快捷命令:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = 增強的 commit 命令
- `x git pp` = `git pull && git push`
:::


## Examples

示例: 克隆 GitHub 倉庫（使用 :gh 短名）

```sh
x git clone :gh/x-cmd/x-cmd
```

示例: 克隆 Gitee 倉庫（使用 :gt 短名）

```sh
x git clone :gt/x-cmd/x-cmd
```

示例: 輕量克隆，跳過 LFS 大文件

```sh
x git cl :gh/x-cmd/x-cmd
```

示例: 查看工作樹狀態

```sh
x git status
```

示例: 添加所有文件並提交

```sh
x git a && x git ac 'fix: bug'
```

示例: 列出所有分支

```sh
x git branch ls
```

示例: 稀疏克隆，只下載頂層目錄

```sh
x git part clone :gh/x-cmd/x-cmd
```

示例: 設置代理優化國內訪問

```sh
x git sp setup localhost:9999
```
## 介紹



git 模組建立在 git 命令的基礎之上，旨在提供更豐富的功能增強，以提升用户在命令列中使用 git 的體驗。


- **兼容**：git 模組繼承了 git 命令的使用，以確保與原生 git 命令體系的兼容性。
- **便捷**：額外提供的封裝命令在設計上採用簡短，可讀性良好的設計體系，並結合交互式終端的補全功能，使用户能夠便捷地執行常見的複合性操作和獲取信息。

## Usage

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `git` 命令和參數 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | 以給定路徑啓動 git |
| `-c` &lt;name=value&gt; |  | 將配置參數傳遞給命令 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--paginate`, `-p` | 將輸出傳遞到一個分頁器 |
| `--no-pager`, `-P` | 不要將輸出傳遞到一個分頁器 |
| `--no-replace-objects` | 不使用替換引用來替換 git 對象 |
| `--bare` | 使用 $PWD 作為倉庫 |
| `--version` | 顯示版本信息 |
| `--man-path` | 打印此版本 Git 使用手冊頁路徑 manpath 並退出 |
| `--info-path` | 打印安裝信息文件的路徑並退出 |
| `--help`, `-h` | 顯示幫助信息 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git sp](/mod/git/sp.md) | 主要為優化中國地區訪問 Bitbucket、Codeberg、GitHub、GitLab 而設, 包括配置短名和設定代理 |
| [x git b](/mod/git/b.md) | 增強分支管理 |
| [x git cfg](/mod/git/cfg.md) | git 配置管理 |
| [x git part](/mod/git/part.md) | 倉庫局部管理 |
| [x git si](/mod/git/si.md) | 提交併推送 |
| [x git ci](/mod/git/ci.md) | 記錄對倉庫的更改，支持 AI 自動生成提交信息 |
| [x git co](/mod/git/co.md) | 切換分支或恢復工作樹文件 |
| [x git cl](/mod/git/cl.md) | 輕量克隆，跳過 LFS 大文件下載 |
| [x git clone](/mod/git/clone.md) | 完整克隆，支持所有選項，克隆後自動應用 gitconfig |
| [x git a](/mod/git/a.md) | `git add` 的簡寫別名. 添加文件內容到暫存區 |
| [x git ac](/mod/git/ac.md) | `git add . && git commit -m` 的簡寫別名 |
| [x git ss](/mod/git/ss.md) | `git status -s` 的簡寫別名. 輸出短格式工作樹狀態 |
| [x git s](/mod/git/s.md) | 顯示工作樹狀態（默認子命令） |
| [x git sm](/mod/git/sm.md) | `git submodule` 的簡寫別名. 初始化、更新或檢查子模組 |
| [x git st](/mod/git/st.md) | `git subtree` 的簡寫別名. 子樹引用管理 |
| [x git pullr](/mod/git/pullr.md) | 更新本地倉庫保持與遠程倉庫同步 |
| [x git pushr](/mod/git/pushr.md) | 將本地倉庫的更改推送到指定的遠程倉庫 |
| [x git sy](/mod/git/sy.md) | git 命令同步操作 |
| [x git last](/mod/git/last.md) | 輸出最新的日誌信息 |
| [x git unadd](/mod/git/unadd.md) | 取消重置當前 HEAD 更改 |
| [x git is](/mod/git/is.md) | 判斷 git 狀態 |
| [x git meta](/mod/git/meta.md) | git 元信息獲取器 |
| [x git rootout](/mod/git/rootout.md) | 刪除指定文件及其所有的 git 歷史記錄 |
| [x git track](/mod/git/track.md) | 跟蹤並連接遠程分支 |
| [x git update](/mod/git/update.md) | 拉取或克隆遠程倉庫 |
| [x git backup](/mod/git/backup.md) | 備份當前倉庫到其他倉庫中 |
| [x git all](/mod/git/all.md) | git 批量操作 |
| [x git pupu](/mod/git/pupu.md) | 拉取和推送分支 |
| [x git push](/mod/git/push.md) | 推送分支 |
| [x git pull](/mod/git/pull.md) | 拉取當前分支 |
| [x git c](/mod/git/c.md) | 當前倉庫成員管理 |
| [x git i](/mod/git/i.md) | 當前倉庫 issue 管理 |
| [x git pr](/mod/git/pr.md) | 當前倉庫 pr 管理 |
| [x git info](/mod/git/info.md) | 查看當前倉庫信息 |
| [x git lz](/mod/git/lz.md) | 通過 lazygit 圖形界面完成提交、合併、推送、查看或切換分支等操作 |
