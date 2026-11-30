---
url: /mod/webtop/pause.md
---
# x webtop pause

暫停 webtop 容器內的所有進程

## Examples

暫停 x-webtop-40000 容器內的所有進程

```sh
x webtop container pause x-webtop-40000
```

暫停容器 ID 為 1c574bbf68f1 容器內的進程

```sh
x webtop container pause --id 1c574bbf68f1
```

暫停所有 webtop 容器內的進程

```sh
x webtop container pause --all
```

## Usage

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 容器 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | 所有 webtop 容器 |


### x webtop pause --all

所有 webtop 容器


- **Usage**:

```sh
x webtop pause --all|-a
```