---
url: /mod/claude/statusline.md
---
# x claude statusline

管理 Claude Code 的狀態欄組件（等同於 x theme statusline）

## Examples

設定 Claude Code 狀態欄使用 el 主題（默認主題）

```sh
x claude stl setup
```

設定 Claude Code 狀態欄使用 "ice" 主題

```sh
x claude stl setup --theme ice
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude statusline setup](#x-claude-statusline-setup) | 設定 Claude Code 狀態欄使用指定主題 |


### x claude statusline setup

設定 Claude Code 狀態欄使用指定主題


- **Usage**:

```sh
x claude statusline|stl setup [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--theme` |  | 指定狀態欄主題 |
