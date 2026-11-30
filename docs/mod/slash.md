---
url: /mod/slash.md
---
# x slash

自動掃描多個 Agent 工具目錄的命令和技能，註冊為 shell 可直接運行的 /command。

掃描目錄: .claude, .agents, .codex, .config/opencode, .openclaw

支持 commands/*.md 和 skills/*/SKILL.md 兩種格式。

通過 x agent request 執行，不限於特定 Agent 平台。

## Examples

加載已編譯的 slash command

```sh
x slash init
```

列出所有已註冊的 slash command

```sh
x slash ls
```

查看 review 命令的註冊配置

```sh
x slash get review
```

啓用 review 命令

```sh
x slash enable review
```

禁用 review 命令

```sh
x slash disable review
```

檢查並自動恢復配置

```sh
x slash check
```

通過 x slash run 運行 slash command

```sh
x slash run review "Check the changes in this PR"
```

示例: 審查當前代碼改動

```sh
/review "Check the changes in this PR"
```

示例: 簡化並重構複雜代碼

```sh
/simplify "This logic is too complex"
```

示例: 進行安全審計

```sh
/security-review "Audit the authentication module"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x slash init](/mod/slash/init.md) | 在 shell 啓動時加載已編譯的 slash command |
| [x slash ls](/mod/slash/ls.md) | 列出所有已註冊的 slash command |
| [x slash compile](/mod/slash/compile.md) | 編譯生成 shell 函數代碼 |
| [x slash cat](/mod/slash/cat.md) | 查看當前配置文件內容 |
| [x slash check](/mod/slash/check.md) | 檢查並自動恢復配置 |
| [x slash get](/mod/slash/get.md) | 獲取指定 slash command 的配置 |
| [x slash enable](/mod/slash/enable.md) | 啓用指定的 slash command |
| [x slash disable](/mod/slash/disable.md) | 禁用指定的 slash command |
| [x slash run](/mod/slash/run.md) | 通過 x agent request 運行指定的 slash command |
