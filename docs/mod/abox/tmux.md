---
url: /mod/abox/tmux.md
---
# x abox tmux

通過 tmux 連接到容器


::: tip 在容器中啓動一個 tmux 會話，適合長時間運行的交互式任務。
如果不指定容器名稱，默認連接名為 "abox-0" 的容器。
:::


## Examples

通過 tmux 連接到默認容器

```sh
x abox tmux
```

通過 tmux 連接到名為 mybox 的容器（簡寫）

```sh
x abox t mybox
```

通過 tmux 連接到名為 mybox 的容器中並啓動名為 claude 的 tmux 會話

```sh
x abox t mybox:claude
```

## Usage

```sh
x abox tmux|t <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱（可選，默認為 abox-0） |
