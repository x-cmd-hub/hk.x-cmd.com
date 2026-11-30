---
url: /mod/repo/init.md
---
# x repo init

把空裸庫推進到 initialized 狀態：scaffold 一份最小 README，commit 後 push 到 main，再 attach 默認 wt

## Usage

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | 查看 init 幫助 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | 倉庫 id（如 x-bash/repo）；裸庫不存在則先 clone --bare |


### x repo init id

倉庫 id（如 x-bash/repo）；裸庫不存在則先 clone --bare


- **Usage**:

```sh
x repo init id
```