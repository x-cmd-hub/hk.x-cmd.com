---
url: /mod/git/sy.md
---
# x git sy

git 命令同步操作

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | 同步跟蹤並連接遠程分支 |
| [x git sy pull](#x-git-sy-pull) | 同步拉取遠程 |
| [x git sy push](#x-git-sy-push) | 同步推送遠程 |
| [x git sy run](#x-git-sy-run) | 同步遠程倉庫 |


### x git sy track

同步跟蹤並連接遠程分支


- **Usage**:

```sh
x git sy|sync track <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 本地分支 |
| `#2` | 遠程分支 |


### x git sy pull

同步拉取遠程


- **Usage**:

```sh
x git sy|sync pull <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 遠程倉庫的名稱 |


### x git sy push

同步推送遠程


- **Usage**:

```sh
x git sy|sync push <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 遠程倉庫的名稱或 url |


### x git sy run

同步遠程倉庫


- **Usage**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 遠程倉庫的名稱或 url |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--clean`, `-c` | 如果當前有未提交的更改，將其保存到 stash |
