---
url: /mod/ls.md
---
# x ls

增強版的 ls 命令，可以更方便地查看文件信息和系統信息

## Examples

示例: 用app查看文件夾及文件信息

```sh
x ls :app
```

示例: 查看cpu信息

```sh
x ls :cpu
```

示例: 查看內存信息

```sh
x ls :mem
```

示例: 查看進程信息

```sh
x ls :proc
```

示例: 查看PATH信息

```sh
x ls :path
```

## Usage

```sh
x ls [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 文件路徑 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ls :cpu](/mod/ls/:cpu.md) | 查看cpu信息 |
| [x ls :mem](/mod/ls/:mem.md) | 查看虛擬內存信息 |
| [x ls :proc](/mod/ls/:proc.md) | 查看進程信息 |
| [x ls :path](/mod/ls/:path.md) | 查看PATH信息 |
| [x ls :app](/mod/ls/:app.md) | 用app查看文件夾及文件 |
