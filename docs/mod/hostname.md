---
url: /mod/hostname.md
---
# x hostname

顯示或設置系統主機名

## Examples

示例: 顯示完整主機名

```sh
x hostname
```

示例: 顯示短主機名

```sh
x hostname --short
```

示例: 設置主機名

```sh
x hostname set myhost
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hostname get](/mod/hostname/get.md) | 獲取系統主機名（默認 --long） |
| [x hostname set](/mod/hostname/set.md) | 設置系統主機名（需要 sudo） |
