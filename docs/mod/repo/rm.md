---
url: /mod/repo/rm.md
---
# x repo rm

刪除倉庫：先用 git worktree remove 移除所有 worktree，再刪除裸庫（危險操作，裸庫是提交的唯一副本）

## Usage

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | 查看 rm 幫助 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | 倉庫 id（如 x-bash/repo） |


### x repo rm id

倉庫 id（如 x-bash/repo）


- **Usage**:

```sh
x repo rm id
```