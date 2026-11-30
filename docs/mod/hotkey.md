---
url: /mod/hotkey.md
---
# x hotkey

為 Bash/Zsh 綁定實用快捷鍵部件



  co (Ctrl+X):          命令找不到時讓 AI 幫你解決

  fzf-history (Ctrl+R): 用 FZF 模糊搜索歷史命令

  fzf-file (Ctrl+T):    用 FZF 交互式搜索文件

  fzf-cd (Alt+C):       用 FZF 快速跳轉目錄


::: tip
僅支持 Bash 和 Zsh 環境
:::


## Examples

臨時試用 co 部件，按 Ctrl+X 讓 AI 幫你處理命令

```sh
x hotkey try co
```

永久啓用多個快捷鍵，Ctrl+R 搜歷史、Ctrl+T 搜文件、Alt+C 跳轉目錄

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

移除 fzf-cd 開機啓動，當前仍可用，重開 shell 後 Alt+C 失效

```sh
x hotkey unuse fzf-cd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hotkey try](/mod/hotkey/try.md) | 臨時試用快捷鍵，重開 shell 後失效 |
| [x hotkey use](/mod/hotkey/use.md) | 永久啓用快捷鍵 |
| [x hotkey unuse](/mod/hotkey/unuse.md) | 從啓動列表移除快捷鍵（當前會話仍有效，重開 shell 後失效） |
| [x hotkey co](/mod/hotkey/co.md) | AI 助手部件配置 |
