---
url: /mod/webtop/home.md
---
# x webtop home

管理 webtop 容器映射的 HOME 目錄

## Examples

顯示 webtop 容器 HOME 目錄的映射路徑

```sh
x webtop home get
```

跳轉到 x-webtop-40000 容器映射的 HOME 目錄

```sh
x webtop home cd x-webtop-40000
```

刪除 x-webtop-40000 容器映射的 HOME 目錄

```sh
x webtop home rm x-webtop-40000
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | 顯示 webtop 容器 HOME 目錄的映射路徑 |
| [x webtop home cd](#x-webtop-home-cd) | 跳轉到 webtop 容器映射的 HOME 目錄 |
| [x webtop home ls](#x-webtop-home-ls) | 查看 webtop 容器映射的 HOME 目錄 (默認啓用交互式 app) |
| [x webtop home rm](#x-webtop-home-rm) | 刪除 webtop 容器映射的 HOME 目錄 |


### x webtop home get

顯示 webtop 容器 HOME 目錄的映射路徑


- **Usage**:

```sh
x webtop home get
```

### x webtop home cd

跳轉到 webtop 容器映射的 HOME 目錄


- **Usage**:

```sh
x webtop home cd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop 容器 |


### x webtop home ls

查看 webtop 容器映射的 HOME 目錄 (默認啓用交互式 app)


- **Usage**:

```sh
x webtop home ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--app` | 啓用交互式 app |
| `--raw` | 顯示原始數據 |


### x webtop home rm

刪除 webtop 容器映射的 HOME 目錄


- **Usage**:

```sh
x webtop home rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop 容器 |
