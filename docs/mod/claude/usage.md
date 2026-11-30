---
url: /mod/claude/usage.md
---
# x claude usage

分析 token 的使用情況和成本

## Examples

統計最近 7 天的 token 使用情況和成本

```sh
x claude usage
```

統計 2025-12-25 至今的 token 使用情況和成本

```sh
x claude usage daily --start 2025-12-25
```

統計所有項目的 token 使用情況和成本

```sh
x claude usage projects
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | 按日期統計 token 使用情況和成本 |
| [x claude usage monthly](#x-claude-usage-monthly) | 按月份統計 token 使用情況和成本 |
| [x claude usage projects](#x-claude-usage-projects) | 按項目統計 token 使用情況和成本 |


### x claude usage daily

按日期統計 token 使用情況和成本


- **Usage**:

```sh
x claude usage daily [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--start` |  | 起始日期 |
| `--end` |  | 結束日期 |


### x claude usage monthly

按月份統計 token 使用情況和成本


- **Usage**:

```sh
x claude usage monthly [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--start` |  | 起始月份 |
| `--end` |  | 結束月份 |


### x claude usage projects

按項目統計 token 使用情況和成本


- **Usage**:

```sh
x claude usage projects
```