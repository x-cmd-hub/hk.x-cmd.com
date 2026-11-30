---
url: /mod/webtop/stop.md
---
# x webtop stop

停止 webtop 容器

## Examples

停止容器名為 x-webtop-40000 的容器

```sh
x webtop container stop x-webtop-40000
```

停止容器後綴名為 40000 的容器

```sh
x webtop container stop 40000
```

停止容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container stop --id 1c574bbf68f1
```

停止所有 webtop 容器

```sh
x webtop container stop --all
```

## Usage

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | 停止所有 webtop 容器 |


### x webtop stop --all

停止所有 webtop 容器


- **Usage**:

```sh
x webtop stop --all|-a
```