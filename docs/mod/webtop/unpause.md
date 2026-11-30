---
url: /mod/webtop/unpause.md
---
# x webtop unpause

取消暫停 webtop 容器內的進程

## Examples

取消暫停 x-webtop-40000 容器內的所有進程

```sh
x webtop container unpause x-webtop-40000
```

取消暫停容器 ID 為 1c574bbf68f1 容器內的進程

```sh
x webtop container unpause --id 1c574bbf68f1
```

取消暫停所有 webtop 容器內的進程

```sh
x webtop container unpause --all
```

## Usage

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 容器 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | 所有 webtop 容器 |


### x webtop unpause --all

所有 webtop 容器


- **Usage**:

```sh
x webtop unpause --all|-a
```