---
url: /mod/claude/skill.md
---
# x claude skill

管理 Claude Skills

## Examples

列出可以添加的技能模板

```sh
x claude skill ll
```

列出用户和項目中的技能

```sh
x claude skill ls
```

在當前項目環境中添加 anthropics 的 docx skill

```sh
x claude skill add anthropics/docx
```

在全局用户環境中啓用 anthropics 的 docx skill

```sh
x claude skill use anthropics/docx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | 顯示指定 Skill 的索引信息 |
| [x claude skill ll](#x-claude-skill-ll) | 列出可添加的 skill |
| [x claude skill ls](#x-claude-skill-ls) | 列出用户和項目中的 skill |
| [x claude skill add](#x-claude-skill-add) | 添加 skill 到用户或項目中 |
| [x claude skill rm](#x-claude-skill-rm) | 刪除用户或項目中的 skill |
| [x claude skill use](#x-claude-skill-use) | 在全局用户環境中啓用指定 skill，相當於 add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | 在全局用户環境中停用指定的 skill，相當於 rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | 根據當前項目的上下文文件，生成推薦的 skill 列表 |


### x claude skill info

顯示指定 Skill 的索引信息


- **Usage**:

```sh
x claude skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定 Skill 的 ID |


### x claude skill ll

列出可添加的 skill


- **Usage**:

```sh
x claude skill ll
```

### x claude skill ls

列出用户和項目中的 skill


- **Usage**:

```sh
x claude skill ls
```

### x claude skill add

添加 skill 到用户或項目中


- **Usage**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | 在全局用户環境中添加 skill |


### x claude skill rm

刪除用户或項目中的 skill


- **Usage**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除的 skill ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | 在全局用户環境中刪除 skill |


### x claude skill use

在全局用户環境中啓用指定 skill，相當於 add --global


- **Usage**:

```sh
x claude skill use <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


### x claude skill unuse

在全局用户環境中停用指定的 skill，相當於 rm --global


- **Usage**:

```sh
x claude skill unuse <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除的 skill ID |


### x claude skill suggest

根據當前項目的上下文文件，生成推薦的 skill 列表


- **Usage**:

```sh
x claude skill suggest
```