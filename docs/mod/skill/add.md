---
url: /mod/skill/add.md
---
# x skill add

添加 skill 到當前項目（默認安裝到 .agents/skills/ 和 .claude/skills/）


::: tip 默認同時安裝到 .agents/skills/ 和 .claude/skills/ 兩個目錄。
使用 --agent 指定 agent 類型可限定只安裝到該 agent 的目錄。
:::

::: tip 使用 clawhub/ 前綴添加 skill 時，系統會根據網絡環境自動選擇數據源。
中國用户使用 ByteDance/Volcano Engine 鏡像站 (cn.clawhub-mirror.com) 以提升訪問速度；

國際用户使用 OpenCLAW 官方平台 (clawhub.ai)。

詳情參閲：https://cn.clawhub-mirror.com/about 或 https://clawhub.ai/about
:::


## Examples

示例: 添加 pptx skill（默認安裝到 .agents/skills/ 和 .claude/skills/）

```sh
x skill add anthropics/pptx
```

示例: 僅為 claude-code agent 添加 pptx skill

```sh
x skill add anthropics/pptx --agent claude
```

示例: 從 Clawhub 添加 self-improving-agent skill

```sh
x skill add clawhub/self-improving-agent
```

示例: 從 GitHub 倉庫添加多個 skills

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

示例: 從 GitHub 添加 skill，跳過緩存強制重新下載

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Usage

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Skill 來源（skills 或 GitHub URL） |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--skill-dir` |  | 指定 skills 存放目錄 |
| `--agent`, `-a` |  | 指定 AI Agent 類型（限定只安裝到該 agent 的 skill 目錄） |
| `--skill`, `-s` |  | 指定要添加的 skill 名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--project`, `-p` | 安裝到項目作用域 |
| `--global`, `-g` | 安裝到全局作用域 |
| `--no-cache` | 跳過緩存，強制重新下載 |
