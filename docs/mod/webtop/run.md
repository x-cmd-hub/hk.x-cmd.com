---
url: /mod/webtop/run.md
---
# x webtop run

從 webtop 鏡像創建並運行新容器

## Examples

從 webtop 鏡像中創建一個 ubuntu-kde 桌面系統容器

```sh
x webtop container run ubuntu-kde
```

創建一個 ubuntu-kde 容器並設定 007 為容器的後綴名

```sh
x webtop container run --name 007 ubuntu-kde
```

創建一個 ubuntu-kde 容器並設定使用 40001 端口

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Usage

```sh
x webtop run <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | webtop 鏡像 |
