---
url: /mod/ccmd/invalidate.md
---
# x ccmd invalidate

清除指定命令的緩存，下次執行將重新生成

## Examples

示例: 清除 curl 命令的緩存

```sh
x ccmd invalidate curl
```

示例: 清除特定命令參數的緩存

```sh
x ccmd invalidate "curl https://api.example.com"
```

## Usage

```sh
x ccmd invalidate|- <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 要清除緩存的命令及其參數 |
