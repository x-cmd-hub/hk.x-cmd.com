---
url: /mod/skill/dir.md
---
# x skill dir

總結、列出指定的 Skill 目錄

## Examples

示例: 列出指定目錄下的 skills

```sh
x skill dir ls --ws /path/to/test
```

示例: 統計工作區 skill 目錄信息

```sh
x skill dir sum --ws /path/to/test
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill dir ls](#x-skill-dir-ls) | 列出指定目錄下的 skills |
| [x skill dir sum](#x-skill-dir-sum) | 統計 skill 目錄信息 |


### x skill dir ls

列出指定目錄下的 skills


- **Examples**:

示例: 列出指定目錄下的 skills

```sh
x skill dir ls --ws /path/to/test
```

- **Usage**:

```sh
x skill dir ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--ws` | 目錄路徑 |


### x skill dir sum

統計 skill 目錄信息


- **Examples**:

示例: 統計工作區 skill 目錄信息

```sh
x skill dir sum --ws /path/to/test
```

- **Usage**:

```sh
x skill dir sum [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--ws` | 目錄路徑 |
