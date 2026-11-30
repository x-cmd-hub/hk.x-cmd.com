---
url: /mod/facl.md
---
# x facl

該模組提供更直觀的方式來顯示文件的訪問控制列表 (ACL)。

## Examples

獲取當前路徑的文件訪問控制列表

```sh
x facl
```

獲取 test 文件的訪問控制列表

```sh
x facl test
```

## Usage

```sh
x facl [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` |  |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x facl get](/mod/facl/get.md) | 獲取文件訪問控制列表 |
| [x facl set](/mod/facl/set.md) | 設置文件訪問控制列表 |
