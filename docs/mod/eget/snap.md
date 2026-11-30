---
url: /mod/eget/snap.md
---
# x eget snap

即下即運行，不安裝到 PATH；類似 npx


::: tip
首次下載後緩存到本地，後續調用零網絡開銷。
:::

::: tip
--auto-check-update 1d：超過 1 天自動檢查 GitHub Release 是否有新版本。間隔最小 5m；檢查失敗後同樣至少等 5 分鐘再重試。
:::


## Examples

直接運行 ripgrep

```sh
x eget snap BurntSushi/ripgrep --version
```

按擴展名搜索文件

```sh
x eget snap sharkdp/fd -e py -e js .
```

在 tmux 中運行 fzf

```sh
x eget snap junegunn/fzf --tmux
```

每天自動檢查更新

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

運行指定版本

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

強制檢查更新

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## Usage

```sh
x eget snap [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--auto-check-update` |  | 定期檢查 GitHub Release 新版本（如 1d、1h、5m，最小 5m） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--update` | 強制檢查更新，忽略緩存 |
| `-t`, `--tag` | 指定版本標籤 |
| `-s`, `--system` | 指定目標平台（如 linux/amd64） |
| `-q`, `--quiet` | 靜默模式 |
