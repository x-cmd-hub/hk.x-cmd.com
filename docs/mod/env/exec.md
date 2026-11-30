---
url: /mod/env/exec.md
---
# x env exec

使用指定 pkg 應用運行可執行文件

## Examples

使用 v18.12.0 版的 node 運行 helloworld.js 文件

```sh
x env exec node=v18.12.0 -- node helloworld.js
```

## Usage

```sh
x env exec <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 可執行文件的路徑 |
