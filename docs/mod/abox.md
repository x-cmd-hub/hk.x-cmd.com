---
url: /mod/abox.md
---
# x abox

abox 是一個用於管理 AI Agent Docker 容器的命令列工具。

它提供了快速啓動、停止、重啓容器的能力，以及通過 tmux、ssh、exec 等方式與容器交互的功能。

適用於本地開發和測試 AI 編程代理（如 Claude Code、Codex、OpenCode）的場景。


::: tip 快速開始：
1. 啓動容器：`x abox start`
2. 連接到容器，並打開 tmux 名為 claude 的會話：`x abox tmux :claude`
3. 停止容器：`x abox stop`
:::


## Examples

啓動默認容器（無 SSH）

```sh
x abox start
```

啓動容器並啓用 SSH（隨機密碼）

```sh
x abox start --pass - --port 2222
```

使用 SSH 公鑰啓動命名容器

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

刪除默認容器

```sh
x abox rm
```

列出所有 abox 容器

```sh
x abox ls
```

通過 tmux 連接到默認容器

```sh
x abox t
```

在容器中啓動名為 claude 的 tmux 會話

```sh
x abox tmux :claude
```

停止默認容器

```sh
x abox stop
```

暫停默認容器

```sh
x abox pause
```

恢復默認容器

```sh
x abox resume
```

在默認容器中啓動交互式 bash

```sh
x abox cmdi bash
```

清理所有 abox 容器和鏡像

```sh
x abox clearall
```

確保 abox 鏡像存在（缺失時自動重建）

```sh
x abox prepare
```

強制重建 abox 鏡像（跳過緩存）

```sh
x abox rebuild
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x abox start](/mod/abox/start.md) | 啓動一個新的 abox 容器 |
| [x abox stop](/mod/abox/stop.md) | 停止指定的 abox 容器 |
| [x abox restart](/mod/abox/restart.md) | 重啓指定的 abox 容器 |
| [x abox pause](/mod/abox/pause.md) | 暫停指定的 abox 容器 |
| [x abox resume](/mod/abox/resume.md) | 恢復指定的 abox 容器 |
| [x abox rm](/mod/abox/rm.md) | 刪除指定的 abox 容器 |
| [x abox ls](/mod/abox/ls.md) | 列出所有 abox 容器 |
| [x abox fz](/mod/abox/fz.md) | 使用 FZF 交互式選擇 abox 容器 |
| [x abox tmux](/mod/abox/tmux.md) | 通過 tmux 連接到容器 |
| [x abox cmd](/mod/abox/cmd.md) | 在容器中執行命令（非交互式） |
| [x abox cmdi](/mod/abox/cmdi.md) | 在容器中執行命令（交互式） |
| [x abox login](/mod/abox/login.md) | 登錄到容器（啓動 bash） |
| [x abox clearall](/mod/abox/clearall.md) | 停止並刪除所有 abox 容器和鏡像 |
| [x abox prepare](/mod/abox/prepare.md) | 確保 abox 鏡像存在，缺失時自動重建 |
| [x abox rebuild](/mod/abox/rebuild.md) | 從 ubuntu 基礎鏡像重建 abox 鏡像，跳過緩存 |
