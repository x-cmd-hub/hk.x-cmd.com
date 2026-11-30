---
url: /mod/abox/rebuild.md
---
# x abox rebuild

從 ubuntu 基礎鏡像重建 abox 鏡像，跳過緩存


::: tip 預裝 curl、jq、sqlite3、git、openssh、tmux、doas，並通過 --xenv 安裝 claude-code、codex、opencode。
使用 --no-cache 強制 apt 層與 xenv 安裝全部重新執行。
:::


## Examples

強制重建 abox 鏡像

```sh
x abox rebuild
```

## Usage

```sh
x abox rebuild
```