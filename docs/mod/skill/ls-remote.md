---
url: /mod/skill/ls-remote.md
---
# x skill ls-remote

列出所有可用 skills（從遠程倉庫）


::: tip 數據源：x-cmd 模組（x-mod/*）、awesome skill 列表、GitHub 倉庫（--github）。
數據每 7 天自動刷新，使用 'x skill update' 強制刷新。
:::


## Examples

示例: 以 TSV 格式列出所有 skills

```sh
x skill lr --tsv
```

示例: 從 GitHub 倉庫列出 skills

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Usage

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | 以 CSV 格式輸出 |
| `--tsv` | 以 TSV 格式輸出 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | 從 GitHub 倉庫列出 skills |


### x skill ls-remote --github

從 GitHub 倉庫列出 skills


- **Usage**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GitHub 倉庫 URL |
