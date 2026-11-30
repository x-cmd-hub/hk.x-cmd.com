---
url: /mod/ccmd/which.md
---
# x ccmd which

查看指定命令的緩存文件路徑

## Examples

示例: 查看 curl 命令的緩存路徑

```sh
x ccmd which curl
```

示例: 查看帶參數命令的緩存路徑

```sh
x ccmd which "curl https://api.example.com"
```

## Usage

```sh
x ccmd which <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 要查詢緩存路徑的命令及其參數 |
