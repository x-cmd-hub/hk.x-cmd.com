---
url: /mod/codex/skill.md
---
# x codex skill

管理用户級 Codex 中的 skill 機制

## Examples

在全局用户環境中啓用 anthropics 的 docx

```sh
x codex skill use anthropics/docx
```

在全局用户環境中停用 anthropics 的 docx

```sh
x codex skill unuse anthropics/docx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | 顯示指定 Skill 的索引信息 |
| [x codex skill ll](#x-codex-skill-ll) | 列出可添加的 skill 列表 |
| [x codex skill ls](#x-codex-skill-ls) | 列出已經激活的 skill 列表 |
| [x codex skill add](#x-codex-skill-add) | 添加 skill 到用户或項目中 |
| [x codex skill rm](#x-codex-skill-rm) | 刪除用户或項目中的 skill |
| [x codex skill use](#x-codex-skill-use) | 在全局用户環境中啓用指定的 Skill |
| [x codex skill unuse](#x-codex-skill-unuse) | 在全局用户環境中停用指定的 Skill |
| [x codex skill suggest](#x-codex-skill-suggest) | 根據當前項目的上下文文件，生成推薦的 skill 列表 |


### x codex skill info

顯示指定 Skill 的索引信息


- **Usage**:

```sh
x codex skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定 Skill 的 ID |


### x codex skill ll

列出可添加的 skill 列表


- **Usage**:

```sh
x codex skill ll
```

### x codex skill ls

列出已經激活的 skill 列表


- **Usage**:

```sh
x codex skill ls
```

### x codex skill add

添加 skill 到用户或項目中


- **Usage**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | 在全局用户環境中添加 skill |


### x codex skill rm

刪除用户或項目中的 skill


- **Usage**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除的 skill ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | 在全局用户環境中刪除 skill |


### x codex skill use

在全局用户環境中啓用指定的 Skill


- **Usage**:

```sh
x codex skill use <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | skill ID |


### x codex skill unuse

在全局用户環境中停用指定的 Skill


- **Usage**:

```sh
x codex skill unuse <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | skill ID |


### x codex skill suggest

根據當前項目的上下文文件，生成推薦的 skill 列表


- **Usage**:

```sh
x codex skill suggest
```