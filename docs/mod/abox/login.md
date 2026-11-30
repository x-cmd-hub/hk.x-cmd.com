---
url: /mod/abox/login.md
---
# x abox login

登錄到容器（啓動 bash）


::: tip 在容器中啓動一個 bash shell，用於直接操作容器。
如果不指定容器名稱，默認登錄名為 "abox-0" 的容器。
:::


## Examples

登錄到默認容器

```sh
x abox login
```

登錄到名為 mybox 的容器

```sh
x abox login mybox
```

## Usage

```sh
x abox login <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱（可選，默認為 abox-0） |
