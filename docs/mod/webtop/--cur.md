---
url: /mod/webtop/--cur.md
---
# x webtop --cur

管理當前會話的 webtop 配置

## Examples

設置當前會話啓用 webtop 容器時默認使用 ubuntu 系統環境

```sh
x webtop --cur os=ubuntu
```

羅列當前會話設置的所有默認值

```sh
x webtop --cur ls
```

## Usage

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x webtop --cur ls](#x-webtop-cur-ls) | 羅列當前會話設置的所有默認值 |


### x webtop --cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

羅列當前會話設置的所有默認值


- **Usage**:

```sh
x webtop --cur|cur ls
```