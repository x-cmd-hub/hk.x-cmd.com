---
url: /mod/gitconfig.md
---
# x gitconfig

Git config 管理
## 介紹



使用 yml 聲明式配置文件管理項目 git config，開箱即用管理項目 `.git/config` 的解決方案。



## 使用方式


1. 在項目根路徑創建聲明式配置文件 `.x-cmd/git/config.yml`
2. 編寫 git 配置，我們提供兩種配置編寫，以下是示例代碼
```yml
# 1. 使用 `.` 進行連接關係
core.editor: vim
# 2. 使用對象嵌套
core:
  editor: vim
```
3. 運行命令進行變更應用 `x gitconfig apply`



## 結合 theme 模組提供變更提示



[theme](/mod/theme.md) 模組會在項目目錄中進行配置文件的改動時間比較，從而在命令列提示符 (prompt) 中插入變更提示，以提示用户需要進行 `apply` 應用配置。


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## `clone` 倉庫後進行配置



在使用 `x git clone`, `x gh cl`, `x gt cl` 等 x-cmd git 系列 CLI 進行項目克隆後，會觸發一次 `apply` 應用配置。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gitconfig apply](/mod/gitconfig/apply.md) | 應用 git 配置 yml |
