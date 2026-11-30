---
url: /start/linux.md
---

# Linux 與 MacOS

🎯 本文檔介紹如何在 `MacOS` 系統和 `Ubuntu`、`Debian`、`Fedora`、`Alpine` 等 Linux 發行版中安裝 `x-cmd`。

安裝成功後，歡迎閲讀 [入門指南](/start/get-started.md) ~ 該指南將引導您快速掌握 x-cmd 的核心功能，包括自動補全、主題定製、模組管理和包管理。

## 在 Posix Shell 中安裝

如果你使用的是 POSIX 兼容的 Shell（如 `bash`、`zsh`、`ash`、`dash`），可以直接運行以下命令完成安裝。

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## 在非 Posix Shell 中安裝

### 推薦方案

建議在系統 shell（例如 bash）上安裝 x-cmd, 然後激活對目標 Non-Posix Shell 的支持：

```bash
# 先安裝 x-cmd
eval "$(curl https://get.x-cmd.com)"

# 激活 fish 支持
x fish --setup

# 重新打開 fish, 以重新加載 rc 文件
fish
```

### 直接在 Non-Posix Shell 中安裝

```bash
## 安裝 x-cmd
curl https://get.x-cmd.com | sh -i

## 激活對 fish shell 的 x-cmd 支持
~/.x-cmd.root/bin/x-cmd fish --setup
```

### 相關 Shell 專題文檔

- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## 在 Linux 容器環境安裝

對於 `CentOS`、`Fedora` 以及預裝了 `curl` 或 `wget` 的 Linux 發行版，可以直接使用上述方法安裝。

### 精簡容器環境的特殊處理

一些精簡的 Linux 容器可能缺少必要工具：

- `Debian` 系容器（如 `Debian`、`Ubuntu`）通常默認不包含 `wget` 和 `curl`
- `Alpine` 容器雖內置 `wget`，但早期版本可能不支持 `https`

因此我們提供基於 `docker cp` 的安裝方法:

```bash
# 方法 1: 運行新容器並安裝 x-cmd
x docker run -x -it <container name or id>

# 方法 2: 為已有容器安裝 x-cmd
x docker setup <container name or id>
```

- 參考：[docker 模組](/mod/docker.md)

## 通過 SSH 方式安裝

:::warning
TODO: 待補充
:::
