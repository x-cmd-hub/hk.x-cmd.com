---
url: /mod/gemini/cli.md
---
# x gemini cli

調用 Google 官方推出的 Gemini CLI


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | 管理用户級 Gemini CLI 中的 skill 機制 |


### x gemini cli skill

管理用户級 Gemini CLI 中的 skill 機制


- **Examples**:

在全局用户環境中啓用 anthropics 的 docx

```sh
x gemini cli skill use anthropics/docx
```

在全局用户環境中停用 anthropics 的 docx

```sh
x gemini cli skill unuse anthropics/docx
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | 顯示指定 Skill 的索引信息 |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | 列出可添加的 skill 列表 |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | 列出已經激活的 skill 列表 |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | 添加 skill 到用户或項目中 |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | 刪除用户或項目中的 skill |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | 在全局用户環境中啓用指定的 Skill |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | 在全局用户環境中停用指定的 Skill |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | 根據當前項目的上下文文件，生成推薦的 skill 列表 |


### x gemini cli skill info

顯示指定 Skill 的索引信息


- **Usage**:

```sh
x gemini cli skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定 Skill 的 ID |


### x gemini cli skill ll

列出可添加的 skill 列表


- **Usage**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

列出已經激活的 skill 列表


- **Usage**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

添加 skill 到用户或項目中


- **Usage**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | 在全局用户環境中添加 skill |


### x gemini cli skill rm

刪除用户或項目中的 skill


- **Usage**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除的 skill ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | 在全局用户環境中刪除 skill |


### x gemini cli skill use

在全局用户環境中啓用指定的 Skill


- **Usage**:

```sh
x gemini cli skill use <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | skill ID |


### x gemini cli skill unuse

在全局用户環境中停用指定的 Skill


- **Usage**:

```sh
x gemini cli skill unuse <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | skill ID |


### x gemini cli skill suggest

根據當前項目的上下文文件，生成推薦的 skill 列表


- **Usage**:

```sh
x gemini cli skill suggest
```