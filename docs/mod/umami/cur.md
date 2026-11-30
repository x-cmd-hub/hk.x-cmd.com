---
url: /mod/umami/cur.md
---
# x umami cur

管理當前會話的 umami 模組配置

## Usage

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x umami cur ls](#x-umami-cur-ls) | 羅列當前會話設置的所有默認值 |


### x umami cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Examples**:

清除當前會話所有配置

```sh
x umami cur clear
```

- **Usage**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

羅列當前會話設置的所有默認值


- **Examples**:

查看當前會話配置

```sh
x umami cur ls
```

- **Usage**:

```sh
x umami cur|--cur ls
```