---
url: /mod/theme/use.md
---
# x theme use

全局使用命令列提示主題

## Examples

使用並設置 'robby' 作為命令列主題

```sh
x theme use robby
```

設置在 vscode 中使用 'robby' 命令列主題

```sh
x theme use --vscode robby
```

使用隨機命令列主題當會話開啓時

```sh
x theme use random
```

使用隨機命令列主題並設置逗號分隔的隨機範圍 "ys,ya,vitesse"

```sh
x theme use random "ys,ya,vitesse"
```

## Usage

```sh
x theme use <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 主題名 |
